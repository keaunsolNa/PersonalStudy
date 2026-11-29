Notion 원본: https://www.notion.so/4275a06fd6d381238e14caa0a18079b7

# 2의 보수 정수 연산: 오버플로 래핑과 MIN_VALUE 의 비대칭, 축소 변환과 부호 확장, 시프트 거리 마스킹, 음수 나머지와 해시 인덱스, 복합 대입의 암묵적 캐스트, Java·JavaScript·PostgreSQL 비교

> 2026-11-29 신규 주제 · 확장 대상: 면접을 위한 CS 전공지식 노트(자료 표현), JAVA(기본형·연산자), Javascript(Number·비트 연산)

## 학습 목표

- 2의 보수 표현에서 오버플로가 값을 어떻게 바꾸는지 비트 패턴으로 계산한다
- `Integer.MIN_VALUE` 가 부호 반전·절댓값·나눗셈·비교자에서 만드는 예외 상황을 실행 결과로 확인한다
- 축소 변환·부호 확장·시프트 마스킹·복합 대입이 값을 바꾸는 규칙을 구분한다
- 같은 연산을 Java·JavaScript·PostgreSQL 이 처리하는 방식의 차이로 경계 값 버그를 예측한다

## 1. 2의 보수 표현

n비트 2의 보수에서 최상위 비트의 가중치는 음수다. 32비트면 최상위 비트가 -2^31 을, 나머지 비트가 양의 가중치를 가지므로 범위는 -2^31 부터 2^31-1 까지다. 부호 반전은 모든 비트를 뒤집고 1 을 더한다. 아래는 OpenJDK 21.0.13 의 `Integer.toBinaryString` 출력이다.

| 값 | 비트 패턴 |
| --- | --- |
| `5` | `101` |
| `-5` | `11111111111111111111111111111011` |
| `-1` | `11111111111111111111111111111111` |
| `Integer.MIN_VALUE` | `10000000000000000000000000000000` |

`~5 + 1` 은 `-5` 이고 `Integer.toHexString(-5)` 는 `fffffffb` 다. 이 표현의 장점은 덧셈 회로가 부호를 구분하지 않아도 된다는 점이다. 덧셈·뺄셈·곱셈은 2^32 로 나눈 나머지 연산과 같고, 결과가 범위를 넘으면 상위 비트가 버려진다. 이후 실행 결과는 OpenJDK 21.0.13, Node.js 22, PostgreSQL 16.15 에서 확인했다.

## 2. 오버플로는 조용히 감긴다

Java 정수 연산은 오버플로에서 예외를 던지지 않는다.

| 식 | 결과 |
| --- | --- |
| `Integer.MAX_VALUE + 1` | `-2147483648` |
| `Integer.MIN_VALUE - 1` | `2147483647` |
| `Integer.MAX_VALUE * 2` | `-2` |
| `long day = 24 * 60 * 60 * 1000 * 1000` | `500654080` |
| `long day = 24L * 60 * 60 * 1000 * 1000` | `86400000000` |
| `3_000_000 * 1024` | `-1222967296` |
| `(long)(100_000 * 100_000)` | `1410065408` |
| `100_000L * 100_000` | `10000000000` |
| `(2_000_000_000 + 2_000_000_000) / 2` | `-147483648` |
| `long ll = 1 << 40` | `256` |
| `Long.MAX_VALUE + 1` | `-9223372036854775808` |

연산의 타입은 피연산자가 정하고 대입 대상은 관여하지 않는다. `int` 끼리의 곱은 `int` 로 계산되어 이미 감긴 뒤에 `long` 으로 확장된다. 바깥에서 `(long)` 으로 캐스트해도 늦다. 첫 피연산자에 `L` 을 붙여야 전체가 `long` 연산이 된다. 파일 크기(바이트), 밀리초·마이크로초 환산, 건수와 단가의 곱이 이 유형에 해당한다. 컴파일러는 이 중 어느 것에도 에러를 내지 않았다.

오버플로를 예외로 바꾸려면 `Math` 의 `Exact` 메서드를 쓴다.

```java
Math.addExact(Integer.MAX_VALUE, 1);      // ArithmeticException: integer overflow
Math.multiplyExact(1 << 20, 1 << 12);     // ArithmeticException: integer overflow
Math.toIntExact(1L << 31);                // ArithmeticException: integer overflow
Math.negateExact(Integer.MIN_VALUE);      // ArithmeticException: integer overflow
Math.absExact(Integer.MIN_VALUE);
// ArithmeticException: Overflow to represent absolute value of Integer.MIN_VALUE
```

