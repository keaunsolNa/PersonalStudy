Notion 원본: https://www.notion.so/42a5a06fd6d381079721c74822a7c0c0

# Java 예외 처리 내부: 예외 테이블과 finally 복제, finally 의 return 이 예외를 삼키는 경로, try-with-resources 디슈가링과 suppressed 예외, 스택 트레이스 생성 비용과 OmitStackTraceInFastThrow, 예외 체이닝과 스택 없는 예외

> 2026-12-03 신규 주제 · 확장 대상: JAVA(예외 문법), Spring(예외 처리 계층)

## 학습 목표

- `javap -c` 의 예외 테이블을 읽어 try/catch/finally 가 바이트코드에서 어떤 구간과 핸들러로 바뀌는지 확인한다.
- finally 의 `return`·`throw` 와 수동 `close()` 가 원본 예외를 버리는 경로를 바이트코드와 실행 결과로 추적한다.
- try-with-resources 의 닫는 순서와 `addSuppressed` 호출 위치를 디슈가링 결과에서 짚는다.
- 스택 트레이스 생성 비용을 재고, 스택이 비어 있는 예외가 만들어지는 두 경로(생성자 플래그, JIT fast throw)를 구분한다.

실행 환경은 OpenJDK 21.0.13(HotSpot Server VM, mixed mode), Linux x86_64, vCPU 2개(Xeon 2.30GHz)다. 아래 출력·바이트코드·수치는 이 환경에서 실행한 결과다.

## 1. 예외 테이블: try 는 명령어가 아니라 구간 정보다

JVM 에는 try 를 여는 명령어가 없다. 메서드의 `Code` 속성에 붙은 예외 테이블이 "pc 가 `[from, to)` 구간일 때 `type` 예외가 나면 `target` 으로 점프한다"는 행을 들고 있다.

```java
static int readValue(int[] values) {
	try {
		return values[0];
	} catch (ArrayIndexOutOfBoundsException e) {
		return -1;
	} finally {
		System.out.println("cleanup");
	}
}
```

`javap -c -p FinallyDemo` 결과다(주석을 줄이고 연속 명령 일부를 한 줄로 묶었다).

```text
   0~2: values[0] 로드
   3: istore_1          // 반환값을 지역 변수 1에 보관
   4~9: println("cleanup")   // finally 사본 1 (정상 경로)
  12: iload_1
  13: ireturn
  14: astore_1          // catch 핸들러
  15: iconst_m1
  16: istore_2
  17~22: println("cleanup")  // finally 사본 2 (catch 경로)
  25: iload_2
  26: ireturn
  27: astore_3          // any 핸들러
  28~33: println("cleanup")  // finally 사본 3 (예외 전파 경로)
  36: aload_3
  37: athrow
Exception table:
   from    to  target type
       0     4    14   Class java/lang/ArrayIndexOutOfBoundsException
       0     4    27   any
      14    17    27   any
```

`to` 는 구간에 포함되지 않는다. 테이블은 위에서부터 검사하므로 `0~4` 에서 난 `ArrayIndexOutOfBoundsException` 은 첫 행, 그 외는 `any` 행에 걸린다. `any` 는 catch_type 인덱스 0, 즉 모든 `Throwable` 을 뜻한다. 셋째 행 `14~17` 은 catch 블록 실행 중에 난 예외도 finally 를 거치게 한다. finally 사본(4~12, 17~25)은 어느 행에도 없으므로 finally 안에서 난 예외는 같은 finally 를 다시 타지 않는다.

## 2. finally 복제와 반환값 스냅샷

위 바이트코드에서 `println` 이 세 번 나온다. javac 는 finally 본문을 서브루틴으로 호출하지 않고 탈출 경로마다 복사해 넣는다. 탈출 경로가 많고 finally 가 길면 클래스 파일이 그만큼 커지므로 긴 정리 로직은 메서드로 뺀다.

복제 위치가 "반환값 계산 뒤, `ireturn` 앞"이라는 점이 스냅샷 의미론을 만든다.

```java
static int returnSnapshot() {
	int count = 1;
	try {
		return count;
	} finally {
		count = 99;
	}
}
```

`returnReference()` 는 `StringBuilder("try")` 를 try 에서 반환하고 finally 에서 `append("+finally")` 를 호출한다.

```text
// returnSnapshot
   2: iload_0
   3: istore_1     // return 값 복사
   4: bipush 99
   6: istore_0     // finally 는 원본 슬롯만 바꾼다
   7: iload_1
   8: ireturn
```

