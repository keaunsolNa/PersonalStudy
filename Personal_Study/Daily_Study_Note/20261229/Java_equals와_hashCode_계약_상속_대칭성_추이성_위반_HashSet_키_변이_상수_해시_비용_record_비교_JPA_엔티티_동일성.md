Notion 원본: https://www.notion.so/4455a06fd6d381b395c4fa1f90913dca

# Java equals 와 hashCode 계약: 상속이 깨는 대칭성·추이성, HashSet 키 변이, 상수 해시 비용, record 의 부동소수점·배열 비교, JPA 엔티티 동일성

> 2026-12-29 신규 주제 · 확장 대상: JAVA(Object 메서드·컬렉션)

## 학습 목표

- 상속 구조에서 `equals` 의 대칭성과 추이성이 깨지는 과정을 컬렉션 결과로 재현한다.
- `HashSet` 에 넣은 객체의 필드를 바꿨을 때 조회·삭제·중복 추가가 어떻게 달라지는지 추적한다.
- `record` 가 생성한 `equals` 와 직접 쓴 `==` 비교의 차이를 구분한다.
- 식별자가 나중에 생기는 엔티티의 `equals`·`hashCode` 를 설계한다.

## 1. 계약은 컬렉션이 기대하는 전제다

`Object.equals` 문서는 반사성, 대칭성, 추이성, 일관성, `null` 비교 시 `false` 를 요구한다. `hashCode` 는 같은 객체라면 같은 값을 돌려줄 것을 요구한다. 어겨도 컴파일러나 JVM 은 아무 말을 하지 않는다. `HashMap`, `HashSet`, `List.contains`, Hibernate 의 영속성 컨텍스트 같은 사용하는 쪽이 조용히 틀린 결과를 낸다.

두 메서드의 역할은 나뉜다. `hashCode` 는 어느 버킷을 볼지 정하고, `equals` 는 버킷 안에서 최종 판정을 한다. 해시가 다르면 `equals` 는 호출되지도 않는다. 따라서 `equals` 만 재정의하면 비교 로직이 옳아도 쓰이지 않는다.

```java
static class NoHash {
	final String key;

	NoHash(String key) {
		this.key = key;
	}

	@Override
	public boolean equals(Object other) {
		return other instanceof NoHash that && that.key.equals(key);
	}
}
```

새 `HashSet` 에 `new NoHash("k")` 를 넣고 다른 `new NoHash("k")` 로 찾는 시도를 1,000번 반복한 결과 한 번도 찾지 못했다. 기본 해시는 객체마다 다른 식별 해시이기 때문이다. `javac -Xlint:overrides` 를 켜면 이 클래스에 경고가 나온다. 이 문서의 결과는 OpenJDK 21.0.13 에서 확인했다.

## 2. 재정의가 아니라 오버로드가 되는 실수

매개변수 타입을 자기 클래스로 쓰면 `Object.equals` 를 재정의한 것이 아니라 메서드를 하나 더 만든 것이다.

```java
static class Over {
	final int id;

	Over(int id) {
		this.id = id;
	}

	public boolean equals(Over other) {
		return id == other.id;
	}

	@Override
	public int hashCode() {
		return id;
	}
}

Over a = new Over(1);
Over b = new Over(1);
Object c = b;
a.equals(b);                          // true  (오버로드 선택)
a.equals(c);                          // false (Object.equals 선택)
new HashSet<>(List.of(a)).contains(b); // false
```

직접 비교하는 단위 테스트는 통과하고 컬렉션에서만 실패한다. 오버로드는 컴파일 시점의 정적 타입으로 고르는데, 컬렉션 내부는 `Object` 로 부르기 때문이다. `@Override` 를 붙이면 컴파일 오류로 바뀌므로 항상 붙인다.

## 3. 상속이 대칭성을 깬다

`Point` 를 상속해 색을 더한 `ColorPoint` 를 만들고, 양쪽 모두 `instanceof` 로 비교한다고 하자.

```java
// Point
@Override
public boolean equals(Object other) {
	return other instanceof Point that && x == that.x && y == that.y;
}

// ColorPoint extends Point
@Override
public boolean equals(Object other) {
	return other instanceof ColorPoint that && super.equals(that) && color.equals(that.color);
}
```

