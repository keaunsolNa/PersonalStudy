Notion 원본: https://www.notion.so/4475a06fd6d38199ba53d437b24436fe

# Java 중첩 클래스와 람다 캡처: 바깥 인스턴스 참조와 누수, JDK 18 의 this$0 생략, 사실상 final 규칙, this 의 의미 차이, 메서드 참조의 평가 시점, 람다 인스턴스 재사용

> 2026-12-31 신규 주제 · 확장 대상: JAVA(내부 클래스, 람다)

## 학습 목표

- 어떤 형태가 바깥 인스턴스를 붙잡는지 필드 수준에서 판별한다.
- 캡처를 줄여 누수와 직렬화 실패를 막는다.
- 익명 클래스를 람다로 바꿀 때 동작이 달라지는 지점을 찾는다.
- 메서드 참조와 람다의 평가 시점 차이를 코드 리뷰에서 잡아낸다.

## 1. 확인 환경

OpenJDK 21.0.13 에서 컴파일하고 실행했다. 누수 판정은 바깥 객체를 `WeakReference` 로 감싸고, 안쪽 객체만 강하게 잡은 채 `System.gc()` 를 다섯 번 부른 뒤 참조가 남는지로 했다. 필드 목록은 리플렉션 `getDeclaredFields()` 결과다.

## 2. 누가 바깥 인스턴스를 붙잡는가

바깥 클래스 `Cap` 은 50MB 배열과 `int n` 을 갖는다. 아홉 가지 형태를 만들어 비교했다.

| 형태 | 생성된 필드 | 바깥 객체 회수 |
|---|---|---|
| 내부 클래스, 바깥 멤버 미사용 | 없음 | 됨 |
| 내부 클래스, `n` 사용 | `this$0: Cap` | 안 됨 |
| `static` 중첩 클래스 | 없음 | 됨 |
| 내부 클래스 + `Serializable`, 미사용 | `this$0: Cap` | 안 됨 |
| 익명 클래스, 미사용 | 없음 | 됨 |
| 익명 클래스, `n` 사용 | `this$0: Cap` | 안 됨 |
| 람다, 미사용 | 없음 | 됨 |
| 람다, `n` 사용 | `arg$1: Cap` | 안 됨 |
| 람다, 지역 변수로 복사한 값 사용 | `arg$1: int` | 됨 |

`n` 은 `int` 하나인데 50MB 가 함께 묶인다. 코드의 `n` 이 실제로는 `this.n` 이기 때문이다. 람다가 캡처하는 것은 필드 값이 아니라 `this` 다. 마지막 줄처럼 지역 변수에 옮기면 값만 캡처한다.

```java
Runnable leaking() {
	return () -> System.out.print(n);        // this 를 캡처
}

Runnable detached() {
	int count = n;
	return () -> System.out.print(count);    // int 를 캡처
}
```

두 코드는 의미도 다르다. 앞은 실행 시점의 `n`, 뒤는 생성 시점의 `n` 을 읽는다. 누수를 고치려고 기계적으로 바꾸면 최신 값을 읽어야 하는 콜백이 옛 값에 고정된다.

문제가 되는 것은 안쪽 객체가 바깥보다 오래 살 때다. 요청 객체가 만든 콜백을 싱글턴 이벤트 버스나 정적 캐시, 스케줄러에 등록하는 구조가 전형적이다. 힙 덤프에서 `this$0` 나 `arg$1` 을 거쳐 큰 객체에 닿는 경로가 보이면 이 유형이다.

## 3. this$0 생략은 JDK 18 부터다

"내부 클래스는 항상 바깥 참조를 갖는다"는 설명은 이제 조건부로만 맞다. 같은 소스를 `--release 17` 로 컴파일하면 바깥 멤버를 쓰지 않는 내부 클래스에도 `this$0` 이 생기고 누수가 재현됐다. JDK 18 의 javac 부터 쓰지 않는 필드를 생략한다(JDK-8271623).

기억할 조건이 셋 있다.

