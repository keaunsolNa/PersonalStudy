Notion 원본: https://www.notion.so/42d5a06fd6d381d18af3d971478374bb

# Java 오토박싱과 Integer 캐시: valueOf 캐시 범위와 == 비교 함정, 래퍼 equals 의 타입 엄격성, 언박싱 NPE 와 삼항 연산자 숫자 승격, List.remove 오버로드 선택, 박싱 비용

> 2026-12-05 신규 주제 · 확장 대상: JAVA(래퍼 클래스·컬렉션), Spring(엔티티 식별자 비교)

## 학습 목표

- 오토박싱·언박싱이 `valueOf`·`xxxValue` 호출로 컴파일되는 것을 바이트코드로 확인한다.
- `Integer`·`Long`·`Character` 캐시 범위에 따라 `==` 결과가 바뀌는 경계를 실행 결과로 구분한다.
- `Long.equals(Integer)`, `Set<Long>.contains(int)`, `List.remove(int)` 가 기대와 다르게 동작하는 원인을 타입 규칙으로 짚는다.
- 언박싱 NPE 가 발생하는 세 위치(대입, 삼항 연산자, 산술)를 재현하고 방어 코드를 적용한다.

## 1. 오토박싱은 컴파일러가 넣는 메서드 호출이다

박싱과 언박싱은 JVM 기능이 아니라 `javac` 가 소스에 끼워 넣는 호출이다. 아래 코드와 이후 모든 결과는 OpenJDK 21.0.13 에서 확인했다.

```java
static Integer f(int i) {
	Integer x = i;
	int y = x;
	return x;
}
```

```text
$ javap -c T
1: invokestatic  #7   // Method java/lang/Integer.valueOf:(I)Ljava/lang/Integer;
6: invokevirtual #13  // Method java/lang/Integer.intValue:()I
```

`Integer x = i` 는 `Integer.valueOf(i)`, `int y = x` 는 `x.intValue()` 다. 이후에 나오는 현상은 전부 이 두 호출의 성질에서 나온다. `valueOf` 는 새 객체를 만들 수도 있고 캐시된 객체를 돌려줄 수도 있으며, `intValue` 는 수신자가 `null` 이면 `NullPointerException` 을 던진다.

## 2. 캐시 범위가 == 결과를 가른다

`Integer.valueOf` 는 -128 이상 127 이하 값에 대해 미리 만들어 둔 객체를 돌려준다. 참조 타입끼리의 `==` 는 값이 아니라 동일 객체 여부를 비교하므로 경계 안팎에서 결과가 달라진다.

```java
Integer a = 127, b = 127, c = 128, d = 128;
System.out.println((a == b) + " " + (c == d) + " " + c.equals(d));  // true false true

Long l1 = 127L, l2 = 127L, l3 = 128L, l4 = 128L;
System.out.println((l1 == l2) + " " + (l3 == l4));  // true false

Double x = 0.5, y = 0.5;
System.out.println(x == y);  // false

Character c1 = 'a', c2 = 'a', c3 = 'Ā', c4 = 'Ā';
System.out.println((c1 == c2) + " " + (c3 == c4));  // true false
```

Java 언어 명세 5.1.7 은 `boolean`, `byte`, `\u0000`~`\u007f` 범위의 `char`, -128~127 범위의 `short`·`int` 에 대해 같은 값의 박싱 결과가 동일 참조임을 보장한다. `Long` 은 명세의 보장 대상이 아니지만 `Long.valueOf` 구현이 같은 범위를 캐시한다. `Float`·`Double` 에는 캐시가 없어서 같은 리터럴도 매번 다른 객체다.

이 함정이 위험한 이유는 테스트에서 드러나지 않기 때문이다. 테스트 데이터의 식별자는 대개 1, 2, 3 이라 `==` 가 우연히 맞고, 운영 데이터의 식별자가 128 을 넘는 순간부터 비교가 틀린다.

