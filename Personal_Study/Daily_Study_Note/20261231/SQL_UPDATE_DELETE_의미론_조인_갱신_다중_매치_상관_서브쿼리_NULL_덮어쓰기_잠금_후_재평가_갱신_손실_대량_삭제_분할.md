Notion 원본: https://www.notion.so/4475a06fd6d381049fe4c95c00b40eb5

# SQL UPDATE·DELETE 의미론: 갱신 전 값 참조, 조인 갱신의 다중 매치, 상관 서브쿼리의 NULL 덮어쓰기, 잠금 대기 후 재평가와 갱신 손실, 불필요한 갱신 비용, 대량 삭제 분할

> 2026-12-31 신규 주제 · 확장 대상: Oracle, SQLD(DML)

## 학습 목표

- `SET` 절의 식이 어느 시점의 값을 읽는지 DBMS 별로 구분한다.
- 조인 갱신이 조용히 임의의 값을 고르는 경우를 찾아 막는다.
- 동시 갱신에서 안전한 문장과 갱신 손실이 나는 문장을 구분한다.
- 대량 갱신과 삭제를 비용에 맞게 나눈다.

## 1. 확인 환경

PostgreSQL 16.16 에서 실행했다. Oracle 과 MySQL 동작은 실행하지 않았고 공식 문서와 일반 지식에 근거하며, 해당 문장에 표시했다. 예제 테이블은 다음과 같다.

```sql
CREATE TABLE emp (id int PRIMARY KEY, dept int, sal int, bonus int);
INSERT INTO emp VALUES (1,10,100,5), (2,10,200,6), (3,20,300,7), (4,NULL,400,8);

CREATE TABLE src (emp_id int, v int);
INSERT INTO src VALUES (1,11), (1,12), (2,21);   -- emp_id 1 이 두 건
```

## 2. SET 의 오른쪽은 갱신 전 행을 읽는다

```sql
UPDATE emp SET sal = bonus, bonus = sal WHERE id = 1 RETURNING sal, bonus;
-- 5, 100
```

임시 변수 없이 두 컬럼이 바뀐다. 표준 SQL 에서 모든 대입은 갱신 전 값을 동시에 읽는다. Oracle 도 같다(일반 지식).

MySQL 은 다르다. 공식 문서는 단일 테이블 `UPDATE` 의 대입이 일반적으로 왼쪽에서 오른쪽으로 평가되고, 이미 바뀐 컬럼은 바뀐 값을 읽는다고 적는다. 위 문장을 MySQL 에서 실행하면 두 컬럼 모두 5가 된다. `SET amount = amount - 10, status = CASE WHEN amount = 0 THEN 'EMPTY' END` 같은 문장은 PostgreSQL 에서는 차감 전 금액을, MySQL 에서는 차감 후 금액을 본다. 두 DB 를 오가는 코드라면 오른쪽에 같은 식을 다시 적어 순서에 의존하지 않게 한다.

문장 안의 서브쿼리도 문장 시작 시점의 스냅샷을 읽는다.

```sql
UPDATE emp SET sal = (SELECT max(sal) FROM emp) + 1;
-- 네 행 모두 401
```

행을 하나 고칠 때마다 최댓값이 올라가 401, 402, 403 이 되지 않는다. 번호를 순서대로 매기려면 `row_number()` 를 계산한 서브쿼리와 조인해야 한다.

CTE 안에 수정문을 넣어도 스냅샷은 하나다. `WITH a AS (UPDATE emp SET sal = sal + 1 WHERE id = 2 RETURNING sal) SELECT ...` 에서 바깥이 `emp` 를 직접 읽으면 201 이 아니라 200 이 나왔다. 바뀐 값이 필요하면 `a` 를 읽는다. 같은 행을 두 CTE 에서 갱신하면 하나만 적용된다. +1 과 +100 을 함께 넣었더니 결과는 201 이고 두 번째 `RETURNING` 은 비어 있었다. 오류도 경고도 없다.

## 3. 조인 갱신에서 여러 건이 맞으면

```sql
UPDATE emp e SET sal = s.v FROM src s WHERE s.emp_id = e.id;
-- id 1 의 sal 은 11
```

`src` 에 1번이 두 건 있는데 오류가 없다. 갱신 건수도 2로 정상처럼 보인다. 원본을 `v` 내림차순으로 저장한 테이블로 바꾸자 같은 문장이 12를 골랐다. 어느 행이 이길지는 물리 순서와 실행 계획이 정하고 문서는 예측할 수 없다고 적는다. 개발 데이터에서는 맞고 통계가 바뀐 운영에서 달라지는 유형이다.

