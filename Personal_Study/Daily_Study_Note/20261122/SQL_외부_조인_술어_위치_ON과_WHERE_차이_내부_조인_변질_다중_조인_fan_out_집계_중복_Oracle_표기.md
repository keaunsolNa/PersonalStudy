Notion 원본: https://www.notion.so/4205a06fd6d381629109ed7e70841945

# 외부 조인 술어 위치: ON 과 WHERE 의 차이, 외부 조인이 내부 조인으로 바뀌는 조건, 다중 1:N 조인의 fan-out 과 집계 중복, Oracle (+) 표기 대응

> 2026-11-22 신규 주제 · 확장 대상: Oracle(조인), SQLD(표준 조인), MySQL

## 학습 목표

- 외부 조인의 논리적 평가 순서(ON → 보존 행 추가 → WHERE)로 같은 술어가 위치에 따라 다른 결과를 내는 이유를 실행 결과로 확인한다
- null 을 거부하는 WHERE 술어가 외부 조인을 내부 조인으로 바꾸는 조건을 구분하고 실행 계획에서 그 변환을 찾는다
- 두 개의 1:N 을 한 번에 조인할 때 SUM·COUNT 가 부풀려지는 fan-out 을 재현하고 사전 집계로 바로잡는다
- Oracle `(+)` 표기를 ANSI 조인으로 옮길 때 필터 술어의 `(+)` 유무를 ON/WHERE 위치로 대응시킨다

## 1. 외부 조인의 논리적 평가 순서

`A LEFT JOIN B ON <조건>` 은 논리적으로 세 단계로 평가된다. 먼저 A 와 B 의 모든 조합 중 ON 조건이 참인 쌍만 남긴다. 다음으로 A 의 행 중 짝을 하나도 찾지 못한 행을 B 쪽 컬럼을 전부 NULL 로 채워 한 번씩 추가한다. 이 단계 때문에 A 를 보존 테이블(preserved side), B 를 NULL 공급 테이블(null-supplying side)이라고 부른다. 마지막으로 WHERE 가 이 결과 전체에 적용된다. ON 은 "짝을 맺을지" 만 결정하고 보존 테이블의 행을 없애지 못하지만, WHERE 는 보존 단계가 끝난 뒤에 돌기 때문에 NULL 로 채워진 행까지 걸러낼 수 있다.

아래 예제 테이블과 모든 결과는 SQLite 3.53.1 (Python `sqlite3`) 에서 실행해 확인한 것이다.

```sql
CREATE TABLE dept (dept_id INTEGER PRIMARY KEY, dept_name TEXT NOT NULL);
CREATE TABLE emp (emp_id INTEGER PRIMARY KEY, emp_name TEXT NOT NULL,
	dept_id INTEGER, status TEXT NOT NULL, mgr_id INTEGER);
CREATE TABLE allowance (emp_id INTEGER NOT NULL, pay_ym TEXT NOT NULL, amount INTEGER NOT NULL);
CREATE TABLE cert (emp_id INTEGER NOT NULL, cert_name TEXT NOT NULL);

INSERT INTO dept VALUES (10,'개발'),(20,'영업'),(30,'총무'),(40,'인사');
INSERT INTO emp VALUES (1,'김',10,'A',NULL),(2,'이',10,'R',1),(3,'박',20,'A',1),
	(4,'최',NULL,'A',NULL),(5,'정',40,'R',NULL);
INSERT INTO allowance VALUES (1,'202609',100),(1,'202610',100),(1,'202611',200),(3,'202611',50);
INSERT INTO cert VALUES (1,'SQLD'),(1,'정보처리기사'),(1,'리눅스마스터'),(2,'SQLD');
```

`status` 는 A(재직)·R(퇴직)이다. 총무(30)에는 사원이 없고, 인사(40)에는 퇴직자만 있으며, 최(4)는 부서가 없다.

## 2. 우측 테이블 필터: ON 에 둘 때와 WHERE 에 둘 때

"모든 부서와, 그 부서의 재직자" 를 뽑는다고 하자. 재직 조건을 ON 에 두면 다음과 같다.

```sql
SELECT d.dept_id, d.dept_name, e.emp_name, e.status
FROM dept d
LEFT JOIN emp e ON e.dept_id = d.dept_id AND e.status = 'A'
ORDER BY d.dept_id, e.emp_id;
```

```text
10|개발|김|A
20|영업|박|A
30|총무|NULL|NULL
40|인사|NULL|NULL
```

