Notion 원본: https://www.notion.so/4415a06fd6d38164b78fd2273d54a92e

# SQL 숫자 타입 의미론: 정수 나눗셈, NUMERIC 정밀도와 스케일, 반올림 규칙 차이, 집계 결과 타입 승격, 부동소수점 비교, 암시적 형변환이 인덱스를 무력화하는 조건

> 2026-12-25 신규 주제 · 확장 대상: Oracle(NUMBER), SQLD(형 변환·집계 함수), 자료형 일반

## 학습 목표

- 피연산자 타입이 나눗셈과 중간 계산 결과를 바꾸는 과정을 PostgreSQL 실행 결과로 재현한다.
- `NUMERIC(p, s)` 의 저장 규칙과 `ROUND` 의 타입별 반올림 차이를 구분한다.
- `SUM`, `AVG` 의 결과 타입 승격과 비율·배분 계산의 오차 처리 방법을 쿼리로 작성한다.
- 문자·숫자 비교에서 어느 쪽이 변환되는지 DBMS 별로 대조하고 인덱스 사용 여부를 실행 계획으로 확인한다.

이 문서의 출력은 PostgreSQL 16.16 에서 실행한 값이다. Oracle·MySQL 동작은 실행하지 않았고 공식 문서 기준으로 적었다.

## 1. 정수끼리 나누면 정수다

PostgreSQL 에서 `/` 의 결과 타입은 피연산자 타입이 정한다.

```sql
SELECT 7/2 AS a, -7/2 AS b, 7/2.0 AS c, -7%3 AS d, floor(-7/2.0) AS e;
--  3 | -3 | 3.5000000000000000 | -1 | -4
```

정수 나눗셈은 0 방향으로 버린다. 음수에서 `floor` 와 결과가 갈라지고(`-3` 과 `-4`), 나머지의 부호는 피제수를 따른다.

버림은 식의 중간에서 일어나므로 곱하는 순서가 결과를 바꾼다.

```sql
SELECT 1/3*100, 100*1/3, 100.0*1/3, round(100.0*1/3, 2);
--  0 | 33 | 33.3333333333333333 | 33.33
```

비율 계산에서 이 실수가 가장 많다. 행이 셋이고 둘이 정상일 때 `count(*) FILTER (WHERE ok) / count(*)` 는 `0` 이고, `round(100.0 * count(*) FILTER (WHERE ok) / count(*), 1)` 은 `66.7` 이다. `count` 가 `bigint` 를 돌려주므로 둘 다 정수라는 사실이 눈에 띄지 않는다. 식의 맨 앞에 `100.0` 을 곱하면 이후 연산이 모두 `numeric` 으로 진행된다.

DBMS 를 옮기면 같은 식이 다른 값을 낸다.

| 식 | PostgreSQL | Oracle | MySQL |
|---|---|---|---|
| `7/2` | `3` | `3.5` | `3.5000` |
| 정수 몫 | `7/2` 또는 `div(7,2)` | `TRUNC(7/2)` | `7 DIV 2` |
| 0 으로 나누기 | 오류 | 오류(ORA-01476) | `SELECT` 에서 `NULL` 과 경고 |

Oracle 에는 정수 전용 산술이 없고 모든 정수가 `NUMBER` 다. MySQL 의 `/` 는 정확한 값끼리 나눌 때 첫 피연산자의 스케일에 `div_precision_increment`(기본 4)를 더한 자릿수로 답한다. Oracle 에서 PostgreSQL 로 이관할 때 `/` 를 쓰는 식은 전부 점검 대상이다. 오류 없이 값만 작아진다.

## 2. 상수의 타입과 오버플로

숫자 상수는 크기와 모양으로 타입이 정해진다. `pg_typeof` 로 보면 `1` 은 `integer`, `3000000000` 은 `bigint`, `9223372036854775808` 은 `numeric`, `1.0` 과 `1e3` 은 `numeric` 이다. `1e3` 이 부동소수점이 아니라는 점이 일반 프로그래밍 언어와 다르다.

연산 결과는 피연산자 타입 안에 머문다. 결과가 넘치면 더 큰 타입으로 바뀌지 않고 오류가 난다.

```sql
SELECT 2147483647 + 1;            -- ERROR: integer out of range
SELECT 100000 * 100000;           -- ERROR: integer out of range
SELECT 100000 * 100000::bigint;   -- 10000000000
```

