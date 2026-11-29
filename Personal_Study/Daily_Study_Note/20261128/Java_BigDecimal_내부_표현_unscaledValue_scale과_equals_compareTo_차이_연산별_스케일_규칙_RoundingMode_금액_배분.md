Notion 원본: https://www.notion.so/4275a06fd6d3815982adc9b326a8b2eb

# Java BigDecimal 내부 표현과 연산 규칙: unscaledValue·scale 모델, double 생성자 함정, equals 와 compareTo 의 차이, 연산별 결과 스케일, RoundingMode 7종 비교, 나눗셈 예외와 금액 배분

> 2026-11-28 신규 주제 · 확장 대상: JAVA(기본 자료형·컬렉션), Oracle(NUMBER 타입)

## 학습 목표

- `BigDecimal` 값을 `unscaledValue × 10^-scale` 로 분해하고 같은 수치가 서로 다른 객체가 되는 조건을 출력으로 확인한다
- `equals` 와 `compareTo` 의 판정 차이가 `HashSet`·`TreeSet`·`HashMap` 키 동작에 주는 영향을 재현한다
- 덧셈·곱셈·나눗셈의 결과 스케일 규칙을 적용해 연산 결과의 자릿수를 계산한다
- `RoundingMode` 별 반올림 결과를 음수·중간값 입력으로 비교하고 금액 배분에서 합계를 보존하는 절차를 작성한다

## 1. 값의 모델: unscaledValue 와 scale

`BigDecimal` 은 임의 정밀도 정수 `unscaledValue`(`BigInteger`)와 32비트 정수 `scale` 두 필드로 값을 표현한다. 수치는 `unscaledValue × 10^(-scale)` 이다. 2.0 과 2.00 은 수치가 같지만 필드가 다르다. 아래 결과는 OpenJDK 21.0.13 에서 실행한 출력이다.

```java
BigDecimal x = new BigDecimal("2.0");
BigDecimal y = new BigDecimal("2.00");
System.out.println(x.unscaledValue() + "/" + x.scale() + "/" + x.precision());
System.out.println(y.unscaledValue() + "/" + y.scale() + "/" + y.precision());
```

출력은 `20/1/2` 와 `200/2/3` 이다. `precision` 은 `unscaledValue` 의 십진 자릿수다. `scale` 은 음수도 가능하다. `new BigDecimal("100").stripTrailingZeros()` 는 `unscaledValue` 1, `scale` -2 가 되고 `toString()` 이 `1E+2` 를 출력했다. 화면이나 파일에 내보낼 때 `toString()` 을 쓰면 지수 표기가 섞인다. `toPlainString()` 은 같은 값을 `100` 으로 출력했다. `new BigDecimal("0.0000001")` 도 `toString()` 은 `1E-7`, `toPlainString()` 은 `0.0000001` 이다. 외부로 나가는 문자열은 `toPlainString()` 또는 `DecimalFormat` 으로 만든다.

## 2. 생성: double 생성자는 이진 오차를 그대로 가져온다

```java
System.out.println(new BigDecimal(0.1));
System.out.println(new BigDecimal("0.1") + " " + BigDecimal.valueOf(0.1));
System.out.println((0.1 + 0.2) + " " + new BigDecimal("0.1").add(new BigDecimal("0.2")));
```

```
0.1000000000000000055511151231257827021181583404541015625
0.1 0.1
0.30000000000000004 0.3
```

`new BigDecimal(double)` 은 `double` 이 실제로 담고 있는 이진 값을 정확히 십진으로 옮긴다. 0.1 은 이진수로 유한하게 표현되지 않으므로 55자리 값이 나온다. `BigDecimal.valueOf(double)` 은 `Double.toString(d)` 의 결과를 문자열 생성자에 넘기므로 `0.1` 이 된다. 다만 `valueOf` 에도 주의점이 있다. `BigDecimal.valueOf(1.0)` 은 `1.0`(scale 1), `BigDecimal.valueOf(100L)` 은 `100`(scale 0), `BigDecimal.valueOf(1e23)` 은 `1.0E+23` 이었고, `float` 를 넘긴 `BigDecimal.valueOf(0.1f)` 는 `double` 로 확장되어 `0.10000000149011612` 가 됐다.

