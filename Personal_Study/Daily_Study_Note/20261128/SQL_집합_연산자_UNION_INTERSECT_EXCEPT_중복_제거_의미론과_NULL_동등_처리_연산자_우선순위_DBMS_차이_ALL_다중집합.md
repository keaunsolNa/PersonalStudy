Notion 원본: https://www.notion.so/4275a06fd6d381e6bcffec0043fc6dcc

# SQL 집합 연산자: UNION·INTERSECT·EXCEPT(MINUS) 의 중복 제거 의미론, NULL 을 같은 값으로 보는 규칙, ALL 의 다중집합 계산, 연산자 우선순위의 DBMS 차이, ORDER BY 위치와 테이블 비교 쿼리

> 2026-11-28 신규 주제 · 확장 대상: SQLD(집합 연산자), Oracle(MINUS), 최적화_기본(정렬·해시 비용)

## 학습 목표

- 중복과 NULL 이 섞인 두 테이블에 UNION·INTERSECT·EXCEPT 를 적용한 결과를 조인·IN·NOT IN 결과와 비교한다
- ALL 이 붙은 연산의 행 수를 값별 출현 횟수로 계산하고, ALL 을 지원하지 않는 DBMS 에서 ROW_NUMBER 로 대체한다
- UNION 과 INTERSECT 를 한 문장에 섞었을 때 DBMS 에 따라 결과가 달라지는 쿼리를 재현하고 괄호·인라인 뷰로 고정한다
- EXCEPT 두 번으로 두 테이블의 차이 행을 양방향으로 추출하는 검증 쿼리를 작성한다

## 1. 실험 데이터와 실행 환경

본문의 쿼리 결과는 SQLite 3.53.1 에서 실행해 얻었다. Oracle·PostgreSQL·MySQL 에 대한 서술은 각 공식 문서 기준이며 이 문서에서 직접 실행하지는 않았다. 해당 부분은 "문서 기준" 으로 표시한다.

```sql
CREATE TABLE a(v); CREATE TABLE b(v); CREATE TABLE d(v);
INSERT INTO a VALUES (1),(1),(1),(2),(NULL),(NULL);
INSERT INTO b VALUES (1),(1),(3),(NULL);
INSERT INTO d VALUES (2),(3);
```

`a` 는 1 이 세 번, NULL 이 두 번 들어 있고 `b` 는 1 이 두 번, NULL 이 한 번이다. 중복과 NULL 을 일부러 넣은 것은 집합 연산자가 이 두 가지를 조인과 다르게 다루기 때문이다.

## 2. 기본 동작: 결과는 중복 없는 집합이다

| 쿼리 | 결과 |
| --- | --- |
| `SELECT v FROM a UNION SELECT v FROM b` | NULL, 1, 2, 3 |
| `SELECT v FROM a UNION ALL SELECT v FROM b` | 10 행 |
| `SELECT v FROM a INTERSECT SELECT v FROM b` | NULL, 1 |
| `SELECT v FROM a EXCEPT SELECT v FROM b` | 2 |
| `SELECT v FROM b EXCEPT SELECT v FROM a` | 3 |

ALL 이 없는 세 연산자는 결과에서 중복을 제거한다. `a` 에 1 이 세 번 있어도 UNION 결과에는 한 번만 나온다. 입력이 한쪽뿐이어도 마찬가지여서 `SELECT v FROM a EXCEPT SELECT v FROM d` 는 `a` 의 중복까지 정리된 NULL, 1 을 반환했다. EXCEPT 는 교환법칙이 성립하지 않는다. 좌우를 바꾸면 2 대신 3 이 나온다.

