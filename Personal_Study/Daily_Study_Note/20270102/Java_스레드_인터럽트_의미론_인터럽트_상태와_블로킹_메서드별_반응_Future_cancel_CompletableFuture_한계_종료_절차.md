Notion 원본: https://www.notion.so/4495a06fd6d381f0bf7fe9f683388a18

# Java 스레드 인터럽트 의미론: 인터럽트 상태와 블로킹 메서드별 반응, `InterruptedException` 처리, `Future.cancel` 과 `CompletableFuture` 의 한계, 스레드 풀 종료 절차

> 2027-01-02 신규 주제 · 확장 대상: JAVA(스레드), Spring(비동기 작업)

## 학습 목표

- 인터럽트가 멈추는 대기와 멈추지 못하는 대기를 구분한다.
- `InterruptedException` 을 잡은 자리에서 복원, 전파, 종료 중 무엇을 할지 정한다.
- 타임아웃과 취소 뒤에도 작업이 계속 도는 코드를 찾아 고친다.
- 처리 중이던 항목을 잃지 않는 종료 절차를 작성한다.

## 1. 인터럽트는 요청이다

`Thread.stop()` 은 JDK 21 에서 호출하면 `UnsupportedOperationException` 을 던진다. 자바에 남은 중단 수단은 `interrupt()` 하나이고, 이것은 상대 스레드를 멈추지 않는다. 하는 일은 두 가지다. 대상의 인터럽트 상태를 참으로 바꾸고, 대상이 특정한 대기 중이면 깨운다. 멈출지 말지는 대상 코드가 정한다.

상태를 읽는 메서드는 둘인데 부작용이 다르다.

| 메서드 | 대상 | 읽은 뒤의 상태 |
|---|---|---|
| `thread.isInterrupted()` | 지정한 스레드 | 그대로 |
| `Thread.interrupted()` | 현재 스레드 | 거짓으로 초기화 |

인터럽트한 상태에서 `Thread.interrupted()` 를 두 번 부르니 `true`, `false` 가 나왔다. 로그에 상태를 남기려고 정적 메서드를 쓰면 로그가 취소 요청을 지워 버린다. 관찰만 할 때는 `Thread.currentThread().isInterrupted()` 를 쓴다.

시작하기 전의 스레드에 `interrupt()` 를 불러도 상태가 남았다. JDK 21 에서 실행해 보니 시작 직후의 값이 `true` 였다.

아래 결과는 모두 OpenJDK 21.0.13 에서 실행해 얻었다.

## 2. 어떤 대기가 깨어나는가

대기 중인 스레드에 100ms 뒤 인터럽트를 걸고 관찰했다.

| 대기 | 반응 | 이후 인터럽트 상태 |
|---|---|---|
| `Thread.sleep`, `Object.wait` | `InterruptedException` | 거짓 |
| `BlockingQueue.take`, `tryLock(시간)`, `lockInterruptibly` | `InterruptedException` | 거짓 |
| `CompletableFuture.get`, `Process.waitFor` | `InterruptedException` | 거짓 |
| `LockSupport.park`, `Selector.select` | 예외 없이 반환 | 참 |
| `ReentrantLock.lock` | 계속 대기 | 락을 얻을 때까지 보류 |
| `CompletableFuture.join` | 계속 대기 | 완료될 때까지 보류 |
| `synchronized` 진입 | 계속 대기 | 참 |
| `ServerSocket.accept` (플랫폼 스레드) | 계속 대기 | 참 |
| `ServerSocketChannel.accept` | `ClosedByInterruptException`, 채널도 닫힘 | 참 |

`InterruptedException` 을 던지는 메서드는 던지면서 상태를 지운다. 예외가 신호를 대신하므로 잡은 쪽이 책임을 넘겨받는다는 약속이다. 이 약속을 모르고 예외를 삼키면 취소 요청은 어디에도 남지 않는다.

`lock()` 과 `join()` 은 깨어나지 않는다. 대기 중에는 상태가 거짓으로 보이는데, 내부에서 인터럽트를 받아 지운 뒤 락을 얻으면 되돌려 놓기 때문이다. 밖에서 `isInterrupted()` 를 찍어 보고 "인터럽트가 안 갔다"고 결론 내리면 틀린다. 교착이 의심되는 구간에서 취소 가능성을 확보하려면 `lockInterruptibly()` 나 시간 제한 `tryLock` 을 쓴다.

