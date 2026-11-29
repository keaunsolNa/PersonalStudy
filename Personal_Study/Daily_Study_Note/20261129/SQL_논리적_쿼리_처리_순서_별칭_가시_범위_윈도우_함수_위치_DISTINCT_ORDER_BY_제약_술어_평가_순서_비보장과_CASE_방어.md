Notion 원본: https://www.notion.so/4275a06fd6d3816d9f15c84d6149a76f

# SQL 논리적 쿼리 처리 순서: 별칭 가시 범위와 DBMS 차이, 윈도우 함수가 WHERE 에 올 수 없는 이유, DISTINCT·ORDER BY 제약, 함수 종속 GROUP BY, 술어 평가 순서 비보장과 CASE·OFFSET 0 방어

> 2026-11-29 신규 주제 · 확장 대상: SQLD(SELECT 문·그룹 함수·윈도우 함수), Oracle(SQL 작성)

## 학습 목표

- SELECT 문의 절이 논리적으로 평가되는 순서로 별칭·집계·윈도우 함수의 사용 가능 위치를 판정한다
- 같은 쿼리가 PostgreSQL 과 SQLite 에서 다르게 해석되는 지점을 실행 결과로 구분한다
- DISTINCT 와 ORDER BY, GROUP BY 와 SELECT 목록 사이의 제약을 에러 메시지로 확인한다
- 술어 평가 순서에 의존한 쿼리가 실패하는 조건을 재현하고 CASE·구체화 경계로 방어한다

## 1. 작성 순서와 평가 순서

SELECT 문은 `SELECT` 로 시작하지만 의미상 가장 먼저 평가되는 절은 `FROM` 이다. 어떤 이름을 어느 절에서 쓸 수 있는지는 이 논리적 순서로 결정된다.

| 단계 | 절 | 이 단계가 만드는 것 |
| --- | --- | --- |
| 1 | `FROM`, `JOIN ... ON` | 입력 행 집합 |
| 2 | `WHERE` | 행 필터 |
| 3 | `GROUP BY` | 그룹, 집계 함수 값 |
| 4 | `HAVING` | 그룹 필터 |
| 5 | 윈도우 함수 | 남은 행에 대한 윈도우 값 |
| 6 | `SELECT` 목록 | 출력 열과 별칭 |
| 7 | `DISTINCT` | 출력 행 중복 제거 |
| 8 | `UNION` 등 집합 연산 | 결합된 결과 |
| 9 | `ORDER BY` | 정렬 |
| 10 | `LIMIT`, `OFFSET`, `FETCH` | 행 수 제한 |

논리적 순서는 결과가 이 순서로 처리한 것과 같아야 한다는 뜻이고 실제 실행 순서는 옵티마이저가 정한다. 2~6절은 논리적 순서가 문법에 주는 제약이고 7절은 물리적 순서가 달라서 생기는 문제다.

실행 환경은 PostgreSQL 16.15 와 SQLite 3.53.1 이다. MySQL 과 Oracle 에 대한 서술은 실행하지 않았고 각 공식 문서 기준이다.

```sql
create table emp(id int primary key, name text, dept text, sal int);
insert into emp values
  (1,'kim','dev',500),(2,'lee','dev',700),(3,'park','hr',400),
  (4,'choi','hr',400),(5,'jung','ops',900),(6,'han',null,300);
```

## 2. 별칭의 가시 범위

별칭은 6단계에서 생기므로 표준에서는 그 뒤인 `ORDER BY` 에서만 쓸 수 있다. 구현은 이보다 넓게 허용하고 범위가 제품마다 다르다.

| 별칭을 쓴 위치 | PostgreSQL 16 | SQLite 3.53 |
| --- | --- | --- |
| `SELECT sal*12 AS annual ... WHERE annual > 6000` | `ERROR: column "annual" does not exist` | 통과 |
| `SELECT dept AS d ... GROUP BY d` | 통과 | 통과 |
| `... HAVING cnt > 1` (`count(*) AS cnt`) | `ERROR: column "cnt" does not exist` | 통과 |
| `ORDER BY annual DESC` | 통과 | 통과 |
| `ORDER BY annual + 1 DESC` | `ERROR: column "annual" does not exist` | 통과 |
| `SELECT sal*12 AS annual, annual*0.1 AS bonus` | `ERROR: column "annual" does not exist` | `no such column: annual` |

PostgreSQL 은 `GROUP BY` 에서 출력 열 이름과 순번을 받지만 `HAVING` 에서는 받지 않고, `ORDER BY` 에서도 별칭이 식의 일부가 되면 거부한다. SQLite 는 `WHERE` 와 `HAVING` 에서도 별칭을 풀어 준다. 같은 SELECT 목록 안에서 앞 항목의 별칭을 참조하는 것은 둘 다 거부했다. 목록의 항목들은 서로 독립적으로 평가된다.

