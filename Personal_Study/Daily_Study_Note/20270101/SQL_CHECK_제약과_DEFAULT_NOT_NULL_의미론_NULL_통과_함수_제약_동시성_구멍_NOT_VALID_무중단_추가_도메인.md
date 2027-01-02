Notion 원본: https://www.notion.so/4495a06fd6d381a597d3ccf5280d6059

# SQL CHECK 제약과 DEFAULT·NOT NULL 의미론: NULL 통과, 다른 행을 보는 함수의 동시성 구멍, DEFAULT 적용 조건, NOT VALID 와 무중단 추가, 도메인

> 2027-01-01 신규 주제 · 확장 대상: SQLD(DDL, 제약조건), Oracle

## 학습 목표

- CHECK 가 통과시키는 값과 막는 값을 NULL 까지 포함해 판정한다.
- CHECK 로 표현하면 안 되는 규칙을 골라내고 대신할 수단을 정한다.
- DEFAULT 가 적용되는 경우와 적용되지 않는 경우를 구분한다.
- 큰 테이블에 컬럼과 제약을 추가할 때 잠금 시간이 짧은 순서로 나눈다.

## 1. 확인 환경

PostgreSQL 16.16 에서 실행했다. Oracle 과 MySQL 동작은 실행하지 않았고 공식 문서와 일반 지식에 근거하며 해당 문장에 표시했다. 오류 문구는 서버가 낸 그대로다.

제약은 애플리케이션 검증과 역할이 다르다. 화면 검증은 사용자에게 친절하게 알려 주는 장치이고, 제약은 배치, 수기 SQL, 이관 스크립트처럼 화면을 거치지 않는 경로까지 막는 마지막 장치다. 그래서 제약에 뚫린 구멍은 평소에 보이지 않다가 이관이나 정산 때 드러난다.

## 2. CHECK 는 참이 아니어도 통과시킨다

`WHERE` 는 조건이 참인 행만 남긴다. CHECK 는 조건이 거짓인 행만 거절한다. NULL 이 끼어 결과가 알 수 없음이 되면 둘의 처리가 반대다.

```sql
CREATE TABLE t1 (
	id  int,
	sal int CHECK (sal > 0),
	s   date,
	e   date,
	st  text CHECK (st IN ('A', 'B')),
	CHECK (e >= s)
);

INSERT INTO t1 VALUES (1, NULL, '2027-01-02', NULL, NULL);   -- 통과
INSERT INTO t1 VALUES (1, 0, NULL, NULL, 'A');
-- ERROR: new row for relation "t1" violates check constraint "t1_sal_check"
```

급여, 종료일, 상태가 모두 NULL 인데 세 제약을 전부 통과했다. `NOT NULL` 을 함께 적지 않은 CHECK 는 "값이 있으면 이래야 한다"는 뜻이다. 종료일처럼 비어 있을 수 있는 컬럼이라면 맞는 동작이고, 상태 코드라면 대개 누락이다.

목록 안에 NULL 을 넣으면 제약이 통째로 무력해진다.

```sql
CREATE TABLE t2 (st text CHECK (st IN ('A', NULL)));
INSERT INTO t2 VALUES ('ZZZ');   -- 통과
```

`'ZZZ' = 'A'` 는 거짓, `'ZZZ' = NULL` 은 알 수 없음이고, 둘을 `OR` 로 묶으면 알 수 없음이다. 어떤 값도 거짓이 되지 않는다. NULL 을 허용하려는 의도였다면 목록에서 빼기만 하면 된다.

JSON 의 키 검사도 같은 구조다.

```sql
CREATE TABLE doc (j jsonb, CHECK (j->>'type' IN ('A', 'B')));
INSERT INTO doc VALUES ('{}');   -- 통과, 키가 없으면 NULL
```

`CHECK (j ? 'type')` 을 추가하면 막힌다. 다만 키는 있고 값이 JSON `null` 인 경우가 남으므로 `(j->>'type') IS NOT NULL` 로 적는 편이 확실하다.

여러 컬럼 중 정확히 하나만 채워야 한다면 `num_nonnulls` 가 짧다. `CHECK (num_nonnulls(emp, dept) = 1)` 은 둘 다 채운 행과 둘 다 비운 행을 모두 거절한다. 이 함수는 항상 숫자를 반환하므로 알 수 없음이 생기지 않는다. Oracle 에서는 `CASE WHEN emp IS NULL THEN 0 ELSE 1 END` 를 더하는 식으로 적는다.

Oracle 은 빈 문자열을 NULL 로 다루므로 `CHECK (st <> '')` 같은 제약은 아무것도 막지 못한다(일반 지식). 빈 값을 막으려면 `NOT NULL` 이 맞다.

