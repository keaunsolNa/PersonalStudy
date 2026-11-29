Notion 원본: https://www.notion.so/4275a06fd6d3812ea744d54d05f8f620

# Java 제네릭 타입 소거: 소거 규칙과 checkcast 삽입, 브리지 메서드, 힙 오염과 제네릭 가변 인자, 구체화 불가 타입의 제약, 와일드카드 캡처, 리플렉션에 남는 Signature 와 슈퍼 타입 토큰

> 2026-11-29 신규 주제 · 확장 대상: JAVA(제네릭·컬렉션), Spring(타입 기반 바인딩)

## 학습 목표

- 타입 매개변수가 바이트코드에서 무엇으로 바뀌는지 `javap` 디스크립터로 확인한다
- 브리지 메서드가 생성되는 조건과 리플렉션에서 걸러내는 방법을 정리한다
- 힙 오염이 `ClassCastException` 으로 드러나는 위치를 원시 타입·제네릭 가변 인자 사례로 재현한다
- 소거 때문에 금지되는 문법을 컴파일 에러 메시지별로 분류하고 대체 수단을 고른다

## 1. 소거 규칙

Java 제네릭은 컴파일 타임에만 검사되고 바이트코드에는 타입 인자가 남지 않는다. 컴파일러는 타입 매개변수를 첫 번째 경계(없으면 `Object`)로 바꾸고, 매개변수화 타입을 원시 타입으로 바꾸고, 필요한 위치에 캐스트와 브리지 메서드를 넣는다. 제네릭 도입 이전에 컴파일된 클래스와 같은 JVM 에서 섞여 돌아야 했기 때문에 이 방식이 선택됐다. 아래 결과는 OpenJDK 21.0.13 에서 `javac` 로 컴파일하고 `javap -p -c -s` 로 확인했다.

```java
public class Small<T extends Number> {
	T v;
	T get() { return v; }
	static String first(List<String> xs) { return xs.get(0); }
	static <T extends Comparable<? super T>> T max(Collection<? extends T> c) { /* ... */ }
}
```

| 선언 | 디스크립터 |
| --- | --- |
| `T v` | `Ljava/lang/Number;` |
| `T get()` | `()Ljava/lang/Number;` |
| `first(List<String>)` | `(Ljava/util/List;)Ljava/lang/String;` |
| `max(Collection<? extends T>)` | `(Ljava/util/Collection;)Ljava/lang/Comparable;` |

`T extends Number` 는 `Number` 로, `List<String>` 은 `List` 로 바뀌었다. `first` 의 본문에는 소스에 없던 캐스트가 들어간다.

```text
invokeinterface java/util/List.get:(I)Ljava/lang/Object;
checkcast     java/lang/String
```

`List.get` 은 `Object` 를 반환하고 호출부가 `String` 으로 내려 받는다. 제네릭 코드의 타입 안전성은 컴파일러가 넣은 이 `checkcast` 가 실패하지 않는다는 보장이다. 런타임에는 클래스가 하나뿐이라 `new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass()` 는 `true` 다.

경계가 여러 개면 첫 번째가 소거 결과다. 위 `max` 는 `Comparable` 로 소거됐지만 JDK 의 `Collections.max` 는 디스크립터가 `(Ljava/util/Collection;)Ljava/lang/Object;` 다. JDK 는 경계를 `T extends Object & Comparable<? super T>` 로 선언해 제네릭 이전의 반환 타입 `Object` 를 바이너리 수준에서 유지했다.

## 2. 브리지 메서드

소거 후에도 오버라이드가 성립하려면 시그니처가 맞아야 한다.

```java
static class LenCmp implements Comparator<String> {
	@Override
	public int compare(String a, String b) { return a.length() - b.length(); }
}
```

`Comparator` 의 소거된 메서드는 `compare(Object, Object)` 인데 구현은 `compare(String, String)` 이다. JVM 은 디스크립터가 다르면 다른 메서드로 보므로 컴파일러가 연결용 메서드를 하나 더 만든다.