```java
record Emp(Long id, String name) {}

Emp e1 = new Emp(1000L, "a"), e2 = new Emp(1000L, "b");
System.out.println(e1.id() == e2.id());                // false
System.out.println(e1.id().equals(e2.id()));           // true
System.out.println(e1.id().longValue() == e2.id());    // true
```

`Integer` 캐시 상한은 `-XX:AutoBoxCacheMax` 로 올릴 수 있다. `-XX:AutoBoxCacheMax=1000` 으로 실행하면 `Integer` 128 과 1000 의 `==` 가 `true` 로 바뀌고 1001 은 `false` 다. 이 옵션은 `Integer` 에만 적용되며 `Long` 캐시는 고정이다. 실행 옵션에 따라 결과가 바뀐다는 사실 자체가 `==` 에 의존하면 안 된다는 근거다.

## 3. 한쪽이 기본형이면 언박싱 비교가 된다

`==` 의 피연산자 중 하나라도 기본형이면 컴파일러는 래퍼 쪽을 언박싱해 숫자 비교를 한다. 관계 연산자 `<`, `>=` 는 참조에 정의되지 않으므로 항상 언박싱한다.

```java
Integer c = 128, d = 128;
System.out.println(c == 128);                        // true
System.out.println(c >= d && c <= d && c != d);      // true
System.out.println(c.compareTo(d) + " " + Integer.compare(c, d));  // 0 0
```

두 번째 줄은 "크거나 같고, 작거나 같은데, 같지 않다"가 참이 되는 경우다. `>=`·`<=` 는 값을, `!=` 는 참조를 비교하기 때문이다. `Comparator` 를 `(x, y) -> x < y ? -1 : (x == y ? 0 : 1)` 처럼 직접 쓰면 128 이상에서 같은 값을 "크다"로 판정해 정렬 계약을 깬다. `Integer.compare` 나 `Comparator.comparing` 을 쓴다.

## 4. 래퍼의 equals 는 타입이 다르면 false 다

`equals` 로 바꿔도 타입이 섞이면 틀린다. 래퍼의 `equals` 는 먼저 `instanceof` 로 같은 래퍼 타입인지 확인하고, 다르면 값을 보지 않는다.

```java
System.out.println(Long.valueOf(1).equals(1));   // false
System.out.println(Long.valueOf(1).equals(1L));  // true
System.out.println(Objects.equals(1L, 1));       // false

Set<Long> set = new HashSet<>(List.of(1L));
System.out.println(set.contains(1) + " " + set.contains(1L));  // false true

Map<Long, String> m = new HashMap<>();
m.put(1L, "a");
System.out.println(m.get(1) + " " + m.get(1L));  // null a
```

`equals(1)` 의 인자 `1` 은 `Object` 매개변수에 맞추느라 `Integer` 로 박싱된다. `int` 가 `long` 으로 넓어진 뒤 박싱되는 일은 없다. 박싱은 선언된 타입 그대로 일어나고, 넓히기와 박싱을 연달아 적용하는 변환은 명세에 없다. 같은 이유로 `Long x = 1;` 은 컴파일 오류다.

```text
error: incompatible types: int cannot be converted to Long
```

대입에서는 컴파일러가 잡아 주지만 `contains`, `get`, `remove`, `equals` 는 매개변수가 `Object` 라서 아무 경고 없이 통과하고 런타임에 조용히 `false`·`null` 을 돌려준다. `Map<Long, V>` 를 `int` 변수로 조회하는 코드는 항상 빗나간다. 키 타입이 `Long` 인 컬렉션에는 리터럴에 `L` 을 붙이거나 변수 타입을 `long` 으로 맞춘다.

## 5. 언박싱 NPE 가 숨는 위치

언박싱은 소스에 메서드 호출이 보이지 않으므로 스택 트레이스의 줄을 봐도 원인이 바로 읽히지 않는다. 가장 흔한 형태는 `Map.get` 결과를 기본형에 받는 대입이다.