같은 조건을 ON 에서 빼 `WHERE e.status = 'A'` 로 옮기면 부서가 두 개 사라진다.

```text
10|개발|김|A
20|영업|박|A
```

ON 에 둔 `e.status = 'A'` 는 "재직자하고만 짝을 맺는다" 는 뜻이라, 짝이 없는 총무와 퇴직자만 있는 인사는 NULL 로 채워져 살아남는다. WHERE 에 둔 같은 술어는 보존 단계 뒤에 평가되는데, NULL 로 채워진 행에서 `NULL = 'A'` 는 UNKNOWN 이므로 탈락한다. 두 번째 쿼리는 `LEFT` 를 `INNER` 로 바꿔 실행해도 결과가 같았다.

## 3. null 을 거부하는 술어와 outer → inner 변환

NULL 공급 테이블의 컬럼이 전부 NULL 일 때 FALSE 또는 UNKNOWN 이 되는 술어를 null-rejecting(또는 strict) 술어라고 한다. `e.status = 'A'`, `e.amount > 0`, `e.emp_name LIKE '김%'`, `e.col IS NOT NULL` 이 모두 여기에 해당한다. WHERE 에 이런 술어가 있으면 보존 단계에서 추가된 행은 전부 버려지므로 외부 조인과 내부 조인의 결과가 같아지고, 옵티마이저는 이를 근거로 외부 조인을 내부 조인으로 바꾼다. SQLite 에서 `EXPLAIN QUERY PLAN` 으로 확인한 결과다.

```text
-- 2절 첫 번째 쿼리 (필터가 ON)
SCAN d
BLOOM FILTER ON e (dept_id=? AND status=?)
SEARCH e USING AUTOMATIC PARTIAL COVERING INDEX (dept_id=? AND status=?) LEFT-JOIN

-- 2절 두 번째 쿼리 (필터가 WHERE)
SCAN e
SEARCH d USING INTEGER PRIMARY KEY (rowid=?)
```

두 번째 계획에는 `LEFT-JOIN` 표시가 없고 구동 테이블이 `emp` 로 뒤집혔다. 외부 조인은 보존 테이블을 먼저 읽어야 하는데 순서가 바뀌었다는 것은 내부 조인으로 취급됐다는 뜻이다. MySQL 은 이를 outer join simplification 이라는 이름으로 문서화하고 있고, PostgreSQL·Oracle 도 같은 변환을 한다는 것이 각 문서의 설명이다. 다만 MySQL·PostgreSQL·Oracle 의 계획은 이 환경에서 실행하지 않았다(미검증, 확인 절차는 9절).

성능에는 이득이지만, 의도가 "모든 부서" 였다면 변환이 일어났다는 사실 자체가 버그의 신호다. 흔히 쓰는 우회인 `OR ... IS NULL` 은 ON 필터와 같지 않다.

2절의 WHERE 를 `WHERE (e.status = 'A' OR e.emp_id IS NULL)` 로 바꿔 실행한 결과다.

```text
10|개발|김|A
20|영업|박|A
30|총무|NULL|NULL
```

사원이 아예 없는 총무는 살아남았지만 퇴직자만 있는 인사(40)는 사라졌다. 인사는 퇴직자 `정` 과 짝이 맺어져 보존 단계의 NULL 행이 만들어지지 않았고, 그 짝은 `status = 'R'` 이라 WHERE 에서 탈락했기 때문이다. "모든 부서" 가 요구사항이면 필터는 ON 에 있어야 한다. `IS NULL` 이 섞인 술어는 null 을 거부하지 않아 계획에도 `LEFT-JOIN` 이 그대로 남아 있었다.

## 4. 보존 테이블 조건을 ON 에 두는 실수

반대 방향의 실수도 있다. 보존 테이블(좌측)의 조건을 ON 에 두면 필터가 되지 않는다.

```sql
SELECT d.dept_id, d.dept_name, e.emp_name
FROM dept d
LEFT JOIN emp e ON e.dept_id = d.dept_id AND d.dept_name = '개발'
ORDER BY d.dept_id, e.emp_id;
```

```text
10|개발|김
10|개발|이
20|영업|NULL
30|총무|NULL
40|인사|NULL
```

ON 은 짝을 맺을지만 정하므로 `d.dept_name = '개발'` 이 거짓인 부서는 "짝 없음" 으로 처리되어 전부 보존된다. 같은 조건을 WHERE 로 옮기면 `10|개발|김`, `10|개발|이` 두 행만 나왔다. 정리하면 보존 테이블의 행을 줄이는 조건은 WHERE 에, NULL 공급 테이블의 짝 후보를 줄이는 조건은 ON 에 둔다.

