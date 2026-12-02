Notion 원본: https://www.notion.so/42a5a06fd6d381179ec4cfcb1b83dd8e

# SQL UPSERT 의미론: INSERT ON CONFLICT 와 MERGE 의 차이, 충돌 대상 유일 키 선택, 동시 실행 경합과 유일 키 위반, 같은 행 중복 갱신 에러, MySQL ON DUPLICATE KEY UPDATE 와 Oracle MERGE 제약

> 2026-12-03 신규 주제 · 확장 대상: Oracle(MERGE 문), SQLD(DML), ORM(저장 시 존재 확인)

## 학습 목표

- "조회 후 없으면 INSERT" 가 깨지는 순서를 두 세션으로 재현하고, 유일 키 충돌 감지에 기반한 구문으로 바꾼다.
- `ON CONFLICT` 의 충돌 대상(arbiter) 유일 인덱스를 직접 지정하고, 다른 유일 키에서 나는 23505 를 구분한다.
- `ON CONFLICT DO UPDATE` 와 `MERGE` 의 동시성 보장 차이를 에러 코드로 구별하고 재시도 대상을 정한다.
- MySQL `ON DUPLICATE KEY UPDATE`, Oracle `MERGE` 의 제약을 공식 문서 기준으로 정리한다.

검증 범위: 1~6절은 PostgreSQL 16.15 에서 전부 실행한 실제 출력이다. MySQL(7절), Oracle(8절)은 **미검증(공식 문서 기준)** 이다.

## 1. 조회 후 INSERT 경합

존재 확인 `SELECT` 와 `INSERT` 사이에는 다른 트랜잭션이 끼어든다. READ COMMITTED 에서 커밋되지 않은 행은 보이지 않으므로 두 세션 모두 "없음" 을 본다.

```sql
CREATE TABLE account_balance (
  account_id bigint PRIMARY KEY,
  balance    numeric(18,2) NOT NULL,
  updated_at timestamptz NOT NULL DEFAULT now()
);
-- 세션 A, B 가 같은 순서로 실행. A 는 INSERT 2초 뒤 COMMIT
BEGIN;
SELECT count(*) FROM account_balance WHERE account_id = 10;  -- A: 0, B: 0
INSERT INTO account_balance (account_id, balance) VALUES (10, 100);
COMMIT;
```

B 의 `INSERT` 는 약 1.3초 대기하다가 A 가 커밋하자 실패했다.

```
ERROR:  23505: duplicate key value violates unique constraint "account_balance_pkey"
```

애플리케이션의 존재 확인은 중복 방지 수단이 아니며, 유일 제약만이 최종 방어선이다.

## 2. INSERT ... ON CONFLICT DO UPDATE 의 원자성

`ON CONFLICT` 는 유일 인덱스 충돌을 감지한 시점에 같은 문장 안에서 UPDATE 로 전환한다. `EXCLUDED` 는 삽입하려던 행, 테이블명(또는 별칭)은 기존 행을 가리킨다.

```sql
CREATE TABLE daily_stat (
  id        bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  stat_date date NOT NULL,
  metric    text NOT NULL,
  cnt       bigint NOT NULL DEFAULT 0,
  deleted   boolean NOT NULL DEFAULT false
);
CREATE UNIQUE INDEX daily_stat_uq ON daily_stat (stat_date, metric);

INSERT INTO daily_stat (stat_date, metric, cnt) VALUES ('2026-12-03','login',1)
ON CONFLICT (stat_date, metric) DO UPDATE SET cnt = daily_stat.cnt + EXCLUDED.cnt
RETURNING id, cnt, (xmax = 0) AS inserted;
```

1회차는 `1 | 1 | t`, 2회차는 `1 | 2 | f` 를 반환했고 명령 태그는 둘 다 `INSERT 0 1` 이라 삽입과 갱신을 구분하지 않는다. `xmax = 0` 은 새로 삽입된 튜플에 갱신·잠금 트랜잭션이 기록되지 않았다는 내부 구현에 기대는 방법이며 문서가 보장하는 인터페이스가 아니다.