`point.equals(colorPoint)` 는 `true` 이고 반대는 `false` 다. 결과가 호출 방향에 달렸으므로 컬렉션의 답도 달라진다. `List.of(point).contains(colorPoint)` 는 `false`, `List.of(colorPoint).contains(point)` 는 `true` 로 나왔다. 어느 쪽을 수신 객체로 삼는지는 컬렉션 구현의 세부 사항이라 의존할 수 없다.

대칭성을 맞추려고 상대가 `ColorPoint` 가 아니면 색을 무시하게 고치면 이번에는 추이성이 깨진다. 빨강은 무색과 같고 무색은 파랑과 같은데 빨강과 파랑은 다르다. 이 구현으로 세 객체를 `HashSet` 에 넣어 보면 순서에 따라 크기가 바뀐다.

| 추가 순서 | 최종 크기 |
|---|---|
| 빨강, 무색, 파랑 | 2 |
| 무색, 빨강, 파랑 | 1 |

값을 추가하는 상속에서 계약을 지키면서 `instanceof` 비교를 유지할 방법은 없다. JDK 도 이 문제를 안고 있다. `java.util.Date` 와 `java.sql.Timestamp` 를 같은 시각으로 만들어 비교하면 `date.equals(timestamp)` 는 `true`, `timestamp.equals(date)` 는 `false` 다. JDBC 에서 받은 값과 직접 만든 `Date` 를 비교하는 테스트가 방향에 따라 실패하는 이유다.

## 4. instanceof 와 getClass 중 무엇을 쓰는가

`getClass() != other.getClass()` 로 비교하면 하위 클래스와는 항상 다르므로 대칭성과 추이성이 지켜진다. 대신 하위 클래스를 상위 타입 자리에 넣었을 때 동작이 달라진다. 필드를 더하지 않은 프록시나 익명 하위 클래스까지 다른 객체가 된다.

| 방식 | 장점 | 문제 |
|---|---|---|
| `instanceof`, 클래스가 `final` | 계약 유지, `null` 처리 포함 | 상속 불가 |
| `instanceof`, 상속 허용 | 프록시와 비교 가능 | 하위 클래스가 필드를 더하면 계약 위반 |
| `getClass()` | 계약 유지 | 프록시·익명 하위 클래스와 불일치 |
| 상속 대신 합성 | 계약 유지 | 상위 타입으로 전달 불가 |

값 객체라면 첫 번째가 답이다. `final class` 나 `record` 로 만들면 고민이 사라진다. 색 있는 점은 `Point` 를 필드로 갖고 `asPoint()` 를 제공한다. `instanceof` 는 `null` 에 대해 `false` 라서 별도의 `null` 검사가 필요 없다는 이점도 있다.

## 5. 가변 필드로 해시를 만들면 객체를 잃어버린다

`hashCode` 에 쓰인 필드를 컬렉션에 넣은 뒤 바꾸면, 객체는 예전 해시의 버킷에 남고 조회는 새 해시로 한다. `id` 로 해시를 만드는 가변 클래스 `Mut` 로 확인했다.

```java
Set<Mut> set = new HashSet<>();
Mut item = new Mut(1);
set.add(item);
item.id = 2;

set.contains(item);                      // false
set.remove(item);                        // false
set.iterator().next().equals(item);      // true
set.add(item);                           // true
set.size();                              // 2 (같은 인스턴스가 두 번)
new HashSet<>(set).size();               // 1
```

순회하면 분명히 있는데 `contains` 는 없다고 하고 지울 수도 없다. 같은 인스턴스를 한 번 더 넣을 수도 있다. `HashMap` 은 노드에 해시 값을 저장해 두고 재사용하므로 내부 배열이 커져도 자리가 고쳐지지 않는다. 새 `HashSet` 으로 복사해야 정상으로 돌아온다. 오래 사는 캐시에서 일어나면 지울 수 없는 항목이 쌓여 메모리 누수가 된다.

키로 쓰는 객체는 불변으로 만든다. 키가 될 필드만 `final` 로 두고 해시는 그 필드로만 계산해도 된다. `ArrayList` 같은 컬렉션을 키로 쓰는 것도 같은 문제를 가진다.

## 6. 해시 품질과 비용