```text
public int compare(java.lang.Object, java.lang.Object);
  descriptor: (Ljava/lang/Object;Ljava/lang/Object;)I
     0: aload_0
     1: aload_1
     2: checkcast     // class java/lang/String
     5: aload_2
     6: checkcast     // class java/lang/String
     9: invokevirtual // Method compare:(Ljava/lang/String;Ljava/lang/String;)I
    12: ireturn
```

리플렉션으로 보면 메서드가 두 개다.

```text
public int LenCmp.compare(java.lang.String,java.lang.String) bridge=false synthetic=false
public int LenCmp.compare(java.lang.Object,java.lang.Object) bridge=true synthetic=true
```

공변 반환 타입도 같은 방식으로 처리된다. `abstract class Base<T> { abstract T make(); }` 를 `String make()` 로 구현하면 `String make()` 와 브리지 `Object make()` 가 함께 나왔다. 원시 타입으로 호출한 `rawCmp.compare("a", 1)` 은 브리지 안의 `checkcast` 에서 `ClassCastException: class java.lang.Integer cannot be cast to class java.lang.String` 이 된다.

`getDeclaredMethods()` 를 순회해 애너테이션을 찾거나 프록시를 만드는 코드는 같은 이름의 메서드를 두 번 만난다. `Method.isBridge()` 로 걸러야 하고, Spring 은 `BridgeMethodResolver` 로 브리지에서 원본 메서드를 찾는다.

## 3. 힙 오염

매개변수화 타입의 변수가 그 타입이 아닌 객체를 가리키는 상태가 힙 오염이다. 원시 타입이 가장 흔한 경로다.

```java
List<String> a = new ArrayList<>();
List raw = a;
raw.add(42);                 // 경고만 나오고 실행됨
Object o = a.get(0);         // 42
String s = a.get(0);         // ClassCastException
```

실행 결과 `a.size()` 는 1 이고 `Object` 로는 42 가 꺼내진다. `String` 에 대입하는 줄에서 `class java.lang.Integer cannot be cast to class java.lang.String` 이 발생했다. 예외가 나는 곳은 잘못된 값을 넣은 줄이 아니라 꺼내서 캐스트하는 줄이다. 스택 트레이스가 원인 지점을 가리키지 않으므로 `javac -Xlint:unchecked` 의 `[unchecked] unchecked call to add(E) as a member of the raw type List` 경고가 유일한 단서다.

삽입 시점에 잡으려면 검사 래퍼를 쓴다. `Collections.checkedList(new ArrayList<>(), String.class)` 에 원시 타입으로 42 를 넣으면 즉시 `Attempt to insert class java.lang.Integer element into collection with element type class java.lang.String` 이다. 외부 라이브러리가 컬렉션을 오염시키는지 추적할 때 쓸 수 있다.

배열은 반대 설계다.

| 구분 | 배열 | 제네릭 컬렉션 |
| --- | --- | --- |
| 변성 | 공변 (`Object[] o = new String[1]` 허용) | 불공변 (`List<Object> lo = new ArrayList<String>()` 컴파일 에러) |
| 런타임 요소 타입 | 보존 | 소거 |
| 잘못된 저장 | 저장 시점에 `ArrayStoreException: java.lang.Integer` | 꺼낼 때 `ClassCastException` |

두 규칙이 충돌하므로 제네릭 배열 생성은 금지된다.

## 4. 제네릭 가변 인자

가변 인자는 배열로 전달되므로 제네릭과 만나면 컴파일러가 제네릭 배열을 대신 만든다.

```java
@SafeVarargs
static <T> T[] toArray(T... xs) { return xs; }
static <T> T[] pair(T a, T b) { return toArray(a, b); }

String[] ok = toArray("x", "y");  // String[]
String[] p = pair("x", "y");      // ClassCastException
```

`pair` 호출은 `class [Ljava.lang.Object; cannot be cast to class [Ljava.lang.String;` 으로 실패했다. `toArray("x", "y")` 를 직접 호출하면 호출부가 요소 타입을 알고 `String[]` 을 만든다. `pair` 안에서는 `T` 가 소거된 상태라 `Object[]` 를 만들고, 그 배열이 `String[]` 변수로 반환되면서 캐스트가 실패한다. `javac -Xlint:all` 은 `@SafeVarargs` 가 붙어 있어도 `[varargs] Varargs method could cause heap pollution from non-reifiable varargs parameter xs` 를 `return xs` 위치에 출력했다.