UNION 과 UNION ALL 의 비용 차이는 실행 계획에 드러난다. SQLite 의 `EXPLAIN QUERY PLAN` 은 UNION 에 대해 양쪽 입력 각각에 `USE TEMP B-TREE FOR ORDER BY` 를 거친 뒤 `MERGE (UNION)` 을 수행했고, UNION ALL 은 `SCAN a`, `SCAN b` 를 이어 붙이는 `COMPOUND QUERY` 뿐이었다. 중복 제거에는 정렬이나 해시가 필요하다. Oracle 실행 계획에서는 `SORT UNIQUE` 또는 `HASH UNIQUE` 단계로 나타난다(문서 기준). 두 입력이 서로 겹칠 수 없다는 것을 알고 있다면(구분 컬럼의 값이 다르거나 기간이 겹치지 않는 경우) UNION ALL 을 쓰는 것이 불필요한 정렬을 없앤다. 반대로 겹칠 수 있는데 UNION ALL 을 쓰면 행이 중복되고, 그 위에 집계를 얹으면 합계가 부풀려진다. 선택 기준은 성능이 아니라 "중복이 가능한가, 가능하다면 제거해야 하는가" 다.

여러 연산자를 이어 쓸 때는 순서가 결과를 바꾼다.

```sql
SELECT v FROM a UNION ALL SELECT v FROM b UNION SELECT v FROM d;
SELECT v FROM a UNION SELECT v FROM b UNION ALL SELECT v FROM d;
```

첫 문장은 NULL, 1, 2, 3 의 4 행, 둘째 문장은 NULL, 1, 2, 3, 2, 3 의 6 행을 반환했다. 뒤에 오는 UNION 은 앞에서 UNION ALL 로 쌓인 중복까지 한꺼번에 제거하고, 뒤에 오는 UNION ALL 은 앞 단계 결과에 행을 그대로 덧붙인다.

## 3. NULL 은 같은 값으로 취급된다

WHERE 절과 조인 조건에서 `NULL = NULL` 은 UNKNOWN 이라 행이 선택되지 않는다. 집합 연산자는 다른 규칙을 쓴다. 중복 판정에서 NULL 끼리는 같은 것으로 본다. 표준이 말하는 "not distinct" 관계이며 DISTINCT 와 GROUP BY 가 쓰는 것과 같은 규칙이다.

| 쿼리 | 결과 |
| --- | --- |
| `SELECT v FROM a INTERSECT SELECT v FROM b` | NULL, 1 |
| `SELECT COUNT(*) FROM a JOIN b ON a.v = b.v` | 6 |
| `SELECT COUNT(*) FROM a WHERE v IN (SELECT v FROM b)` | 3 |
| `SELECT DISTINCT v FROM a WHERE EXISTS (SELECT 1 FROM b WHERE b.v = a.v)` | 1 |
| `SELECT COUNT(*) FROM a WHERE v NOT IN (SELECT v FROM b)` | 0 |
| `SELECT v FROM a WHERE NOT EXISTS (SELECT 1 FROM b WHERE b.v = a.v)` | 2, NULL, NULL |
| `SELECT v FROM a EXCEPT SELECT v FROM b` | 2 |

INTERSECT 는 NULL 을 교집합에 포함한다. 조인은 1 끼리의 조합 3×2 = 6 행만 만들고 NULL 은 매칭하지 않는다. IN 과 EXISTS 도 NULL 행을 건지지 못한다. 차집합 쪽은 차이가 더 크다. `NOT IN` 은 서브쿼리에 NULL 이 하나라도 있으면 0 행이고, `NOT EXISTS` 는 `a` 의 NULL 행을 "매칭 없음" 으로 보아 결과에 남긴다. EXCEPT 는 NULL 을 `b` 의 NULL 과 같은 것으로 보고 제거한다. 세 구문의 결과가 모두 다르다.

"두 테이블에 공통으로 있는 값" 이나 "한쪽에만 있는 값" 을 구할 때 NULL 이 가능한 컬럼이면 조인·IN 으로 옮긴 쿼리는 집합 연산자와 동치가 아니다. 동치로 만들려면 NULL 안전 비교가 필요하다. SQLite 에서 조건을 `b.v IS a.v` 로 바꾸자 EXISTS 결과가 1, NULL 로 INTERSECT 와 일치했다. 표준 구문은 `IS NOT DISTINCT FROM` 이고 PostgreSQL 이 지원하며, MySQL 은 `<=>` 연산자를 쓴다(문서 기준). Oracle 19c 에는 이 연산자가 없어 `(a.v = b.v OR (a.v IS NULL AND b.v IS NULL))` 로 풀어 쓰거나 `DECODE(a.v, b.v, 1, 0) = 1` 을 쓴다. DECODE 는 NULL 끼리를 같은 값으로 비교한다(문서 기준).