## 5. 안티 조인: IS NULL 은 NOT NULL 컬럼에 건다

3절과 달리 WHERE 의 `IS NULL` 은 보존 단계에서 추가된 행만 남기는 용도로 쓴다. "사원이 없는 부서" 는 다음과 같다.

```sql
SELECT d.dept_id, d.dept_name
FROM dept d
LEFT JOIN emp e ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL;
```

결과는 `30|총무` 한 행이고, `NOT EXISTS (SELECT 1 FROM emp e WHERE e.dept_id = d.dept_id)` 로 쓴 쿼리와 같았다. 이 패턴에서 `IS NULL` 을 거는 컬럼은 우측 테이블의 PK 나 NOT NULL 컬럼이어야 한다. NULL 을 허용하는 컬럼에 걸면 "짝이 없어서 NULL" 과 "짝은 있는데 원래 NULL" 이 섞인다. 사원을 관리자와 자기 조인한 뒤 `m.mgr_id IS NULL` 로 "관리자가 없는 사원" 을 찾으려 한 경우다.

```sql
SELECT e.emp_id, e.emp_name, m.emp_name AS mgr
FROM emp e
LEFT JOIN emp m ON m.emp_id = e.mgr_id
WHERE m.mgr_id IS NULL
ORDER BY e.emp_id;
```

다섯 명 전원이 나왔다. 관리자가 김인 이(`2|이|김`)·박(`3|박|김`)까지 포함된 것이다. 김 자신의 `mgr_id` 가 NULL 이기 때문이다. 조건을 `m.emp_id IS NULL` 로 바꾸면 `1|김`, `4|최`, `5|정` 세 행만 나왔다. ON 필터를 결합하면 "재직자가 없는 부서" 도 표현된다. `ON e.dept_id = d.dept_id AND e.status = 'A'` 에 `WHERE e.emp_id IS NULL` 을 붙인 쿼리는 `30|총무`, `40|인사` 를 돌려주었다.

## 6. 조인 체인에서의 변질: LEFT JOIN 뒤의 INNER JOIN

WHERE 가 아니라 뒤따르는 조인의 ON 이 외부 조인을 무력화하기도 한다.

```sql
SELECT d.dept_id, e.emp_name, a.pay_ym, a.amount
FROM dept d
LEFT JOIN emp e ON e.dept_id = d.dept_id
JOIN allowance a ON a.emp_id = e.emp_id
ORDER BY d.dept_id, e.emp_id, a.pay_ym;
```

김의 수당 3행과 박의 수당 1행, 모두 4행만 나오고 총무·인사가 사라졌다. 조인은 왼쪽부터 결합되므로 `(dept LEFT JOIN emp)` 의 결과에 `allowance` 가 내부 조인되고, `a.emp_id = e.emp_id` 는 `e.emp_id` 가 NULL 인 보존 행을 거부한다. 두 번째 조인도 `LEFT JOIN` 으로 바꾸면 수당이 없는 사원(이, 정)과 사원이 없는 부서까지 7행이 나온다. "수당을 받은 사원만 붙이되 부서는 모두" 가 요구라면 `dept d LEFT JOIN (emp e JOIN allowance a ON a.emp_id = e.emp_id) ON e.dept_id = d.dept_id` 처럼 괄호로 결합 순서를 바꾼다. 이 형태는 위 4행에 `30|NULL|NULL|NULL`, `40|NULL|NULL|NULL` 이 더해진 6행을 돌려주었다. 외부 조인으로 NULL 이 될 수 있게 된 컬럼을 이후의 내부 조인 조건이나 WHERE 에서 다시 비교하면 외부 조인은 사라진다.

## 7. 다중 1:N 조인의 fan-out 과 집계 중복

사원별 수당 합계와 자격증 수를 한 쿼리로 구하려고 두 자식 테이블을 나란히 조인하면 숫자가 부풀려진다.

```sql
SELECT e.emp_id, e.emp_name, COUNT(*) AS row_cnt,
	SUM(a.amount) AS amt, COUNT(c.cert_name) AS cert_cnt
FROM emp e
LEFT JOIN allowance a ON a.emp_id = e.emp_id
LEFT JOIN cert c ON c.emp_id = e.emp_id
GROUP BY e.emp_id, e.emp_name
ORDER BY e.emp_id;
```

```text
1|김|9|1200|9
2|이|1|NULL|1
3|박|1|50|0
4|최|1|NULL|0
5|정|1|NULL|0
```