문서 기준으로 MySQL 은 `GROUP BY`, `HAVING`, `ORDER BY` 에서 별칭을 허용하고 `WHERE` 에서는 허용하지 않는다. Oracle 19c 는 `ORDER BY` 에서만 허용한다. 여러 DBMS 에서 같은 SQL 을 써야 하면 인라인 뷰로 별칭을 한 단계 아래에서 만든다.

```sql
select * from (select name, sal*12 as annual from emp) t
where annual > 6000 order by annual;   -- lee 8400, jung 10800
```

## 3. 이름이 겹칠 때의 우선순위

별칭이 입력 열 이름과 같으면 절마다 다른 쪽이 선택된다.

```sql
select name, -sal as sal from emp order by sal limit 2;      -- jung -900, lee -700
select name, -sal as sal from emp order by emp.sal limit 2;  -- han -300, park -400
select case when sal >= 500 then 'high' else 'low' end as dept, count(*)
from emp group by dept;
```

`ORDER BY sal` 은 출력 열(부호를 바꾼 값)을 기준으로 정렬했고, `emp.sal` 로 한정하면 입력 열 기준이 됐다. `GROUP BY dept` 는 반대로 입력 열이 우선이다. 세 번째 쿼리는 PostgreSQL 에서 `ERROR: column "emp.sal" must appear in the GROUP BY clause or be used in an aggregate function` 이다. 원래 `dept` 열로 그룹화했기 때문에 `sal` 을 쓰는 CASE 식이 그룹 밖의 열을 참조한 것이 된다. SQLite 는 에러 없이 네 행을 돌려줬다. 입력 열 `dept` 로 네 그룹을 만들고 각 그룹에서 임의의 한 행으로 CASE 를 계산했다. 별칭을 `grade` 로 바꾸면 두 DBMS 모두 `high 3, low 3` 이다.

SQLite 의 `WHERE` 도 입력 열이 우선이다. `select name, -sal as sal from emp where sal > 600` 은 원래 급여가 600 을 넘는 `lee`, `jung` 을 돌려줬다. 별칭을 입력 열과 같은 이름으로 짓지 않는 것이 가장 단순한 회피책이다.

## 4. 집계와 윈도우 함수의 위치

집계 값은 3단계, 윈도우 값은 5단계에서 생긴다. 그보다 앞 단계의 절에서는 쓸 수 없다.

| 쿼리 | PostgreSQL 16 |
| --- | --- |
| `... WHERE count(*) > 1 GROUP BY dept` | `ERROR: aggregate functions are not allowed in WHERE` |
| `... WHERE rank() OVER (ORDER BY sal DESC) <= 2` | `ERROR: window functions are not allowed in WHERE` |
| `... QUALIFY rk <= 2` | `ERROR: syntax error at or near "rk"` |

SQLite 도 각각 `misuse of aggregate function count()`, `misuse of window function rank()` 로 거부했다. 윈도우 결과로 거르려면 인라인 뷰나 CTE 로 한 단계를 더 만든다. 일부 DBMS(Snowflake, BigQuery, Teradata)는 이 용도의 `QUALIFY` 절을 제공하지만 PostgreSQL 16 에는 없다.

```sql
select * from (
  select name, sal, rank() over (order by sal desc) rk from emp
) t where rk <= 2;                      -- jung 900 1, lee 700 2
```

윈도우 함수는 `GROUP BY` 와 `HAVING` 이 끝난 행을 대상으로 한다. 그래서 윈도우 정의 안에 집계 함수를 넣을 수 있다.

```sql
select dept, sum(sal) total, rank() over (order by sum(sal) desc) rk
from emp group by dept having sum(sal) > 300 order by rk;
-- dev 1200 1 / ops 900 2 / hr 800 3
```

부서가 NULL 인 그룹(합계 300)은 `HAVING` 에서 먼저 빠지고 남은 세 그룹에만 순위가 매겨졌다.

`WHERE` 가 윈도우보다 먼저라는 점은 결과를 바꾼다.

```sql
select name, sal, rank() over (order by sal desc) rk from emp where dept = 'hr';
-- park 400 1 / choi 400 1
select * from (
  select name, dept, sal, rank() over (order by sal desc) rk from emp
) t where dept = 'hr';
-- park hr 400 4 / choi hr 400 4
```

첫 쿼리의 순위는 hr 부서 안에서의 순위이고 둘째는 전체 순위다. 전체 순위나 누적 합계에서 일부만 보여주는 화면은 둘째 형태여야 한다. 조회 조건을 `WHERE` 에 추가하는 순간 윈도우의 모집단이 바뀐다.

## 5. DISTINCT 와 ORDER BY, GROUP BY 와 SELECT 목록

