Notion 원본: https://www.notion.so/4495a06fd6d3819fabdcff73e2025da5

# Java 인터페이스 default 메서드: 클래스 우선 규칙과 충돌 해소, X.super 의 한계, 인터페이스 초기화 시점, 부분 재배포의 바이너리 호환성 오류, 동적 프록시

> 2027-01-01 신규 주제 · 확장 대상: JAVA(인터페이스, 상속), Spring

## 학습 목표

- 같은 시그니처의 메서드가 여러 경로로 들어올 때 어느 본문이 실행되는지 규칙으로 판정한다.
- `X.super.method()` 를 쓸 수 있는 경우와 컴파일이 거절되는 경우를 구분한다.
- 인터페이스만 다시 배포했을 때 생기는 실행 중 오류를 재현하고 배포 순서를 정한다.
- default 메서드를 넣을 곳과 추상 클래스나 정적 유틸리티로 둘 곳을 나눈다.

## 1. 확인 환경과 배경

OpenJDK 21.0.13 에서 컴파일하고 실행했다. 오류 문구는 `javac` 와 JVM 이 낸 그대로다.

default 메서드는 이미 배포된 인터페이스에 메서드를 더하기 위해 Java 8 에서 들어왔다. `Collection.stream()` 을 추상 메서드로 추가했다면 세상의 모든 `Collection` 구현체가 컴파일되지 않았을 것이다. 목적이 호환성이므로 규칙도 "기존 클래스의 동작을 바꾸지 않는다"를 중심으로 짜여 있다. 이 관점을 잡고 보면 아래 규칙을 외울 것이 거의 없다.

## 2. 세 가지 판정 규칙

순서대로 적용한다.

첫째, 클래스 계층에 있는 메서드가 인터페이스의 default 를 항상 이긴다.

```java
interface Named {
	default String name() {
		return "interface";
	}
}

class Base {
	public String name() {
		return "class";
	}
}

class Child extends Base implements Named {
}
// new Child().name() → "class"
```

`Base` 는 `Named` 를 모르지만 이긴다. 추상 클래스의 추상 메서드도 이긴다. `abstract class Base { public abstract String name(); }` 로 바꾸면 `Child` 는 default 본문을 물려받지 못하고 `Child is not abstract and does not override abstract method name()` 오류가 난다. 클래스 쪽에서 "하위 클래스가 반드시 구현하라"고 적은 뜻을 인터페이스가 무력화하지 못한다.

둘째, 클래스에 없으면 더 구체적인 인터페이스가 이긴다.

```java
interface A { default String n() { return "A"; } }
interface B extends A { default String n() { return "B"; } }
class Parent implements A { }
class Child extends Parent implements B { }
// new Child().n() → "B"
```

`Parent` 가 `A` 의 본문을 물려받고 있어도 그것은 클래스가 선언한 메서드가 아니다. 본문의 출처는 여전히 인터페이스 `A` 이고, `B` 가 `A` 를 재정의했으므로 `B` 가 선택된다. 상속 경로의 거리가 아니라 재정의 관계로 정한다.

셋째, 그래도 하나로 정해지지 않으면 컴파일 오류다.

```java
interface A { default String n() { return "A"; } }
interface B { default String n() { return "B"; } }
class C implements A, B { }
// error: types A and B are incompatible;
//   class C inherits unrelated defaults for n() from types A and B
```

한쪽이 추상이어도 충돌이다. `B` 의 `n()` 이 추상이면 `A` 의 본문으로 채워질 것 같지만 그렇지 않다. 두 인터페이스는 서로를 모르므로 `A` 의 본문이 `B` 의 계약을 만족한다는 보장이 없다.

반대로 다이아몬드 모양이라도 본문이 하나면 문제가 없다. `A` 에만 본문이 있고 `B`, `D` 가 각각 `A` 를 상속하기만 했다면 `class C implements B, D` 는 그대로 `A` 의 본문을 쓴다.

## 3. X.super 로 고르기와 그 한계