첫째, 실행 JVM 이 아니라 컴파일 대상 버전이 기준이다. JDK 21 로 빌드해도 `--release 17` 이면 예전 동작이다. 의존 라이브러리도 각자 컴파일된 시점의 모양을 유지한다.

둘째, `Serializable` 이면서 `serialVersionUID` 가 없는 클래스는 생략하지 않는다. 표의 네 번째 줄이 여기에 해당한다. 필드가 사라지면 기본 `serialVersionUID` 계산이 달라져 기존 직렬화 데이터를 못 읽기 때문이다.

셋째, 생성자 매개변수는 그대로 남는다. `javap` 으로 보면 필드가 없는 클래스도 `Cap$Inner(Cap)` 이다. 리플렉션으로 기본 생성자를 찾으면 여전히 실패한다.

```text
java.lang.NoSuchMethodException: Cap$Inner.<init>()
```

DTO 를 `static` 없이 중첩 선언했을 때 Jackson 이나 JPA 가 인스턴스를 만들지 못하는 원인이 이것이다. 최적화에 기대지 말고 바깥 인스턴스가 필요 없는 중첩 클래스에는 `static` 을 붙인다. 중첩 `record`, `enum`, 인터페이스는 항상 암묵적으로 `static` 이라 이 고민이 없다. 정적 메서드에서 내부 클래스를 `new In()` 으로 만들면 `non-static variable this cannot be referenced from a static context` 로 막히는 것도 같은 이유다.

## 4. this 와 이름 범위가 다르다

익명 클래스는 새 클래스이고 람다는 바깥 메서드의 일부다.

```java
class Cap {
	String name = "outer";

	Shape anon() {
		return new Shape() {
			String name = "anon";

			public String who() {
				return this.name + "/" + Cap.this.name;   // anon/outer
			}
		};
	}

	Shape lambda() {
		return () -> this.name;                           // outer
	}
}
```

IDE 의 "람다로 변환"은 `this` 를 쓰는 익명 클래스에 대해서는 대개 제안하지 않지만, 손으로 바꿀 때 놓치기 쉽다. 자기 자신을 해제하는 리스너가 대표 사례다. `bus.unregister(this)` 가 익명 클래스 안에 있으면 리스너를 넘기고, 람다로 바꾸면 바깥 객체를 넘긴다. 매개변수 타입이 `Object` 라면 컴파일도 된다.

지역 변수 이름도 규칙이 갈린다. 바깥 메서드에 `int z` 가 있을 때 람다 안에서 `int z` 를 다시 선언하면 `variable z is already defined` 오류다. 익명 클래스의 메서드 안에서는 새 범위라 허용되고 바깥 변수를 가린다.

람다는 스스로를 가리킬 수단이 없다. 지역 변수에 담은 람다가 자기 이름을 부르면 `variable rec might not have been initialized`, 필드 초기화식이면 `self-reference in initializer` 가 난다. 재귀가 필요하면 메서드로 빼고 메서드 참조를 넘긴다.

## 5. 사실상 final: 값 복사를 숨기지 않기 위한 규칙

지역 변수는 스택 프레임에 있고 람다는 그 프레임보다 오래 살 수 있다. 그래서 값을 복사해 넣는다. 복사본과 원본이 달라질 수 있다면 어느 값인지 헷갈리므로, 재대입이 한 번이라도 있는 변수는 캡처를 금지한다.

```java
int x = 0;
Runnable r = () -> System.out.println(x);   // 오류
x++;                                         // 캡처 뒤의 재대입도 원인이 된다
```

오류는 캡처한 줄에 나지만 원인은 아래의 `x++` 일 수 있다. 선언과 대입이 나뉘어도 경로마다 정확히 한 번만 대입되면 사실상 final 로 인정된다.

```java
int y;
if (cond) {
	y = 1;
} else {
	y = 2;
}
Runnable q = () -> System.out.println(y);   // 통과
```

반복문은 형태에 따라 다르다. `for (int i = 0; ...; i++)` 의 `i` 는 하나의 변수가 계속 바뀌므로 캡처할 수 없다. 향상된 for 문은 반복마다 새 변수라서 캡처할 수 있고, 세 번 도는 동안 만든 람다가 각각 `1 2 3` 을 출력했다.