반올림 결과가 달라지는 사례도 재현된다.

```java
new BigDecimal(2.675).setScale(2, RoundingMode.HALF_UP);
new BigDecimal("2.675").setScale(2, RoundingMode.HALF_UP);
```

첫 줄은 `2.67`, 둘째 줄은 `2.68` 이다. `double` 2.675 의 실제 값이 2.67499999... 이기 때문이다. 입력이 문자열(화면 입력, CSV, JSON)이라면 `double` 을 거치지 말고 문자열 생성자로 바로 만든다. 문자열 생성자는 구분자를 허용하지 않는다. `new BigDecimal("1,000")` 은 `NumberFormatException: Character , is neither a decimal digit number, decimal point, nor "e" notation exponential mark.` 를 던졌다. 천 단위 구분자가 있는 입력은 `DecimalFormat.setParseBigDecimal(true)` 로 파싱하거나 구분자를 제거한 뒤 넘긴다.

## 3. equals 는 스케일까지 비교한다

```java
System.out.println(x.equals(y) + " " + x.compareTo(y) + " " + x.hashCode() + " " + y.hashCode());
Set<BigDecimal> hs = new HashSet<>(List.of(x, y));
Set<BigDecimal> ts = new TreeSet<>(List.of(x, y));
System.out.println(hs.size() + " " + ts.size());
```

출력은 `false 0 621 6202` 와 `2 1` 이다. `equals` 는 `unscaledValue` 와 `scale` 이 모두 같아야 `true` 이고, `compareTo` 는 수치만 비교한다. `hashCode` 도 스케일을 포함해 계산되므로 `HashSet` 은 두 값을 다른 원소로, `TreeSet` 은 같은 원소로 취급한다. `Comparable` 문서가 말하는 "equals 와 일관되지 않은 자연 순서" 의 대표 사례로 `BigDecimal` 이 직접 언급되어 있다.

| 비교 방법 | `2.0` 대 `2.00` | 용도 |
| --- | --- | --- |
| `a.equals(b)` | `false` | 표현까지 동일한지 확인 |
| `a.compareTo(b) == 0` | `true` | 수치 동등 비교 |
| `a.signum() == 0` | 해당 없음 | 0 판정 |
| `a.stripTrailingZeros().equals(b.stripTrailingZeros())` | `true` | 해시 키 정규화 |

0 판정에서 자주 틀린다. `BigDecimal.ZERO.equals(new BigDecimal("0.00"))` 는 `false` 였다. DB 의 `NUMBER(15,2)` 컬럼에서 읽은 0 은 scale 2 로 들어오므로 `ZERO.equals` 로는 걸러지지 않는다. `signum() == 0` 또는 `compareTo(BigDecimal.ZERO) == 0` 을 쓴다.

연산 결과끼리의 비교도 같은 함정이 있다. `new BigDecimal("0.1").add(new BigDecimal("0.2")).equals(new BigDecimal("0.3"))` 은 `true` 지만, 피연산자 하나를 `"0.10"` 으로 바꾸면 합이 `0.30` 이 되어 `false` 다. 테스트 단언에서 `assertEquals` 로 `BigDecimal` 을 비교하면 스케일 차이로 실패한다. AssertJ 의 `isEqualByComparingTo` 가 `compareTo` 기반 비교를 제공한다.