정수 나눗셈만 예외가 있다. `1 / 0` 은 `ArithmeticException: / by zero` 다.

## 3. MIN_VALUE 의 비대칭

음수가 양수보다 하나 더 많아서 `Integer.MIN_VALUE` 에는 짝이 되는 양수가 없다.

| 식 | 결과 |
| --- | --- |
| `-Integer.MIN_VALUE` | `-2147483648` |
| `Math.abs(Integer.MIN_VALUE)` | `-2147483648` |
| `Integer.MIN_VALUE / -1` | `-2147483648` |
| `Integer.MIN_VALUE % -1` | `0` |
| `Math.abs(Long.MIN_VALUE)` | `-9223372036854775808` |

`Math.abs` 의 결과가 음수일 수 있다는 점이 해시 인덱스 계산에서 문제가 된다. `"polygenelubricants".hashCode()` 는 정확히 `Integer.MIN_VALUE` 다.

| 인덱스 계산 (`h` 는 위 해시, 버킷 10개) | 결과 |
| --- | --- |
| `h % 10` | `-8` |
| `Math.abs(h) % 10` | `-8` |
| `Math.floorMod(h, 10)` | `2` |
| `(h & 0x7fffffff) % 10` | `0` |

앞의 두 식으로 배열에 접근하면 `ArrayIndexOutOfBoundsException: Index -8 out of bounds for length 10` 이다. `Math.abs` 로 감싼 코드는 거의 모든 입력에서 동작하다가 특정 키에서만 실패한다. 뒤의 두 식은 항상 0 이상이지만 서로 다른 값을 낸다. 샤드나 파티션 번호를 여러 서비스가 각자 계산한다면 같은 식을 써야 한다. `HashMap` 은 테이블 크기를 2의 거듭제곱으로 두고 `(n - 1) & hash` 로 인덱스를 구해 부호 문제를 피한다.

뺄셈으로 만든 비교자도 같은 이유로 깨진다.

```java
Integer[] xs = { Integer.MIN_VALUE, 1, Integer.MAX_VALUE, -1 };
Arrays.sort(xs, (x, y) -> x - y);    // [-1, 1, 2147483647, -2147483648]
Arrays.sort(xs, Integer::compare);   // [-2147483648, -1, 1, 2147483647]
```

`Integer.MAX_VALUE - (-1)` 이 오버플로로 `-2147483648` 이 되어 큰 값이 작다고 판정된다. 비교자는 `Integer.compare`, `Comparator.comparingInt` 로 작성한다.

## 4. 나눗셈, 나머지, 시프트

정수 나눗셈은 0 방향으로 버리고 산술 시프트는 음의 무한대 방향으로 버린다. 음수에서 두 결과가 다르다.

| 식 | 결과 | 규칙 |
| --- | --- | --- |
| `-7 / 2` | `-3` | 0 방향 절사 |
| `-7 % 2` | `-1` | 나머지의 부호는 피제수를 따름 |
| `Math.floorDiv(-7, 2)` | `-4` | 음의 무한대 방향 |
| `Math.floorMod(-7, 2)` | `1` | 나머지의 부호는 제수를 따름 |
| `-7 >> 1` | `-4` | 산술 시프트, 부호 비트 복제 |
| `-8 >>> 1` | `2147483644` | 논리 시프트, 0 채움 |
| `-1 >>> 28` | `15` | 상위 4비트 추출 |
| `-1 >> 31` | `-1` | 부호만 남김 |

홀수 판정을 `x % 2 == 1` 로 쓰면 음수 홀수를 놓친다. `x % 2 != 0` 또는 `(x & 1) == 1` 로 쓴다. 요일, 시간대, 원형 버퍼처럼 음수가 들어올 수 있는 주기 계산은 `floorMod` 가 맞다.

시프트 거리는 타입 폭으로 마스킹된다. `int` 는 거리의 하위 5비트, `long` 은 하위 6비트만 쓴다.

| 식 | 결과 |
| --- | --- |
| `1 << 31` | `-2147483648` |
| `1 << 32` | `1` |
| `1 << 33` | `2` |
| `1 << -1` | `-2147483648` |
| `1L << 32` | `4294967296` |
| `1L << 64` | `1` |

플래그 비트를 `1 << n` 으로 만드는 코드는 `n` 이 32 이상이 되는 순간 앞쪽 비트와 겹친다. 항목이 31개를 넘을 수 있으면 `1L << n` 과 `long`, 그 이상이면 `BitSet` 이나 `EnumSet` 을 쓴다. 논리 시프트는 합이 오버플로된 경우의 중간값 계산에도 쓰인다. `(2_000_000_000 + 2_000_000_000) >>> 1` 은 `2000000000` 이다. 감긴 합을 부호 없는 값으로 해석하기 때문이다.