```text
returnSnapshot=1
returnReference=try+finally
```

기본형은 복사본이 반환되므로 finally 의 대입이 보이지 않는다. 참조형은 참조값만 복사되므로 finally 에서 바꾼 객체 상태가 호출자에게 보인다.

## 3. finally 의 return 과 throw 가 예외를 삼키는 경로

```java
@SuppressWarnings("finally")
static int swallowByReturn() {
	try {
		throw new IllegalStateException("lost");
	} finally {
		return 7;
	}
}
```

`replaceByThrow()` 는 try 에서 `IllegalStateException("original")` 을, finally 에서 `IllegalArgumentException("from finally")` 을 던진다.

```text
// swallowByReturn
   9: athrow
  10: astore_0      // any 핸들러가 예외를 지역 변수 0에 저장
  11: bipush 7
  13: ireturn       // 다시 던지는 aload_0/athrow 가 없다
Exception table:
       0    11    10   any
```

```text
swallowByReturn=7
java.lang.IllegalArgumentException: from finally cause=null suppressed=0
```

1절의 `any` 핸들러는 `astore → finally 사본 → aload → athrow` 순서였다. finally 가 `return` 으로 끝나면 javac 는 뒤쪽 `aload/athrow` 를 만들지 않는다. 예외 객체는 지역 변수에 저장된 채 버려지고 호출자는 7을 받는다. `throw` 로 끝나는 경우도 같아서 원본 예외는 새 예외의 `cause` 에도 `suppressed` 에도 없다.

옵션 없이 컴파일하면 경고가 없고(`@SuppressWarnings` 제거 기준), `-Xlint:finally` 를 줘야 `warning: [finally] finally clause cannot complete normally` 가 나온다.

## 4. try-with-resources 디슈가링

```java
static void useOne(NamedResource source) throws Exception {
	try (NamedResource resource = source) {
		System.out.println("body");
	}
}
```

```text
   0: aload_0
   1: astore_1
   2~7: println("body")
  10: aload_1
  11: ifnull        41      // 정상 경로: null 이면 close 생략
  14: aload_1
  15: invokevirtual close
  18: goto          41
  21: astore_2              // 본문 예외(primary)
  22: aload_1
  23: ifnull        39
  26: aload_1
  27: invokevirtual close
  30: goto          39
  33: astore_3              // close 예외
  34: aload_2
  35: aload_3
  36: invokevirtual Throwable.addSuppressed
  39: aload_2
  40: athrow                // 항상 primary 를 던진다
  41: return
Exception table:
       2    10    21   Class java/lang/Throwable
      26    30    33   Class java/lang/Throwable
```

자원이 null 이면 `ifnull` 로 `close()` 를 건너뛴다. `useOne(null)` 은 `body` 를 출력하고 NPE 없이 끝났다. 정상 경로의 `close()`(14~18)는 예외 테이블 밖이라서 본문이 성공하고 `close()` 만 실패하면 그 예외가 그대로 전파된다. 본문이 실패한 경로의 `close()`(26~30)만 둘째 행으로 보호되고, 거기서 난 예외는 `addSuppressed` 로 primary 에 붙는다.

## 5. 닫는 순서와 suppressed 예외 관찰

```java
static void closeInReverse() {
	try (NamedResource first = new NamedResource("A", true);
		NamedResource second = new NamedResource("B", true)) {
		throw new IllegalArgumentException("body failed");
	}
}
```

`closeManually()` 는 자원 D 를 열고 같은 본문 예외를 던진 뒤 finally 에서 `resource.close()` 를 직접 부른다. `NamedResource` 는 생성과 `close()` 때 이름을 출력하고 둘째 인자가 true 면 `close()` 에서 `IllegalStateException` 을 던진다.

```text
open A
open B
close B
close A
java.lang.IllegalArgumentException: body failed
	at ResourceDemo.closeInReverse(ResourceDemo.java:30)
	at ResourceDemo.main(ResourceDemo.java:51)
	Suppressed: java.lang.IllegalStateException: close failed: B
		at ResourceDemo$NamedResource.close(ResourceDemo.java:16)
		...
	Suppressed: java.lang.IllegalStateException: close failed: A
		...
open D
close D
manual=java.lang.IllegalStateException: close failed: D suppressed=0
```

자원은 선언 역순으로 닫히고, B 의 `close()` 가 실패해도 A 는 닫힌다. `getSuppressed()` 순서는 닫힌 순서(B, A)다. 수동 finally 는 3절과 같은 경로를 타서 `close()` 예외가 본문 예외를 덮어쓰고 `body failed` 는 어디에도 남지 않는다.

