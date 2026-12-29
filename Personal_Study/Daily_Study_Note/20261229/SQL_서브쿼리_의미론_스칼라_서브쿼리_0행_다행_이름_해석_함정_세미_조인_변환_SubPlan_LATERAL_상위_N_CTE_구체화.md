Notion 원본: https://www.notion.so/4455a06fd6d381ef8128d0929b3c1c35

# SQL 서브쿼리 의미론과 실행: 스칼라 서브쿼리 0행·다행 규칙, 이름 해석 함정, 세미 조인 변환과 SubPlan 잔류, LATERAL 상위 N, CTE 구체화

> 2026-12-29 신규 주제 · 확장 대상: SQLD(서브쿼리·조인)

## 학습 목표

- 스칼라 서브쿼리가 0행, 1행, 여러 행을 돌려줄 때의 결과를 구분한다.
- 서브쿼리 안의 오타가 전체 행 조회·삭제로 이어지는 이름 해석 규칙을 재현한다.
- 실행 계획에서 `InitPlan`, `SubPlan`, `hashed SubPlan`, `Semi Join` 을 읽고 반복 횟수를 확인한다.
- 그룹별 상위 N 조회를 `LATERAL` 과 윈도우 함수로 작성하고 읽은 행 수를 비교한다.

## 1. 서브쿼리는 놓인 자리에 따라 의미가 다르다

같은 `SELECT` 문도 어디에 쓰느냐에 따라 요구 조건이 다르다. 값 하나를 기대하는 자리에서는 스칼라 서브쿼리, 존재나 포함을 묻는 자리에서는 `EXISTS`·`IN`·`ANY`·`ALL`, `FROM` 절에서는 파생 테이블이다. 자리마다 0행과 NULL 의 처리 규칙이 다르고, 옵티마이저가 조인으로 바꿀 수 있는지도 달라진다.

실험은 PostgreSQL 16.16 에서 했다. `dept` 는 1,001행이고 그중 `id = 1001` 은 소속 직원이 없다. `emp` 는 10만 행이며 부서마다 100명이다. 인덱스는 `emp(dept_id, sal DESC)` 를 만들었다. Oracle 과 MySQL 에 관한 서술은 공식 문서와 일반지식 기반이며 실행하지 않았다.

## 2. 스칼라 서브쿼리: 0행은 NULL, 2행은 오류

```sql
SELECT (SELECT id FROM emp WHERE dept_id = 1);
-- ERROR: more than one row returned by a subquery used as an expression
```

2행 이상은 실행 중 오류다. 데이터에 달린 오류라서 개발 환경에서는 한 건만 있어 통과하고 운영에서 터진다. `LIMIT 1` 로 덮으면 어느 행이 나올지 정해지지 않은 값이 조용히 들어간다. 유일성이 업무 규칙이라면 유니크 제약으로 보장하고, 아니라면 `MAX` 나 `ORDER BY` 를 붙여 무엇을 고를지 명시한다.

0행은 오류가 아니라 NULL 이다. 여기서 집계 함수의 유무가 결과를 바꾼다.

| 빈 부서에 대한 스칼라 서브쿼리 | 결과 |
|---|---|
| `SELECT sal FROM emp WHERE dept_id = 1001` | NULL (0행) |
| `SELECT MAX(sal) ...` | NULL (1행, 값이 NULL) |
| `SELECT COUNT(*) ...` | 0 |
| `SELECT COUNT(*) ... GROUP BY dept_id` | NULL (0행) |

마지막 줄이 함정이다. `COUNT` 는 절대 NULL 이 아니라고 외우고 있으면, `GROUP BY` 를 붙인 순간 그룹이 하나도 없어 0행이 되고 NULL 이 나온다는 사실을 놓친다. 스칼라 서브쿼리 안에는 `GROUP BY` 를 쓰지 않는 것이 원칙이다.

`UPDATE` 에서는 이 NULL 이 데이터를 지운다.

```sql
UPDATE dept d
SET name = (SELECT e.name FROM emp e WHERE e.id = d.id AND e.id <= 3);
```

3건만 바꾸려던 문장이 1,001행을 모두 갱신했고 998행의 `name` 이 NULL 이 됐다. 서브쿼리는 값을 정할 뿐 대상 행을 줄이지 않는다. `WHERE EXISTS (...)` 를 바깥에 붙이거나 PostgreSQL 의 `UPDATE ... FROM` 을 쓴다. 후자로 바꾸면 3행만 갱신된다.