필드는 이 제한을 받지 않는다. 값이 아니라 `this` 를 복사하기 때문이다. 규칙을 피하려고 배열 한 칸을 쓰는 코드도 컴파일된다.

```java
int[] count = {0};
IntStream.range(0, 1_000_000).parallel().forEach(i -> count[0]++);
System.out.println(count[0]);   // 이번 실행에서는 998455
```

네 번 실행해 두 번은 정확히 1000000 이 나왔고 두 번은 모자랐다. 배열 참조는 final 이지만 원소는 여러 스레드가 동시에 고친다. 이 규칙이 스레드 안전성을 보장하는 것이 아니라, 안전하지 않은 공유를 쓰기 번거롭게 만들 뿐이다. 합계는 `sum()` 이나 `LongAdder` 로 구한다.

## 6. 메서드 참조는 수신 객체를 먼저 평가한다

`expr::method` 는 만들어지는 순간 `expr` 을 평가해 결과를 저장한다. 람다는 호출될 때마다 본문을 평가한다.

```java
StringBuilder[] h = { new StringBuilder("old") };
Supplier<String> ref = h[0]::toString;
Supplier<String> lam = () -> h[0].toString();
h[0] = new StringBuilder("new");

ref.get();   // old
lam.get();   // new
```

필드를 수신 객체로 쓸 때 문제가 커진다. `this.client::send` 를 등록해 둔 뒤 설정 갱신으로 `client` 를 교체하면, 등록된 참조는 닫힌 옛 클라이언트를 계속 부른다. `req -> client.send(req)` 로 쓰면 `this` 를 통해 매번 새 필드를 읽는다. 정적 분석 도구의 "메서드 참조로 바꾸라"는 제안을 그대로 적용하면 안 되는 경우다.

객체가 같고 상태만 바뀌면 둘 다 최신 상태를 본다. `sb::toString` 을 만든 뒤 `sb.append("b")` 를 하면 `ab` 가 나온다. 고정되는 것은 참조이지 내용이 아니다.

null 처리 시점도 다르다. 수신 객체가 null 이면 메서드 참조는 생성하는 줄에서 `NullPointerException` 이 나고, 람다는 호출할 때 난다. 전자가 원인 위치에 더 가깝다. 다만 `Optional.orElseGet(fallback::load)` 에서 `fallback` 이 null 이면 값이 있어 대체 경로를 쓰지 않는 경우에도 실패한다.

## 7. 인스턴스 재사용과 할당 비용

| 비교 | 결과 |
|---|---|
| 캡처 없는 람다, 같은 코드 위치를 두 번 실행 | 같은 객체 |
| 캡처하는 람다, 같은 값으로 두 번 | 다른 객체 |
| 본문이 같은 캡처 없는 람다 두 개, 다른 위치 | 다른 객체 |

HotSpot 은 캡처가 없는 람다를 호출 위치마다 하나만 만든다. 결과를 정적 필드에 저장해 할당이 제거되지 않게 하고 100만 번 만들었을 때, 캡처 없는 쪽은 회당 0바이트에 가까웠고 `int` 하나를 캡처한 쪽은 16바이트였다. 대부분의 코드에서 무시할 수 있는 크기다. 초당 수천만 번 도는 경로에서 `map.computeIfAbsent(key, k -> create(k, ctx))` 처럼 `ctx` 를 캡처하는 경우에만 `get` 을 먼저 시도하는 방식을 고려한다.

동일성에 의존하면 안 된다. 언어 명세는 람다 평가 결과가 새 객체인지 기존 객체인지 정하지 않는다. 다음 코드는 해제되지 않는다.

```java
bus.register(this::onEvent);
bus.unregister(this::onEvent);   // 새 객체이므로 찾지 못한다
```

람다와 메서드 참조는 `equals` 를 재정의하지 않는다. 등록할 때 쓴 참조를 필드에 보관하거나, 해제용 핸들을 돌려주는 API 로 만든다. `synchronized (lambda)` 도 같은 이유로 쓰지 않는다.

## 8. 직렬화와 이중 중괄호 초기화

