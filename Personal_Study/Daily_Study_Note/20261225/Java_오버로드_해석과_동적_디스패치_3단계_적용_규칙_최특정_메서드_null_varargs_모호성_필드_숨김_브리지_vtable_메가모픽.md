Notion 원본: https://www.notion.so/4415a06fd6d38119a2f4d561e79db929

# Java 오버로드 해석과 동적 디스패치: 3단계 적용 규칙, 가장 구체적인 메서드 선택, null·varargs 모호성, 오버라이드와 숨김의 차이, 재컴파일 없는 배포, 메가모픽 호출 비용

> 2026-12-25 신규 주제 · 확장 대상: JAVA(메서드·상속·다형성)

## 학습 목표

- 컴파일러가 오버로드 후보를 고르는 3단계를 실행 결과로 재현하고 박싱·가변 인자가 밀리는 이유를 짚는다.
- `null`, 람다, 가변 인자에서 나는 "reference to ... is ambiguous" 오류의 원인을 후보 비교로 분석한다.
- 정적 메서드·필드·`private` 메서드가 다형성에서 빠지는 것을 바이트코드와 함께 확인한다.
- 라이브러리만 교체했을 때 기존 호출부가 어떤 메서드에 묶여 있는지 실험하고, 구현체 수에 따른 가상 호출 비용을 측정한다.

## 1. 결정은 두 번 일어난다

`p.eq(c)` 한 줄의 실행 대상은 두 단계로 정해진다. 컴파일러는 수신 객체와 인자의 **정적 타입**으로 시그니처 하나를 고른다. JVM 은 그 시그니처를 수신 객체의 **실제 타입**에서 찾아 실행한다. 인자의 실제 타입은 어느 단계에서도 쓰이지 않는다.

```java
class P {
	String eq(P p) { return "P.eq(P)"; }
}
class C extends P {
	String eq(C c) { return "C.eq(C)"; }   // 오버라이드가 아니라 오버로드
}

P p = new C();
C c = new C();
p.eq(c);        // P.eq(P)
c.eq(c);        // C.eq(C)
c.eq(p);        // P.eq(P)
c.eq((P)c);     // P.eq(P)
```

OpenJDK 21.0.13 에서 실행한 결과다. 첫 줄에서 `p` 의 정적 타입은 `P` 이고, `P` 에는 `eq(P)` 만 있다. 바이트코드에는 `invokevirtual P.eq:(LP;)` 가 박힌다. 실행 시점에 실제 타입 `C` 를 뒤져도 `eq(P)` 를 재정의한 메서드가 없으니 `P` 의 것이 실행된다. `C.eq(C)` 는 시그니처가 다른 별개의 메서드다.

이 규칙이 만드는 대표적 버그가 `equals` 오버로드다.

```java
class Pt {
	int x;
	Pt(int x) { this.x = x; }
	public boolean equals(Pt o) { return x == o.x; }   // Object.equals(Object) 를 재정의하지 않음
	public int hashCode() { return x; }
}

new Pt(1).equals(new Pt(1));             // true
new Pt(1).equals((Object)new Pt(1));     // false
List.of(new Pt(1)).contains(new Pt(1));  // false
```

직접 호출하는 테스트는 통과하고 컬렉션에 넣으면 실패한다. `@Override` 를 붙였다면 `method does not override or implement a method from a supertype` 으로 컴파일이 막혔을 것이다.

## 2. 오버로드 해석의 3단계

JLS 15.12.2 는 후보를 세 단계로 나눠 찾고, 앞 단계에서 하나라도 적용 가능하면 뒤 단계는 보지 않는다.

1. 엄격한 호출: 서브타이핑과 기본형 확장만 허용한다.
2. 느슨한 호출: 박싱과 언박싱을 추가로 허용한다.
3. 가변 인자 호출: `T...` 를 펼쳐서 맞춘다.

```java
static String f(long x)    { return "long"; }
static String f(Integer x) { return "Integer"; }
static String f(Object x)  { return "Object"; }
static String f(int... x)  { return "int..."; }

f(1)                   // long      1단계: int -> long 확장
f((byte)1)             // long
f(Integer.valueOf(1))  // Integer   1단계: 그대로 일치
f(1.0)                 // Object    1단계 후보 없음 -> 2단계: Double 로 박싱 후 Object
f()                    // int...    3단계
f(1, 2)                // int...
```