`@SafeVarargs` 를 붙일 수 있는 조건은 두 가지다. 가변 인자 배열에 아무것도 저장하지 않고, 배열 참조를 메서드 밖으로 내보내지 않는다. 배열이 필요하지 않으면 `List.of(a, b)` 를 반환하는 쪽이 안전하다.

## 5. 구체화 불가 타입의 제약

런타임에 타입 정보가 온전히 남는 타입을 구체화 가능(reifiable) 타입이라 한다. 원시 타입, 비제네릭 타입, `List<?>` 같은 비한정 와일드카드 타입이 여기에 속한다. 그 밖의 타입은 런타임 검사가 필요한 문법에 쓸 수 없다.

| 코드 | `javac` 에러 |
| --- | --- |
| `new T()` | `unexpected type; required: class, found: type parameter T` |
| `new T[10]`, `new List<String>[4]` | `generic array creation` |
| `o instanceof T` | `Object cannot be safely cast to T` |
| `o instanceof List<String>` (`o` 는 `Object`) | `Object cannot be safely cast to List<String>` |
| `void f(List<String>)` 와 `void f(List<Integer>)` | `name clash: f(List<Integer>) and f(List<String>) have the same erasure` |
| `static T shared` | `non-static type variable T cannot be referenced from a static context` |
| 제네릭 클래스가 `Exception` 상속 | `a generic class may not extend java.lang.Throwable` |
| `List<int>` | `unexpected type; required: reference, found: int` |

`List<String>.class` 는 구문 오류다. 허용되는 형태도 확인했다. `new List<?>[4]` 와 `o instanceof List<?>` 는 컴파일된다. 정적 타입이 타입 인자를 이미 보장하면 `instanceof` 에 매개변수화 타입을 쓸 수 있다(Java 16 부터). `Collection<String> c` 에 대한 `c instanceof List<String> l` 이 통과했다.

대체 수단은 타입 정보를 값으로 넘기는 것이다.

```java
static <T> T create(Supplier<T> s) { return s.get(); }           // create(StringBuilder::new)
static <T> T[] newArray(Class<T> c, int n) {
	@SuppressWarnings("unchecked")
	T[] a = (T[])Array.newInstance(c, n);                         // String[] 생성 확인
	return a;
}
String[] arr = List.of("a", "b").toArray(String[]::new);
```

오버로드 충돌은 메서드 이름을 나누는 것 외에 방법이 없다.

## 6. 와일드카드 캡처

와일드카드 타입의 변수를 사용할 때 컴파일러는 `?` 를 이름 없는 타입 변수로 바꾼다. 에러 메시지의 `CAP#1` 이 그것이다.

