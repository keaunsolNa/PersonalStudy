Notion 원본: https://www.notion.so/4465a06fd6d381499f3de17372705b2c

# SQL 시퀀스와 채번: 롤백되지 않는 nextval, CACHE 와 번호 역전, IDENTITY 어긋남 복구, MAX+1 경합, 결번 없는 문서번호와 커밋 순서 함정

> 2026-12-30 신규 주제 · 확장 대상: SQLD(시퀀스·제약조건), Oracle(시퀀스)

## 학습 목표

- 시퀀스 번호가 비는 다섯 가지 경로를 재현한다.
- `MAX + 1` 채번이 동시 실행에서 깨지는 과정을 확인하고 대안을 구현한다.
- 데이터 이관 뒤 어긋난 IDENTITY 를 진단하고 맞춘다.
- "마지막 id 보다 큰 행" 방식의 증분 조회가 행을 놓치는 조건을 설명한다.

## 1. 요구사항부터 나눈다

채번 요구는 두 종류다. 하나는 겹치지 않기만 하면 되는 식별자다. 다른 하나는 빠짐없이 이어져야 하는 업무 번호다. 시퀀스는 앞의 것만 보장한다. 둘을 섞으면 "번호가 왜 비었느냐"는 문의가 온다.

실험은 PostgreSQL 16.16 에서 했다. Oracle 과 MySQL 에 관한 서술은 공식 문서와 일반지식 기반이며 실행하지 않았다.

## 2. 번호가 비는 다섯 가지 경로

`nextval` 은 트랜잭션에 속하지 않는다. 롤백해도 돌아가지 않는다. 이렇게 하지 않으면 한 트랜잭션이 끝날 때까지 다른 세션이 번호를 받지 못한다. 결번은 동시성을 위해 치른 값이다.

```sql
CREATE TABLE doc (
    id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    code text UNIQUE
);
INSERT INTO doc(code) VALUES ('A');                         -- 1
BEGIN; INSERT INTO doc(code) VALUES ('B'); ROLLBACK;        -- 2 소모
INSERT INTO doc(code) VALUES ('A');                         -- 유니크 위반, 3 소모
INSERT INTO doc(code) VALUES ('A') ON CONFLICT DO NOTHING;  -- 0행, 4 소모
INSERT INTO doc(code) VALUES ('C') RETURNING id;            -- 5
```

행은 두 개인데 번호는 5까지 갔다. 롤백, 제약 위반, 충돌 무시가 각각 하나씩 썼다. 특히 `ON CONFLICT` 를 쓰는 반복 배치는 새로 넣는 행이 없어도 매번 입력 건수만큼 번호를 쓴다. 하루 100만 건을 다시 올리는 배치라면 `integer` 의 21억은 6년이 안 돼 바닥난다. MySQL InnoDB 의 `ON DUPLICATE KEY UPDATE` 도 같은 방식으로 번호를 소모한다.

네 번째는 비정상 종료다. PostgreSQL 은 시퀀스 변경을 32개씩 묶어 미리 WAL 에 적는다. 4까지 쓴 시퀀스에서 서버를 즉시 종료(`-m immediate`)하고 다시 띄우자 다음 값은 37이었다. 정상 재시작에서는 이어졌다.

다섯 번째는 캐시다. 다음 절에서 다룬다.

반대로 `setval` 도 롤백되지 않는다. 트랜잭션 안에서 `setval('s1', 1000)` 을 하고 롤백해도 값은 1000이다. `ALTER SEQUENCE ... RESTART` 와 `TRUNCATE ... RESTART IDENTITY` 는 롤백하면 원래대로 돌아왔다. 운영에서 값을 손볼 때 되돌릴 수 있는 쪽은 후자다.

## 3. CACHE: 순서가 뒤집힌다

```sql
CREATE SEQUENCE cs CACHE 20;
```

| 순서 | 세션 | 값 |
|---|---|---|
| 1 | A | 1 |
| 2 | B | 21 |
| 3 | A | 2 |
| 4 | B | 22 |
| 5 | C | 41 |

PostgreSQL 의 캐시는 세션별이다. 각 세션이 20개씩 떼어 가므로 나중에 넣은 행이 더 작은 번호를 가질 수 있고, 세션이 끝나면 남은 번호는 버려진다. 커넥션 풀에서는 요청마다 다른 세션이 걸리므로 번호로 등록 순서를 정하는 화면이 틀어진다.