`f(1)` 이 `Integer` 가 아니라 `long` 인 것이 핵심이다. 박싱은 2단계라 확장이 가능한 1단계에서 이미 끝난다. 이 순서는 Java 5 에서 박싱과 가변 인자를 추가할 때 기존 코드의 의미를 바꾸지 않으려고 정한 것이다.

변환은 연달아 조합되지 않는 경우가 있다. `h(Long)` 과 `h(Object)` 가 있을 때 `h(1)` 은 `Object` 로 간다. `int` 를 `long` 으로 확장한 뒤 `Long` 으로 박싱하는 경로는 허용되지 않고, `Integer` 로 박싱한 뒤 상위 타입 `Object` 로 가는 경로만 가능하다. `h(Long)` 만 있으면 `int cannot be converted to Long` 컴파일 오류다.

`char` 산술도 타입을 바꾼다. `c(char)` 와 `c(int)` 에 대해 `c('a')` 는 `char`, `c('a' + 1)` 은 `int` 다. `StringBuilder.append('a' + 1)` 이 `b` 대신 `98` 을 붙이는 현상이 이것이고, `append((char)('a' + 1))` 로 캐스트해야 한다.

## 3. 가장 구체적인 메서드

한 단계에서 여러 후보가 남으면 가장 구체적인 것을 고른다. `m1` 의 매개변수 타입이 모두 `m2` 의 대응 타입의 서브타입이면 `m1` 이 더 구체적이다. `n(Object)` 와 `n(String)` 에 `null` 을 넘기면 `String` 이 선택된다. 어느 쪽도 상대보다 구체적이지 않으면 컴파일 오류다.

```java
static void a(Integer x) {}      static void a(String x) {}
static void b(long x, int y) {}  static void b(int x, long y) {}
static void d2(int... x) {}      static void d2(Integer... x) {}

a(null);     // error: reference to a is ambiguous
b(1, 1);     // error: reference to b is ambiguous
d2(1);       // error: reference to d2 is ambiguous
```

`Integer` 와 `String` 은 서로 서브타입 관계가 없다. `b` 는 첫 인자에서는 두 번째 후보가, 둘째 인자에서는 첫 번째 후보가 더 구체적이라 결론이 나지 않는다. 한편 `d(int...)` 와 `d(long...)` 에 `d()` 를 호출하면 통과한다. 기본형 사이에도 `int` 가 `long` 의 서브타입이라는 관계가 정의되어 있기 때문이다.

람다는 모호성이 더 잘 생긴다.

```java
static void l(Function<String, Integer> f) {}
static void l(ToIntFunction<String> f) {}

l(s -> s.length());            // error: reference to l is ambiguous
l((String s) -> s.length());   // 통과
```

매개변수 타입을 생략한 람다는 본문을 보고 후보를 비교하는 데 쓰이지 않는다. 타입을 명시하면 본문 식 `s.length()` 가 `int` 라는 정보까지 써서 `ToIntFunction` 을 고른다. API 를 설계할 때 같은 개수의 인자를 받는 함수형 인터페이스 오버로드를 피하는 이유다. `Comparator` 가 `comparing` 과 `comparingInt` 로 이름을 나눈 것도 이 문제를 비켜 간다.

반환 타입은 해석에 참여하지 않는다. `int r()` 와 `long r()` 는 `already defined`, `e(List<String>)` 과 `e(List<Integer>)` 는 소거 후 시그니처가 같아 `name clash` 다.

## 4. 가변 인자의 배열 해석

`Object...` 는 `Object[]` 로 컴파일된다. 넘긴 인자 하나가 이미 `Object[]` 에 대입 가능하면 1단계에서 배열 그대로 전달된다.

```java
static String v(Object... x) { return x == null ? "null" : "" + x.length; }

v((Object[])null)            // null    배열 자리에 null
v((Object)null)              // 1       원소가 null 하나
v(new String[]{"a", "b"})    // 2       String[] 은 Object[] 의 서브타입
v(new int[]{1, 2})           // 1       int[] 는 Object[] 가 아니라 Object
```