`HashMap` 키로 써야 한다면 넣기 전에 정규화한다. `stripTrailingZeros()` 로 스케일을 최소화하거나 `setScale(n)` 으로 고정 스케일을 강제한다. JPA 엔티티에서 `BigDecimal` 필드를 `equals` 에 포함할 때도 같은 문제가 생긴다. 메모리에서 만든 `10` 과 DB 에서 읽은 `10.00` 이 달라져 변경 감지가 불필요한 UPDATE 를 만들 수 있으므로 엔티티에 값을 넣는 시점에 컬럼 스케일에 맞춰 `setScale` 한다.

## 4. 연산별 결과 스케일

`BigDecimal` 은 불변이다. 모든 연산은 새 객체를 반환한다. 반환값을 버리는 실수는 컴파일러가 잡지 않는다.

```java
BigDecimal sum = BigDecimal.ZERO;
for (int i = 0; i < 10; i++) {
	sum.add(new BigDecimal("0.1"));
}
System.out.println(sum);
```

출력은 `0` 이다. `sum = sum.add(...)` 로 다시 대입해야 한다. 같은 반복을 `double` 로 하면 `0.9999999999999999` 가 나오고 `== 1.0` 은 `false` 였다.

연산마다 결과 스케일(선호 스케일)이 정해져 있다.

| 연산 | 결과 스케일 | 실행 예 | 결과 |
| --- | --- | --- | --- |
| `add`, `subtract` | 두 스케일 중 큰 값 | `1.10 + 2.205` | `3.305` |
| `multiply` | 두 스케일의 합 | `1.10 × 2.205` | `2.42550` |
| `divide(divisor)` | 피제수 스케일 − 제수 스케일 (정확한 몫이 더 필요하면 늘어남) | `10.00 ÷ 4` | `2.50` |
| `divide(divisor)` | 위와 같음 | `10 ÷ 4`, `1.00 ÷ 8` | `2.5`, `0.125` |

곱셈은 스케일이 누적된다. 단가(scale 2) × 수량(scale 3) × 세율(scale 4) 은 scale 9 가 된다. 중간 결과를 반올림하지 않고 끝까지 가져간 뒤 마지막에 한 번 `setScale` 하는 것이 오차를 줄이는 기본 순서다. 중간 단계마다 반올림하면 단계 수만큼 오차가 쌓인다.

## 5. 나눗셈: 무한 소수는 예외다

```java
BigDecimal.ONE.divide(new BigDecimal("3"));
```

`ArithmeticException: Non-terminating decimal expansion; no exact representable decimal result.` 가 발생한다. 인자 하나짜리 `divide` 는 정확한 몫을 요구하고, 1/3 은 유한 소수로 표현되지 않는다. 테스트 데이터가 `10 ÷ 4` 처럼 나누어 떨어지는 값뿐이면 운영에서 처음 터진다. 나눗셈은 항상 스케일과 반올림 모드를 지정한다.

```java
BigDecimal.ONE.divide(new BigDecimal("3"), 4, RoundingMode.HALF_UP);
BigDecimal.ONE.divide(new BigDecimal("3"), MathContext.DECIMAL64);
```

첫 줄은 `0.3333`, 둘째 줄은 `0.3333333333333333` 이다. 두 방식은 기준이 다르다. `scale` 지정은 소수점 이하 자릿수를, `MathContext` 는 전체 유효 자릿수(precision)를 제한한다.

```java
new BigDecimal("123.456").round(new MathContext(4));
new BigDecimal("123.456").setScale(1, RoundingMode.HALF_UP);
new BigDecimal("0.001234").round(new MathContext(2));
new BigDecimal("123456").round(new MathContext(2));
```

결과는 순서대로 `123.5`, `123.5`, `0.0012`, `1.2E+5` 다. 유효 자릿수 2 로 반올림한 123456 은 120000 이 되고 스케일이 음수가 된다. 금액처럼 소수점 이하 자릿수가 고정된 값에는 `setScale` 을, 과학 계산처럼 유효 숫자가 기준인 값에는 `MathContext` 를 쓴다. `setScale` 에 반올림 모드를 주지 않고 자릿수를 줄이면 `new BigDecimal("2.55").setScale(1)` 이 `ArithmeticException: Rounding necessary` 를 던졌다. `RoundingMode.UNNECESSARY` 가 기본이기 때문이다. 자릿수를 넘는 입력을 거부하는 검증 용도로는 이 동작을 그대로 쓸 수 있다.