`DISTINCT` 는 윈도우 함수까지 계산된 출력 행에 적용된다.

```sql
select distinct dept, row_number() over (order by id) rn from emp where dept = 'dev';
-- dev 1 / dev 2  (중복 제거되지 않음)
select distinct dept, count(*) over (partition by dept) c from emp order by dept;
-- dev 2 / hr 2 / ops 1 / NULL 1
```

`row_number()` 가 행마다 다른 값을 만들어 `DISTINCT` 가 할 일이 없어진다. 둘째 쿼리는 같은 파티션의 행이 같은 값을 가지므로 그룹 집계와 같은 결과가 된다.

`DISTINCT` 뒤의 `ORDER BY` 는 출력 열만 참조할 수 있다.

| 쿼리 | PostgreSQL 16 | SQLite 3.53 |
| --- | --- | --- |
| `SELECT DISTINCT dept FROM emp ORDER BY sal` | `ERROR: for SELECT DISTINCT, ORDER BY expressions must appear in select list` | 통과 (NULL, hr, dev, ops) |
| `SELECT dept FROM emp ORDER BY sal LIMIT 3` | 통과 | 통과 |
| `SELECT dept, name, count(*) FROM emp GROUP BY dept` | `ERROR: column "emp.name" must appear in the GROUP BY clause or be used in an aggregate function` | 통과 (그룹당 임의의 name) |
| `SELECT id, name, count(*) FROM emp GROUP BY id` | 통과 | 통과 |

중복을 제거하면 `dev` 한 행이 급여 500 과 700 중 어느 값으로 정렬돼야 하는지 정해지지 않는다. PostgreSQL 은 이를 거부하고 SQLite 는 정의되지 않은 순서로 결과를 낸다. 원하는 기준이 부서별 최소 급여라면 `GROUP BY dept ORDER BY min(sal)` 로 의도를 적어야 한다.

`GROUP BY` 에 없는 열을 SELECT 하는 것도 같은 종류의 문제다. PostgreSQL 은 그룹 키가 기본 키여서 나머지 열이 함수적으로 결정되는 경우(넷째 줄)만 허용한다. MySQL 은 `ONLY_FULL_GROUP_BY` 모드가 꺼져 있으면 SQLite 처럼 임의의 값을 돌려준다(문서 기준).

집계만 있는 쿼리와 `GROUP BY` 가 있는 쿼리는 빈 입력에서 행 수가 다르다. `select count(*) from emp where false` 는 0 이 담긴 한 행이고, `select dept, count(*) from emp where false group by dept` 는 0행이다. 단건 조회로 매핑한 코드에서 후자는 null 이 된다. `select count(*) from emp limit 0` 도 0행이다. `LIMIT` 은 집계가 끝난 뒤에 적용된다.

## 6. WHERE 와 HAVING

집계를 쓰지 않는 조건은 두 절 어디에 써도 결과가 같다. PostgreSQL 은 이를 알고 `HAVING` 의 비집계 조건을 스캔 단계로 내린다.

```sql
explain (costs off) select dept, count(*) from emp group by dept having dept <> 'hr';
```

```text
HashAggregate
  Group Key: dept
  ->  Seq Scan on emp
        Filter: (dept <> 'hr'::text)
```

`WHERE dept <> 'hr'` 로 쓴 쿼리와 계획이 동일했다. 모든 옵티마이저가 이 변환을 한다는 보장은 없으므로 행 조건은 `WHERE`, 그룹 조건은 `HAVING` 에 적는다.

## 7. 술어 평가 순서는 보장되지 않는다

`WHERE a AND b` 에서 `a` 가 먼저 평가된다는 보장은 없다. 문자열 열에 숫자와 문자가 섞인 테이블로 확인했다.

```sql
create table kv(kind text, val text);
insert into kv values ('num','10'),('num','3'),('txt','abc');
create function is_num(t text) returns boolean language plpgsql immutable
as $$ begin return t ~ '^[0-9]+$'; end $$;
```

| 쿼리 | 결과 |
| --- | --- |
| `WHERE kind = 'num' AND val::int > 5` | 통과 (num 10) |
| `WHERE val::int > 5 AND kind = 'num'` | 통과 (num 10) |
| `WHERE is_num(val) AND val::int > 5` | `ERROR: invalid input syntax for type integer: "abc"` |
| `FROM (SELECT * FROM kv WHERE is_num(val)) s WHERE val::int > 5` | 같은 ERROR |
| `WHERE CASE WHEN is_num(val) THEN val::int > 5 ELSE false END` | 통과 |
| `WITH s AS MATERIALIZED (... WHERE is_num(val)) SELECT * FROM s WHERE val::int > 5` | 통과 |
| `FROM (SELECT * FROM kv WHERE is_num(val) OFFSET 0) s WHERE val::int > 5` | 통과 |