`v(null)` 을 캐스트 없이 쓰면 `non-varargs call of varargs method with inexact argument type` 경고가 난다. 로거의 `log.info("{}", array)` 가 배열 전체 대신 첫 원소만 찍거나, `Arrays.asList(new int[]{1, 2})` 의 크기가 1 이 되는 것이 같은 규칙이다. `String.valueOf(char[])` 도 비슷한 함정을 가진다. `char[]` 변수를 넘기면 문자열 내용이 나오지만 `(Object)` 로 받은 뒤 넘기면 `[C@...` 형태의 식별 문자열이 나온다.

## 5. 다형성에서 빠지는 것들

오버라이드는 인스턴스 메서드에만 적용된다. 필드, 정적 메서드, `private` 메서드는 정적 타입으로 결정된다.

```java
class P {
	String name = "P";
	String who() { return "P.who"; }
	static String st() { return "P.st"; }
	private String pr() { return "P.pr"; }
	String callPr() { return pr(); }
	String nm() { return name; }
}
class C extends P {
	String name = "C";
	@Override String who() { return "C.who"; }
	static String st() { return "C.st"; }
	private String pr() { return "C.pr"; }
}

P p = new C();
p.who()        // C.who   오버라이드
p.name         // P       필드는 숨김
((C)p).name    // C
p.nm()         // P       P 의 메서드 안에서 name 은 P.name
p.callPr()     // P.pr    private 은 재정의되지 않음
p.st()         // P.st    invokestatic 으로 컴파일됨
```

`C` 의 인스턴스에는 `name` 필드가 두 개 들어 있다. 하위 클래스에서 같은 이름의 필드를 다시 선언하면 상위 클래스 메서드는 계속 옛 필드를 본다. DTO 상속에서 필드를 재선언했다가 상위 getter 가 `null` 을 돌려주는 버그가 여기서 나온다.

`pr()` 호출은 Java 11 이후 바이트코드에서 `invokevirtual` 로 나온다. 중첩 클래스 간 접근(JEP 181)을 위해 바뀐 것이고, JVM 이 대상이 `private` 이면 선택 과정을 생략하므로 결과는 `P.pr` 로 같다. 명령어 이름만 보고 동적 디스패치라고 판단하면 틀린다.

오버라이드에는 제약이 붙는다. 접근 권한을 좁히면 `attempting to assign weaker access privileges`, 정적과 인스턴스를 섞으면 `overridden method is static` 또는 `overriding method is static`, `final` 이면 `overridden method is final` 이 난다.

## 6. 공변 반환과 기본 메서드 충돌

`P self()` 를 `C self()` 로 재정의하면 반환 타입이 다른 메서드가 된다. JVM 의 메서드 식별자에는 반환 타입이 포함되므로 그대로는 재정의가 성립하지 않는다. 컴파일러는 `C` 에 메서드를 하나 더 만든다.

```java
C self();                        // 개발자가 쓴 메서드
P self();                        // 컴파일러가 만든 브리지
	0: aload_0
	1: invokevirtual  self:()LC;
	4: areturn
```

`P` 타입으로 호출하면 브리지가 선택되고, 브리지가 진짜 메서드를 부른다. 리플렉션으로 `getDeclaredMethods()` 를 돌면 `self` 가 두 개 보이므로 `isBridge()` 로 걸러야 한다.

인터페이스 기본 메서드는 두 규칙으로 정리된다. 클래스 쪽 구현이 인터페이스보다 우선하고, 인터페이스끼리는 더 하위의 것이 우선한다. `interface B extends A` 가 `hi()` 를 재정의했을 때 `class D1 implements A, B` 의 `hi()` 는 `B`, `class D2 extends Base implements B` 의 `hi()` 는 `Base` 였다. 서로 무관한 두 인터페이스가 같은 기본 메서드를 가지면 `inherits unrelated defaults` 오류이고, 클래스에서 재정의한 뒤 `X.super.m()` 으로 고른다.

## 7. 재컴파일 없이 라이브러리만 바꾸면

시그니처가 호출부의 바이트코드에 박힌다는 사실은 배포에서 드러난다. 호출부 `L.log("x")` 와 `L.id()` 를 v1 로 컴파일하고 라이브러리만 바꿔 실행했다.