모든 객체가 같은 해시를 돌려줘도 계약 위반은 아니다. 느려질 뿐이다. `HashMap` 에 n 개를 넣는 시간을 재면 다음과 같다. 단일 실행의 세 번째 반복값이라 크기의 경향만 본다.

| n | 상수 해시, 비교 불가 키 | 상수 해시, `Comparable` 키 | 고른 해시 |
|---|---|---|---|
| 2,000 | 7.0 ms | 1.7 ms | 0.22 ms |
| 4,000 | 24.0 ms | 1.0 ms | 0.29 ms |
| 8,000 | 106.1 ms | 3.5 ms | 0.23 ms |

첫 열은 n 이 두 배가 될 때 약 네 배로 늘어 전체가 제곱 시간이다. 버킷이 트리로 바뀌어도 키가 `Comparable` 이 아니면 대소를 정할 수 없어 같은 키가 있는지 양쪽을 다 뒤진다. `Comparable` 을 구현하면 트리 탐색이 제대로 동작한다.

`31 * a + b` 방식은 충돌을 만들기 쉽다. `"Aa"` 와 `"BB"` 의 해시는 둘 다 2112 이고, `Point(0, 31)` 과 `Point(1, 0)` 은 둘 다 31 이다. 좌표처럼 작은 정수 두 개를 섞을 때 흔하지만, 버킷 몇 개가 겹치는 정도라 대개 문제가 되지 않는다. 외부 입력이 키라면 의도적 충돌 공격을 고려한다.

`Objects.hash(...)` 는 가변 인자 배열을 만들고 원시값을 박싱한다. 인자 세 개로 측정한 호출당 할당은 48바이트였다. 문자열 상수 두 개와 `Integer` 하나를 넣은 결과로, 배열 32바이트와 `Integer` 16바이트다. 대부분은 무시해도 되고, 수백만 건을 담는 키라면 직접 계산한다.

```java
@Override
public int hashCode() {
	int result = Integer.hashCode(x);
	result = 31 * result + Integer.hashCode(y);
	return result;
}
```

`Objects.hash(array)` 도 함정이다. 배열 하나를 `int[]` 로 넘기면 원소가 아니라 배열 객체의 식별 해시를 쓴다. 내용이 같은 두 `int[]` 가 다른 값을 냈다. `Arrays.hashCode` 를 쓴다.

## 7. record 가 만들어 주는 것과 만들어 주지 않는 것

`record` 의 `equals` 는 모든 구성 요소를 비교하고, 참조는 `Objects.equals`, 원시값은 래퍼의 `compare` 와 같은 기준으로 본다. 그래서 `==` 와 다른 답이 나오는 구간이 있다.

| 비교 | `==` | `record` 의 `equals` |
|---|---|---|
| `0.0` 과 `-0.0` | `true` | `false` |
| `NaN` 과 `NaN` | `false` | `true` |

`NaN` 이 자기 자신과 같아야 반사성이 지켜지므로 `record` 쪽이 계약에 맞다. 클래스에서 `double` 필드를 `==` 로 비교하면 `NaN` 을 가진 객체는 자기 자신과도 다르다. `Double.compare(a, b) == 0` 을 쓴다.

배열 구성 요소는 참조로 비교된다. `new Arr(new int[] {1}).equals(new Arr(new int[] {1}))` 는 `false` 다. 배열 대신 `List` 를 쓰면 원소 비교가 되고 불변 복사도 `List.copyOf` 로 끝난다. `BigDecimal` 필드는 `equals` 가 스케일까지 보므로 `1.0` 과 `1.00` 이 다른 값이 된다. 압축 생성자에서 스케일을 맞춰 두면 비교가 안정된다.

```java
record Money(String currency, BigDecimal amount) {
	Money {
		Objects.requireNonNull(currency);
		amount = amount.setScale(2, RoundingMode.UNNECESSARY);
	}
}
```

`RoundingMode.UNNECESSARY` 는 자릿수가 넘치면 예외를 던지므로 값이 몰래 반올림되지 않는다.

## 8. equals 를 쓰지 않는 컬렉션과 섞을 때

`TreeSet` 과 `TreeMap` 은 `equals` 대신 `compareTo` 나 `Comparator` 의 0 여부로 같음을 정한다. `BigDecimal` `1.0` 과 `1.00` 을 넣으면 `HashSet` 은 2개, `TreeSet` 은 1개다.