JDBC 호출은 대부분 소켓 읽기에서 기다린다. 드라이버가 따로 처리하지 않는 한 인터럽트로 빠져나오지 못한다(일반 지식, 드라이버별 확인 필요). 쿼리는 `Statement.setQueryTimeout` 이나 소켓 타임아웃으로 제한해야 한다.

## 3. 이미 인터럽트된 상태로 들어가면

상태가 참인 채로 블로킹 메서드를 부르면 기다릴 필요가 없어도 예외가 난다. 먼저 상태를 켜 놓고 확인했다.

| 호출 | 결과 |
|---|---|
| `Thread.sleep(1000)` | 즉시 `InterruptedException` |
| 원소가 있는 큐의 `take()` | `InterruptedException` |
| 자리가 있는 큐의 `put()` | `InterruptedException` |
| 허가가 남은 `Semaphore.acquire()` | `InterruptedException` |
| 비어 있는 락의 `lockInterruptibly()` | `InterruptedException` |
| 이미 0인 `CountDownLatch.await()` | `InterruptedException` |
| 완료된 `CompletableFuture.get()` | 정상 반환 |
| `queue.offer(x)`, `queue.poll()` | 정상 |
| `FileChannel.read` | `ClosedByInterruptException`, 채널 닫힘 |
| `FileInputStream.read`, `Files.readString` | 정상 |

정리 코드가 여기에 걸린다. 상태를 복원한 다음 `finally` 에서 `queue.put(실패항목)` 으로 되돌리려 하면 큐에 자리가 있어도 실패한다. 정리 단계에서는 `offer` 처럼 기다리지 않는 메서드를 쓰거나, 정리를 마친 뒤에 상태를 복원한다.

`FileChannel` 은 더 아프다. 한 스레드가 인터럽트되면 채널 자체가 닫혀서 그 채널을 함께 쓰던 다른 스레드까지 실패한다. 여러 스레드가 공유하는 파일을 인터럽트되는 풀에서 읽는다면 채널을 스레드마다 열거나 `AsynchronousFileChannel` 을 고려한다.

## 4. 잡은 자리에서 할 일

선택지는 셋이다. 호출자에게 그대로 던지거나, 던질 수 없으면 상태를 복원하고 빠져나오거나, 내가 그 스레드의 주인이라면 종료한다.

```java
// 1) 전파. 시그니처에 적을 수 있다면 이것이 가장 단순하다.
Order fetch() throws InterruptedException {
	return queue.take();
}

// 2) 복원. Runnable, 스트림 안, 인터페이스 구현처럼 던질 수 없는 자리.
public void run() {
	try {
		while (true) {
			handle(queue.take());
		}
	} catch (InterruptedException e) {
		Thread.currentThread().interrupt();
	}
}
```

`try` 가 반복문을 감싼 위치가 핵심이다. 반대로 반복문 안에서 잡고 복원하면 빠져나오지 못하면서 대기만 사라진다.

```java
while (running) {
	try {
		Thread.sleep(50);
		poll();
	} catch (InterruptedException e) {
		Thread.currentThread().interrupt();   // 복원했지만 반복은 계속
	}
}
```

다음 `sleep` 이 즉시 예외를 던지고, 다시 복원하고, 또 던진다. 50ms 간격이어야 할 반복이 남은 90ms 정도에 28,823번 돌았다. "복원해라"라는 규칙만 외워 적용하면 이렇게 CPU 를 태우는 코드가 된다. 복원 다음 줄에는 `return` 이나 `break` 가 있어야 한다.

`catch (Exception e) { log.error(...) }` 도 같은 문제를 숨긴다. `InterruptedException` 이 `Exception` 의 하위 타입이라 함께 잡히고, 상태는 지워진 채 반복이 이어진다. 블로킹 호출을 감싼 넓은 `catch` 앞에는 `InterruptedException` 을 따로 둔다.

중간에 그만둘 수 없는 작업이라면 기억해 두었다가 끝나고 복원한다.

```java
static void awaitFully(CountDownLatch latch) {
	boolean interrupted = false;
	try {
		while (true) {
			try {
				latch.await();
				return;
			} catch (InterruptedException e) {
				interrupted = true;
			}
		}
	} finally {
		if (interrupted) {
			Thread.currentThread().interrupt();
		}
	}
}
```