몫과 나머지는 `divideAndRemainder` 로 한 번에 얻는다. `10 ÷ 3` 은 `[3, 1]` 이고, `new BigDecimal("-7.5").remainder(new BigDecimal("2"))` 는 `-1.5` 였다. 나머지의 부호는 피제수를 따른다.

## 6. RoundingMode 7종

`setScale(0, mode)` 를 여섯 입력에 적용한 결과다.

| 모드 | 2.5 | 3.5 | -2.5 | 2.4 | 2.6 | -2.6 |
| --- | --- | --- | --- | --- | --- | --- |
| `HALF_UP` | 3 | 4 | -3 | 2 | 3 | -3 |
| `HALF_EVEN` | 2 | 4 | -2 | 2 | 3 | -3 |
| `HALF_DOWN` | 2 | 3 | -2 | 2 | 3 | -3 |
| `UP` | 3 | 4 | -3 | 3 | 3 | -3 |
| `DOWN` | 2 | 3 | -2 | 2 | 2 | -2 |
| `CEILING` | 3 | 4 | -2 | 3 | 3 | -2 |
| `FLOOR` | 2 | 3 | -3 | 2 | 2 | -3 |

`UP`·`DOWN` 은 0 에서 멀어지거나 가까워지는 방향이고, `CEILING`·`FLOOR` 는 양의 무한대·음의 무한대 방향이다. 양수에서는 `UP` 과 `CEILING`, `DOWN` 과 `FLOOR` 가 같지만 음수에서 갈린다. 환급·차감처럼 음수 금액이 섞이는 계산에서 "절사" 요건을 `FLOOR` 로 구현하면 -2.5 가 -3 이 되어 절댓값이 커진다. 요건이 "원 미만 버림" 이면 `DOWN` 이 맞는지, 음수에서의 기대 결과가 무엇인지 요구사항에서 확인해야 한다.

`HALF_EVEN`(은행가 반올림)은 중간값을 짝수 쪽으로 보낸다. 2.5 는 2, 3.5 는 4 다. 대량의 값을 반올림해 합산할 때 `HALF_UP` 은 중간값을 항상 위로 올려 합계가 한쪽으로 치우치고, `HALF_EVEN` 은 올림과 내림이 절반씩 나와 치우침이 상쇄된다. `MathContext.DECIMAL64` 등의 기본 모드도 `HALF_EVEN` 이다. Oracle 의 `ROUND(n, d)` 는 `NUMBER` 에 대해 0 에서 먼 쪽으로 반올림하므로(`HALF_UP` 대응) SQL 에서 계산한 값과 Java 에서 계산한 값을 대조하는 로직은 모드를 일치시켜야 한다.

## 7. 금액 배분: 반올림 후 합계가 맞지 않는 문제

```java
new BigDecimal("1000").divide(new BigDecimal("3"), 0, RoundingMode.HALF_UP).multiply(new BigDecimal("3"));
```

결과는 `999` 다. 1000 원을 3 명에게 나누면 333 원씩이고 1 원이 사라진다. 각 몫을 독립적으로 반올림하면 합계가 원금과 달라진다. 배분은 "내림으로 기본 몫을 정하고, 남은 최소 단위를 앞에서부터 하나씩 더하는" 절차로 합계를 보존한다.