비교 기준이 다른 집합끼리는 대칭성도 깨진다. 대소문자를 무시하는 `TreeSet` 에 `"a"` 를 넣고 `"A"` 가 든 `HashSet` 과 비교하면 `treeSet.equals(hashSet)` 은 `true`, 반대는 `false` 다. `AbstractSet.equals` 가 자기 쪽의 `contains` 로 상대 원소를 확인하기 때문이다. 테스트에서 집합을 비교할 때는 같은 종류로 맞춘다.

리스트는 구현이 달라도 원소와 순서가 같으면 같다. `ArrayList` 와 `LinkedList` 는 서로 같고, `List` 와 `Set` 은 원소가 같아도 항상 다르다. 자기 자신을 원소로 넣은 리스트의 `hashCode` 는 `StackOverflowError` 가 난다. 양방향 연관관계를 가진 객체에 모든 필드를 쓰는 `equals` 를 자동 생성하면 같은 일이 생긴다. Lombok `@Data` 를 양방향 엔티티에 붙였을 때의 증상이다.

## 9. JPA 엔티티의 동일성

엔티티는 앞의 조언이 충돌하는 대상이다. 식별자는 저장 전까지 `null` 이고, 저장하면서 바뀌며, 지연 로딩 프록시는 하위 클래스다. 흔히 쓰는 타협안은 다음과 같다.

```java
@Override
public boolean equals(Object other) {
	if (this == other) {
		return true;
	}
	if (!(other instanceof Member that)) {
		return false;
	}
	return getId() != null && getId().equals(that.getId());
}

@Override
public int hashCode() {
	return Member.class.hashCode();
}
```

해시가 상수라서 `id` 가 나중에 채워져도 버킷이 바뀌지 않는다. 같은 구조의 일반 클래스로 확인하면 `id` 가 없을 때 `HashSet` 에 넣고 `10` 을 채운 뒤에도 `contains` 가 `true` 였고, 저장 전 객체 둘은 서로 달랐다. 대가는 6절의 상수 해시 비용이다. 한 컬렉션에 수천 건을 담는 연관관계라면 부담이 되지만, 그 크기의 컬렉션은 그 전에 조회 방식을 바꿀 문제다.

상대의 필드를 직접 읽지 않고 `getId()` 를 부르는 이유는 프록시다. 초기화되지 않은 Hibernate 프록시의 필드는 비어 있고 게터를 거쳐야 값이 나온다. 이 절의 Hibernate 동작은 공식 문서와 일반적으로 알려진 내용이며 이번에 실행해 확인하지 않았다.

사번이나 주문번호처럼 바뀌지 않는 업무 키가 있으면 그것으로 비교하는 편이 가장 낫다. UUID 를 생성자에서 직접 할당하는 방법도 식별자가 처음부터 있으므로 문제를 없앤다.

## 10. 점검 순서

| 증상 | 원인 | 조치 |
|---|---|---|
| `contains` 가 항상 `false` | `hashCode` 누락 또는 `equals` 오버로드 | `@Override`, `-Xlint:overrides` |
| 순회하면 있는데 삭제가 안 됨 | 넣은 뒤 해시 필드 변경 | 키 불변화 |
| 추가 순서에 따라 크기가 다름 | 추이성 위반 | 상속을 합성으로 |
| 비교 방향에 따라 결과가 다름 | 대칭성 위반 | `final` 또는 `getClass()` |
| 금액이 같은데 다르다고 나옴 | `BigDecimal` 스케일 | 생성 시 정규화 |
| `hashCode` 에서 StackOverflowError | 순환 참조 | 연관 필드 제외 |

계약 검사는 EqualsVerifier 같은 도구에 맡길 수 있다. 직접 쓴다면 대칭성은 두 방향을, 해시는 같은 값으로 만든 두 인스턴스를, 가변성은 컬렉션에 넣은 뒤 상태를 바꾸는 시나리오를 최소한으로 둔다.

## 참고

- Java SE 21 API, Object.equals 와 Object.hashCode: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html
- Java SE 21 API, Record: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Record.html
- Java SE 21 API, java.sql.Timestamp: https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Timestamp.html
- Hibernate ORM User Guide, Implementing equals() and hashCode(): https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html
- Joshua Bloch, Effective Java 3rd Edition, Item 10~11