두 세션이 없는 키 11 에 동시에 upsert 하면(A 는 2초 뒤 커밋) B 는 대기 후 에러 없이 UPDATE 경로로 넘어간다.

```sql
INSERT INTO account_balance AS t (account_id, balance) VALUES (11, 100)
ON CONFLICT (account_id) DO UPDATE SET balance = t.balance + EXCLUDED.balance
RETURNING balance, (xmax = 0) AS inserted;
-- A: 100.00 | t      B(1.28초 대기): 200.00 | f
```

READ COMMITTED 에서 B 의 UPDATE 는 문장 스냅샷에 보이지 않던 A 의 커밋 행을 대상으로 삼는다. B 를 REPEATABLE READ 로 실행하면 보이지 않는 행을 고칠 수 없어 다음 에러로 끝났다. 이 격리 수준부터는 upsert 도 재시도가 필요하다.

```
ERROR:  40001: could not serialize access due to concurrent update
```

## 3. 충돌 대상 유일 키 선택

`ON CONFLICT (cols)` 는 인덱스 이름이 아니라 컬럼 목록으로 유일 인덱스를 추론한다. 일치하는 유일 인덱스가 없으면 계획 단계에서 실패한다.

```
ERROR:  42P10: there is no unique or exclusion constraint matching the ON CONFLICT specification
```

부분 유일 인덱스는 인덱스 조건까지 적어야 추론된다. 조건을 빼면 위와 같은 42P10 이다.

```sql
DROP INDEX daily_stat_uq;
CREATE UNIQUE INDEX daily_stat_live_uq ON daily_stat (stat_date, metric) WHERE NOT deleted;

INSERT INTO daily_stat (stat_date, metric, cnt) VALUES ('2026-12-03','login',1)
ON CONFLICT (stat_date, metric) WHERE NOT deleted
DO UPDATE SET cnt = daily_stat.cnt + 1 RETURNING id, cnt;   -- 1 | 3

DROP INDEX daily_stat_live_uq;   -- 이후 절을 위해 원복
CREATE UNIQUE INDEX daily_stat_uq ON daily_stat (stat_date, metric);
```

지정한 arbiter 가 아닌 유일 키의 충돌은 그대로 에러다.

```sql
CREATE TABLE member (member_id bigint PRIMARY KEY, email text NOT NULL UNIQUE, name text NOT NULL);
INSERT INTO member VALUES (1,'a@example.com','A'), (2,'b@example.com','B');

INSERT INTO member VALUES (3,'b@example.com','C')
ON CONFLICT (member_id) DO UPDATE SET name = EXCLUDED.name;
-- ERROR:  23505: duplicate key value violates unique constraint "member_email_key"

INSERT INTO member VALUES (3,'b@example.com','C')
ON CONFLICT ON CONSTRAINT member_email_key DO UPDATE SET name = EXCLUDED.name
RETURNING *;   -- 2 | b@example.com | C
```

두 번째 문장은 `member_id = 3` 을 넣으려 했는데 `member_id = 2` 행의 이름이 바뀌었다. arbiter 가 "같은 행" 의 정의를 결정하므로 업무 식별자인 유일 키 하나만 지정한다. 대상을 생략한 `ON CONFLICT DO NOTHING` 은 모든 유일 인덱스 충돌을 무시하고(`INSERT 0 0`), `DO UPDATE` 에서 대상을 생략하면 42601 `ON CONFLICT DO UPDATE requires inference specification or constraint name` 이다.

## 4. DO NOTHING·WHERE 와 RETURNING, 시퀀스 공백

`RETURNING` 은 실제로 삽입되거나 갱신된 행만 돌려준다. `DO NOTHING` 으로 건너뛴 행과 `DO UPDATE ... WHERE` 조건이 거짓인 행은 결과에 없다.

```sql
INSERT INTO daily_stat (stat_date, metric, cnt) VALUES ('2026-12-03','login',1)
ON CONFLICT (stat_date, metric) DO NOTHING RETURNING id;   -- (0 rows), INSERT 0 0

INSERT INTO account_balance VALUES (1, 100.00, '2026-12-03 10:00+09');
INSERT INTO account_balance AS t VALUES (1, 50.00, '2026-12-03 09:00+09')
ON CONFLICT (account_id) DO UPDATE
SET balance = EXCLUDED.balance, updated_at = EXCLUDED.updated_at
WHERE t.updated_at < EXCLUDED.updated_at
RETURNING *;                                                -- (0 rows), INSERT 0 0
```