김의 실제 수당 합계는 400, 자격증은 3개다. `allowance` 와 `cert` 는 서로 관계가 없는데 둘 다 `emp_id` 로만 묶이므로 사원 한 명 안에서 3 × 3 = 9행의 곱이 만들어진다. 수당 한 건이 자격증 수만큼, 자격증 한 건이 수당 건수만큼 반복되어 합계는 3배(1200), 건수도 3배(9)가 되었다. 자식이 한쪽에만 있는 사원(이, 박)은 맞게 나오므로 테스트 데이터가 빈약하면 드러나지 않는다.

`DISTINCT` 로 덮으려는 시도는 절반만 통한다. 같은 쿼리에서 집계를 `SUM(DISTINCT a.amount)`, `COUNT(DISTINCT c.cert_name)` 으로 바꾼 결과는 김이 `300|3` 이었다. 자격증 수는 이름이 유일해서 맞았지만, 수당은 9월과 10월이 똑같이 100 이라 하나로 합쳐져 400 이 아닌 300 이 되었다. 근본 해법은 조인하기 전에 자식을 부모 키 단위로 1행으로 줄이는 것이다.

```sql
SELECT e.emp_id, e.emp_name, COALESCE(a.amt, 0) AS amt, COALESCE(c.cert_cnt, 0) AS cert_cnt
FROM emp e
LEFT JOIN (SELECT emp_id, SUM(amount) AS amt FROM allowance GROUP BY emp_id) a
	ON a.emp_id = e.emp_id
LEFT JOIN (SELECT emp_id, COUNT(*) AS cert_cnt FROM cert GROUP BY emp_id) c
	ON c.emp_id = e.emp_id
ORDER BY e.emp_id;
```

```text
1|김|400|3
2|이|0|1
3|박|50|0
4|최|0|0
5|정|0|0
```

인라인 뷰가 `emp_id` 당 1행을 보장하므로 조인이 1:1 이 되어 곱이 생기지 않는다. SELECT 절에 `(SELECT COALESCE(SUM(a.amount), 0) FROM allowance a WHERE a.emp_id = e.emp_id)` 와 `(SELECT COUNT(*) FROM cert c WHERE c.emp_id = e.emp_id)` 를 둔 스칼라 서브쿼리 형태도 같은 5행을 돌려주었다. 부모를 대부분 읽는 배치·통계성 쿼리는 자식을 한 번씩 전체 집계해 해시 조인하는 사전 집계 쪽이 유리하고, 부모를 몇 건만 읽는 화면 조회는 부모 행마다 인덱스로 자식을 찾는 스칼라 서브쿼리나 `LATERAL`(Oracle 12c 이상, PostgreSQL, MySQL 8.0.14 이상)이 유리하다. SQLite 는 `LATERAL` 을 지원하지 않아 그 형태는 실행하지 않았다(미검증).

외부 조인 집계에는 함정이 하나 더 있다. `COUNT(*)` 는 보존 단계에서 추가된 NULL 행도 센다. 부서별 인원을 `dept LEFT JOIN emp` 로 세면 사원이 없는 총무가 `COUNT(*)` 로는 1, `COUNT(e.emp_id)` 로는 0 이 나왔다. 외부 조인 뒤의 건수는 NULL 공급 테이블의 NOT NULL 컬럼으로 센다.

## 8. FULL OUTER JOIN 에서의 술어 위치

`FULL OUTER JOIN` 은 양쪽이 모두 보존 테이블이다. 필터 없이 `dept` 와 `emp` 를 묶으면 짝이 맞은 4행에 사원 없는 총무(`30|총무|NULL|NULL`)와 부서 없는 최(`NULL|NULL|4|최`)가 더해져 6행이 나왔다. 여기서는 어느 쪽 조건이든 ON 에 두면 필터 역할을 하지 못한다.

```sql
SELECT d.dept_id, d.dept_name, e.emp_id, e.emp_name, e.status
FROM dept d
FULL OUTER JOIN emp e ON e.dept_id = d.dept_id AND e.status = 'A';
```

```text
10|개발|1|김|A
20|영업|3|박|A
30|총무|NULL|NULL|NULL
40|인사|NULL|NULL|NULL
NULL|NULL|2|이|R
NULL|NULL|4|최|A
NULL|NULL|5|정|R
```