## 5. 축소 변환과 부호 확장

정수를 더 좁은 정수 타입으로 캐스트하면 하위 비트만 남는다. 부동소수점을 정수로 캐스트하면 범위 끝 값으로 포화된다. 두 규칙이 다르다.

| 식 | 결과 | 규칙 |
| --- | --- | --- |
| `(byte)200` | `-56` | 하위 8비트 |
| `(short)70000` | `4464` | 하위 16비트 |
| `(int)3_000_000_000L` | `-1294967296` | 하위 32비트 |
| `(int)1_800_000_000_000L` | `408702976` | epoch 밀리초를 `int` 로 받은 경우 |
| `(int)3e10` | `2147483647` | 포화 |
| `(int)-3e10` | `-2147483648` | 포화 |
| `(int)Double.NaN` | `0` | NaN 은 0 |
| `(long)1e30` | `9223372036854775807` | 포화 |
| `(int)-3.99` | `-3` | 0 방향 절사 |
| `(byte)300.7` | `44` | `int` 300 으로 바꾼 뒤 하위 8비트 |

반대 방향인 확장은 부호 비트를 채워 넣는다. 바이트 배열을 다루는 코드에서 자주 문제가 된다.

```java
byte b = (byte)0xF0;            // -16
int widened = b;                // -16, 16진수 fffffff0
int unsigned = b & 0xFF;        // 240
int viaApi = Byte.toUnsignedInt(b); // 240
byte b2 = b; b2 >>>= 4;         // -1
int high = (b & 0xFF) >>> 4;    // 15
```

`b >>>= 4` 가 15 가 아닌 이유는 시프트 전에 `b` 가 `int` 로 부호 확장되고, 시프트 결과가 다시 `byte` 로 잘리기 때문이다. 해시 값을 16진수로 바꾸거나 이진 프로토콜의 길이 필드를 조립할 때는 먼저 `& 0xFF` 로 부호 확장을 지운다. `char` 는 유일한 부호 없는 정수 타입이라 `(int)(char)-1` 은 `65535` 다.

확장이 항상 무손실인 것도 아니다. `long` 에서 `double` 로의 변환은 캐스트 없이 허용되지만 2^53 을 넘는 값은 정밀도를 잃는다. `(long)(double)((1L << 53) + 1)` 은 `9007199254740992` 다.

## 6. 복합 대입의 암묵적 캐스트

`byte`, `short`, `char` 의 산술 결과는 `int` 다. 단순 대입은 컴파일러가 막는다.

| 코드 | `javac` 결과 |
| --- | --- |
| `short s = 1; s = s + 1;` | `possible lossy conversion from int to short` |
| `byte b = 200;` | `possible lossy conversion from int to byte` |
| `int v = 1; byte nb = v;` | `possible lossy conversion from int to byte` |
| `final int k = 10; byte ok = k;` | 통과 (범위 안의 컴파일 타임 상수) |
| `float f = 1.1;` | `possible lossy conversion from double to float` |
| `char ch = 65; ch = ch + 1;` | `possible lossy conversion from int to char` |

복합 대입과 증감 연산자는 이 검사를 거치지 않는다. `a op= b` 는 `a = (T)(a op b)` 로 정의되어 있고 `T` 는 `a` 의 타입이다.

| 코드 | 결과 |
| --- | --- |
| `short sh = 1; sh += 1; sh++;` | `3` |
| `byte bb = 127; bb++;` | `-128` |
| `int i = 0; i += 3.7;` | `3` |
| `int big = 0; big += 3_000_000_000L;` | `-1294967296` |
| `char c = 'a'; c += 1;` | `b` (`c + 1` 은 `int` 98) |

누적 변수의 타입이 좁으면 `+=` 가 경고 없이 값을 자른다. 합계·누계 변수는 더하는 값보다 넓은 타입으로 선언하고, `int` 누적에 `double` 이나 `long` 을 더하는 코드는 리뷰에서 확인한다.

## 7. 부호 없는 해석과 다른 언어

Java 에는 부호 없는 정수 타입이 없고 같은 비트를 부호 없이 해석하는 메서드가 있다.

| 식 | 결과 |
| --- | --- |
| `Integer.toUnsignedString(-1)` | `4294967295` |
| `Integer.toUnsignedLong(-1)` | `4294967295` |
| `Integer.compareUnsigned(-1, 1)` | `1` |
| `Integer.divideUnsigned(-1, 2)` | `2147483647` |
| `Integer.parseUnsignedInt("4294967295")` | `-1` |
| `Integer.parseInt("2147483648")` | `NumberFormatException` |