| 라이브러리 | 변경 내용 | `L.log("x")` | `L.id()` |
|---|---|---|---|
| v1 | `log(Object)`, `Object id()` | `Object` | 정상 |
| v2 | `log(String)` 추가 | `Object` | 정상 |
| v3 | `id()` 반환을 `String` 으로 변경 | `Object` | `NoSuchMethodError: 'java.lang.Object L.id()'` |
| v2 로 재컴파일 | - | `String` | 정상 |

v2 를 배포해도 기존 jar 는 계속 `log(Object)` 를 부르고, 나중에 무관한 수정으로 재컴파일하는 순간 동작이 바뀐다. v3 는 소스 수준에서는 호환되는 변경인데도 실행 중에 깨진다. 공통 모듈을 고칠 때 의존 모듈을 함께 다시 빌드해야 하는 이유이고, 공개 API 에서는 반환 타입을 바꾸는 대신 새 메서드를 추가한다.

## 8. 인자의 실제 타입으로 분기하려면

Java 는 단일 디스패치라 `d(Shape)`, `d(Circle)`, `d(Sq)` 를 오버로드해 두고 `Shape` 배열을 돌면 전부 `d(Shape)` 가 불린다. 실제 타입으로 나누는 방법은 세 가지다.

첫째, 동작을 `Shape` 의 메서드로 옮겨 오버라이드한다. 타입이 늘어나기 쉬운 경우에 맞다. 둘째, 방문자 패턴으로 가상 호출을 두 번 한다. 셋째, 봉인 인터페이스와 패턴 매칭 `switch` 를 쓴다.

```java
sealed interface N permits I1, I2 {}
record I1(int v) implements N {}
record I2(String v) implements N {}

static String sw(N n) {
	return switch (n) {
		case I1(int v) -> "I1 " + v;
		case I2(String v) -> "I2 " + v;
	};
}
```

`permits` 에 타입을 추가하면 모든 `switch` 가 컴파일 오류로 알려 준다. 동작이 늘어나고 타입 집합이 고정된 도메인(신청서 상태, 결재 이벤트)에 맞고, 방문자의 `accept` 상용구가 필요 없다.

## 9. 가상 호출의 비용

HotSpot 은 클래스마다 가상 메서드 표를 두고, `invokevirtual` 은 고정 위치의 항목을, `invokeinterface` 는 인터페이스별 표를 찾아 점프한다. 실제 비용은 표 조회보다 인라이닝 여부가 정한다. JIT 는 호출 지점마다 관측된 수신 타입을 기록해 하나나 둘이면 타입 비교 후 본문을 직접 끼워 넣는다.

인터페이스 메서드 `a(int)` 를 구현한 클래스 수를 바꿔 원소 1,024 개 배열(타입 무작위 배치)을 1억 번 호출했다. 30회 중 최솟값이고 JMH 가 아닌 단순 루프 측정이라 비율만 참고한다.

| 호출 지점에서 관측된 타입 수 | 호출당 시간 |
|---|---|
| 1 | 0.29 ns |
| 2 | 0.70 ns |
| 3 | 4.81 ns |
| 4 | 5.12 ns |

둘에서 셋으로 넘어갈 때 약 7배 뛴다. 인라이닝이 풀리고 간접 분기 예측 실패까지 더해진 값이다. 수치 자체는 5ns 라 DB 호출이 있는 업무 코드에서는 의미가 없다. 직렬화기나 파서의 안쪽 루프처럼 초당 수억 번 도는 지점에서만 타입별로 루프를 나누는 최적화를 검토한다.

## 참고

- The Java Language Specification SE 21, 15.12 Method Invocation Expressions: https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html
- The Java Language Specification SE 21, 8.4.8 Inheritance, Overriding, and Hiding: https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html
- The Java Language Specification SE 21, Chapter 13 Binary Compatibility: https://docs.oracle.com/javase/specs/jls/se21/html/jls-13.html
- The Java Virtual Machine Specification SE 21, 5.4.6 Method Selection: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html
- JEP 181: Nest-Based Access Control: https://openjdk.org/jeps/181
- JEP 441: Pattern Matching for switch: https://openjdk.org/jeps/441
- Joshua Bloch, Effective Java 3판, 아이템 40·52·53