퇴직자 이·정은 걸러지지 않고 "부서와 짝을 맺지 못한 사원" 으로 보존되었다. 같은 조건을 WHERE 에 두면 `10|개발|1|김|A`, `20|영업|3|박|A`, `NULL|NULL|4|최|A` 세 행이 나왔다. `e.status = 'A'` 가 사원 쪽 NULL 을 거부하므로 부서 쪽 보존이 사라져 사실상 `emp LEFT JOIN dept` 가 된 것이다. 한쪽만 걸러야 하면 걸러낸 인라인 뷰를 먼저 만들어 조인한다.

## 9. Oracle (+) 표기 대응과 Oracle 19c 검증 절차

이 절의 Oracle 관련 내용은 Oracle SQL Language Reference 의 Joins 절에 근거하며, 이 환경에서 실행하지 않았다(미검증). `(+)` 는 NULL 공급 테이블의 컬럼에 붙인다. `WHERE e.dept_id(+) = d.dept_id` 는 `dept d LEFT JOIN emp e` 에 대응한다. 핵심은 필터 술어의 `(+)` 유무가 ANSI 의 ON/WHERE 위치와 일대일로 대응한다는 점이다.

| Oracle 표기 | ANSI 대응 | 2절 예제에서의 의미 |
|---|---|---|
| `e.dept_id(+) = d.dept_id AND e.status(+) = 'A'` | `ON e.dept_id = d.dept_id AND e.status = 'A'` | 모든 부서 유지 |
| `e.dept_id(+) = d.dept_id AND e.status = 'A'` | `ON e.dept_id = d.dept_id` + `WHERE e.status = 'A'` | 내부 조인으로 변질 |

레거시 쿼리를 ANSI 로 옮길 때는 술어마다 `(+)` 가 붙었는지 확인해 붙은 것은 ON 으로, 안 붙은 것은 WHERE 로 보낸다. 상수 필터에 `(+)` 가 빠져 있는 쿼리는 이미 내부 조인으로 동작하고 있으므로, 옮기면서 임의로 ON 에 넣으면 결과가 달라진다. 문서에 명시된 제약으로는 같은 쿼리 블록에서 ANSI 조인 구문과 함께 쓸 수 없다는 점, 한 술어의 양쪽에 모두 붙일 수 없어 FULL OUTER JOIN 을 직접 표현하지 못한다는 점, `(+)` 가 붙은 조건을 `OR` 로 묶거나 `IN` 조건에 쓸 수 없다는 점, 조인 조건이 여러 개면 모든 조건에 `(+)` 를 붙여야 한다는 점이 있다.

Oracle 19c 에서 직접 확인하는 순서다. 1절의 DDL 에서 `INTEGER` 를 `NUMBER`, `TEXT` 를 `VARCHAR2(30)` 로 바꾸고 `INSERT` 는 행별로 나눠 만든 뒤 다음을 실행한다.

```sql
-- (1) (+) 유무에 따른 결과 행 수: 4행과 2행이 나와야 2절과 일치
SELECT d.dept_id, e.emp_name FROM dept d, emp e
WHERE e.dept_id(+) = d.dept_id AND e.status(+) = 'A' ORDER BY 1;

SELECT d.dept_id, e.emp_name FROM dept d, emp e
WHERE e.dept_id(+) = d.dept_id AND e.status = 'A' ORDER BY 1;

-- (2) outer → inner 변환 확인: 두 번째 쿼리 실행 직후 같은 세션에서
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'BASIC +PREDICATE'));
```

판정 기준은 계획의 조인 오퍼레이션 이름이다. 첫 번째 쿼리에는 `HASH JOIN OUTER`(또는 `NESTED LOOPS OUTER`)가, 두 번째 쿼리에는 `OUTER` 가 빠진 `HASH JOIN` 이 나오면 변환이 일어난 것이다. `SET SERVEROUTPUT ON` 상태에서는 `DISPLAY_CURSOR(NULL, NULL)` 이 직전 문장을 잡지 못하므로 끄고 실행한다.

## 참고

- Oracle Database 19c SQL Language Reference, Joins (Outer Joins, `(+)` 연산자 제약): https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Joins.html
- Oracle Database 19c PL/SQL Packages and Types Reference, DBMS_XPLAN: https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_XPLAN.html
- MySQL 8.4 Reference Manual, Outer Join Simplification: https://dev.mysql.com/doc/refman/8.4/en/outer-join-simplification.html
- PostgreSQL Documentation, Table Expressions (Joined Tables, LATERAL Subqueries): https://www.postgresql.org/docs/current/queries-table-expressions.html
- SQLite, The SQLite Query Optimizer Overview (OUTER JOIN strength reduction): https://www.sqlite.org/optoverview.html