덧셈·뺄셈·곱셈은 부호 해석과 무관하게 같은 비트를 내므로 전용 메서드가 없다. 나눗셈, 비교, 문자열 변환만 구분한다.

같은 연산을 세 환경에서 실행한 결과다.

| 연산 | Java `int` | JavaScript | PostgreSQL `integer` |
| --- | --- | --- | --- |
| `2147483647 + 1` | `-2147483648` | `2147483648` | `ERROR: integer out of range` |
| `-7 / 2` | `-3` | `-3.5` | `-3` |
| `-7 % 2` | `-1` | `-1` | `-1` |
| `1 << 31` | `-2147483648` | `-2147483648` | `-2147483648` |
| `1 << 32` | `1` | `1` | `1` |
| 최솟값 `/ -1`, `abs(최솟값)` | `-2147483648` | 해당 없음 | `ERROR: integer out of range` |
| 문자열 `2147483648` 변환 | `NumberFormatException` | `2147483648` | `ERROR: value "2147483648" is out of range for type integer` |

PostgreSQL 은 `bigint` 와 `smallint` 도 범위를 넘으면 에러다(`bigint out of range`, `smallint out of range`). SQLite 는 `9223372036854775807 + 1` 을 에러 없이 실수 `9.223372036854776e+18` 로 바꿨다. DB 는 에러를 내고 Java 는 감기므로, 계산을 애플리케이션으로 옮기면 DB 에서는 실패하던 경계 값이 틀린 값으로 저장된다.

JavaScript 의 숫자는 64비트 부동소수점이고 비트 연산자만 피연산자를 32비트 정수로 바꾼다.

| 식 (Node.js 22) | 결과 |
| --- | --- |
| `2 ** 31 \| 0` | `-2147483648` |
| `5000000000 \| 0` | `705032704` |
| `-1 >>> 0` | `4294967295` |
| `Math.imul(65536, 65536)` | `0` |
| `2 ** 53 + 1` | `9007199254740992` |
| `JSON.parse("9007199254740993")` | `9007199254740992` |
| `BigInt.asIntN(32, 2n ** 31n)` | `-2147483648n` |

마지막에서 두 번째 줄이 백엔드와 프런트 사이에서 자주 나타난다. Java `long` 식별자를 JSON 숫자로 내려보내면 2^53 을 넘는 값은 브라우저에서 끝자리가 바뀐다. 그런 필드는 문자열로 직렬화한다(Jackson 의 `ToStringSerializer`).

## 8. 점검표

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| 큰 수의 곱이 음수나 엉뚱한 값 | `int` 로 계산된 뒤 `long` 에 대입 | 첫 피연산자에 `L`, `Math.multiplyExact` |
| 음수 배열 인덱스 | `hashCode() % n`, `Math.abs(MIN_VALUE)` | `Math.floorMod` |
| 정렬 결과가 뒤섞임 | 뺄셈 비교자의 오버플로 | `Integer.compare`, `Comparator.comparingInt` |
| 바이트 값이 음수로 나옴 | 확장 시 부호 확장 | `b & 0xFF`, `Byte.toUnsignedInt` |
| 32번째 이후 플래그가 겹침 | 시프트 거리 마스킹 | `1L << n`, `BitSet` |
| 누계가 잘리거나 소수점이 사라짐 | 복합 대입의 암묵적 캐스트 | 누적 변수를 넓은 타입으로 선언 |
| 음수 홀수 판정 누락, 주기 계산 음수 | `%` 는 피제수 부호를 따름 | `!= 0` 비교, `Math.floorMod` |
| 화면에서 ID 끝자리가 바뀜 | JSON 숫자가 2^53 초과 | 문자열로 직렬화 |

## 참고

- JLS 21, 4.2.2 Integer Operations: https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html
- JLS 21, 5.1.2 Widening Primitive Conversion / 5.1.3 Narrowing Primitive Conversion: https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html
- JLS 21, 15.17 Multiplicative Operators / 15.19 Shift Operators / 15.26.2 Compound Assignment Operators: https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html
- Java SE 21 API, java.lang.Math: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Math.html
- Java SE 21 API, java.lang.Integer: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Integer.html
- ECMAScript Language Specification, ToInt32: https://tc39.es/ecma262/#sec-toint32
- MDN, Number.MAX_SAFE_INTEGER: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER
- PostgreSQL 16 Documentation, 8.1 Numeric Types: https://www.postgresql.org/docs/16/datatype-numeric.html
- Joshua Bloch, Effective Java 3판, 아이템 14