## 3. 이름과 검사 순서

이름을 적지 않으면 PostgreSQL 은 컬럼 하나를 쓰는 제약에 `테이블_컬럼_check`, 여러 컬럼을 쓰면 `테이블_check` 를 붙인다. Oracle 은 `SYS_C` 로 시작하는 번호를 붙인다(일반 지식). 번호로는 어떤 규칙을 어겼는지 알 수 없고 환경마다 달라 삭제 스크립트도 공유할 수 없다. 제약에는 항상 이름을 붙인다.

여러 제약을 한꺼번에 어기면 PostgreSQL 은 이름의 알파벳 순서로 검사한다. `z_first` 와 `a_second` 를 이 순서로 선언했는데 오류는 `a_second` 로 났다. 애플리케이션이 제약 이름을 보고 메시지를 바꾼다면 어느 이름이 먼저 나와도 괜찮게 만든다.

제약은 `BEFORE` 트리거가 끝난 뒤에 검사한다. 음수를 절댓값으로 바꾸는 트리거를 둔 테이블에 -5 를 넣자 5 로 저장되고 통과했다. 반대로 `ON CONFLICT DO NOTHING` 은 CHECK 위반을 무시해 주지 않는다. 기본 키가 겹쳐 어차피 버려질 행이었는데도 CHECK 오류가 먼저 났다.

CHECK 는 지연시킬 수 없다.

```text
ERROR:  CHECK constraints cannot be marked DEFERRABLE
```

PostgreSQL 의 제한이고, Oracle 은 CHECK 에도 `DEFERRABLE` 을 허용한다(문서). 두 문장에 걸쳐 잠시 조건이 어긋나는 처리를 Oracle 에서 가져올 때 걸린다.

## 4. 다른 행이나 시각을 보는 규칙은 CHECK 가 아니다

서브쿼리는 바로 거절된다.

```text
ERROR:  cannot use subquery in check constraint
```

함수로 감싸면 PostgreSQL 은 받아 준다. 부서 정원을 넘지 못하게 하는 제약을 이렇게 만들었다.

```sql
CREATE FUNCTION okcap(dd int) RETURNS boolean LANGUAGE sql AS
	'SELECT count(*) < (SELECT cap FROM dept WHERE id = dd) FROM e5 WHERE d = dd';

ALTER TABLE e5 ADD CONSTRAINT cap_ck CHECK (okcap(d));
```

한 세션에서 시험하면 정원 1인 부서에 두 번째 행이 거절되어 잘 되는 것처럼 보인다. 세 가지가 깨진다.

- 동시에 넣으면 뚫린다. 두 세션이 각각 한 명을 넣고 커밋했더니 정원 1인 부서에 두 명이 들어갔다. 커밋 전의 행은 서로 보이지 않는다.
- 반대쪽이 바뀌면 검사하지 않는다. 정원을 0으로 줄여도 기존 행에 대한 오류는 없다.
- 그 뒤 기존 행의 다른 컬럼을 고치는 `UPDATE` 가 실패한다. 이미 어긋난 행이라 손댈 수 없게 된다.

덤프 복원에서도 문제가 된다. `pg_dump` 는 CHECK 를 `CREATE TABLE` 안에 적고 데이터를 나중에 넣는다. 제약이 다른 테이블을 읽는다면 적재 순서에 따라 정상 데이터가 거절된다. 문서도 CHECK 식이 변하지 않는다고 가정하며 다른 행을 참조하지 말라고 적는다.

시각도 같다. `CHECK (d <= current_date)` 는 만들 수 있다. 입력할 때는 미래 날짜를 막아 주지만 시간이 흐르면 의미가 달라지는 조건이고, 반대 방향인 `d >= current_date` 라면 내일 복원할 때 오늘 데이터가 거절된다. Oracle 은 `SYSDATE` 와 사용자 정의 함수, 서브쿼리를 CHECK 에서 모두 금지한다(문서).

규칙별로 쓸 수단은 다음과 같다.

| 규칙 | 수단 |
|---|---|
| 한 행 안의 컬럼 사이 관계 | CHECK |
| 다른 테이블에 존재해야 함 | 외래 키 |
| 같은 값이 하나만, 조건부로 하나만 | 유일 제약, 부분 유일 인덱스 |
| 기간이 겹치지 않아야 함 | 배제 제약 (Oracle 은 부모 행 잠금 후 검사) |
| 합계, 건수 제한 | 부모 행을 `FOR UPDATE` 로 잠근 뒤 검사 |
| 입력 시점의 날짜 제한 | 트리거 또는 애플리케이션 |

## 5. DEFAULT 는 NULL 을 대신하지 않는다