다만 `UPDATE ... FROM` 은 매칭이 여러 건이어도 오류를 내지 않는다. `e.dept_id = d.id` 로 부서당 100명이 매칭되는 조건을 주자 1,000행이 갱신되고 끝났다. 100명 중 누구의 이름이 들어갔는지는 보장되지 않는다. 같은 조건을 스칼라 서브쿼리로 쓰면 다행 오류로 멈춘다. 안전장치로는 스칼라 서브쿼리가 낫고, 범위 제한으로는 `FROM` 이 낫다.

## 3. 안쪽에 없는 컬럼은 바깥에서 찾는다

서브쿼리 안의 이름은 안쪽 `FROM` 에서 먼저 찾고, 없으면 바깥 쿼리에서 찾는다. 상관 서브쿼리를 가능하게 하는 규칙이지만 오타를 숨긴다.

```sql
CREATE TABLE bad(emp_id int);
INSERT INTO bad VALUES (1);

SELECT count(*) FROM emp WHERE dept_id IN (SELECT dept_id FROM bad);
-- 100000
```

`bad` 에는 `dept_id` 가 없다. 그래서 바깥 `emp.dept_id` 로 해석되고 조건은 `dept_id IN (dept_id)` 가 된다. `bad` 에 한 행이라도 있으면 NULL 이 아닌 모든 행이 참이다. 이 문장이 `DELETE` 였다면 테이블이 비워진다. 오류도 경고도 없다.

```sql
SELECT count(*) FROM emp e WHERE e.dept_id IN (SELECT b.dept_id FROM bad b);
-- ERROR: column b.dept_id does not exist
```

별칭을 붙이면 즉시 오류가 된다. 서브쿼리 안의 모든 컬럼에 별칭을 붙이는 규칙은 가독성이 아니라 사고 방지 목적이다. 표준 SQL 의 이름 해석이라 Oracle 과 MySQL 도 같은 방식이다. `DELETE ... IN (SELECT ...)` 를 실행하기 전에는 서브쿼리를 단독으로 한 번 돌려 본다.

## 4. 상관 서브쿼리는 몇 번 실행되는가

실행 계획의 `loops` 가 답이다. 부서별 인원을 스칼라 서브쿼리로 세면 바깥 행마다 한 번씩 돈다.

```
Seq Scan on dept d (actual rows=1001 loops=1)
  SubPlan 1
    ->  Aggregate (actual rows=1 loops=1001)
          ->  Bitmap Heap Scan on emp e (actual rows=100 loops=1001)
Execution Time: 57.133 ms
```

집계를 먼저 하고 조인하면 `emp` 를 한 번만 읽는다.

```sql
SELECT d.id, COALESCE(c.n, 0)
FROM dept d
LEFT JOIN (SELECT dept_id, count(*) AS n FROM emp GROUP BY dept_id) c
       ON c.dept_id = d.id;
```

이쪽은 10.9 ms 였다. 인덱스가 있을 때는 5배 차이지만 인덱스를 지우면 상관 서브쿼리는 3,448 ms, 집계 조인은 11 ms 가 된다. 바깥 행마다 10만 행을 훑기 때문이다. `COALESCE` 를 빼면 빈 부서의 값이 0 에서 NULL 로 바뀐다. 실제로 두 결과의 `count(컬럼)` 은 1001 과 1000 으로 달랐다. 재작성할 때 가장 자주 빠뜨리는 부분이다.

상관이 항상 나쁜 것은 아니다. 바깥이 화면 한 페이지 20행이고 안쪽에 맞는 인덱스가 있으면 20번 탐색으로 끝나고, 전체를 집계하는 쪽이 오히려 많이 읽는다.

바깥을 참조하지 않는 서브쿼리는 한 번만 실행된다. `WHERE sal > (SELECT avg(sal) FROM emp)` 의 계획에는 `InitPlan` 이 나오고 `loops=1` 이다. 여기서 부작용도 생긴다. `(SELECT random())` 을 5행에 붙이면 값이 전부 같다. 행마다 다른 값이 필요하면 바깥 컬럼을 참조하게 만들어야 하고, `random() + g * 0` 처럼 쓰면 5개가 모두 달라졌다.

## 5. EXISTS 와 IN 은 세미 조인으로 바뀐다

"직원이 있는 부서"를 `EXISTS` 와 `IN` 으로 각각 쓰면 계획이 같다.

```
Nested Loop Semi Join (actual rows=1000 loops=1)
  ->  Seq Scan on dept d (actual rows=1001 loops=1)
  ->  Index Only Scan using emp_dept_id_sal_idx on emp e (actual rows=1 loops=1001)
```