```java
static List<BigDecimal> allocate(BigDecimal total, int parts, int scale) {
	BigDecimal unit = BigDecimal.ONE.movePointLeft(scale);
	BigDecimal base = total.divide(BigDecimal.valueOf(parts), scale, RoundingMode.DOWN);
	BigDecimal rest = total.subtract(base.multiply(BigDecimal.valueOf(parts)));
	int extra = rest.divide(unit, 0, RoundingMode.UNNECESSARY).intValueExact();
	List<BigDecimal> result = new ArrayList<>();
	for (int i = 0; i < parts; i++) {
		result.add(i < extra ? base.add(unit) : base);
	}
	return result;
}
```

`allocate(new BigDecimal("1000"), 3, 0)` 은 `[334, 333, 333]`, `allocate(new BigDecimal("100.00"), 3, 2)` 는 `[33.34, 33.33, 33.33]`, `allocate(new BigDecimal("10"), 4, 0)` 은 `[3, 3, 2, 2]` 를 반환했고 세 경우 모두 합계가 원금과 `compareTo` 로 일치했다. 남는 단위를 누구에게 줄지(첫 번째, 마지막, 금액이 큰 순)는 업무 규칙이다. 비율 배분(가중치가 다른 경우)은 같은 원리로 각 몫을 내림한 뒤 소수부가 큰 순서로 잔여 단위를 배정한다(최대 잉여법).

`rest.divide(unit, 0, RoundingMode.UNNECESSARY)` 와 `intValueExact()` 는 가정이 깨지면 예외를 던지도록 한 방어 장치다. `intValue()` 는 조용히 잘린다. `new BigDecimal("123.99").intValue()` 는 `123`, `new BigDecimal("4294967297").intValue()` 는 `1` 이었고, `intValueExact()` 는 `ArithmeticException: Rounding necessary` 를 던졌다. `new BigDecimal("1e400").doubleValue()` 는 `Infinity` 다. 축소 변환에는 `Exact` 계열을 쓴다.

## 8. 경계에서의 처리

| 경계 | 주의점 | 조치 |
| --- | --- | --- |
| JDBC | `getDouble` 로 읽으면 이진 오차 유입 | `getBigDecimal` 사용, 스케일은 컬럼 정의를 따름 |
| JPA | `@Column(precision, scale)` 과 메모리 값의 스케일 불일치 | 대입 시 `setScale` 로 정규화 |
| JSON 직렬화 | `toString()` 기반이면 `1E+2` 출력, JavaScript `number` 는 2^53 초과 정수와 긴 소수를 보존하지 못함 | 문자열로 직렬화하거나 plain 표기 옵션 사용 |
| 비교 | `equals` 는 스케일 포함 | `compareTo`, `signum` |
| 로그·화면 | 지수 표기 | `toPlainString`, `DecimalFormat` |

성능 면에서 `BigDecimal` 은 연산마다 객체를 할당하므로 `long` 정수 연산보다 느리다. 통화의 최소 단위(원, 센트)를 `long` 으로 저장하는 방식은 덧셈·뺄셈 위주의 대량 집계에서 유리하고, 비율 곱셈·나눗셈과 반올림 규칙이 섞이는 계산은 `BigDecimal` 이 규칙을 코드에 명시할 수 있어 검증하기 쉽다. 어느 쪽이든 `double` 을 금액의 저장·전달 타입으로 쓰지 않는 것이 공통 전제다.

## 참고

- Java SE 21 API, java.math.BigDecimal: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html
- Java SE 21 API, java.math.RoundingMode: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/RoundingMode.html
- Java SE 21 API, java.math.MathContext: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/MathContext.html
- Java SE 21 API, java.lang.Comparable (consistent with equals): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Comparable.html
- Joshua Bloch, Effective Java 3rd Edition, Item 60 (Avoid float and double if exact answers are required)
- Oracle Database SQL Language Reference, ROUND (number): https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ROUND-number.html
- AssertJ, AbstractBigDecimalAssert.isEqualByComparingTo: https://assertj.github.io/doc/
- Martin Fowler, Patterns of Enterprise Application Architecture, Money 패턴 (allocate)