초 단위 값에 `1000 * 60 * 60 * 24 * 30` 같은 상수를 곱하는 코드가 여기 걸린다. 한쪽 피연산자만 `bigint` 로 바꾸면 전체가 `bigint` 로 계산된다. Java 의 `int` 곱셈과 달리 조용히 음수로 돌지 않으므로 발견은 빠르다.

## 3. NUMERIC(p, s) 는 저장할 때 반올림한다

`p` 는 전체 유효 자릿수, `s` 는 소수 자릿수다. 정수부에 쓸 수 있는 자리는 `p - s` 개다. 소수부가 넘치면 반올림하고, 정수부가 넘치면 거부한다.

```sql
CREATE TEMP TABLE t (n numeric(10,2));
INSERT INTO t VALUES (1.005), (1.004), (-1.005), (99999999.994) RETURNING n;
-- 1.01 | 1.00 | -1.01 | 99999999.99
INSERT INTO t VALUES (99999999.995);   -- ERROR: numeric field overflow
INSERT INTO t VALUES (123456789);      -- ERROR: numeric field overflow
```

`99999999.995` 는 정수부가 8자리라 맞아 보이지만 반올림하면 `100000000.00` 이 되어 넘친다. 소수 자릿수 초과가 경고 없이 반올림된다는 점은 Oracle 의 `NUMBER(p,s)` 도 같다. 정수부 초과는 ORA-01438 이다. 이율이나 환율처럼 자릿수가 의미를 갖는 값은 입력 단계에서 스케일을 검증해야 한다.

스케일은 음수도 되고 정밀도보다 클 수도 있다. `12345.678::numeric(5,-2)` 는 `12300`, `0.00123::numeric(3,5)` 는 `0.00123` 이다. PostgreSQL 은 15 버전부터 이를 허용하고 Oracle 은 이전부터 지원했다.

스케일을 생략한 `NUMERIC` 의 뜻이 DBMS 마다 다르다. PostgreSQL 에서는 제한 없는 자릿수이고, Oracle 의 `NUMBER` 도 유효 자릿수 안에서 소수를 그대로 저장한다. MySQL 의 `DECIMAL` 은 `DECIMAL(10,0)` 이라 소수부가 사라진다.

나눗셈 결과의 스케일은 정해진 식으로 계산된다. `1.0/3` 은 소수 20자리, `10000000000.0/3` 은 8자리다. 유효 숫자를 일정 수준 이상 확보하는 방식이라 몫이 크면 소수 자릿수가 줄어든다. 잘린 몫을 다시 곱하면 원래 값이 나오지 않는다. `(1::numeric/3)*3 = 1` 은 거짓이고 `1*3/3::numeric` 은 정확히 1 이다. 곱셈을 먼저, 나눗셈을 마지막에 둔다.

## 4. ROUND 는 타입에 따라 규칙이 다르다

```sql
SELECT round(2.5), round(2.5::float8), round(3.5::float8), round(-2.5);
--  3 | 2 | 4 | -3
SELECT 2.5::int, 2.5::float8::int;
--  3 | 2
```

`numeric` 은 5를 0에서 먼 쪽으로 올리고, `double precision` 은 짝수 쪽으로 붙인다. 정수 캐스트도 원본 타입의 규칙을 따른다. 같은 금액을 한 배치는 `numeric` 으로, 다른 배치는 `float8` 로 계산하면 `.5` 경계에서 1원씩 어긋난다. Oracle 도 `NUMBER` 는 0에서 먼 쪽, `BINARY_DOUBLE` 은 짝수 쪽 반올림으로 문서화되어 있다.

자릿수를 주는 `round(x, 2)` 는 `numeric` 전용이다. `round(2.675::float8, 2)` 는 `function round(double precision, integer) does not exist` 로 실패한다. `float8` 을 `numeric` 으로 바꿔 넘기면 `2.68` 이 나오는데, 캐스트가 유효 숫자 15자리로 먼저 다듬기 때문이다. Java 의 `new BigDecimal(2.675)` 는 이진 값을 그대로 펼쳐 `2.67` 로 내려가므로 DB 와 애플리케이션이 다른 답을 낼 수 있다.

## 5. 집계는 결과 타입을 승격한다

| 입력 | `SUM` | `AVG` |
|---|---|---|
| `smallint`, `integer` | `bigint` | `numeric` |
| `bigint` | `numeric` | `numeric` |
| `numeric` | `numeric` | `numeric` |
| `real` | `real` | `double precision` |
| `double precision` | `double precision` | `double precision` |