## 6. 스택 트레이스 생성 비용과 스택 없는 예외

`Throwable` 생성자는 `fillInStackTrace()` 를 호출해 현재 스레드의 프레임을 걸어 올라가며 기록한다. 비용은 스택 깊이에 비례한다. 네 인자 생성자 `Throwable(message, cause, enableSuppression, writableStackTrace)` 에서 `writableStackTrace` 를 false 로 주면 이 단계를 건너뛴다.

```java
static class StacklessException extends RuntimeException {
	private static final long serialVersionUID = 1L;

	StacklessException(String message) {
		super(message, null, false, false);
	}
}
```

재귀로 지정한 깊이까지 내려가 예외를 던지는 메서드를 만들고, 깊이별로 20만 회씩 던지고 잡는 루프를 `System.nanoTime()` 으로 쟀다(3라운드 중 마지막 값, ns/회). JMH 가 아닌 거친 측정이고 실행마다 10~25% 흔들렸으므로 자릿수만 본다.

| 재귀 깊이 | 일반 예외 | 스택 없는 예외 | 예외 없이 반환만 |
| --- | --- | --- | --- |
| 1 | 503 ns | 10 ns | 0 ns |
| 10 | 877 ns | 250 ns | 12 ns |
| 100 | 5,996 ns | 2,382 ns | 60 ns |
| 500 | 27,444 ns | 11,353 ns | 349 ns |

깊이 1에서는 비용 대부분이 스택 기록이고, 스택을 끄면 50분의 1 수준이 된다. 깊이가 커지면 스택 없는 예외도 느려진다. 프레임을 되감으며 핸들러를 찾는 비용은 플래그와 무관하다. 깊이 100에서는 스택을 꺼도 건당 2μs 를 넘었다.

스택 없는 예외의 `getStackTrace().length` 는 0이었다. `enableSuppression=false` 라서 `addSuppressed` 호출 뒤에도 `getSuppressed().length` 는 0이었고, `printStackTrace` 는 `StackCostDemo$StacklessException: fast` 한 줄만 찍었다. 발생 위치를 추적할 수 없으므로 메시지와 타입만으로 원인이 확정되는 업무 예외에 한정한다.

## 7. OmitStackTraceInFastThrow 와 helpful NPE 메시지

핫 코드에서 같은 암시적 예외가 반복되면 JIT 컴파일된 코드는 새 예외를 만들지 않고 미리 만들어 둔 스택 없는 예외를 던진다. 이 동작을 제어하는 플래그가 `-XX:+OmitStackTraceInFastThrow`(기본 켜짐)다.

```java
static int readLength(String text) {
	return text.length();
}
```

`main` 은 `readLength(null)` 을 200만 번 호출해 NPE 를 잡고, 첫 예외(first)와 마지막 예외(last)의 프레임 수·메시지, `getStackTrace().length == 0` 이 처음 관찰된 반복 번호를 출력한다.

```text
# java FastThrowDemo
first: frames=2 message=Cannot invoke "String.length()" because "<parameter1>" is null
last : frames=0 message=null
firstEmptyAt=5283

# java -XX:-OmitStackTraceInFastThrow FastThrowDemo
last : frames=2 message=Cannot invoke "String.length()" because "<parameter1>" is null
firstEmptyAt=-1
```

이 환경에서 재현됐다. 기본 설정에서는 5,283번째 반복부터 스택이 0프레임이 됐고(다른 실행에서는 5,309) 메시지도 null 이 됐다. `last.printStackTrace()` 는 `java.lang.NullPointerException` 한 줄만 찍었다. 같은 로그의 앞쪽에서 스택이 살아 있는 첫 발생을 찾거나, `-XX:-OmitStackTraceInFastThrow` 로 재기동한다. 플래그를 끄면 반복 예외마다 6절의 비용을 낸다. `ArithmeticException`, `ArrayIndexOutOfBoundsException` 등 다른 암시적 예외도 대상으로 알려져 있으나 미검증이다.

메시지의 `"<parameter1>"` 은 JEP 358 helpful NPE 가 지역 변수 이름을 찾지 못했다는 표시다. `javac -g` 로 컴파일하면 `because "text" is null` 로 바뀌었다. 필드 체인 `member.address.city.length()` 는 `-g` 없이 `Cannot read field "city" because "<local1>.address" is null`, `-g` 로는 `"member.address" is null` 을 출력했다. `-XX:-ShowCodeDetailsInExceptionMessages` 를 주면 메시지는 null 이었다.