문장마다 반응이 다르다.

| 문장 | 중복 매치의 결과 |
|---|---|
| PostgreSQL `UPDATE ... FROM` | 하나를 임의로 적용, 오류 없음 |
| PostgreSQL `MERGE` | `cannot affect row a second time` 오류 |
| 상관 서브쿼리 | `more than one row returned by a subquery` 오류 |
| Oracle `MERGE` | ORA-30926 (문서) |
| Oracle 조인 뷰 갱신 | 키 보존이 보장되지 않으면 ORA-01779 (문서) |
| `DELETE ... USING` | 한 번만 삭제, 결과는 같음 |

Oracle 의 ORA-01779 는 데이터가 아니라 유일 제약의 유무로 판단한다. 실제로 중복이 없어도 유일 키가 없으면 거절된다. 21c 부터는 이 제한이 풀려 실행 시점 검사로 바뀌었다고 문서가 적으므로, 19c 에서 막히던 문장이 상위 버전에서는 데이터에 따라 실패할 수 있다.

PostgreSQL 에서는 직접 막아야 한다. 규칙이 있으면 원본을 한 건으로 줄여 놓고 조인한다.

```sql
UPDATE emp e
SET sal = s.v
FROM (
	SELECT DISTINCT ON (emp_id) emp_id, v
	FROM src
	ORDER BY emp_id, v DESC
) s
WHERE s.emp_id = e.id
  AND e.sal IS DISTINCT FROM s.v;
```

규칙이 없다면 중복은 데이터 오류다. `GROUP BY emp_id HAVING count(*) > 1` 을 먼저 실행해 건수가 있으면 중단하거나, 오류를 내 주는 `MERGE` 를 쓴다.

## 4. 상관 서브쿼리는 맞지 않는 행을 NULL 로 만든다

Oracle 이나 표준 SQL 에 익숙하면 이렇게 쓴다.

```sql
UPDATE emp e
SET sal = (SELECT s.v FROM src s WHERE s.emp_id = e.id AND s.v <> 12);
```

| id | 실행 전 | 실행 후 |
|---|---|---|
| 1 | 100 | 11 |
| 2 | 200 | 21 |
| 3 | 300 | NULL |
| 4 | 400 | NULL |

`WHERE` 가 없으므로 모든 행이 대상이고, 짝이 없는 행의 서브쿼리는 0행이라 NULL 이다. 급여 두 건이 사라졌다. 컬럼이 `NOT NULL` 이면 오류로 드러나지만 아니면 조용하다. 대상을 제한하는 조건을 서브쿼리와 같은 모양으로 한 번 더 적어야 한다.

```sql
UPDATE emp e
SET sal = (SELECT max(s.v) FROM src s WHERE s.emp_id = e.id)
WHERE EXISTS (SELECT 1 FROM src s WHERE s.emp_id = e.id);
```

`NVL(서브쿼리, sal)` 로 감싸는 방법도 결과는 같지만 바뀌지 않는 행까지 모두 갱신한다. 비용은 6절에서 본다. 원본의 값이 실제로 NULL 인 경우를 구분하지 못한다는 문제도 있다.

`FROM` 에 대상 테이블을 다시 적는 실수도 전체 갱신으로 이어진다.

```sql
UPDATE emp SET sal = 0 FROM emp x WHERE x.id = 1;            -- 4건 모두 0
UPDATE emp SET sal = 0 FROM emp x WHERE x.id = emp.id AND x.id = 1;   -- 1건
```

SQL Server 에서는 `FROM` 에 적은 테이블이 갱신 대상을 가리키지만 PostgreSQL 에서는 별개의 자기 조인이다. 대상과 잇는 조건이 없어 카티션 곱이 된다.

## 5. 잠금을 기다린 뒤 무엇을 다시 계산하는가

잔액 100 인 행에서 세션 1이 60을 빼고 커밋 전에 2초 멈춘다. 그 사이 세션 2가 같은 행을 갱신하려고 기다린다. 격리 수준은 `READ COMMITTED` 다.

```sql
-- 안전: 0건 갱신
UPDATE acc SET bal = bal - 60 WHERE id = 1 AND bal >= 60;

-- 갱신 손실: 결과 40, 두 번 출금했는데 한 번만 반영
UPDATE acc SET bal = (SELECT bal FROM acc WHERE id = 1) - 60 WHERE id = 1;
```