충돌은 클래스가 직접 재정의해서 푼다. 원하는 본문은 `인터페이스이름.super.메서드()` 로 부른다.

```java
class C implements A, B {
	@Override
	public String n() {
		return A.super.n() + B.super.n();   // "AB"
	}
}
```

이름을 적을 수 있는 것은 직접 구현한 인터페이스뿐이다. `B extends A` 일 때 `class C implements B` 안에서 `A.super.n()` 을 부르면 `not an enclosing class: A` 가 난다. `implements A, B` 로 `A` 를 덧붙여도 소용없다.

```text
error: bad type qualifier A in default super call
  redundant interface A is extended by B
```

`B` 가 `A` 를 재정의해 놓은 것을 건너뛰지 못하게 막는 규칙이다. `super.super.method()` 가 없는 것과 같은 이유다. 건너뛰어야 할 상황이라면 `A` 의 본문을 정적 메서드나 별도 클래스로 빼는 것이 답이다.

하위 인터페이스는 default 를 다시 추상으로 되돌릴 수 있다. `interface B extends A { String n(); }` 로 적으면 `B` 를 구현하는 클래스는 `n()` 을 직접 구현해야 한다. 상위의 기본 동작이 하위 계약에서는 틀린 경우에 쓴다.

## 4. default 로 만들 수 없는 것

`equals`, `hashCode`, `toString` 은 default 로 정의할 수 없다.

```text
error: default method toString in interface A overrides a member of java.lang.Object
```

첫 번째 규칙 때문에 정의해도 쓰일 일이 없다. 모든 클래스는 `Object` 의 구현을 물려받고 클래스가 이긴다. 그래서 아예 선언을 막는다. 인터페이스에 `boolean equals(Object o);` 를 추상으로 적는 것은 가능하다. `Comparator` 가 그렇게 문서화 용도로 적어 두었고, `Object` 의 공개 메서드와 겹치는 추상 메서드는 함수형 인터페이스의 추상 메서드 개수에 포함되지 않는다.

접근 제어도 걸린다. 부모 클래스에 같은 시그니처의 package-private 메서드가 있으면 컴파일이 거절된다.

```text
error: n() in S cannot implement n() in I
  attempting to assign weaker access privileges; was public
```

클래스 메서드가 이기므로 그 메서드가 인터페이스 구현 역할을 해야 하는데 공개 범위가 부족하다.

제네릭이 끼면 소거 때문에 충돌하기도 한다. `A` 의 `f(List<String>)` 과 `B` 의 `f(List<Integer>)` 는 소거 후 같아져 `name clash` 오류가 나고, 이것은 재정의로도 풀 수 없다. 반환 타입만 다른 `Object g()` 와 `String g()` 는 재정의로 풀린다. 더 좁은 `String` 을 반환하면 양쪽 계약을 모두 만족한다.

## 5. 정적 메서드와 private 메서드는 상속되지 않는다

인터페이스의 정적 메서드는 구현 클래스에서 보이지 않는다. `interface A { static String s() {...} }` 를 구현한 클래스에서 `s()`, `C.s()`, `new C().s()` 가 모두 `cannot find symbol` 이었다. 반드시 `A.s()` 로 부른다. 클래스의 정적 메서드가 하위 클래스 이름으로도 불리는 것과 다르다. 인터페이스는 여러 개를 구현하므로 정적 메서드까지 상속하면 이름 충돌이 늘어난다.

Java 9 부터 쓸 수 있는 `private` 메서드는 default 본문 사이의 중복을 줄이는 용도다. 구현 클래스에 노출되지 않아 나중에 지워도 호환성 문제가 없다.

초기화 시점도 달라진다. 클래스를 초기화할 때 보통은 구현한 인터페이스를 초기화하지 않는다. default 메서드를 선언한 인터페이스는 예외다.

```java
interface A { int X = log("A init"); default void d() { } }
interface B { int X = log("B init"); void e(); }
class C implements A, B { public void e() { } }

new C();                  // "A init" 출력
System.out.println("made");
int x = B.X;              // 이때 "B init" 출력
```