둘째 줄은 위험한 캐스트를 먼저 적었는데도 통과했다. 계획의 필터는 `((kind = 'num'::text) AND ((val)::integer > 5))` 로 작성 순서와 반대였다. 플래너가 조건을 추정 비용이 낮은 순으로 다시 배열한다. 셋째 줄이 같은 규칙의 반대 결과다. 사용자 정의 함수는 기본 비용이 높게 잡혀 검사 함수가 뒤로 밀렸고, 계획은 `(((val)::integer > 5) AND is_num(val))` 였다. 검사를 먼저 적어도 캐스트가 먼저 실행된다.

서브쿼리로 감싸는 것은 방어가 되지 않는다. 플래너가 서브쿼리를 평탄화해 두 조건을 같은 스캔의 필터로 합친다. 평가 순서를 강제하는 수단은 세 가지가 통과했다. `CASE` 는 조건이 참인 분기만 평가한다. `MATERIALIZED` CTE 와 `OFFSET 0` 은 평탄화를 막는 경계다. `OFFSET 0` 의 계획은 안쪽 `Seq Scan` 에 `Filter: is_num(val)`, 바깥 `Subquery Scan` 에 `Filter: ((s.val)::integer > 5)` 로 나뉘었다.

`CASE` 에도 한계가 있다. 상수 식은 계획 단계에서 미리 계산된다.

```sql
select case when x > 0 then x else 1/0 end from d limit 1;  -- ERROR: division by zero
```

`ELSE` 분기가 실행될 행이 없어도 `1/0` 이 상수 접기 중에 평가된다. 0 으로 나누기는 `10 / nullif(x, 0)` 처럼 식 자체를 안전하게 만든다. 변환 가능 여부는 PostgreSQL 16 의 `pg_input_is_valid(val, 'integer')` 로 확인할 수 있다. `'abc'` 에 false, `'10'` 에 true 를 돌려줬고 `CASE` 와 함께 쓰면 위 쿼리가 통과했다. Oracle 은 `VALIDATE_CONVERSION` 과 `TO_NUMBER(val DEFAULT NULL ON CONVERSION ERROR)` 를 제공한다(12.2 부터, 문서 기준).

## 8. 점검표

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| `WHERE`·`HAVING` 에서 별칭을 못 찾음 | 별칭은 SELECT 목록 단계에서 생김 | 인라인 뷰·CTE 로 한 단계 내린다 |
| DBMS 를 바꾸니 그룹 결과가 달라짐 | 별칭과 입력 열 이름 충돌 | 별칭을 입력 열과 다르게 짓는다 |
| 윈도우 함수 조건이 거부됨 | 윈도우는 `WHERE`·`HAVING` 뒤에 계산 | 서브쿼리에서 계산 후 바깥에서 필터 |
| 조건을 추가하니 순위·누계가 바뀜 | `WHERE` 가 윈도우 모집단을 줄임 | 윈도우 계산을 안쪽에 두고 바깥에서 필터 |
| `DISTINCT` 가 중복을 못 줄임 | 행마다 다른 윈도우 값이 포함됨 | 윈도우 열 제거 또는 `GROUP BY` |
| `DISTINCT` + `ORDER BY` 에러 | 정렬 기준이 출력 열이 아님 | `GROUP BY` 와 집계로 정렬 기준 명시 |
| 검사 조건이 있는데 변환 에러 | 술어 재배열, 서브쿼리 평탄화 | `CASE`, 안전 변환 함수, `MATERIALIZED`·`OFFSET 0` |
| 집계 쿼리 결과가 null | `GROUP BY` 가 있으면 빈 입력에 0행 | 전체 집계로 바꾸거나 호출부에서 0행 처리 |

## 참고

- PostgreSQL 16 Documentation, SELECT: https://www.postgresql.org/docs/16/sql-select.html
- PostgreSQL 16 Documentation, 4.2.14 Expression Evaluation Rules: https://www.postgresql.org/docs/16/sql-expressions.html
- PostgreSQL 16 Documentation, 3.5 Window Functions: https://www.postgresql.org/docs/16/tutorial-window.html
- PostgreSQL 16 Documentation, 7.8 WITH Queries (MATERIALIZED): https://www.postgresql.org/docs/16/queries-with.html
- SQLite Documentation, SELECT: https://www.sqlite.org/lang_select.html
- MySQL 8.4 Reference Manual, Problems with Column Aliases: https://dev.mysql.com/doc/refman/8.4/en/problems-with-alias.html
- MySQL 8.4 Reference Manual, MySQL Handling of GROUP BY: https://dev.mysql.com/doc/refman/8.4/en/group-by-handling.html
- Oracle Database 19c SQL Language Reference, SELECT: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html
