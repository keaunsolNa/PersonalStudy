Notion 원본: https://www.notion.so/4445a06fd6d38115b5ebfbd85808336d

# Java enum 내부 구조: 컴파일 결과와 values() 복제 비용, switch 매핑 테이블과 재컴파일 없는 배포, 싱글턴 보장, EnumSet·EnumMap 구현, 영속화 전략

> 2026-12-28 신규 주제 · 확장 대상: JAVA(enum·클래스 초기화·컬렉션)

## 학습 목표

- `javap` 출력으로 enum 상수, `$VALUES`, 상수별 본문이 어떤 클래스 파일이 되는지 추적한다.
- `values()` 의 배열 복제 비용을 할당 바이트로 측정하고 캐시 위치를 정한다.
- 상수 순서 변경·추가·삭제를 재컴파일 없이 배포했을 때 `switch` 의 동작을 재현한다.
- `ordinal()` 저장이 데이터를 망가뜨리는 경로를 추적하고 코드 값 매핑으로 교체한다.

## 1. enum 은 정적 필드를 가진 클래스다

`enum` 선언은 `java.lang.Enum` 을 상속하는 클래스로 컴파일된다. 상수는 `public static final` 필드이고, 전체 상수는 `$VALUES` 배열에 보관된다. 아래는 OpenJDK 21.0.13 에서 컴파일한 결과다.

```java
public enum St {
	DRAFT,
	SUBMITTED {
		@Override
		boolean open() {
			return false;
		}
	},
	DONE;

	boolean open() {
		return true;
	}
}
```

```
public class St extends java.lang.Enum<St> {
  public static final St DRAFT;
  public static final St SUBMITTED;
  public static final St DONE;
  private static final St[] $VALUES;
  public static St[] values();
  public static St valueOf(java.lang.String);
  private St();
  ...
}
```

본문을 가진 `SUBMITTED` 는 별도 파일 `St$1.class` 로 나온다. 이 때문에 상수의 실제 클래스가 enum 클래스와 다를 수 있다. 상수마다 본문이 있는 `Op` 로 확인하면 다음과 같다.

```java
Op.PLUS.getClass();            // class T$Op$1
Op.PLUS.getDeclaringClass();   // class T$Op
Op.PLUS.getClass().isEnum();   // false
```

리플렉션으로 enum 여부를 판별하는 직렬화 코드나 공통 유틸리티가 `getClass().isEnum()` 을 쓰면 본문 있는 상수에서만 실패한다. `value instanceof Enum<?>` 로 검사하고 타입이 필요하면 `getDeclaringClass()` 를 쓴다. 평소에는 멀쩡하다가 누군가 상수에 본문을 추가한 날 깨지는 종류의 버그다.

## 2. 초기화 순서와 생성자 제약

상수는 정적 초기화 블록의 맨 앞에서 선언 순서대로 생성된다. 그 뒤에 `$VALUES` 가 채워지고, 사용자가 선언한 정적 필드는 마지막에 초기화된다. 따라서 생성자가 실행되는 시점에 정적 필드는 아직 비어 있다. 컴파일러는 직접 접근을 막는다.

```java
enum Y { A; static int n = 0; Y() { n++; } }
// error: illegal reference to static field from initializer
```

메서드를 한 번 거치면 컴파일러가 알아채지 못한다. 생성자에서 정적 메서드 `add(this)` 를 호출해 정적 리스트에 등록하는 코드는 컴파일되지만, 처음 접근할 때 리스트가 `null` 이라 `ExceptionInInitializerError` 로 죽고 원인은 `NullPointerException` 이다. 이후 같은 클래스를 다시 쓰면 `NoClassDefFoundError` 가 나서 원래 원인이 가려진다.

코드 값으로 상수를 찾는 역방향 맵은 정적 블록에서 채운다. 이 시점에는 모든 상수가 준비되어 있다.

```java
enum PayType {
	CASH("C"), CARD("D");

	private static final Map<String, PayType> BY_CODE = new HashMap<>();

	static {
		for (PayType type : values()) {
			if (BY_CODE.put(type.code, type) != null) {
				throw new IllegalStateException("중복 코드: " + type.code);
			}
		}
	}

	private final String code;

	PayType(String code) {
		this.code = code;
	}
}
```