DEFAULT 는 컬럼을 적지 않았거나 `DEFAULT` 키워드를 적었을 때만 쓰인다.

```sql
CREATE TABLE t7 (a int DEFAULT 5 NOT NULL, b text DEFAULT 'x');

INSERT INTO t7 (a) VALUES (NULL);
-- ERROR: null value in column "a" ... violates not-null constraint
INSERT INTO t7 (b) VALUES (NULL);    -- a = 5, b = NULL
INSERT INTO t7 DEFAULT VALUES;       -- a = 5, b = 'x'
UPDATE t7 SET b = DEFAULT WHERE b IS NULL;   -- b = 'x'
```

JPA 나 MyBatis 가 만드는 `INSERT` 는 보통 모든 컬럼을 나열하고 값이 없으면 NULL 을 바인딩한다. DB 의 DEFAULT 는 한 번도 쓰이지 않는다. 엔티티에서 기본값을 채우거나, 매퍼에서 값이 있을 때만 컬럼을 적거나, Oracle 12c 부터 있는 `DEFAULT ON NULL` 을 쓴다(문서).

DEFAULT 식이 평가되는 시점도 확인해 둔다. `DEFAULT now()` 는 행을 넣을 때마다 평가되지만 `timestamptz` 컬럼에 `DEFAULT 'now'` 를 적으면 테이블을 만든 시각이 굳는다. 카탈로그에 `'2027-01-02 03:18:32.815736+00'::timestamp with time zone` 으로 저장된 것을 확인했다.

DEFAULT 를 바꾸거나 지워도 기존 행은 그대로다. 새로 들어오는 행에만 영향이 있다.

## 6. 큰 테이블에 추가할 때의 비용

300만 건, 361MB 테이블에서 한 번씩 잰 시간이다.

| 문장 | 시간 | 이유 |
|---|---|---|
| `ADD COLUMN c1 int DEFAULT 7 NOT NULL` | 0.6ms | 기본값을 카탈로그에만 기록 |
| `ADD COLUMN ... DEFAULT random()` | 235ms | 행마다 값이 달라 테이블을 다시 씀 |
| `ADD CONSTRAINT ... CHECK (v >= 0)` | 171ms | 전체 검사 |
| `ADD CONSTRAINT ... CHECK (...) NOT VALID` | 0.6ms | 기존 행을 검사하지 않음 |
| `ALTER COLUMN v SET NOT NULL` | 154ms | 전체 검사 |
| 검증된 `CHECK (v IS NOT NULL)` 이 있을 때 `SET NOT NULL` | 0.6ms | 제약으로 증명되어 검사 생략 |

`now()` 는 한 문장 안에서 값이 같으므로 상수처럼 처리되어 다시 쓰지 않는다. `clock_timestamp()`, `random()`, `gen_random_uuid()` 는 다시 쓴다. 이때 테이블 파일 번호가 바뀌는 것으로 확인할 수 있다.

시간 자체보다 잠금이 문제다. 위 문장은 대부분 `ACCESS EXCLUSIVE` 잠금을 잡아 조회까지 막는다. 수백 GB 테이블이라면 검사 시간 동안 서비스가 멈춘다. 나누면 이렇게 된다.

```sql
-- 1. 짧은 잠금, 이후 들어오는 행은 바로 검사된다
ALTER TABLE big ADD CONSTRAINT v_nn CHECK (v IS NOT NULL) NOT VALID;

-- 2. 읽기와 쓰기를 막지 않는 잠금으로 기존 행 검사
ALTER TABLE big VALIDATE CONSTRAINT v_nn;

-- 3. 검사 없이 NOT NULL 로 전환하고 보조 제약 제거
ALTER TABLE big ALTER COLUMN v SET NOT NULL;
ALTER TABLE big DROP CONSTRAINT v_nn;
```

`VALIDATE` 는 `SHARE UPDATE EXCLUSIVE` 잠금만 잡는다(문서). 18 버전부터는 NOT NULL 제약 자체를 `NOT VALID` 로 추가할 수 있어 보조 CHECK 가 필요 없다(문서).

짧은 잠금도 앞에 오래 걸리는 조회가 있으면 그 뒤에서 기다리고, 그동안 들어온 모든 조회가 다시 그 뒤에 줄을 선다. `SET lock_timeout = '2s'` 를 걸고 실패하면 재시도한다.

Oracle 에서는 `ENABLE NOVALIDATE` 가 `NOT VALID` 에 해당한다. `NOT NULL` 과 함께 준 기본값을 메타데이터로만 처리하는 최적화는 11g, NULL 허용 컬럼까지 넓어진 것은 12c 다(일반 지식).

## 7. NOT VALID 의 의미