| 코드 | 결과 |
| --- | --- |
| `List<?> l; l.set(0, l.get(1));` | `Object cannot be converted to CAP#1` |
| `List<? extends Number> ln; ln.add(1);` | `int cannot be converted to CAP#1` (CAP#1 extends Number) |
| `Number n = ln.get(0);` | 통과 |
| `List<? super Integer> ls; ls.add(1);` | 통과 |
| `Integer i = ls.get(0);` | `CAP#1 cannot be converted to Integer` (CAP#1 super Integer) |

`? extends` 는 꺼내기 전용, `? super` 는 넣기 전용이다. 값을 생산하는 매개변수에는 `extends`, 소비하는 매개변수에는 `super` 를 쓴다는 규칙이 여기서 나온다. `Comparable<? super T>` 는 `T` 를 소비하는 쪽이라 `super` 다.

첫 줄의 `swap` 은 같은 리스트에서 꺼낸 값을 다시 넣는데도 거부된다. `l.get(1)` 의 타입은 캡처의 상한인 `Object` 로 읽히고, `set` 은 `CAP#1` 을 요구한다. 캡처에 이름을 붙이는 헬퍼 메서드로 해결한다.

```java
static void swap(List<?> l) { swapHelper(l); }
private static <E> void swapHelper(List<E> l) { l.set(0, l.get(1)); }
```

공개 API 는 `List<?>` 로 단순하게 두고 내부에서만 타입 변수를 쓴다.

## 7. 리플렉션에 남는 정보

소거되는 것은 인스턴스와 바이트코드 명령의 타입 인자다. 선언에 적힌 제네릭 정보는 클래스 파일의 `Signature` 속성에 남고 리플렉션으로 읽힌다.

```java
static List<Map<String, Integer>> field;
static abstract class TypeRef<T> {
	final Type type = ((ParameterizedType)getClass().getGenericSuperclass()).getActualTypeArguments()[0];
}
```

| 호출 | 출력 |
| --- | --- |
| `getDeclaredField("field").getType()` | `interface java.util.List` |
| `getDeclaredField("field").getGenericType()` | `java.util.List<java.util.Map<java.lang.String, java.lang.Integer>>` |
| `new TypeRef<List<Map<String, Integer>>>() {}.type` | `java.util.List<java.util.Map<java.lang.String, java.lang.Integer>>` |
| `new ArrayList<String>() {}.getClass().getGenericSuperclass()` | `java.util.ArrayList<java.lang.String>` |
| `new ArrayList<String>().getClass().getGenericSuperclass()` | `java.util.AbstractList<E>` |

익명 서브클래스를 만들면 `extends TypeRef<...>` 라는 선언이 생기고, 그 선언의 타입 인자가 클래스 파일에 기록된다. 이것이 슈퍼 타입 토큰이다. Jackson 의 `TypeReference`, Spring 의 `ParameterizedTypeReference` 가 같은 구조이고 끝의 `{}` 를 빼면 동작하지 않는다. 마지막 줄처럼 일반 인스턴스에서는 타입 변수 `E` 만 보인다.

Spring MVC 가 `@RequestBody List<UserDto>` 를 요소 타입까지 맞춰 역직렬화하는 것도 메서드 매개변수의 제네릭 시그니처를 읽기 때문이다. 반대로 `objectMapper.readValue(json, List.class)` 처럼 `Class` 만 넘기면 요소 타입을 전달할 방법이 없어 요소가 `LinkedHashMap` 으로 만들어진다. 이를 `List<UserDto>` 변수에 받으면 3절과 같은 힙 오염이고, 요소를 꺼내 쓰는 줄에서 `ClassCastException` 이 난다.

## 8. 점검표

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| 컬렉션에서 꺼내는 줄의 `ClassCastException` | 힙 오염 (원시 타입, 비검사 캐스트) | `-Xlint:unchecked` 경고 제거, `Collections.checkedList` 로 삽입 지점 추적 |
| `Object[]` 를 `String[]` 으로 캐스트 실패 | 제네릭 가변 인자 배열 반환 | 배열을 내보내지 않는다, `List.of` |
| 리플렉션에 같은 메서드가 두 번 | 브리지 메서드 | `isBridge()` 필터 |
| `name clash ... same erasure` | 소거 후 시그니처 동일 | 메서드 이름 분리 |
| `generic array creation` | 배열 공변성과 소거의 충돌 | `List`, `Array.newInstance`, `IntFunction<T[]>` |
| `CAP#1` 변환 에러 | 와일드카드 캡처 | 헬퍼 제네릭 메서드, `extends`·`super` 방향 재검토 |
| 역직렬화 결과 요소가 `LinkedHashMap` | `Class` 로는 타입 인자 전달 불가 | `TypeReference`, `ParameterizedTypeReference` |

## 참고

- JLS 21, 4.6 Type Erasure / 4.7 Reifiable Types / 4.12.2 Variables of Class Type (heap pollution): https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html
- JLS 21, 5.1.10 Capture Conversion: https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html
- JVMS 21, 4.7.9 The Signature Attribute: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html
- The Java Tutorials, Type Erasure: https://docs.oracle.com/javase/tutorial/java/generics/erasure.html
- The Java Tutorials, Restrictions on Generics: https://docs.oracle.com/javase/tutorial/java/generics/restrictions.html
- JEP 394, Pattern Matching for instanceof: https://openjdk.org/jeps/394
- Joshua Bloch, Effective Java 3판, 아이템 26·28·31·32·33
- Spring Framework API, BridgeMethodResolver: https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/BridgeMethodResolver.html