인터럽트를 받고도 끝까지 기다렸고, 끝난 뒤 상태가 참으로 남았다. Guava 의 `Uninterruptibles` 가 이 모양이다.

## 5. 계산만 하는 작업

블로킹 호출이 없는 반복문에는 깨어날 지점이 없다. 직접 확인해야 한다.

```java
for (int i = 0; i < rows.size(); i++) {
	if (Thread.currentThread().isInterrupted()) {
		throw new CancellationException("처리 " + i + "건에서 중단");
	}
	process(rows.get(i));
}
```

비용은 무시할 만하다. 2억 번 확인에 45ms 가 걸렸다. 매 건 확인해도 되지만, 중단해도 되는 경계인지가 더 중요하다. 파일 하나를 반쯤 쓴 지점이나 트랜잭션 중간이 아니라 한 건이 끝난 지점에 둔다.

## 6. Future 취소가 하는 일

`cancel(true)` 는 실행 중인 스레드에 인터럽트를 건다. `cancel(false)` 는 아무 신호도 보내지 않고 결과만 버린다. 둘 다 `Future` 는 즉시 완료 상태가 된다.

인터럽트를 무시하는 작업을 취소해 보면 간극이 드러난다.

```java
Future<?> f = pool.submit(() -> {
	while (!stop.get()) {
		try {
			Thread.sleep(20);
		} catch (InterruptedException e) {
			// 무시
		}
	}
});
f.cancel(true);
f.isDone();        // true
f.isCancelled();   // true
```

`isDone()` 이 참인데 스레드는 계속 돌고 있었다. 스레드 하나짜리 풀에 다음 작업을 넣으니 200ms 안에 시작하지 못했다. `isDone` 은 결과를 더 기다릴 필요가 없다는 뜻이지 작업이 끝났다는 뜻이 아니다. 취소한 작업이 쓰던 파일이나 커넥션을 바로 정리하면 아직 쓰고 있는 것을 닫게 된다.

`get(시간)` 의 타임아웃도 작업을 멈추지 않는다. 50ms 에 `TimeoutException` 이 난 작업이 600ms 를 다 채우고 끝났다. 시간을 넘긴 작업을 그만두게 하려면 직접 취소한다.

```java
try {
	return f.get(3, TimeUnit.SECONDS);
} catch (TimeoutException e) {
	f.cancel(true);
	throw new ReportTimeoutException(e);
}
```

`invokeAll(작업들, 시간)` 과 `invokeAny` 는 남은 작업을 스스로 취소한다. 실행해 보니 둘 다 늦은 작업이 인터럽트를 받았다.

큐에서 기다리던 작업을 취소하면 실행되지는 않지만 큐에는 남는다. 취소 직후 큐 크기는 그대로 1이었다. 취소가 잦은 풀은 큐 길이 지표가 부풀고 용량 제한 큐가 일찍 찬다. `ThreadPoolExecutor.purge()` 로 걷어낼 수 있다.

풀은 작업 사이에 인터럽트 상태를 정리한다. 앞 작업이 상태를 켠 채 끝나도 다음 작업은 거짓으로 시작했다.

## 7. CompletableFuture 는 인터럽트하지 않는다

```java
CompletableFuture<Void> cf = CompletableFuture.runAsync(task, pool);
cf.cancel(true);
```

`cancel` 은 `true` 를 돌려줬지만 작업은 인터럽트 없이 끝까지 실행됐다. 문서에도 매개변수가 효과 없다고 적혀 있다. `orTimeout` 역시 결과만 `TimeoutException` 으로 완료시키고 작업은 그대로 돈다.

외부 호출에 `orTimeout(3초)` 을 붙여 두면 응답은 빨라지지만 느린 호출이 풀의 스레드를 계속 차지한다. 장애가 길어지면 타임아웃은 잘 나는데 풀이 말라 모든 요청이 막힌다. HTTP 클라이언트와 DB 자체의 타임아웃을 먼저 걸고 `orTimeout` 은 그보다 길게 둔다. 정말로 멈춰야 하는 작업이면 `ExecutorService.submit` 이 돌려준 `Future` 를 보관해 취소한다.