## 4. ALL 은 다중집합 연산이다

UNION ALL 은 단순 연결이지만, INTERSECT ALL 과 EXCEPT ALL 은 값별 출현 횟수를 계산한다. 값 x 가 왼쪽에 m 번, 오른쪽에 n 번 있을 때 결과에 나타나는 횟수는 다음과 같다.

| 연산 | x 의 출현 횟수 | a, b 에 적용 (1: 3회·2회, 2: 1회·0회, NULL: 2회·1회) |
| --- | --- | --- |
| `UNION ALL` | m + n | 10 행 |
| `INTERSECT ALL` | min(m, n) | 1, 1, NULL |
| `EXCEPT ALL` | max(m − n, 0) | 1, 2, NULL |
| `INTERSECT` | 양쪽에 있으면 1 | 1, NULL |
| `EXCEPT` | 오른쪽에 없으면 1 | 2 |

`EXCEPT ALL` 과 `EXCEPT` 의 차이가 실무에서 의미가 있다. 재고나 건수처럼 같은 행이 여러 번 존재하는 것이 정상인 데이터에서 "a 에 3 건, b 에 2 건" 의 차이 1 건은 EXCEPT 로는 보이지 않는다.

SQLite 는 `INTERSECT ALL` 에 `near "all": syntax error` 를 반환했다. PostgreSQL 은 두 구문을 지원하고, MySQL 은 8.0.31 에서 INTERSECT·EXCEPT 와 함께 ALL 변형을 추가했으며, Oracle 은 21c 에서 `EXCEPT` 키워드와 `MINUS ALL`·`INTERSECT ALL` 을 추가했다(문서 기준). Oracle 19c 이하와 SQLite 에서는 ROW_NUMBER 로 같은 값에 순번을 붙여 순번까지 포함한 집합 연산으로 대체한다.

```sql
SELECT v, rn FROM (SELECT v, ROW_NUMBER() OVER (PARTITION BY v ORDER BY v) rn FROM a)
EXCEPT
SELECT v, rn FROM (SELECT v, ROW_NUMBER() OVER (PARTITION BY v ORDER BY v) rn FROM b);
```

결과는 (NULL, 2), (1, 3), (2, 1) 의 3 행이다. `a` 의 1 세 건 중 순번 1, 2 는 `b` 의 순번 1, 2 와 상쇄되고 순번 3 만 남는다. 표의 `EXCEPT ALL` 계산과 일치한다. EXCEPT 를 INTERSECT 로 바꾸면 (NULL, 1), (1, 1), (1, 2) 가 나와 `INTERSECT ALL` 계산과 일치했다. PARTITION BY 도 NULL 을 한 그룹으로 묶으므로 NULL 처리까지 맞는다.

## 5. 연산자 우선순위는 DBMS 마다 다르다

```sql
SELECT v FROM a UNION SELECT v FROM b INTERSECT SELECT v FROM d ORDER BY v;
```

SQLite 는 2, 3 을 반환했다. 왼쪽부터 차례로 평가해 (a ∪ b) ∩ d 를 계산한 결과다. INTERSECT 부분을 인라인 뷰로 먼저 묶으면 결과가 달라진다.

```sql
SELECT v FROM a UNION SELECT v FROM (SELECT v FROM b INTERSECT SELECT v FROM d) ORDER BY v;
```

이 문장은 NULL, 1, 2, 3 을 반환했다. a ∪ (b ∩ d) 다. 표준 SQL 은 INTERSECT 가 UNION·EXCEPT 보다 먼저 결합한다고 정하므로, 표준을 따르는 DBMS 에서는 괄호 없는 첫 문장이 둘째 문장과 같은 결과를 낸다.

| DBMS | INTERSECT 우선순위 | 근거 |
| --- | --- | --- |
| SQLite 3.53.1 | 동일, 왼쪽부터 | 위 실행 결과 |
| Oracle 19c | 동일, 왼쪽부터 | 문서 기준. SQL Language Reference 는 향후 표준에 맞춰 변경될 수 있으므로 괄호를 쓰라고 권고 |
| PostgreSQL | INTERSECT 가 먼저 | 문서 기준 |
| MySQL 8.0.31 이상 | INTERSECT 가 먼저 | 문서 기준 |
| Tibero 7 | 미확인 | 해당 버전 문서로 확인 필요 |