`put` 의 반환값으로 중복 코드를 검사하면 상수를 복사해 붙이다 코드를 안 바꾼 실수가 기동 시점에 드러난다.

## 3. values() 는 호출할 때마다 배열을 복제한다

`values()` 의 바이트코드는 `$VALUES.clone()` 이다. 배열은 불변으로 만들 수 없으므로 내부 배열을 보호하려면 복사본을 줘야 한다. `Color.values() == Color.values()` 는 `false` 다.

상수 8개인 enum 에서 스레드 할당량을 측정했다.

| 방식 | 호출당 할당 |
|---|---|
| `C.values()` | 48.0 바이트 |
| `static final C[] V = C.values()` 재사용 | 0 바이트 |

48바이트는 배열 헤더 16바이트와 압축 참조 8개의 32바이트다. 요청당 몇 번 부르는 정도면 무시해도 된다. 문제는 행마다 `values()[ordinal]` 이나 `for (X x : X.values())` 로 탐색하는 변환기다. 상수 50개짜리 enum 을 100만 행에 적용하면 216MB 의 단명 객체가 생긴다. JIT 의 탈출 분석이 없애 주는 경우도 있지만 배열이 메서드 밖으로 나가면 기대할 수 없다.

뜨거운 경로에서는 `private static final` 배열에 담아 두거나 2절의 맵을 쓴다. 캐시한 배열을 `public` 으로 노출하면 호출부가 내용을 바꿀 수 있으므로 외부에는 `List.of(values())` 를 준다.

`valueOf("red")` 는 대소문자를 구분하며 `IllegalArgumentException: No enum constant T.Color.red` 를 던진다. `null` 은 `NullPointerException: Name is null` 이다. 외부 입력을 그대로 넣으면 잘못된 요청이 500 오류로 바뀌므로 `Optional` 을 반환하는 조회 메서드를 따로 두는 편이 낫다.

## 4. switch 는 ordinal 을 직접 쓰지 않는다

enum `switch` 를 `ordinal()` 값으로 바로 분기하면 상수 순서가 바뀌었을 때 틀린 분기로 간다. `javac` 는 이를 피하려고 `Sw$1` 이라는 합성 클래스에 매핑 테이블을 만든다.

```
class Sw$1 {
  static final int[] $SwitchMap$St;
  static {
     // $SwitchMap$St = new int[St.values().length];
     // try { $SwitchMap$St[St.DRAFT.ordinal()] = 1; } catch (NoSuchFieldError e) { }
     // try { $SwitchMap$St[St.DONE.ordinal()]  = 2; } catch (NoSuchFieldError e) { }
     // ...
  }
}
```

테이블은 실행 시점의 `ordinal()` 로 채워진다. `switch` 는 `$SwitchMap$St[s.ordinal()]` 을 읽어 1, 2, 3 으로 분기한다. enum 이 다른 jar 에 있고 그 jar 만 교체되는 상황을 가정한 설계다.

`Sw` 는 그대로 두고 `St` 만 `{ REJECTED, DONE, SUBMITTED, DRAFT }` 로 바꿔 컴파일한 뒤 실행했다.

| 상수 | `switch` 문 (`default` 있음) | `switch` 식 (`default` 없음) |
|---|---|---|
| REJECTED (새 상수) | `default` 로 처리 | `java.lang.MatchException` |
| DONE | 정상 | 정상 |
| SUBMITTED | `default` 로 처리 (원래 case 가 없음) | 정상 |
| DRAFT | 정상 | 정상 |

순서가 뒤집혔는데도 기존 상수는 모두 올바르게 분기했다. 상수를 삭제한 경우에도 `NoSuchFieldError` 를 삼키므로 나머지 상수는 동작했다.

새 상수는 `switch` 식에서 예외가 된다. `default` 를 쓰지 않은 `switch` 식에 컴파일러가 숨은 `default` 를 넣기 때문이다. 같은 소스를 `--release 17` 로 컴파일하면 예외가 `IncompatibleClassChangeError` 로 바뀐다. `Error` 계열이라 `catch (Exception e)` 로는 잡히지 않는다.

## 5. 완전성 검사와 null 처리