얻는 것은 크지 않았다. 2코어 환경에서 16개 클라이언트가 한 건씩 넣는 부하를 5초간 돌렸다.

| 채번 방식 | 1 클라이언트 | 16 클라이언트 |
|---|---|---|
| 시퀀스 (`CACHE 1`) | 5,601 TPS | 19,405 TPS |
| 시퀀스 (`CACHE 100`) | 5,834 TPS | 21,546 TPS |
| 채번 테이블 `UPDATE` | 2,542 TPS | 1,741 TPS |

커밋마다 디스크 동기화가 있는 `INSERT` 에서는 시퀀스가 병목이 아니다. 기본값 1로 두고, 대량 적재에서 `nextval` 경합이 실제로 보일 때 올린다.

Oracle 은 기본이 `CACHE 20` 이고 캐시가 인스턴스의 SGA 에 있다. 단일 인스턴스에서는 세션이 달라도 이어지지만, RAC 에서는 노드마다 범위가 달라 순서가 섞인다. `ORDER` 옵션은 순서를 맞추는 대신 노드 간 조율 비용을 낸다. `NOCACHE` 는 호출마다 데이터 사전을 갱신하므로 결번을 줄이려고 켜면 성능을 잃는다. 게다가 롤백에 의한 결번은 그대로다.

## 4. nextval 과 currval 을 읽는 규칙

`currval` 은 "현재 값"이 아니라 "이 세션이 마지막으로 받은 값"이다. 한 번도 받지 않은 세션에서 부르면 `currval of sequence "s1" is not yet defined in this session` 오류다. Oracle 의 ORA-08002 와 같은 규칙이다. 세션별이라서 다른 세션이 끼어들어도 부모와 자식을 같은 번호로 넣을 수 있다. 다만 커넥션 풀에서 트랜잭션 없이 두 문장을 보내면 세션이 바뀔 수 있다. `INSERT ... RETURNING id` 로 바로 받는 편이 안전하다.

한 문장 안에서 두 번 부르는 경우는 DBMS 마다 다르다. PostgreSQL 은 `SELECT nextval('s1'), nextval('s1')` 에서 1과 2를 준다. Oracle 은 한 행에서 `NEXTVAL` 을 여러 번 써도 같은 값을 준다. 같은 번호를 두 컬럼에 넣는 Oracle SQL 을 그대로 옮기면 PostgreSQL 에서 값이 갈라진다.

정렬한 순서로 번호를 매기는 이관 SQL 도 확인했다. PostgreSQL 16 에서 `SELECT nextval('s1'), k FROM t ORDER BY v` 는 정렬 뒤에 번호를 붙였다. Oracle 은 `NEXTVAL` 을 `ORDER BY` 나 `DISTINCT` 가 있는 질의에 직접 쓰지 못한다(ORA-02287). 정렬을 인라인 뷰로 감싼 뒤 바깥에서 부르면 두 DBMS 에서 모두 쓸 수 있는 형태가 된다.

## 5. 이관 뒤에 어긋나는 IDENTITY

직접 번호를 넣으면 시퀀스는 그 사실을 모른다.

```sql
INSERT INTO doc(id, code) VALUES (100, 'D');
-- ERROR: cannot insert a non-DEFAULT value into column "id"

INSERT INTO doc(id, code) OVERRIDING SYSTEM VALUE VALUES (6, 'D');
INSERT INTO doc(code) VALUES ('E');
-- ERROR: duplicate key value violates unique constraint "doc_pkey"  (id)=(6)
```

`GENERATED ALWAYS` 는 실수를 막아 준다. `BY DEFAULT` 나 `serial` 은 직접 넣은 값을 그냥 받는다. 이관처럼 의도한 경우에는 `OVERRIDING SYSTEM VALUE` 를 쓰고, 끝나면 반드시 시퀀스를 맞춘다.

```sql
SELECT setval(
    pg_get_serial_sequence('doc', 'id'),
    COALESCE((SELECT MAX(id) FROM doc), 0) + 1,
    false
);
```

세 번째 인자 `false` 는 "이 값을 아직 쓰지 않았다"는 뜻이다. 다음 `nextval` 이 바로 이 값을 준다. `COALESCE` 와 `+ 1` 을 함께 쓰는 이유는 빈 테이블 때문이다. 시퀀스의 최솟값은 1이라 `setval('s1', 0)` 은 범위 오류다.