같은 SQL 문자열이 DBMS 에 따라 다른 결과를 낸다. 에러가 나지 않고 결과만 달라지므로 이관 검증에서 놓치기 쉽다. 서로 다른 집합 연산자를 한 문장에 섞을 때는 항상 괄호로 순서를 고정한다. SQLite 는 복합 SELECT 의 구성원을 괄호로 감싸는 구문(`(SELECT ...) UNION (SELECT ...)`)을 `near "(": syntax error` 로 거부했으므로 인라인 뷰로 묶어야 한다.

## 6. 컬럼 수·타입·이름·ORDER BY

컬럼 수가 다르면 에러다. SQLite 는 `SELECTs to the left and right of UNION do not have the same number of result columns` 를 반환했다. 컬럼은 이름이 아니라 위치로 대응된다. 컬럼 순서를 바꿔 쓴 두 SELECT 는 타입이 호환되면 에러 없이 엉뚱한 값끼리 합쳐진다. `SELECT *` 끼리의 UNION 이 위험한 이유다. 컬럼이 추가되거나 순서가 다른 테이블 사이에서는 컬럼 목록을 명시한다.

결과 컬럼 이름은 첫 번째 SELECT 를 따른다. `SELECT v AS x FROM a UNION SELECT v AS y FROM b` 의 결과 컬럼명은 `x` 였다.

타입 처리는 DBMS 차이가 크다. SQLite 는 `SELECT 1 UNION SELECT '1'` 에 정수 1 과 문자열 '1' 두 행을 반환했고, `SELECT 1 UNION SELECT 1.0` 은 한 행으로 합쳤다. Oracle 은 대응 컬럼의 타입 그룹(숫자·문자·날짜)이 다르면 ORA-01790 을 내고, PostgreSQL 은 타입이 정해지지 않은 리터럴 `'1'` 을 상대 컬럼 타입인 정수로 해석한다(문서 기준). 한쪽에 없는 컬럼을 NULL 로 채울 때 `CAST(NULL AS NUMBER)` 처럼 타입을 명시해 두면 DBMS 별 추론 차이를 피할 수 있다.

ORDER BY 는 문장 전체에 한 번, 맨 끝에만 온다.

| 쿼리 | 결과 |
| --- | --- |
| `SELECT v FROM a ORDER BY v UNION SELECT v FROM b` | 에러 `ORDER BY clause should come after UNION not before` |
| `... UNION ... ORDER BY 1 DESC` | 3, 2, 1, NULL |
| `... UNION ... ORDER BY v + 1` | 에러 `1st ORDER BY term does not match any column in the result set` |
| `SELECT v FROM a UNION ALL SELECT v FROM b LIMIT 2` | 전체 결과에서 2 행 |

복합 쿼리의 ORDER BY 는 결과 컬럼의 이름이나 위치만 참조할 수 있고 임의의 식은 쓸 수 없다. 식으로 정렬하려면 전체를 인라인 뷰로 감싼다. LIMIT 도 전체 결과에 적용된다. "각 테이블에서 최신 1 건씩" 을 합치려면 각각을 인라인 뷰로 만들어 그 안에서 정렬·제한한 뒤 UNION ALL 로 잇는다. `SELECT * FROM (SELECT v FROM a ORDER BY v DESC LIMIT 1) UNION ALL SELECT * FROM (SELECT v FROM b ORDER BY v DESC LIMIT 1)` 은 2, 3 을 반환했다.

UNION 결과가 정렬되어 보이는 것은 중복 제거 구현이 정렬을 썼기 때문이고 보장된 동작이 아니다. 해시 기반 중복 제거가 선택되면 순서가 달라진다. 순서가 필요하면 ORDER BY 를 쓴다.

## 7. 두 테이블 비교 쿼리

이관·배치 검증에서 "원본과 대상이 같은가" 를 확인할 때 EXCEPT 를 양방향으로 쓴다.