`WHERE` 는 늦게 도착한 과거 이벤트가 최신 값을 덮지 못하게 하는 용도로 쓴다. 더 새로운 시각(11:00)으로 다시 실행하면 `1 | 70.00` 이 반환됐다. 조건이 거짓이어도 충돌 행은 잠긴다고 문서에 명시돼 있다. "있으면 id 조회, 없으면 생성" 은 0행 결과를 처리해야 하며, 아래 형태가 1행(id = 1)을 돌려줬다. 단, 다른 세션의 같은 키 삽입이 문장 시작 뒤에 커밋되면 두 갈래 모두 비어 0행이 된다(두 세션으로 재현). 0행이면 호출 측에서 다시 조회한다.

```sql
WITH ins AS (
  INSERT INTO daily_stat (stat_date, metric) VALUES ('2026-12-03','login')
  ON CONFLICT (stat_date, metric) DO NOTHING RETURNING id
)
SELECT id FROM ins
UNION ALL
SELECT id FROM daily_stat WHERE stat_date = '2026-12-03' AND metric = 'login'
LIMIT 1;
```

기본값(시퀀스)은 충돌 판정 전에 계산된다. `login` 을 삽입 1회, 충돌 3회(DO UPDATE 1, DO NOTHING 2) 실행한 뒤 넣은 `signup` 의 id 는 2 가 아니라 5 였다. 충돌이 잦은 테이블의 키는 `bigint` 로 둔다.

## 5. 같은 행 중복 갱신 에러

한 문장의 입력에 같은 충돌 키가 두 번 들어 있으면 `DO UPDATE` 는 전체가 실패한다.

```sql
INSERT INTO daily_stat (stat_date, metric, cnt)
VALUES ('2026-12-04','login',1), ('2026-12-04','login',2)
ON CONFLICT (stat_date, metric) DO UPDATE SET cnt = daily_stat.cnt + EXCLUDED.cnt;
```

```
ERROR:  21000: ON CONFLICT DO UPDATE command cannot affect row a second time
```

같은 입력을 `DO NOTHING` 으로 실행하면 에러 없이 첫 행만 들어간다(`INSERT 0 1`, cnt = 1). 배치 upsert 는 입력을 충돌 키로 먼저 집계하거나 중복을 제거한다. 아래는 위 행(cnt = 1)에 3 을 더해 `cnt = 4` 를 반환했다.

```sql
INSERT INTO daily_stat (stat_date, metric, cnt)
SELECT stat_date, metric, sum(cnt)
FROM (VALUES ('2026-12-04'::date,'login',1), ('2026-12-04','login',2)) v(stat_date, metric, cnt)
GROUP BY stat_date, metric
ON CONFLICT (stat_date, metric) DO UPDATE SET cnt = daily_stat.cnt + EXCLUDED.cnt
RETURNING id, cnt;
```

## 6. PostgreSQL MERGE 는 원자적 upsert 가 아니다

`MERGE`(15 도입)는 소스와 대상을 조인한 뒤 `WHEN MATCHED` / `WHEN NOT MATCHED` 분기를 위에서부터 평가해 처음 맞는 하나만 실행한다.

```sql
MERGE INTO account_balance t
USING (VALUES (1, 30.00), (2, 500.00)) s(account_id, amount)
ON t.account_id = s.account_id
WHEN MATCHED AND t.balance + s.amount < 0 THEN DO NOTHING
WHEN MATCHED THEN UPDATE SET balance = t.balance + s.amount, updated_at = now()
WHEN NOT MATCHED THEN INSERT (account_id, balance) VALUES (s.account_id, s.amount);
-- MERGE 2   (1 → 100.00, 2 → 500.00)
```