`NOT VALID` 는 제약이 꺼져 있다는 뜻이 아니다. 기존 행을 검사하지 않았다는 기록일 뿐 새 행과 수정되는 행은 모두 검사한다.

```sql
CREATE TABLE nv (a int);
INSERT INTO nv VALUES (-1);
ALTER TABLE nv ADD CONSTRAINT nvp CHECK (a > 0) NOT VALID;

INSERT INTO nv VALUES (-2);     -- 거절
UPDATE nv SET a = -1;           -- 거절, 원래 값과 같아도
ALTER TABLE nv VALIDATE CONSTRAINT nvp;
-- ERROR: check constraint "nvp" of relation "nv" is violated by some row
```

두 번째가 운영에서 문제가 된다. 과거 데이터가 어긋난 채로 제약을 걸면 그 행의 전혀 다른 컬럼을 고치는 화면도 실패한다. `VALIDATE` 를 미뤄 두지 말고, 먼저 위반 행을 세어 정리 계획을 세운 뒤 건다.

```sql
SELECT count(*) FROM nv WHERE (a > 0) IS FALSE;
```

`WHERE NOT (a > 0)` 도 결과는 같다. `a <= 0` 처럼 조건을 손으로 뒤집으면 복잡한 식에서 틀리기 쉬우니 제약 식을 그대로 감싼다.

MySQL 은 8.0.16 전까지 CHECK 를 구문만 받고 무시했다(문서). 오래된 스키마를 올린 환경이라면 적혀 있는 제약이 한 번도 적용된 적 없을 수 있으므로 같은 방식으로 위반 행을 먼저 센다.

## 8. 도메인과 옵티마이저

여러 테이블에 반복되는 규칙은 도메인으로 묶을 수 있다. `CREATE DOMAIN posint AS int CHECK (value > 0)` 은 컬럼뿐 아니라 배열 원소와 형변환에서도 검사됐다. 다만 도메인의 `NOT NULL` 은 믿을 수 없다. `NOT NULL` 도메인 컬럼을 외부 조인의 안쪽에서 읽었더니 타입은 그 도메인인데 값은 NULL 이었다. 필수 여부는 테이블 컬럼에 적는다.

제약은 조회 성능에도 쓰일 수 있지만 기본 설정에서는 기대하지 않는다. `CHECK (v >= 0)` 이 있어도 `WHERE v < 0` 은 전체를 읽었다. `constraint_exclusion = on` 으로 바꾸자 읽지 않고 빈 결과를 냈다. 기본값 `partition` 은 상속 하위 테이블과 `UNION ALL` 에만 적용되고, 모든 쿼리에 켜면 계획 시간이 늘어난다.

컬럼을 지우면 그 컬럼을 쓰는 CHECK 도 함께 사라진다. `CHECK (a < b)` 가 있는 테이블에서 `b` 를 지우자 경고 없이 제약이 없어졌다. 컬럼 삭제 전에는 `pg_constraint` 에서 걸린 제약을 확인한다.

## 9. 점검 순서

기존 스키마를 검토할 때는 다음 순서로 본다. CHECK 가 걸린 컬럼 중 `NOT NULL` 이 없는 것이 의도인지 확인한다. 식 안에 함수 호출이 있으면 다른 테이블이나 시각을 읽는지 연다. 이름이 자동 생성된 제약을 찾는다. 검증되지 않은 제약을 찾는다.

```sql
SELECT conrelid::regclass AS tbl, conname, convalidated, pg_get_constraintdef(oid)
FROM pg_constraint
WHERE contype = 'c'
ORDER BY convalidated, 1, 2;
```

Oracle 이라면 `USER_CONSTRAINTS` 의 `VALIDATED`, `GENERATED`, `SEARCH_CONDITION` 을 본다(일반 지식). 그 결과를 애플리케이션의 검증 규칙과 나란히 놓으면 한쪽에만 있는 규칙이 드러난다.

## 참고

- PostgreSQL 16, Constraints: https://www.postgresql.org/docs/16/ddl-constraints.html
- PostgreSQL 16, ALTER TABLE: https://www.postgresql.org/docs/16/sql-altertable.html
- PostgreSQL 18, ALTER TABLE: https://www.postgresql.org/docs/18/sql-altertable.html
- PostgreSQL 16, CREATE DOMAIN: https://www.postgresql.org/docs/16/sql-createdomain.html
- PostgreSQL 16, constraint_exclusion: https://www.postgresql.org/docs/16/runtime-config-query.html
- Oracle 19c, constraint: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/constraint.html
- MySQL 8.0, CHECK Constraints: https://dev.mysql.com/doc/refman/8.0/en/create-table-check-constraints.html