내부 클래스가 `Serializable` 이어도 바깥 객체가 아니면 직렬화는 실패한다.

```text
java.io.NotSerializableException: Cap$1Outer2
```

람다도 같다. `(Runnable & Serializable) () -> System.out.print(c.n)` 을 직렬화하면 캡처한 `Cap` 때문에 `NotSerializableException: Cap` 이 난다. Spark 나 Flink 처럼 함수를 네트워크로 보내는 프레임워크에서 필드를 참조하는 람다가 실패하는 원인이다. 필요한 값을 지역 변수로 옮긴 뒤 캡처하면 해결된다. 2절의 누수 대응과 처방이 같다.

이중 중괄호 초기화는 익명 서브클래스를 만드는 문법이다.

```java
Map<String, Integer> m = new HashMap<>() {{
	put("a", 1);
}};
m.getClass();   // class Cap$4
```

클래스 파일이 하나 늘고, 인스턴스 메서드 안에서 바깥 멤버를 쓰면 바깥 객체도 붙잡는다. `Map` 의 `equals` 는 내용 비교라서 `Map.of("a", 1)` 과 같다고 나오지만, `getClass()` 를 비교하는 코드나 구체 클래스로 분기하는 직렬화 설정에서는 어긋난다. `Map.of` 나 정적 팩터리 메서드로 대체한다.

## 9. 비공개 접근과 클래스 파일

바깥 클래스와 중첩 클래스는 서로의 `private` 멤버를 읽을 수 있다. JDK 11 부터는 JVM 이 둥지(nest) 단위로 허용한다. `getNestHost()` 는 내부 클래스와 정적 중첩 클래스 모두 `Cap` 을 돌려줬다. 그 전에는 javac 가 `access$000` 같은 다리 메서드를 만들어 우회했다. 오래된 스택 트레이스나 커버리지 보고서에 이 이름이 보이면 낮은 대상 버전으로 컴파일된 클래스다.

익명 클래스는 `Cap$1.class`, 지역 클래스는 `Cap$1Outer2.class` 처럼 파일이 생긴다. 번호는 소스에 나온 순서라 중간에 하나를 추가하면 뒤가 밀린다. 로그 설정이나 프로파일러 필터에 `Cap$3` 을 적어 두면 다음 배포에서 다른 클래스를 가리킨다. 람다는 클래스 파일을 만들지 않고 본문이 `lambda$메서드명$번호` 라는 비공개 메서드로 들어간다.

## 10. 고르는 기준

| 상황 | 선택 |
|---|---|
| 바깥 인스턴스가 필요 없는 보조 타입 | `static` 중첩 클래스나 `record` |
| 바깥 상태를 계속 읽는 반복자, 뷰 | 내부 클래스 |
| 메서드 하나, 상태 없음 | 람다 |
| 상태나 메서드가 둘 이상, 자기 참조 필요 | 익명 클래스나 이름 있는 클래스 |
| 바깥보다 오래 사는 콜백 | 필요한 값만 지역 변수로 옮겨 캡처 |
| 교체될 수 있는 필드에 위임 | 메서드 참조 대신 람다 |
| 등록 후 해제할 리스너 | 필드에 저장한 하나의 참조 |

리뷰에서 볼 질문은 세 개로 줄어든다. 이 객체는 누구보다 오래 사는가, 본문에 숨은 `this.` 이 있는가, 그 값은 지금 것이어야 하는가 아니면 실행 시점의 것이어야 하는가.

## 참고

- Java Language Specification 21, 8.1.3 Inner Classes and Enclosing Instances: https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html
- Java Language Specification 21, 15.27 Lambda Expressions, 15.13 Method Reference Expressions: https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html
- JDK-8271623, Omit enclosing instance fields from inner classes that don't use it: https://bugs.openjdk.org/browse/JDK-8271623
- JDK-8277965, Enclosing instance optimization affects serialization: https://bugs.openjdk.org/browse/JDK-8277965
- JEP 181, Nest-Based Access Control: https://openjdk.org/jeps/181
- Joshua Bloch, Effective Java 3판, 아이템 24, 42, 43