```java
Map<String, Integer> cnt = new HashMap<>();
int v = cnt.get("x");
```

```text
java.lang.NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because the return value of "java.util.Map.get(Object)" is null
```

JDK 14 이후의 상세 NPE 메시지가 `intValue()` 를 명시하므로 이 문구가 보이면 언박싱이 원인이다. 집계는 `getOrDefault` 나 `merge` 로 `null` 경로를 없앤다.

```java
cnt.merge("x", 1, Integer::sum);
cnt.merge("x", 1, Integer::sum);
System.out.println(cnt + " " + cnt.getOrDefault("y", 0));  // {x=2} 0
```

두 번째는 삼항 연산자다. 두 결과 피연산자 중 하나가 기본형이고 다른 하나가 그 래퍼면 식 전체의 타입이 기본형이 되어 래퍼 쪽이 언박싱된다.

```java
static Integer nullInt() { return null; }

Integer r = flag ? nullInt() : 0;                    // flag 가 true 면 NPE
Integer r2 = flag ? nullInt() : Integer.valueOf(0);  // null
```

첫 줄은 좌변이 `Integer` 라서 안전해 보이지만, 식의 타입이 `int` 로 정해지면서 `nullInt().intValue()` 가 먼저 실행되고 그 결과가 다시 박싱된다. 두 피연산자를 모두 래퍼로 맞추면 식의 타입이 `Integer` 가 되어 `null` 이 그대로 전달된다. 삼항 연산자의 타입 결정 규칙은 숫자 타입이 섞일 때도 결과를 바꾼다.

```java
Object o2 = true ? Integer.valueOf(1) : Double.valueOf(2);
System.out.println(o2);  // 1.0
Object o3 = true ? (Object) Integer.valueOf(1) : Double.valueOf(2);
System.out.println(o3);  // 1
```

`Integer` 와 `Double` 이 만나면 둘 다 언박싱된 뒤 이항 숫자 승격으로 `double` 이 되고, 선택된 `1` 이 `1.0` 으로 바뀐다. 한쪽을 `Object` 로 캐스팅하면 숫자 조건식이 아닌 참조 조건식으로 분류되어 승격이 일어나지 않는다. 세 번째 위치는 산술이다. `Integer total = null; total += 1;` 이나 엔티티의 `Integer` 필드에 대한 `getCount() + 1` 은 모두 언박싱을 거친다. DB 의 NULL 허용 숫자 컬럼을 래퍼 필드로 매핑했다면 산술 전에 `null` 을 처리한다.

## 6. List.remove 의 오버로드 선택

`List<Integer>` 에는 `remove(int index)` 와 `remove(Object o)` 가 함께 있다. 오버로드 해석은 박싱 없이 맞는 후보를 먼저 찾으므로 `int` 인자는 인덱스 버전으로 간다.

```java
List<Integer> list = new ArrayList<>(List.of(10, 20, 30, 1));
list.remove(1);
System.out.println(list);  // [10, 30, 1]
list.remove(Integer.valueOf(1));
System.out.println(list);  // [10, 30]
```

`remove(1)` 은 값 1 이 아니라 1번 인덱스의 20 을 지웠다. 값으로 지우려면 `Integer.valueOf(1)` 로 `Object` 버전을 고르게 한다. 오버로드 해석은 세 단계다. 박싱·가변 인자 없이 찾고, 없으면 박싱을 허용해 찾고, 그래도 없으면 가변 인자를 허용한다. 제네릭 도입 이전 코드의 동작을 보존하려고 정한 순서다. `Set<Integer>.remove(1)` 은 인덱스 버전이 없으므로 값 삭제가 되어, 같은 호출문이 컬렉션 타입에 따라 다른 뜻이 된다.

## 7. 박싱 비용

누적 변수를 래퍼로 선언하면 반복마다 언박싱, 덧셈, `valueOf` 가 일어나고 캐시 범위를 벗어난 값은 매번 새 객체가 된다.