`switch` 식은 모든 상수를 다뤄야 컴파일된다. 하나를 빼면 `the switch expression does not cover all possible input values` 오류가 난다. 화살표를 쓰지 않는 예전 `switch` 문은 모든 상수에서 `return` 해도 완전하다고 인정받지 못해 `missing return statement` 가 난다.

```java
int rate = switch (type) {   // default 를 쓰지 않는다
	case CASH -> 0;
	case CARD -> 3;
};
```

`default` 를 생략하면 상수를 추가했을 때 고쳐야 할 자리를 컴파일러가 모두 찾아 준다. enum 과 사용처를 함께 빌드하는 모노리스에서는 이 방식이 유리하다. 외부 라이브러리의 enum 처럼 따로 배포되는 경우라면 4절의 `MatchException` 을 감안해 `default` 를 두고 명시적으로 처리한다.

`null` 을 넣으면 `switch` 는 `NullPointerException` 을 던진다. `default` 가 있어도 마찬가지다. Java 21 에서는 `case null` 을 쓸 수 있다.

```java
String label = switch (color) {
	case null -> "미지정";
	case RED -> "빨강";
	default -> "기타";
};
```

## 6. 싱글턴 보장은 세 경로를 막는다

상수가 JVM 에 하나뿐이라는 보장이 있어서 enum 은 `==` 로 비교할 수 있다. 이 보장은 리플렉션, 직렬화, 복제 세 경로를 막아야 성립한다.

```java
Constructor<?> k = Color.class.getDeclaredConstructors()[0];
// private T$Color(java.lang.String,int)
k.setAccessible(true);
k.newInstance("X", 9);
// IllegalArgumentException: Cannot reflectively create enum objects
```

생성자에 `String` 과 `int` 가 추가된 것은 이름과 순번을 `Enum` 에 넘기기 위해서다. 직렬화는 상수의 이름만 기록하고, 역직렬화는 `Enum.valueOf` 로 기존 인스턴스를 찾는다. 실제로 직렬화했다 읽은 `GREEN` 은 원본과 `==` 이다. 필드 값은 기록되지 않으므로 enum 에 가변 상태를 두면 전송되지 않는다. `clone()` 은 `Enum` 에서 `final` 로 막혀 있다.

이름으로 기록한다는 것은 상수 이름을 바꾸면 예전 데이터를 읽지 못한다는 뜻이기도 하다. 세션 저장소나 캐시에 Java 직렬화를 쓴다면 이름 변경 배포 직후 역직렬화 오류가 난다.

`hashCode()` 는 `final` 이고 객체 식별 해시를 그대로 쓴다. `Color.RED.hashCode() == System.identityHashCode(Color.RED)` 가 참이다. JVM 마다 값이 같다는 보장이 없으므로 샤드 번호나 파티션 키 계산에 쓰면 안 된다. 키에 enum 이 포함된 `record` 의 `hashCode()` 도 같은 이유로 프로세스 밖으로 내보낼 수 없다. 필요하면 `name().hashCode()` 를 쓴다.

## 7. EnumSet 과 EnumMap

`EnumSet` 은 집합을 비트로 표현한다. 상수가 64개 이하면 `long` 하나를 쓰는 `RegularEnumSet`, 65개부터는 `long[]` 을 쓰는 `JumboEnumSet` 이 선택된다. 65개짜리 enum 으로 `EnumSet.allOf` 를 호출하면 `JumboEnumSet` 이 나온다. `contains` 는 비트 하나를 검사하고, `containsAll` 과 `retainAll` 은 `long` 단위 비트 연산으로 끝난다.

`EnumMap` 은 `ordinal()` 을 인덱스로 쓰는 배열이다. 해시 계산도 충돌도 없다. 상수 8개, 무작위 키 조회를 단순 루프로 재면 `EnumMap.get` 이 약 1.0~2.3ns, `HashMap.get` 이 약 3.0~4.0ns 였다. JMH 로 잰 값이 아니므로 자릿수 비교로만 읽어야 한다. 실무에서 더 큰 차이는 순서다.

```java
EnumMap<Color, Integer> m = new EnumMap<>(Color.class);
m.put(Color.BLUE, 1);
m.put(Color.RED, 2);
System.out.println(m);   // {RED=2, BLUE=1}
```

순회 순서가 항상 선언 순서라 로그, 화면, 테스트 기대값이 안정적이다.