증상이 헷갈리는 점은 스스로 풀리는 것처럼 보인다는 것이다. 실패할 때마다 번호가 하나씩 소모되므로, 100건을 이관했다면 101번째 시도부터 성공한다. 사용자가 저장 버튼을 여러 번 눌러 해결했다는 문의가 오면 이 경우다.

타입도 확인한다. `serial` 의 시퀀스는 `integer` 상한에서 `nextval: reached maximum value of sequence` 로 멈춘다. 별도로 만든 `bigint` 시퀀스를 `int` 컬럼에 쓰면 `integer out of range` 다. 새 테이블은 `bigint` 로 시작한다.

`CREATE TABLE ser2 (LIKE ser INCLUDING ALL)` 로 `serial` 테이블을 복제하면 기본값이 원본 시퀀스를 그대로 가리킨다. 두 테이블이 번호를 나눠 쓰고, 원본을 지우려 하면 의존성 오류가 난다. IDENTITY 를 권하는 이유 중 하나다.

## 6. MAX + 1 은 왜 깨지는가

```sql
INSERT INTO m SELECT MAX(id) + 1 FROM m;
```

세션 A 가 2를 넣고 커밋하지 않은 상태에서 세션 B 가 같은 문장을 실행하면, B 는 아직 보이지 않는 2를 모르고 역시 2를 계산한다. 유니크 제약이 있으면 B 는 A 를 기다리다가 A 가 커밋하는 순간 중복 키 오류를 받는다.

제약이 없으면 더 나쁘다. 16개 클라이언트가 100건씩 넣자 1,601행에 서로 다른 번호는 163개뿐이었다. 오류는 하나도 없었다. 운영 데이터에서 중복 사번이나 중복 문서번호가 나중에 발견되는 경로다. 채번 컬럼에는 방식과 무관하게 유니크 제약을 건다.

흔한 보완책의 한계도 있다. `SELECT MAX(id) FROM m FOR UPDATE` 는 PostgreSQL 에서 `FOR UPDATE is not allowed with aggregate functions` 오류다. 마지막 행을 잠그는 방식은 행이 하나도 없는 첫 채번에서 잠글 대상이 없다. 빈 테이블에서 `MAX(id) + 1` 이 `NULL` 인 것도 함께 처리해야 한다.

## 7. 결번 없는 업무 번호

번호가 이어져야 한다면 채번과 저장이 같이 커밋되고 같이 롤백돼야 한다. 채번 테이블의 행 잠금이 이 역할을 한다.

```sql
CREATE TABLE doc_no (
    org     text,
    ym      char(6),
    last_no int NOT NULL,
    PRIMARY KEY (org, ym)
);

INSERT INTO doc_no VALUES ('HR', '202612', 1)
ON CONFLICT (org, ym) DO UPDATE SET last_no = doc_no.last_no + 1
RETURNING last_no;
```

첫 채번과 이후 채번이 한 문장이라 달이 바뀌는 순간의 경합도 처리된다. A 가 1을 받고 커밋하지 않은 동안 B 는 `Lock / transactionid` 로 대기했다. A 가 롤백하자 B 가 1을 받았다. 결번도 중복도 없다.

대가는 3절 표의 마지막 줄이다. 클라이언트를 16개로 늘려도 TPS 는 2,542 에서 1,741 로 오히려 줄었다. 같은 키의 트랜잭션이 한 줄로 서기 때문이다. 그래서 규칙이 두 가지 붙는다.

첫째, 채번은 트랜잭션의 마지막에 한다. 잠금은 커밋까지 유지되므로 번호를 먼저 받고 외부 API 를 호출하면 그 시간만큼 모든 저장이 멈춘다. 둘째, 키를 업무 단위로 쪼갠다. 부서와 월로 나누면 서로 기다리지 않는다.

Spring 에서 채번 메서드에 `REQUIRES_NEW` 를 붙이면 잠금은 짧아지지만 바깥이 롤백될 때 결번이 생긴다. 시퀀스와 같은 성질이 되므로 채번 테이블을 쓸 이유가 사라진다.

기존 테이블에 `MAX + 1` 이 이미 퍼져 있다면 키 단위 잠금을 앞에 두는 방법이 있다.

```sql
BEGIN;
SELECT pg_advisory_xact_lock(hashtext('doc:HR:202612'));
INSERT INTO tgt SELECT MAX(id) + 1, 1 FROM tgt;
COMMIT;
```

16개 클라이언트로 3,200건을 넣어 실패가 0건이었다. 단, 같은 잠금을 거치지 않는 경로가 하나라도 있으면 보호가 깨진다. Oracle 에서는 `DBMS_LOCK` 이 비슷한 역할을 한다.