Spring 의 `@Async` 가 `CompletableFuture` 를 돌려주는 경우도 같은 한계를 갖는다(일반 지식).

## 8. 종료 절차

`shutdown()` 은 새 작업을 거절하고 들어온 작업은 끝까지 처리한다. `shutdownNow()` 는 실행 중인 스레드를 모두 인터럽트하고 시작하지 못한 작업을 돌려준다.

```java
pool.shutdown();
if (!pool.awaitTermination(20, TimeUnit.SECONDS)) {
	List<Runnable> pending = pool.shutdownNow();
	log.warn("시작하지 못한 작업 {}건", pending.size());
	if (!pool.awaitTermination(5, TimeUnit.SECONDS)) {
		log.error("인터럽트에 반응하지 않는 작업이 있음");
	}
}
```

인터럽트를 무시하는 작업이 있으면 두 번째 `awaitTermination` 도 거짓이다. 앞 절의 작업으로 실행하니 그랬고, 작업이 보는 플래그를 내린 뒤에야 참이 됐다. 마지막 로그가 그런 작업의 존재를 알려 주는 유일한 신호다.

JDK 19 부터 `ExecutorService` 는 `close()` 를 갖는다. 작업이 끝날 때까지 기한 없이 기다리며, 기다리는 스레드가 인터럽트되면 그때 `shutdownNow()` 를 부른다. 상태를 켜 놓고 `close()` 를 불렀더니 안에서 돌던 작업이 인터럽트를 받고 끝났다. 시간 제한이 필요하면 위의 절차를 쓴다.

큐에서 꺼내 처리하는 소비자는 종료할 때 남은 항목을 챙긴다.

```java
} catch (InterruptedException e) {
	Thread.currentThread().interrupt();
} finally {
	List<Job> rest = new ArrayList<>();
	queue.drainTo(rest);      // 기다리지 않으므로 인터럽트 상태에서도 동작
	repository.markPending(rest);
}
```

`markPending` 이 블로킹 메서드를 쓴다면 3절의 이유로 실패할 수 있다. 저장이 꼭 필요하면 복원을 저장 뒤로 옮긴다. 강제 종료까지 견뎌야 하는 작업은 메모리 큐가 아니라 테이블이나 브로커에 상태를 둔다.

## 9. 가상 스레드에서 달라지는 점

가상 스레드도 같은 규칙을 따르지만 소켓이 다르다. 플랫폼 스레드의 `ServerSocket.accept()` 는 인터럽트에 반응하지 않았는데, 가상 스레드에서는 `SocketException: Closed by interrupt` 가 나고 소켓이 닫혔다. 상태는 참으로 남는다.

취소가 더 잘 듣는다는 장점과 소켓이 닫힌다는 부작용이 함께 온다. 커넥션 풀에서 빌린 연결을 쓰던 가상 스레드를 인터럽트하면 그 연결은 깨진 채 반납될 수 있으므로 풀의 유효성 검사가 필요하다.

플랫폼 스레드에서 소켓 대기를 풀려면 다른 스레드에서 소켓을 닫는다. `close()` 를 부르니 기다리던 쪽에서 `SocketException: Socket closed` 가 났다.

## 10. 리뷰 기준

`InterruptedException` 을 잡는 곳마다 그다음에 실행되는 줄이 무엇인지 본다. 반복이 이어지면 잘못이다. 타임아웃이 있는 곳에서는 시간이 지난 작업이 실제로 멈추는지 본다. `cancel` 이 없거나 `CompletableFuture` 라면 멈추지 않는다. 취소할 수 있어야 하는 작업이라면 안쪽의 블로킹 호출이 2절 표의 어느 줄에 해당하는지 확인한다. 반응하지 않는 호출이 하나라도 있으면 그 호출 자체에 시간 제한을 건다.

## 참고

- Java SE 21, Thread.interrupt: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html#interrupt()
- Java SE 21, CompletableFuture.cancel: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html#cancel(boolean)
- Java SE 21, ExecutorService: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html
- Java SE 21, InterruptibleChannel: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/InterruptibleChannel.html
- JEP 444, Virtual Threads: https://openjdk.org/jeps/444
- Java Concurrency in Practice, 7장 Cancellation and Shutdown, Brian Goetz 외