분기 판정은 조인 결과에 따른다. 유일 인덱스 충돌 감지가 아니므로 없는 키에 대한 동시 실행은 둘 다 `NOT MATCHED` 로 판정한다. 키 12 에 대해 A(2초 뒤 커밋), B 가 같은 `MERGE` 를 실행한 결과 B 는 1.29초 대기 후 실패했다.

```
ERROR:  23505: duplicate key value violates unique constraint "account_balance_pkey"
```

행이 이미 있을 때의 동시 `MERGE` 는 B 가 대기 후 최신 행에 갱신을 적용했다(둘 다 `MERGE 1`, 잔액 300.00).

소스가 `(k,10),(k,20)` 일 때 k 가 대상에 있으면 `21000: MERGE command cannot affect row a second time`, 없으면 두 행 모두 INSERT 를 시도해 `23505` 였다.

16.15 에서 `MERGE ... RETURNING` 은 `42601: syntax error at or near "RETURNING"` 이다. `RETURNING` 과 `merge_action()` 은 17 문서에 있으며 미검증이다. ON 절 컬럼을 UPDATE 하는 것은 허용됐다(`SET account_id = 100` → `MERGE 1`).

| 기준 | `ON CONFLICT DO UPDATE` | `MERGE` |
| --- | --- | --- |
| 판정 근거 | 유일 인덱스 충돌 | 조인 조건 |
| 없는 키 동시 실행 | 한쪽 INSERT, 한쪽 UPDATE | 한쪽 23505 |
| 분기 | INSERT 또는 UPDATE/무시 | 조건부 다중 분기, DELETE |

단건 upsert 는 `ON CONFLICT`, 삭제·조건 분기가 필요한 배치 동기화는 `MERGE` 에 23505 재시도를 붙여 쓴다.

## 7. MySQL INSERT ... ON DUPLICATE KEY UPDATE (미검증, 공식 문서 기준)

[공식문서] 충돌 대상을 지정하는 문법이 없다. PRIMARY KEY 를 포함한 어떤 유일 인덱스든 중복이면 UPDATE 로 전환된다. 유일 키가 여러 개인 테이블에서 입력 행이 서로 다른 기존 행들과 각각 충돌하면 그중 한 행만 갱신되며, 매뉴얼은 유일 인덱스가 여러 개인 테이블에 이 구문을 쓰지 말 것을 권한다.

```sql
-- 8.0.19+ 행 별칭. VALUES(col) 은 8.0.20 부터 deprecated
INSERT INTO daily_stat (stat_date, metric, cnt) VALUES ('2026-12-03','login',1) AS new
ON DUPLICATE KEY UPDATE cnt = daily_stat.cnt + new.cnt;
SELECT ROW_COUNT();
```

[공식문서] 영향 행 수는 삽입 1, 갱신 2, 기존 값과 동일해 변경이 없으면 0 이다. `CLIENT_FOUND_ROWS` 플래그로 접속하면 변경 없는 경우가 1 이 된다. AUTO_INCREMENT 값은 UPDATE 로 끝난 시도에서도 소모될 수 있어 번호 공백이 생긴다.

[공식문서] `REPLACE` 는 충돌 행을 DELETE 한 뒤 INSERT 한다. 지정하지 않은 컬럼은 기본값으로 돌아가고 삭제 트리거와 외래 키 `ON DELETE` 동작이 실행된다. `INSERT IGNORE` 는 중복 키뿐 아니라 다른 에러도 경고로 낮춘다. 변환 불가 값은 가장 가까운 값으로 조정되어 들어간다.

독자 검증: 위 문장을 3회 실행해 `ROW_COUNT()` 가 1, 2, 2 인지, `SET cnt = cnt` 로 바꾸면 0 인지, `SHOW CREATE TABLE` 의 `AUTO_INCREMENT` 가 행 수보다 앞서는지 확인한다.

## 8. Oracle MERGE 제약과 JPA save (미검증, 공식 문서 기준)