많은 경우 더 나은 답은 번호를 늦게 붙이는 것이다. 저장할 때는 시퀀스 식별자만 쓰고, 결재 완료나 마감 시점에 확정된 건에만 업무 번호를 부여한다. 취소된 초안이 번호를 쓰지 않아 결번 문의 자체가 준다.

## 8. 번호 문자열의 자릿수

```sql
SELECT 'HR-202612-' || lpad(12345::text, 4, '0');   -- HR-202612-1234
```

`lpad` 는 길이를 넘으면 잘라 낸다. 12345번이 1234번과 같은 문자열이 된다. Oracle 의 `LPAD` 도 지정 길이로 자른다. `to_char(12345, 'FM0000')` 은 `####` 를 돌려준다. 이쪽은 최소한 눈에 띈다. 유니크 제약이 있으면 둘 다 저장 시점에 걸린다. 자릿수를 정할 때는 예상 최대 건수에 여유를 두고, 숫자 컬럼을 따로 저장해 정렬과 검색에 쓴다.

## 9. 번호 순서는 커밋 순서가 아니다

증분 동기화에서 가장 위험한 가정이다. 세션 A 가 1번을 넣고 아직 커밋하지 않았고, B 가 2번을 넣고 커밋했다.

| 시점 | 조회 | 결과 |
|---|---|---|
| A 커밋 전 | `WHERE id > 0` | 2번만 보임, 마지막 위치를 2로 저장 |
| A 커밋 후 | `WHERE id > 2` | 0건 |

1번은 영원히 전달되지 않는다. 등록 시각을 기준으로 삼아도 같다. 트랜잭션 시작 시각이 기록되므로 늦게 커밋된 행이 과거 시각을 갖는다.

진행 중인 트랜잭션이 있을 수 있는 구간을 읽지 않으면 막을 수 있다.

```sql
ALTER TABLE ev ADD tx xid8 NOT NULL DEFAULT pg_current_xact_id();

SELECT id, p FROM ev
WHERE id > :last
  AND tx < pg_snapshot_xmin(pg_current_snapshot())
ORDER BY id;
```

A 가 열려 있는 동안 이 조회는 0건을 돌려줬고, 커밋한 뒤에는 두 행을 모두 돌려줬다. 대신 어디선가 긴 트랜잭션이 열려 있으면 전달이 밀린다. 처리 여부 컬럼을 두고 `FOR UPDATE SKIP LOCKED` 로 가져가거나, 로그 기반 CDC 를 쓰는 방법도 같은 문제를 피한다.

## 10. 선택 기준과 점검 SQL

| 요구 | 방식 |
|---|---|
| 겹치지 않는 식별자 | IDENTITY (`bigint`) |
| 이어지는 업무 번호, 저장이 드묾 | 채번 테이블 + 같은 트랜잭션 |
| 이어지는 업무 번호, 저장이 많음 | 식별자는 시퀀스, 번호는 확정 시점에 부여 |
| 여러 DB 에서 독립 생성 | UUIDv7 등 분산 ID |

결번 구간은 윈도우 함수로 찾는다.

```sql
SELECT prev + 1 AS from_no, id - 1 AS to_no
FROM (SELECT id, LAG(id) OVER (ORDER BY id) AS prev FROM doc) t
WHERE id - prev > 1;
```

`1, 2, 5, 6, 9` 를 넣으면 `3~4` 와 `7~8` 이 나온다. 결번이 있다는 것만으로는 삭제인지 롤백인지 알 수 없다. 감사 대상 번호라면 취소 건도 행을 남기고 상태로 구분한다.

## 참고

- PostgreSQL 16, CREATE SEQUENCE: https://www.postgresql.org/docs/16/sql-createsequence.html
- PostgreSQL 16, Sequence Manipulation Functions: https://www.postgresql.org/docs/16/functions-sequence.html
- PostgreSQL 16, Explicit Locking (Advisory Locks): https://www.postgresql.org/docs/16/explicit-locking.html
- Oracle Database 19c SQL Language Reference, Sequence Pseudocolumns: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Sequence-Pseudocolumns.html
- Oracle Database 19c SQL Language Reference, CREATE SEQUENCE: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-SEQUENCE.html
- MySQL 8.0, AUTO_INCREMENT Handling in InnoDB: https://dev.mysql.com/doc/refman/8.0/en/innodb-auto-increment-handling.html