첫 문장은 잠금이 풀리면 최신 행으로 `WHERE` 를 다시 평가한다. 잔액이 40이므로 조건에서 탈락한다. `SET` 의 `bal` 도 최신 값을 읽는다. 두 번째는 서브쿼리가 문장 시작 시점의 100 을 이미 읽어 두었고 다시 실행하지 않는다. 100 - 60 = 40 이 그대로 저장된다. 애플리케이션에서 잔액을 `SELECT` 하고 계산한 값을 `UPDATE` 하는 코드와 같은 결함이 문장 하나 안에서 생긴 것이다.

재평가에는 비대칭도 있다. 세션 1이 1번 행의 잔액을 100 에서 5로, 2번을 5에서 100 으로 바꾸는 동안 세션 2가 `WHERE bal = 100` 으로 갱신을 시도했다. 결과는 0건이었다. 1번은 기다렸다가 탈락했고, 2번은 스냅샷에서 5였으므로 처음부터 후보가 아니었다. 문장 전후 어느 시점에도 잔액 100 인 행이 하나 있었는데 놓친다. 상태값을 조건으로 작업을 집어 가는 배치라면 한 번에 다 처리된다고 가정하지 말고 반복 실행한다.

`REPEATABLE READ` 에서는 재평가하지 않고 `could not serialize access due to concurrent update` 로 실패한다. 트랜잭션을 처음부터 재시도하는 코드가 있어야 한다.

실무 규칙은 단순하다. 조건과 계산을 갱신 대상 행의 컬럼으로 직접 쓰고, 영향받은 건수를 확인한다. MyBatis 나 JDBC 의 반환값이 0이면 잔액 부족이나 경합으로 처리한다.

## 6. 값이 같아도 갱신은 갱신이다

`UPDATE emp SET sal = sal WHERE id = 2` 뒤에 행의 물리 위치 `ctid` 가 `(0,2)` 에서 `(0,29)` 로 바뀌었다. PostgreSQL 은 값을 비교하지 않고 새 버전을 쓴다. 100만 건, 135MB 테이블로 비용을 쟀다.

| 문장 | 시간 | 결과 |
|---|---|---|
| `SET st = st` 전체 | 4.6초 | 테이블 269MB 로 증가 |
| `SET st = 1 WHERE id % 2 = 1`, 이미 전부 1 | 3.1초 | 50만 건 갱신 |
| 위 문장에 `AND st IS DISTINCT FROM 1` | 0.09초 | 0건 |

매일 도는 동기화 배치가 바뀌지 않은 행까지 덮어쓰고 있다면 조건 한 줄로 대부분이 사라진다. `<>` 대신 `IS DISTINCT FROM` 을 쓰는 이유는 NULL 이다. 현재 값이 NULL 이면 `st <> 1` 은 참이 되지 않아 갱신에서 빠진다. Oracle 19c 에는 이 연산자가 없어 `DECODE(st, 1, 0, 1) = 1` 로 NULL 까지 비교하는 관용구를 쓴다(일반 지식). MySQL 은 값이 같으면 실제로 갱신하지 않는다고 문서가 적는다.

줄일 때 확인할 점도 있다. `updated_at` 을 채우는 트리거나 변경 이력, CDC 가 "배치가 이 행을 확인했다"는 신호로 쓰이고 있었다면 의미가 바뀐다.

바뀌기 전 값이 필요하면 PostgreSQL 16 에서는 `FOR UPDATE` 로 먼저 읽은 CTE 와 조인한다. 200 에서 400 으로 바뀐 기록을 한 문장으로 얻었다. 18 부터는 `RETURNING old.sal, new.sal` 을 쓸 수 있다.

## 7. 대량 삭제는 한 번에, 또는 키 범위로

30만 건을 지우는 세 방법을 비교했다.

| 방법 | 시간 |
|---|---|
| `DELETE` 한 번 (롤백으로 측정) | 159ms |
| 기본 키 범위로 1만 건씩, 매번 커밋 | 238ms |
| `ctid` 를 `LIMIT` 으로 뽑아 1만 건씩 | 479ms |

나눌수록 총 시간은 늘어난다. 그래도 나누는 이유는 잠금을 오래 잡지 않고, 복제 지연과 재시도 비용을 줄이고, 중간에 정리 작업이 끼어들 틈을 주기 위해서다. 한 번에 지워도 되는 새벽 배치라면 나눌 이유가 없다.

PostgreSQL 은 `DELETE ... LIMIT` 을 지원하지 않아 구문 오류가 난다. 조건에 맞는 것을 매번 앞에서부터 찾는 방식은 이미 지운 행의 흔적을 다시 훑는다. 키 범위로 전진하면 그 비용이 없다.