```java
long sum = 0;
for (int i = 0; i < 100_000_000; i++) { sum += i; }

Long sumB = 0L;
for (int i = 0; i < 100_000_000; i++) { sumB += i; }
```

같은 JVM 에서 `System.nanoTime` 으로 세 번 측정한 값은 기본형 37~42ms, 래퍼 557~655ms 였다. JMH 를 쓰지 않은 단순 측정이라 절대값은 의미가 없고 한 자릿수 배 이상 벌어진다는 방향만 읽는다. 이스케이프 분석이 할당을 지워 주는 경우도 있지만, 값이 컬렉션에 들어가거나 메서드 경계를 넘으면 객체가 실제로 생긴다.

메모리도 차이가 난다. 압축 참조를 쓰는 64비트 HotSpot 에서 `Integer` 객체 하나는 헤더 12바이트와 값 4바이트로 16바이트이고, 이를 가리키는 참조가 4바이트 더 든다. `int[]` 원소 하나가 4바이트인 것과 비교하면 `List<Integer>` 는 원소당 약 다섯 배를 쓰고 객체가 힙에 흩어져 캐시 지역성도 나쁘다. 대량 숫자 처리는 `int[]` 나 `IntStream` 을 쓰고, `Stream<Integer>` 의 합계는 `mapToInt(Integer::intValue).sum()` 으로 기본형 스트림에 넘긴다.

래퍼 클래스는 값 기반 클래스로 지정되어 있다. 생성자 `new Integer(int)` 는 제거 예정으로 표시됐고, 래퍼 객체를 락으로 쓰면 `javac -Xlint` 가 경고한다.

```text
warning: [synchronization] attempt to synchronize on an instance of a value-based class
```

캐시된 `Integer` 는 JVM 전체가 공유하는 객체라서 `synchronized (count)` 는 관계없는 코드와 같은 모니터를 잡을 수 있다. 락은 전용 `Object` 필드로 둔다.

## 8. 진단 요약

| 증상 | 원인 | 조치 |
|---|---|---|
| ID 비교가 128 이상에서만 실패 | 래퍼끼리 `==` 는 참조 비교, 캐시는 -128~127 | `equals` 또는 `Objects.equals`, 양쪽 타입 일치 확인 |
| `map.get(id)` 가 항상 `null` | 키는 `Long`, 인자는 `int` 가 `Integer` 로 박싱 | 인자를 `long` 으로 선언하거나 `L` 접미사 |
| `Objects.equals(1L, 1)` 이 `false` | 래퍼 `equals` 는 타입부터 비교 | 기본형으로 풀어 `==` 비교 |
| NPE 메시지에 `intValue()` | `null` 래퍼 언박싱 | `getOrDefault`·`merge`, 필드 기본값 |
| 삼항 연산자 줄에서 NPE | 기본형과 래퍼 혼합으로 식 타입이 기본형 | 두 피연산자를 래퍼로 통일 |
| 삼항 결과가 `1` 대신 `1.0` | 이항 숫자 승격 | 타입 통일 또는 `if` 문 |
| `list.remove(n)` 이 다른 원소 삭제 | `remove(int index)` 선택 | `remove(Integer.valueOf(n))` |
| 정렬 결과가 큰 값에서 흔들림 | 직접 쓴 비교자의 `==` | `Integer.compare`, `Comparator.comparing` |

## 참고

- Java Language Specification 5.1.7 Boxing Conversion: https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html#jls-5.1.7
- Java Language Specification 15.25 Conditional Operator: https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.25
- Java Language Specification 15.12.2 Compile-Time Step 2 (Determine Method Signature): https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12.2
- Java SE 21 API, Integer.valueOf: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Integer.html#valueOf(int)
- JEP 358 Helpful NullPointerExceptions: https://openjdk.org/jeps/358
- JEP 390 Warnings for Value-Based Classes: https://openjdk.org/jeps/390
- Joshua Bloch, Effective Java 3rd Edition, Item 61 (Prefer primitive types to boxed primitives)