상수만 있던 인터페이스에 default 메서드 하나를 추가하면 상수 초기화 식이 더 일찍 실행된다. 초기화 식이 설정 파일을 읽거나 다른 클래스를 건드린다면 순서가 바뀐다.

## 6. 인터페이스만 다시 배포하면

소스는 호환되는데 바이너리가 깨지는 경우, 그 반대 경우가 모두 있다. 라이브러리 jar 만 교체하는 환경에서 실제로 겪는 일이다.

`class C implements A, B` 가 `B` 의 `hi()` 를 쓰고 있을 때, `A` 에 같은 시그니처의 default `hi()` 를 추가하고 `A` 만 다시 컴파일했다.

```text
Exception in thread "main" java.lang.IncompatibleClassChangeError:
  Conflicting default methods: A.hi B.hi
	at C.hi(C.java)
```

`C` 는 바뀌지 않았고 적재도 된다. 호출하는 순간 실패한다. 호출하지 않으면 배포 직후 점검에서는 보이지 않는다. `C` 를 다시 컴파일하면 2절의 충돌 오류가 나므로 소스 수준에서는 바로 드러난다. 인터페이스에 default 를 추가하는 일은 대체로 안전하지만, 흔한 이름을 고르면 다른 인터페이스와 부딪힐 수 있다.

추상 메서드를 추가하면 예상대로다. 기존 호출은 계속 동작하고 새 메서드를 부를 때 `AbstractMethodError` 가 난다.

부모 클래스 쪽 변경도 영향을 준다. `class C extends S implements I` 에서 `I` 의 default `hi()` 를 쓰던 중 `S` 에 `hi()` 를 추가했다.

| `S` 에 추가한 메서드 | `S` 만 재배포한 결과 |
|---|---|
| `public String hi()` | 조용히 `S` 의 본문으로 바뀜 |
| package-private `String hi()` | `IllegalAccessError` |

첫 번째 줄이 더 위험하다. 오류 없이 동작이 바뀐다. 공통 부모 클래스에 메서드를 추가하기 전에 하위 클래스가 구현하는 인터페이스에 같은 이름의 default 가 있는지 검색해야 한다.

운영 규칙은 간단하다. 인터페이스나 공통 부모가 바뀌면 그것을 구현하는 모듈도 함께 다시 빌드해 배포한다. 일부 클래스 파일만 교체하는 배포 방식에서는 이 목록을 사람이 만들어야 하므로 변경 영향에 구현체 목록을 포함한다.

## 7. 프록시와 default 메서드

JDK 동적 프록시에서는 default 메서드 호출도 핸들러로 들어온다. 본문이 저절로 실행되지 않는다.

```java
Greeter g = (Greeter) Proxy.newProxyInstance(
	Greeter.class.getClassLoader(),
	new Class<?>[] {Greeter.class},
	(proxy, method, args) -> {
		if (method.isDefault()) {
			return InvocationHandler.invokeDefault(proxy, method, args);
		}
		return "kim";
	});

g.hi();   // default 본문 "hi " + name() 실행, name() 도 다시 핸들러로 들어온다
```

`InvocationHandler.invokeDefault` 는 Java 16 에 추가됐다. 그전에는 `MethodHandles.Lookup` 으로 우회해야 했다. `isDefault()` 분기를 빼먹으면 default 메서드에도 `"kim"` 을 돌려준다. 직접 만든 HTTP 클라이언트 프록시나 매퍼 프록시에 default 메서드를 추가했는데 본문이 무시된다면 이 분기부터 본다.

Spring Data 리포지토리와 최근 버전의 MyBatis 매퍼는 이 처리를 갖추고 있어 인터페이스에 default 메서드를 적으면 본문이 실행된다(일반 지식, 이번에 실행하지 않음). 매퍼에서 조회 결과를 `Optional` 로 감싸거나 기본 정렬을 채우는 얇은 메서드에 쓸 만하다.

## 8. 기본 구현을 믿기 전에 볼 것

default 본문은 인터페이스의 다른 메서드만으로 작성된다. 구현체의 내부를 모르므로 올바르지만 느리거나, 동시성 보장이 없을 수 있다.