```sql
CREATE PROCEDURE purge_by_key(batch int) LANGUAGE plpgsql AS $$
DECLARE
	lo int := 0;
	hi int;
BEGIN
	LOOP
		SELECT max(id) INTO hi
		FROM (SELECT id FROM q WHERE id > lo ORDER BY id LIMIT batch) s;
		EXIT WHEN hi IS NULL;
		DELETE FROM q WHERE id > lo AND id <= hi AND st = 'old';
		lo := hi;
		COMMIT;
	END LOOP;
END $$;
```

지운 공간은 바로 돌아오지 않는다. 269MB 테이블에서 `id` 기준 앞쪽 절반을 지우고 `VACUUM` 까지 했지만 크기는 그대로 269MB 였다. 빈 공간은 재사용될 뿐 파일 끝이 비어야 줄어든다. Oracle 에서 `DELETE` 후 고수위선이 내려가지 않아 전체 스캔이 빨라지지 않는 것과 같은 현상이다(일반 지식). 기간별로 지우는 테이블은 파티션을 떼어 내는 설계가 맞다.

## 8. TRUNCATE 는 빠른 DELETE 가 아니다

| 항목 | PostgreSQL | Oracle (문서·일반 지식) |
|---|---|---|
| 롤백 | 가능 | 불가, 암묵적 커밋 |
| 앞선 미커밋 작업 | 유지 | 함께 커밋됨 |
| 참조하는 외래 키 | 자식이 비어도 오류 | 활성 외래 키가 있으면 오류 |
| 시퀀스 | 기본은 유지, `RESTART IDENTITY` 로 초기화 | 별도 처리 |
| 행 트리거 | 실행 안 됨 | 실행 안 됨 |

PostgreSQL 에서 `TRUNCATE` 후 롤백하자 두 건이 돌아왔다. 테스트 초기화 코드를 Oracle 로 옮길 때는 이 차이 때문에 롤백 기반 격리가 깨진다. `CASCADE` 는 참조하는 테이블까지 비우므로 운영 스크립트에 습관적으로 붙이지 않는다.

지우면서 보관하려면 한 문장으로 묶는다. 삭제한 행과 옮긴 행이 어긋날 수 없다.

```sql
WITH d AS (DELETE FROM emp WHERE dept = 10 RETURNING *)
INSERT INTO emp_archive SELECT * FROM d;
```

`INSERT ... SELECT` 와 `DELETE` 를 같은 조건으로 따로 실행하면 `READ COMMITTED` 에서는 두 문장 사이에 들어온 행이 보관되지 않고 지워진다.

## 9. 유일 제약과 실행 전 점검

`UPDATE u SET n = n + 1` 은 유일 컬럼에서 실패했다. 1을 2로 바꾸는 순간 아직 바뀌지 않은 2와 부딪힌다. PostgreSQL 은 기본 유일 제약을 행마다 검사하기 때문이다. `DEFERRABLE` 로 선언하면 문장이 끝날 때 검사해 성공한다. Oracle 은 문장 단위로 검사하므로 선언 없이도 된다(일반 지식).

운영에서 직접 실행하는 갱신은 순서를 고정해 두면 사고가 준다.

```sql
BEGIN;
SELECT count(*) FROM emp e WHERE EXISTS (SELECT 1 FROM src s WHERE s.emp_id = e.id);
UPDATE emp e SET sal = ... WHERE EXISTS (...);   -- 건수가 위와 같은지 확인
SELECT count(*) FROM emp WHERE sal IS NULL;      -- 뜻밖의 NULL 확인
COMMIT;   -- 다르면 ROLLBACK
```

리뷰할 때 볼 항목은 다섯이다. 원본의 조인 키가 유일한가, 짝이 없는 행은 어떻게 되는가, 계산이 대상 행의 컬럼을 직접 읽는가, 바뀌지 않는 행을 걸렀는가, 영향받은 건수를 확인하는가.

## 참고

- PostgreSQL 16, UPDATE: https://www.postgresql.org/docs/16/sql-update.html
- PostgreSQL 16, Transaction Isolation: https://www.postgresql.org/docs/16/transaction-iso.html
- PostgreSQL 16, Data-Modifying Statements in WITH: https://www.postgresql.org/docs/16/queries-with.html
- PostgreSQL 16, TRUNCATE: https://www.postgresql.org/docs/16/sql-truncate.html
- PostgreSQL 18, Returning Data from Modified Rows: https://www.postgresql.org/docs/18/dml-returning.html
- MySQL 8.0, UPDATE Statement: https://dev.mysql.com/doc/refman/8.0/en/update.html
- Oracle, ORA-01779: https://docs.oracle.com/error-help/db/ora-01779
- Oracle, ORA-30926: https://docs.oracle.com/error-help/db/ora-30926