[공식문서] Oracle 19c 의 upsert 수단은 `MERGE` 뿐이며 판정 근거는 PostgreSQL `MERGE` 와 같이 조인이다. ON 절이 참조한 컬럼은 UPDATE 할 수 없고(ORA-38104), 소스의 여러 행이 대상 한 행에 매칭되면 ORA-30926(unable to get a stable set of rows in the source tables)이다. 19c `MERGE` 문법에는 RETURNING 절이 없어 생성된 키는 별도 조회로 얻는다. `DELETE WHERE` 는 `WHEN MATCHED THEN UPDATE` 에 딸린 절로, 해당 문장이 갱신한 행만 갱신 후 값으로 조건을 평가해 지운다. 없는 키에 대한 동시 `MERGE` 는 둘 다 INSERT 분기로 가서 늦은 쪽이 ORA-00001 을 받을 것으로 예상한다(문서에 명시된 동작은 아님).

```sql
-- Oracle 19c 검증용
CREATE TABLE account_balance (account_id NUMBER PRIMARY KEY, balance NUMBER(18,2) NOT NULL);

MERGE INTO account_balance t   -- 세션 A, B 순서로 실행, A 는 커밋 보류
USING (SELECT 12 AS account_id, 100 AS amount FROM dual) s
ON (t.account_id = s.account_id)
WHEN MATCHED THEN UPDATE SET t.balance = t.balance + s.amount
WHEN NOT MATCHED THEN INSERT (account_id, balance) VALUES (s.account_id, s.amount);
-- 기대: B 대기 → A COMMIT 후 B 에 ORA-00001

MERGE INTO account_balance t   -- 기대: ORA-30926 (A 커밋 후 실행)
USING (SELECT 12 AS account_id, 10 AS amount FROM dual
       UNION ALL SELECT 12, 20 FROM dual) s
ON (t.account_id = s.account_id)
WHEN MATCHED THEN UPDATE SET t.balance = t.balance + s.amount;

-- 위 문장의 SET 을 t.account_id = 100 으로 바꾸면 기대: ORA-38104
```

Spring Data JPA 의 `save()` 는 엔티티가 새것이면 `persist`, 아니면 `merge` 를 호출한다. 새것 여부는 기본적으로 `@Version` 필드나 식별자가 null 인지로 판단한다. 식별자를 직접 할당한 엔티티는 `merge` 로 가서 SELECT 후 INSERT 또는 UPDATE 를 수행하므로 1절과 같은 경합 구조다.

## 9. 점검표

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| 존재 확인 후 INSERT 인데 23505 / ORA-00001 | 조회와 삽입 사이 경합 | 유일 제약 유지, upsert 구문 또는 재시도 |
| PG 42P10 | 컬럼 목록·부분 인덱스 조건과 일치하는 유일 인덱스 없음 | 인덱스 생성, `WHERE` 조건 명시 |
| `ON CONFLICT` 인데 23505 | arbiter 가 아닌 유일 키 충돌 | 업무 식별 키 재검토, 예외 처리 분리 |
| PG 21000 / ORA-30926 | 한 문장 입력에 같은 키 중복 | 소스를 `GROUP BY`·중복 제거 후 실행 |
| `RETURNING` 0행 | `DO NOTHING` 또는 `DO UPDATE WHERE` 거짓 | 0행 분기 처리, 재조회 |
| PG `MERGE` 동시 실행 23505 | 조인 판정이라 둘 다 NOT MATCHED | 재시도 또는 `ON CONFLICT` 로 교체 |
| REPEATABLE READ upsert 40001 | 스냅샷 밖 커밋 행과 충돌 | 트랜잭션 단위 재시도 |

## 참고

- PostgreSQL 16 INSERT (ON CONFLICT): https://www.postgresql.org/docs/16/sql-insert.html
- PostgreSQL 16 MERGE: https://www.postgresql.org/docs/16/sql-merge.html
- PostgreSQL 17 MERGE (RETURNING, merge_action): https://www.postgresql.org/docs/17/sql-merge.html
- MySQL 8.0 INSERT ... ON DUPLICATE KEY UPDATE: https://dev.mysql.com/doc/refman/8.0/en/insert-on-duplicate.html
- MySQL 8.0 REPLACE: https://dev.mysql.com/doc/refman/8.0/en/replace.html
- Oracle Database 19c SQL Language Reference, MERGE: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/MERGE.html