단일 행에서는 넘치던 값이 합계에서는 넘치지 않는다. `bigint` 최댓값과 1의 `SUM` 은 `9223372036854775808` 로 정상 계산된다. 대신 애플리케이션 매핑이 바뀐다. `bigint` 컬럼의 `SUM` 을 `Long` 으로 받는 코드는 결과가 `numeric` 이라 `BigDecimal` 로 읽어야 하고, 억지로 `Long` 으로 받으면 범위를 넘는 순간 실패한다.

500만 행을 병렬 없이 합산한 두 번째 실행 시간은 `bigint` 228ms, `float8` 276ms, `numeric` 375ms 였다. 단일 측정이라 순서만 참고한다. 저장 크기는 `bigint` 가 8바이트 고정, `numeric` 은 값에 따라 변한다. `pg_column_size` 로 `1` 은 8, `123456789.12` 는 14, 유효 숫자 24자리 값은 18바이트였다. 금액은 `numeric` 의 비용을 낼 가치가 있고, 식별자나 건수는 `bigint` 가 낫다.

## 6. 부동소수점 비교

```sql
SELECT 0.1 + 0.2 = 0.3;                              -- true  (numeric)
SELECT 0.1::float8 + 0.2::float8 = 0.3::float8;      -- false
SELECT 0.1::real = 0.1::float8;                      -- false
SELECT 9007199254740993::float8;                     -- 9.007199254740992e+15
```

0.1 을 열 번 더한 `float8` 합계는 `0.9999999999999999` 라 `= 1` 비교가 거짓이고, `numeric` 으로 바꿔 더하면 참이다. `real` 과 `double precision` 의 비교는 짧은 쪽을 넓혀서 하므로 같은 0.1 이 다르다고 나온다. 금액, 근무 시간, 비율처럼 십진수로 입력받는 값에는 `numeric` 을 쓰고, 센서값이나 통계 가중치처럼 근삿값이 본질인 데이터에만 `float8` 을 쓴다.

PostgreSQL 은 `NaN` 을 자기 자신과 같고 모든 수보다 크다고 정의한다. IEEE 754 와 다른 규칙이며 정렬과 인덱스를 위해 전순서가 필요하기 때문이다. `ORDER BY x DESC` 의 맨 위에 `NaN` 이 올라오는 이유다.

## 7. 반올림한 몫을 합치면 총액이 어긋난다

100.00 을 셋으로 나눠 각각 반올림하면 `33.33 * 3 = 99.99` 로 0.01 이 남는다. 최대 잔여법은 먼저 버림으로 나누고, 남은 단위를 소수부가 큰 순서대로 하나씩 배분한다.

```sql
WITH v(id, amt) AS (VALUES (1, 1), (2, 1), (3, 1)),
x AS (
  SELECT id,
         trunc(100.00 * amt / sum(amt) OVER ()) AS base,
         100.00 * amt / sum(amt) OVER ()
           - trunc(100.00 * amt / sum(amt) OVER ()) AS frac
  FROM v
)
SELECT id,
       base + CASE WHEN row_number() OVER (ORDER BY frac DESC, id)
                        <= 100 - sum(base) OVER () THEN 1 ELSE 0 END AS alloc
FROM x ORDER BY id;
-- 34 | 33 | 33
```

합계가 항상 100 이 되고, `ORDER BY frac DESC, id` 에 유일 키를 넣어 재실행해도 같은 행이 단수를 받는다. 마지막 행에 차액을 몰아주는 방식은 구현이 짧지만 행이 많으면 한 행에 여러 단위가 쏠린다. 급여나 비용 배부에서는 단수 처리 규칙을 업무 규정으로 먼저 확정하고 쿼리에 옮긴다.

## 8. 암시적 형변환과 인덱스

문자 컬럼을 숫자와 비교하면 어느 한쪽을 변환해야 한다. 여기서 DBMS 가 갈린다.

```sql
-- emp_no varchar(10) PRIMARY KEY, 값은 '000123' 형식
SELECT * FROM e WHERE emp_no = 123;
-- PostgreSQL: ERROR: operator does not exist: character varying = integer
```