두 컬렉션의 예외 동작은 `HashMap` 과 다르다.

| 동작 | 결과 |
|---|---|
| `enumSet.contains(null)` | `false` |
| `enumSet.add(null)` | `NullPointerException` |
| `enumMap.get(null)` | `null` |
| `new EnumMap<>(빈 HashMap)` | `IllegalArgumentException: Specified map is empty` |
| 순회 중 `add` | 예외 없음, 새 원소가 보이지 않을 수 있음 |

네 번째 행은 운영에서만 터지기 쉽다. 일반 맵을 받아 `EnumMap` 으로 복사하는 코드는 빈 맵에서 키 타입을 알아낼 방법이 없어 실패한다. 클래스를 받는 생성자로 만든 뒤 `putAll` 하면 안전하다. 스트림에서는 `Collectors.groupingBy(f, () -> new EnumMap<>(X.class), toList())` 로 지정한다. 둘 다 스레드 안전하지 않다.

## 8. DB 와 API 에 내보내는 값

JPA 의 `@Enumerated` 는 기본이 `ORDINAL` 이다. 컬럼에 순번이 저장되므로 상수를 중간에 끼워 넣거나 순서를 바꾸면 기존 행의 의미가 바뀐다. 4절의 매핑 테이블은 코드를 지켜 주지만 이미 저장된 숫자는 지켜 주지 못한다. 오류 없이 값이 틀어지는 점이 가장 위험하다.

| 방식 | 순서 변경 | 이름 변경 | 특징 |
|---|---|---|---|
| `ORDINAL` | 데이터 의미가 바뀜 | 안전 | 저장 공간이 작고 DB 만 봐서는 뜻을 모름 |
| `STRING` | 안전 | 기존 행을 못 읽음 | 읽기 쉽고 컬럼 길이 관리 필요 |
| 코드 값과 `AttributeConverter` | 안전 | 안전 | 변환기 작성 필요, 기존 코드 체계와 연결 |

공통 코드 테이블을 쓰는 업무 시스템에서는 세 번째가 맞는다. 자바 이름은 자유롭게 바꾸고 코드 값만 고정하면 된다. 변환기에서 모르는 코드를 만났을 때 `null` 을 반환하면 다음 저장에서 원래 값이 지워질 수 있으므로 예외를 던진다.

어떤 방식이든 DB 에 `CHECK` 제약이나 코드 테이블 외래 키를 함께 두면 다른 경로로 들어온 잘못된 값을 막을 수 있다. 다만 상수를 추가할 때 스키마 변경이 먼저 나가야 하므로 배포 순서를 정해 둬야 한다.

## 9. 점검 요약

| 증상 | 원인 | 해결 |
|---|---|---|
| 특정 상수만 enum 이 아니라고 판정 | 상수 본문이 하위 클래스를 만듦 | `getDeclaringClass()` |
| `ExceptionInInitializerError` | 생성자가 정적 필드를 간접 사용 | 정적 블록에서 등록 |
| 변환기에서 할당량 급증 | `values()` 반복 복제 | 배열 또는 맵 캐시 |
| 배포 후 `MatchException` | 새 상수를 모르는 `switch` 식 | 함께 재빌드하거나 `default` |
| 과거 데이터의 상태가 바뀜 | `ORDINAL` 저장 후 순서 변경 | 코드 값 변환기 |
| 빈 결과에서만 `EnumMap` 생성 실패 | 키 타입을 알 수 없음 | `new EnumMap<>(X.class)` |
| 서버마다 샤드 계산이 다름 | 식별 해시 사용 | `name()` 기반 해시 |

## 참고

- Java Language Specification 21, 8.9 Enum Classes: https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.9
- Java Language Specification 21, 13.4.26 Evolution of Enum Classes: https://docs.oracle.com/javase/specs/jls/se21/html/jls-13.html#jls-13.4.26
- Java SE 21 API, EnumMap: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumMap.html
- Java SE 21 API, EnumSet: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumSet.html
- Java Object Serialization Specification, 1.12 Serialization of Enum Constants: https://docs.oracle.com/en/java/javase/21/docs/specs/serialization/serial-arch.html
- Joshua Bloch, Effective Java 3rd Edition, Item 34~38