세미 조인은 첫 매칭에서 멈춘다. 안쪽 `rows=1` 이 그 증거다. `EXISTS` 가 `IN` 보다 빠르다는 오래된 조언은 이 변환이 되는 한 의미가 없다. `EXISTS` 안의 `SELECT 1`, `SELECT *`, `LIMIT 1` 도 차이를 만들지 않는다.

일반 조인으로 바꾸면 의미가 달라진다. `dept JOIN emp` 는 부서당 100번씩 10만 행을 낸다. 여기에 `DISTINCT` 를 붙이는 것은 불린 뒤에 줄이는 방식이다. 존재 여부만 필요하면 `EXISTS` 가 의도도 비용도 맞다.

변환이 막히는 형태는 다음과 같다.

| 조건 | 계획 | 실행 시간 |
|---|---|---|
| `EXISTS (...)` | Semi Join | 4.0 ms |
| `EXISTS (...) OR d.name = 'empty'` | hashed SubPlan, `emp` 전체 읽기 | 12.7 ms |
| `(SELECT count(*) ...) > 0` | SubPlan 1,001회 | 53.0 ms |
| `NOT EXISTS (...)` | Anti Join | 9.9 ms |
| `NOT IN (SELECT dept_id ...)` | hashed SubPlan 필터 | 22.6 ms |

`OR` 로 묶인 `EXISTS` 는 조인으로 표현할 수 없어 필터로 남는다. 느리면 두 조건을 `UNION` 으로 나눈다. 존재 확인을 `count(*) > 0` 으로 쓰면 100건을 다 세고 나서 비교하므로 13배 느렸다. 애플리케이션 코드에서 `countBy...() > 0` 으로 존재를 확인하는 것도 같은 낭비다. `NOT IN` 은 안쪽에 NULL 이 있을 때의 의미 때문에 안티 조인으로 바뀌지 않는다.

## 6. ANY 와 ALL 의 빈 집합 규칙

`ALL` 은 빈 집합에 대해 참이고 `ANY` 는 거짓이다. 집계로 바꾸면 의미가 달라진다.

| 식 (안쪽이 0행) | 결과 |
|---|---|
| `5 > ALL (빈 집합)` | true |
| `5 > ANY (빈 집합)` | false |
| `5 > (SELECT MAX(sal) ... 빈 집합)` | NULL |

"모든 직원보다 급여가 높은가"를 `> ALL` 에서 `> MAX` 로 고치면 비교 대상이 없는 경우가 참에서 NULL 로 바뀌고, `WHERE` 에서는 행이 사라진다. NULL 이 섞이면 방향도 갈린다. `5 > ALL (1, NULL)` 은 NULL 이고 `5 > ANY (1, NULL)` 은 참이다. `ANY` 는 하나만 참이면 되기 때문이다.

행 단위 비교는 `(a, b) IN (SELECT x, y ...)` 로 쓴다. 두 컬럼을 문자열로 이어 붙여 비교하는 방식은 `('1', '23')` 과 `('12', '3')` 을 구분하지 못하고 인덱스도 쓰지 못한다. 스칼라 자리에 두 컬럼을 넣으면 `subquery must return only one column` 오류다.

## 7. LATERAL: FROM 절에서 바깥을 참조하기

파생 테이블은 옆 테이블의 컬럼을 볼 수 없다. `LATERAL` 을 붙이면 왼쪽 행마다 서브쿼리를 평가하고 여러 행과 여러 컬럼을 돌려받는다. 부서별 급여 상위 3명이 대표적이다.

```sql
SELECT d.id, t.*
FROM dept d
CROSS JOIN LATERAL (
    SELECT e.id, e.sal
    FROM emp e
    WHERE e.dept_id = d.id
    ORDER BY e.sal DESC
    LIMIT 3
) t;
```

| 방식 | 인덱스에서 읽은 행 | 실행 시간 |
|---|---|---|
| `LATERAL` + `LIMIT 3` | 부서당 3행, 약 3,000 | 5.8 ms |
| `ROW_NUMBER() <= 3` | 100,000 | 27.3 ms |

윈도우 함수도 PostgreSQL 의 `Run Condition` 덕분에 번호 매기기를 일찍 멈추지만 인덱스는 끝까지 읽는다. 그룹이 적고 그룹당 행이 많을수록 `LATERAL` 이 유리하다. 반대로 그룹 수가 전체 행 수에 가깝거나 `(dept_id, sal DESC)` 인덱스가 없으면 윈도우 함수가 낫다.