PostgreSQL 은 거부한다. Oracle 은 문자와 숫자를 비교할 때 문자 쪽을 숫자로 바꾼다. 조건이 `TO_NUMBER(emp_no) = 123` 으로 실행되므로 `emp_no` 인덱스를 쓰지 못하고, 숫자가 아닌 값이 한 행이라도 있으면 ORA-01722 가 난다. MySQL 도 문자열 컬럼을 숫자와 비교하면 인덱스로 찾을 수 없다고 문서에 명시되어 있고, 양쪽을 부동소수점으로 바꿔 비교하므로 `'123abc'` 도 123 과 같다고 판정한다.

반대로 숫자 컬럼을 문자 상수와 비교하는 `emp_id = '123'` 은 상수만 한 번 변환되어 인덱스를 쓴다. 변환되는 쪽이 컬럼인지 상수인지가 전부다.

PostgreSQL 도 숫자 타입끼리는 암시적으로 변환하므로 같은 문제가 생긴다.

```sql
-- id bigint PRIMARY KEY, 10만 행
EXPLAIN (COSTS OFF) SELECT * FROM ii WHERE id = 5;      -- Index Scan
EXPLAIN (COSTS OFF) SELECT * FROM ii WHERE id = 5.0;    -- Seq Scan, Filter: ((id)::numeric = 5.0)
```

정수 타입끼리(`int` 컬럼과 `bigint` 상수)는 교차 타입 연산자가 인덱스 연산자 패밀리에 등록되어 있어 문제없다. `bigint` 와 `numeric` 사이에는 없어서 컬럼이 `numeric` 으로 변환된다. 애플리케이션에서는 바인드 타입으로 나타난다. `numeric` 매개변수로 준비한 문장은 한 행을 찾으려고 99,999행을 걸러냈고, `bigint` 매개변수로는 `Index Only Scan` 이었다. 식별자를 `BigDecimal` 로 바인딩하는 매퍼가 있다면 `Long` 으로 바꾼다.

문자열 비교 의미론도 조심한다. `'10' < '9'` 는 참이고 `10 < 9` 는 거짓이다. 숫자를 문자 컬럼에 저장하면 정렬과 범위 조건이 모두 틀어진다. 사번처럼 앞자리 0이 의미를 갖는 코드는 문자로 저장하고 항상 문자로 비교하며, 계산하는 값은 숫자로 저장한다.

## 9. 진단 요약

| 증상 | 원인 | 해결 |
|---|---|---|
| 비율이 0 또는 정수로 나옴 | 정수 나눗셈 | 앞에 `100.0 *` 를 곱함 |
| Oracle 이관 후 값이 작아짐 | `/` 의 의미 차이 | 피연산자를 `numeric` 으로 캐스트 |
| `integer out of range` | 중간 결과 오버플로 | 한쪽을 `bigint` 로 캐스트 |
| 배치별 1원 차이 | `numeric` 과 `float8` 의 반올림 규칙 차이 | 금액은 끝까지 `numeric` |
| `round(double precision, integer)` 없음 | 자릿수 반올림은 `numeric` 전용 | `::numeric` 캐스트 |
| 배분 합계가 총액과 다름 | 개별 반올림 | 버림 후 최대 잔여법 |
| PK 조회가 풀 스캔 | 컬럼 쪽 형변환 | 바인드 타입을 컬럼에 맞춤 |
| ORA-01722 | 문자 컬럼의 암시적 `TO_NUMBER` | 상수를 문자로 표기 |
| `ORDER BY` 가 1, 10, 2 순 | 숫자를 문자로 저장 | 숫자 타입으로 변경 |

## 참고

- PostgreSQL 16 Documentation, 8.1 Numeric Types: https://www.postgresql.org/docs/16/datatype-numeric.html
- PostgreSQL 16 Documentation, 9.3 Mathematical Functions and Operators: https://www.postgresql.org/docs/16/functions-math.html
- PostgreSQL 16 Documentation, 9.21 Aggregate Functions: https://www.postgresql.org/docs/16/functions-aggregate.html
- Oracle Database 19c SQL Language Reference, Data Type Comparison Rules: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Data-Type-Comparison-Rules.html
- MySQL 8.4 Reference Manual, 14.3 Type Conversion in Expression Evaluation: https://dev.mysql.com/doc/refman/8.4/en/type-conversion.html
- MySQL 8.4 Reference Manual, 14.6.1 Arithmetic Operators: https://dev.mysql.com/doc/refman/8.4/en/arithmetic-functions.html