```sql
CREATE TABLE e1(id, nm); CREATE TABLE e2(id, nm);
INSERT INTO e1 VALUES (1,'a'),(2,'b'),(3,NULL);
INSERT INTO e2 VALUES (1,'a'),(2,'B'),(3,NULL),(4,'d');

SELECT 'only_e1', * FROM (SELECT * FROM e1 EXCEPT SELECT * FROM e2)
UNION ALL
SELECT 'only_e2', * FROM (SELECT * FROM e2 EXCEPT SELECT * FROM e1);
```

결과는 `('only_e1', 2, 'b')`, `('only_e2', 2, 'B')`, `('only_e2', 4, 'd')` 다. 값이 바뀐 행은 양쪽에 한 번씩, 한쪽에만 있는 행은 한 번 나온다. `(3, NULL)` 은 양쪽에 있고 NULL 이 같은 값으로 취급되어 차이로 잡히지 않았다. 같은 비교를 FULL OUTER JOIN 과 컬럼별 `<>` 조건으로 쓰면 NULL 컬럼마다 NULL 안전 비교를 풀어 써야 하고 컬럼 수만큼 조건이 늘어난다.

이 쿼리에는 두 가지 한계가 있다. 첫째, EXCEPT 는 중복을 제거하므로 "같은 행이 원본에 2 건, 대상에 1 건" 인 차이를 놓친다. 건수까지 검증하려면 4절의 ROW_NUMBER 방식을 쓰거나 양쪽을 `GROUP BY 전체 컬럼` 으로 건수를 붙인 뒤 비교한다. 둘째, 전 컬럼을 대상으로 정렬 또는 해시를 수행하므로 대용량 테이블에서는 비용이 크다. 키 범위로 나누어 실행하거나, 키별 해시값(Oracle 의 `STANDARD_HASH`, `ORA_HASH`)을 먼저 비교해 차이 나는 키만 상세 비교하는 2 단계 방식으로 줄인다. Oracle 은 LOB 컬럼을 중복 제거 연산에 쓸 수 없으므로(문서 기준) 비교 대상에서 빼거나 해시값으로 대체한다.

## 8. 선택 기준

| 요구 | 구문 | 주의 |
| --- | --- | --- |
| 두 결과를 이어 붙임 | `UNION ALL` | 겹침이 없거나 중복 유지가 의도일 때 |
| 합친 뒤 중복 제거 | `UNION` | 정렬·해시 비용, LOB 제약 |
| 공통 값, NULL 포함 | `INTERSECT` | 조인·IN 으로 바꾸면 NULL 행이 빠짐 |
| 한쪽에만 있는 값, NULL 포함 | `EXCEPT` / `MINUS` | `NOT IN`·`NOT EXISTS` 와 NULL 결과가 다름 |
| 건수 차이까지 비교 | `EXCEPT ALL` 또는 ROW_NUMBER 대체 | Oracle 19c·SQLite 는 ALL 미지원 |
| 연산자 혼용 | 괄호 또는 인라인 뷰 | INTERSECT 우선순위가 DBMS 마다 다름 |

## 참고

- SQLite, SELECT (Compound Select Statements): https://www.sqlite.org/lang_select.html#compound
- PostgreSQL Documentation, Combining Queries (UNION, INTERSECT, EXCEPT): https://www.postgresql.org/docs/current/queries-union.html
- PostgreSQL Documentation, UNION, CASE, and Related Constructs (타입 해석): https://www.postgresql.org/docs/current/typeconv-union-case.html
- Oracle Database 19c SQL Language Reference, The UNION [ALL], INTERSECT, MINUS Operators: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/The-UNION-ALL-INTERSECT-MINUS-Operators.html
- Oracle Database 21c New Features (Enhanced SQL Set Operators): https://docs.oracle.com/en/database/oracle/oracle-database/21/nfcon/
- MySQL 8.0 Reference Manual, Set Operations with UNION, INTERSECT, and EXCEPT: https://dev.mysql.com/doc/refman/8.0/en/set-operations.html
- MySQL 8.0 Reference Manual, NULL-safe equal to operator: https://dev.mysql.com/doc/refman/8.0/en/comparison-operators.html
- ISO/IEC 9075-2 SQL/Foundation, query expression (INTERSECT 우선순위, distinct 판정)