`Map.computeIfAbsent` 가 좋은 예다. 어느 타입이 본문을 선언했는지 확인했다.

| 타입 | `computeIfAbsent` 의 선언 위치 |
|---|---|
| `HashMap` | `HashMap` |
| `TreeMap` | `TreeMap` |
| `ConcurrentHashMap` | `ConcurrentHashMap` |
| `AbstractMap` | `Map` (default) |

`AbstractMap` 을 상속해 만든 맵은 default 를 그대로 쓴다. `Map` 의 기본 구현은 `get` 뒤에 `put` 을 하는 두 단계라서 원자적이지 않다고 문서가 밝힌다. 인터페이스 이름만 보고 원자성을 기대하면 안 된다.

null 처리도 본문마다 다르다. `HashMap` 에 `k` 의 값으로 `null` 을 넣으면 `getOrDefault("k", "d")` 는 `null` 을 반환한다. 키가 있기 때문이다. 이어서 `putIfAbsent("k", "p")` 를 부르면 `null` 을 반환하고 값은 `p` 로 바뀐다. 이쪽은 `null` 값을 없는 것으로 본다.

상태를 가지려는 시도는 피한다. 인터페이스에는 인스턴스 필드가 없어 정적 맵에 `this` 를 키로 저장하는 편법이 나온다.

```java
interface Audited {
	Map<Object, String> STORE = new WeakHashMap<>();

	default void auditBy(String user) {
		STORE.put(this, user);
	}

	default String auditBy() {
		return STORE.get(this);
	}
}

record Order(int id) implements Audited { }

Order x = new Order(1);
Order y = new Order(1);
x.auditBy("kim");
y.auditBy();        // "kim"
```

맵이 `equals` 로 비교하므로 값이 같은 다른 객체와 상태를 공유한다. 동기화도 없다. 상태가 필요하면 추상 클래스를 쓰거나 필드로 위임한다.

## 9. 어디에 둘 것인가

| 필요 | 선택 |
|---|---|
| 기존 인터페이스에 선택 기능 추가 | default 메서드 |
| 다른 추상 메서드의 조합으로 표현되는 편의 기능 | default 메서드 |
| 필드와 생성자가 필요한 공통 구현 | 추상 클래스 |
| 인스턴스와 무관한 생성, 변환 | 인터페이스의 정적 메서드 |
| 구현체가 반드시 고민해야 하는 동작 | 추상 메서드로 남긴다 |

마지막 줄이 중요하다. `default void validate() { }` 처럼 빈 본문을 넣으면 구현체가 빠뜨려도 컴파일러가 알려 주지 않는다. `throw new UnsupportedOperationException()` 을 기본으로 넣는 것도 오류를 실행 시점으로 미룰 뿐이다.

닫힌 종류를 다룬다면 `sealed` 인터페이스와 패턴 매칭을 default 메서드 안에서 함께 쓰는 방법이 있다. 종류가 늘어나면 `switch` 가 완전하지 않다는 컴파일 오류가 나므로, 기본 구현이 새 종류를 조용히 삼키지 않는다.

추가할 때의 점검 순서는 이름이 다른 인터페이스나 부모 클래스와 겹치는지, 기본 본문이 모든 구현체에서 올바른지, 구현 모듈을 함께 배포할 수 있는지다.

## 참고

- JLS 21, 8.4.8.4 Class Inherits Methods with Override-Equivalent Signatures: https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.4.8.4
- JLS 21, 9.4 Method Declarations (Interfaces): https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html#jls-9.4
- JLS 21, 12.4.1 When Initialization Occurs: https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.4.1
- JLS 21, 13.5 Evolution of Interfaces: https://docs.oracle.com/javase/specs/jls/se21/html/jls-13.html#jls-13.5
- JVMS 21, 5.4.6 Method Selection: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html#jvms-5.4.6
- Java SE 21 API, InvocationHandler.invokeDefault: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/reflect/InvocationHandler.html
- Java SE 21 API, Map: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html