## 8. 예외 체이닝, multi-catch, 정밀 rethrow

```java
static void wrapWithCause() {
	try {
		loadOrder();
	} catch (SQLException e) {
		throw new OrderException("order load failed", e);
	}
}
```

`wrapWithoutCause()` 는 catch 에서 `new OrderException("order load failed: " + e.getMessage())` 를 던진다.

```text
ChainDemo$OrderException: order load failed
	at ChainDemo.wrapWithCause(ChainDemo.java:23)
	...
Caused by: java.sql.SQLException: connection reset
	at ChainDemo.loadOrder(ChainDemo.java:16)
	at ChainDemo.wrapWithCause(ChainDemo.java:21)
	... 1 more
ChainDemo$OrderException: order load failed: connection reset
	at ChainDemo.wrapWithoutCause(ChainDemo.java:31)
	...
```

`cause` 를 넘기지 않으면 메시지 문자열만 남고 발생 지점(`loadOrder` 16행)과 원본 타입이 사라진다. `cause` 생성자가 없는 레거시 예외는 `initCause()` 로 붙이되 한 번만 된다.

두 번째 `initCause` 호출은 `IllegalStateException: Can't overwrite cause with java.lang.RuntimeException: again` 으로 실패했다. 생성자에 `cause` 로 null 을 명시한 경우도 "설정됨"으로 취급되어 같은 예외가 났다.

```java
static void rethrowPrecisely(boolean useFile) throws IOException, SQLException {
	try {
		if (useFile) {
			throw new IOException("disk");
		}
		throw new SQLException("db");
	} catch (Exception e) {
		System.out.println("log " + e.getClass().getSimpleName());
		throw e;
	}
}
```

`catch (Exception e)` 로 잡아 다시 던지는데 `throws` 는 두 타입만 선언했고 컴파일된다. 컴파일러가 try 블록이 던질 수 있는 체크 예외로 `throw e` 의 타입을 좁힌다. 호출부의 `catch (IOException | SQLException e)` 에는 인자에 따라 두 타입이 각각 잡혔다. 조건은 `e` 가 사실상 final 인 것이다. `e = new Exception("replaced")` 를 넣자 `unreported exception Exception; must be caught or declared to be thrown` 으로 컴파일이 실패했다. multi-catch 파라미터는 암묵적 final 이라 대입하면 `multi-catch parameter e may not be assigned` 오류가 난다.

Spring 관련 메모(여기서 실행하지 않음, 공식 문서 기준): `@Transactional` 은 기본적으로 `RuntimeException` 과 `Error` 에서만 롤백하고 체크 예외에서는 커밋한다. 체크 예외로 롤백하려면 `rollbackFor` 를 지정한다. finally 의 `return` 이 예외를 삼키면 프록시는 예외를 보지 못한다.

## 9. 점검표

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| 예외가 났는데 메서드가 정상값을 반환 | finally 의 `return` 이 any 핸들러의 재던지기를 없앰 | finally 에서 `return`·`throw` 금지, `-Xlint:finally` 적용 |
| 본문 예외 대신 close 예외만 로그에 남음 | 수동 finally 의 `close()` 예외가 덮어씀 | try-with-resources 로 전환, `getSuppressed()` 확인 |
| `Caused by` 없이 감싼 예외만 보임 | 래핑 시 `cause` 미전달 | `(message, cause)` 생성자 사용, 없으면 `initCause` 1회 |
| NPE 로그에 스택과 메시지가 없음 | JIT fast throw 가 사전 할당 예외를 던짐 | 첫 발생 로그 탐색, `-XX:-OmitStackTraceInFastThrow` |
| 체크 예외인데 트랜잭션이 커밋됨 | `@Transactional` 기본 롤백 대상이 언체크 예외 | `rollbackFor` 지정(미실행, 문서 기준) |

## 참고

- JLS 21 §14.20.2 try-finally 실행: https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20.2
- JLS 21 §14.20.3 try-with-resources: https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20.3
- JVMS 21 §3.12 Throwing and Handling Exceptions: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-3.html#jvms-3.12
- Javadoc `java.lang.Throwable` (Java SE 21): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Throwable.html
- JEP 358 Helpful NullPointerExceptions: https://openjdk.org/jeps/358
- Spring `@Transactional` Javadoc: https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/annotation/Transactional.html