`CROSS JOIN LATERAL` 은 결과가 없는 부서를 버린다. 빈 부서도 남기려면 `LEFT JOIN LATERAL (...) ON true` 로 쓴다. 이 경우 부서 1,001개가 모두 나왔다.

Oracle 은 12c 부터 `LATERAL` 과 `CROSS APPLY`, `OUTER APPLY` 를, MySQL 은 8.0.14 부터 `LATERAL` 을 지원한다. Oracle 에서는 `LIMIT` 대신 `FETCH FIRST 3 ROWS ONLY` 를 쓴다.

## 8. 코드명 조회용 스칼라 서브쿼리

목록 화면에서 코드 이름을 붙일 때 `SELECT` 절에 스칼라 서브쿼리를 늘어놓는 습관이 있다. 10만 행에 부서명 하나를 붙인 결과다.

| 방식 | 부서 조회 횟수 | 실행 시간 |
|---|---|---|
| 스칼라 서브쿼리 | 100,000 | 127.4 ms |
| `LEFT JOIN` (해시 조인) | 1 (전체 스캔) | 11.9 ms |
| `LEFT JOIN LATERAL ... LIMIT 1` (Memoize) | 1,000 | 19.6 ms |

PostgreSQL 은 스칼라 서브쿼리의 결과를 입력값별로 캐시하지 않는다. `LATERAL` 로 바꾸면 `Memoize` 노드가 붙어 99,000번이 캐시에서 해결됐다. Oracle 은 스칼라 서브쿼리 캐싱이 있어 같은 입력값의 반복 실행을 줄이는 것으로 알려져 있다. Oracle 에서 문제없던 쿼리를 PostgreSQL 로 옮기면 느려지는 원인 중 하나다. 조인으로 바꿀 때는 `LEFT JOIN` 을 써야 코드가 없는 행이 남고, 코드 테이블의 키가 유일해야 행이 불어나지 않는다.

## 9. CTE 는 최적화 경계가 될 수 있다

PostgreSQL 12 부터 한 번만 참조되는 CTE 는 본문에 합쳐진다. `WITH c AS (SELECT * FROM emp) SELECT * FROM c WHERE id = 5` 는 기본 키 인덱스를 타고 0.016 ms 에 끝났다. `AS MATERIALIZED` 를 붙이면 10만 행을 먼저 만들고 거르느라 16 ms 가 걸렸다.

두 번 이상 참조하면 기본값이 구체화다. 집계 CTE 를 자기 조인한 쿼리에서 바깥의 `dept_id = 5` 조건이 안으로 들어가지 못하고 1,000개 그룹을 모두 만든 뒤 999개를 버렸다. 무거운 계산을 한 번만 하려는 목적이라면 이 동작이 맞고, 조건으로 크게 줄어드는 경우라면 CTE 안에 조건을 직접 넣거나 `NOT MATERIALIZED` 를 붙인다.

## 10. 고르는 순서

| 필요한 것 | 형태 |
|---|---|
| 존재 여부 | `EXISTS` / `NOT EXISTS` |
| 그룹별 집계 하나 | 집계 후 `LEFT JOIN` + `COALESCE` |
| 그룹별 상위 N | `LATERAL` + 인덱스, 없으면 `ROW_NUMBER` |
| 코드명 붙이기 | `LEFT JOIN` |
| 전체 기준값 하나 | 비상관 스칼라 서브쿼리 |

느린 쿼리를 받으면 먼저 `EXPLAIN (ANALYZE)` 에서 `SubPlan` 과 큰 `loops` 를 찾는다. 재작성한 뒤에는 행 수와 함께 빈 그룹의 값이 0 인지 NULL 인지도 대조한다. 별칭 없는 컬럼이 서브쿼리에 남아 있으면 성능보다 먼저 고친다.

## 참고

- PostgreSQL 16, Subquery Expressions: https://www.postgresql.org/docs/16/functions-subquery.html
- PostgreSQL 16, Scalar Subqueries: https://www.postgresql.org/docs/16/sql-expressions.html
- PostgreSQL 16, LATERAL Subqueries: https://www.postgresql.org/docs/16/queries-table-expressions.html
- PostgreSQL 16, CTE Materialization: https://www.postgresql.org/docs/16/queries-with.html
- MySQL 8.0, Lateral Derived Tables: https://dev.mysql.com/doc/refman/8.0/en/lateral-derived-tables.html
- Oracle Database 19c SQL Language Reference, SELECT: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html
