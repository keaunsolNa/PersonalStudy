Notion 원본: https://www.notion.so/4445a06fd6d38116aa91dc303d8939c4

# SQL 외래 키 제약 의미론: NULL 과 MATCH 규칙, NO ACTION 과 RESTRICT 차이, 지연 제약, 자식 인덱스 부재 비용, NOT VALID 무중단 추가, 부모 행 잠금

> 2026-12-28 신규 주제 · 확장 대상: Oracle·SQLD(제약조건·정규화), ORM(연관 관계 매핑)

## 학습 목표

- 복합 외래 키에서 일부 컬럼이 `NULL` 일 때 검사가 생략되는 규칙을 재현한다.
- `NO ACTION`, `RESTRICT`, 지연 제약의 검사 시점을 같은 문장으로 비교한다.
- 자식 컬럼에 인덱스가 없을 때 부모 삭제 비용을 트리거 시간으로 측정한다.
- 운영 테이블에 외래 키를 추가하는 두 단계 절차와 각 단계의 잠금 수준을 확인한다.

## 1. 외래 키는 두 방향으로 검사한다

외래 키는 자식 쪽 `INSERT`·`UPDATE` 에서 부모가 있는지, 부모 쪽 `DELETE`·`UPDATE` 에서 자식이 남아 있는지를 각각 검사한다. 두 검사는 비용과 잠금이 다르다. 이 문서의 결과는 PostgreSQL 16.16 에서 실행해 얻었고, Oracle 과 MySQL 동작은 공식 문서 기준이며 실행하지 않았다.

PostgreSQL 은 외래 키마다 내부 트리거를 만들어 행 단위로 검사한다. `EXPLAIN ANALYZE` 하단에 `Trigger for constraint ...` 로 시간이 따로 표시되므로, 느린 `DELETE` 를 볼 때는 계획 트리보다 이 줄을 먼저 확인한다.

참조 대상은 기본 키가 아니어도 된다. 유일 제약이 있는 컬럼이면 충분하다. 다만 지연 가능한 유일 제약은 참조할 수 없다. `cannot use a deferrable unique constraint for referenced table` 오류가 난다.

양쪽 타입은 비교할 수 있어야 한다. `integer` 기본 키를 `bigint` 컬럼이 참조하는 것은 허용되지만 `text` 컬럼이 참조하면 `Key columns "x" and "id" are of incompatible types: text and integer` 로 거부된다.

## 2. NULL 이 섞이면 검사하지 않는다

외래 키 컬럼이 `NULL` 이면 참조하지 않는 것으로 본다. 단일 컬럼에서는 자연스럽지만 복합 키에서는 구멍이 된다.

```sql
create table dept(co int, id int, nm text, primary key(co, id));
create table emp(eid int primary key, co int, did int,
  foreign key(co, did) references dept(co, id));
insert into dept values(1, 10, 'a');

insert into emp values(2, null, 99);  -- 통과. 부서 99 는 없다
insert into emp values(3, 1, null);   -- 통과
insert into emp values(5, 1, 99);     -- 실패: Key (co, did)=(1, 99) is not present
```

기본 규칙인 `MATCH SIMPLE` 은 컬럼 중 하나라도 `NULL` 이면 나머지 값이 엉터리여도 검사를 생략한다. 회사 코드와 부서 코드를 묶어 참조하는 다중 회사 구조에서 회사 코드가 비면 존재하지 않는 부서가 들어간다.

막는 방법은 두 가지다. `MATCH FULL` 은 "전부 `NULL` 이거나 전부 값이 있거나"만 허용한다. 위 데이터가 있는 상태에서 추가하면 `MATCH FULL does not allow mixing of null and nonnull key values` 로 실패한다. 더 흔한 방법은 회사 코드처럼 항상 있어야 하는 컬럼을 `NOT NULL` 로 두는 것이다. Oracle 과 MySQL 은 `MATCH FULL` 을 지원하지 않으므로 `NOT NULL` 이나 `CHECK` 로 표현해야 한다.

`CHECK` 제약도 `NULL` 에 관대하다. `check (a > 0)` 은 `a` 가 `NULL` 이면 결과가 `UNKNOWN` 이라 통과한다. `CHECK` 는 거짓일 때만 막고, `WHERE` 는 참일 때만 통과시킨다. 같은 조건식이 두 자리에서 반대로 작동하는 셈이다.

## 3. 참조 동작과 복합 키의 SET NULL

부모를 지울 때의 동작은 다섯 가지다.

| 동작 | 결과 | 주의 |
|---|---|---|
| `NO ACTION` (기본) | 자식이 있으면 오류 | 지연 검사 가능 |
| `RESTRICT` | 자식이 있으면 오류 | 지연 불가 |
| `CASCADE` | 자식도 삭제 | 삭제 범위가 문장에 보이지 않음 |
| `SET NULL` | 자식 컬럼을 `NULL` 로 | 복합 키는 전부 `NULL` |
| `SET DEFAULT` | 기본값으로 변경 | 기본값도 부모에 있어야 함 |

`SET NULL` 은 복합 키의 모든 컬럼을 비운다. 회사 코드가 `NOT NULL` 이면 부모 삭제가 실패한다.

```sql
create table sn(id int primary key, co int not null, mgr int, unique(co, id),
  foreign key(co, mgr) references sn(co, id) on delete set null);
insert into sn values(1, 1, null), (2, 1, 1);
delete from sn where id = 1;
-- ERROR: null value in column "co" of relation "sn" violates not-null constraint
```

PostgreSQL 15 부터는 `on delete set null (mgr)` 처럼 비울 컬럼을 지정할 수 있다. 같은 삭제가 성공하고 결과 행은 `(2, 1, NULL)` 이다. 관리자가 퇴사하면 관리자 칸만 비우는 요구를 제약만으로 표현한다.

`SET DEFAULT` 는 기본값이 부모에 없으면 외래 키 위반으로 실패한다. "미지정" 같은 대표 행을 부모에 미리 넣어 둬야 한다.

`CASCADE` 의 위험은 가시성이다. `DELETE 1` 이라고 표시되지만 자식 삭제 건수는 나오지 않는다. 여러 단계로 이어진 테이블에서는 한 행 삭제가 수십만 행 삭제와 긴 잠금이 될 수 있다. 부모 없이는 의미가 없는 명세 행에만 쓰고, 이력이나 정산 데이터에는 기본 동작을 두는 구분이 무난하다. Oracle 은 `ON DELETE CASCADE` 와 `ON DELETE SET NULL` 만 있고 `ON UPDATE` 절이 없다. MySQL 에서 `CASCADE` 로 지워진 자식에는 트리거가 실행되지 않으므로 감사 로그를 트리거로 쌓는 구조와 맞지 않는다.

## 4. NO ACTION 과 RESTRICT 는 검사 시점이 다르다

이름만 다른 것처럼 보이지만 차이가 있다. `NO ACTION` 은 문장이 끝났을 때 참조가 유효하면 통과시키고, `RESTRICT` 는 참조된 값이 바뀌는 것 자체를 막는다. 기본 키를 한 칸씩 미는 갱신으로 차이가 드러난다.

```sql
create table nx(id int primary key); insert into nx values(3), (2), (1);
create table n1(pid int references nx); insert into n1 values(2);
update nx set id = id + 1;   -- UPDATE 3. 문장 후에도 id 2 인 행이 있다

create table ny(id int primary key); insert into ny values(3), (2), (1);
create table n2(pid int references ny on update restrict); insert into n2 values(2);
update ny set id = id + 1;   -- ERROR: Key (id)=(2) is still referenced from table "n2"
```

첫 번째는 원래 2 였던 행이 3 이 되고 1 이었던 행이 2 가 됐다. 자식은 여전히 존재하는 2 를 가리키므로 통과한다. 자식이 의미상 다른 행을 가리키게 됐다는 점은 제약이 알 수 없다. 의미 있는 값을 기본 키로 쓰고 갱신하면 안 되는 이유다.

문장이 끝난 뒤 검사한다는 규칙 덕분에 자기 참조 테이블의 다중 행 작업이 편하다. `insert into org values(2, 1), (1, null)` 은 자식이 먼저 나와도 통과하고, `delete from org where id in (1, 2)` 도 한 번에 지워진다. 같은 작업을 행마다 별도 문장으로 보내면 순서를 맞춰야 한다. ORM 이 자기 참조 엔티티를 한 건씩 삭제하다 실패하는 원인이다.

## 5. 지연 제약은 커밋까지 검사를 미룬다

서로 참조하는 두 테이블에 `NOT NULL` 외래 키가 있으면 어느 쪽도 먼저 넣을 수 없다. `DEFERRABLE INITIALLY DEFERRED` 는 검사를 커밋 시점으로 옮긴다.

```sql
alter table a1 add constraint a1_b
  foreign key(bid) references b1 deferrable initially deferred;

begin;
insert into a1 values(1, 1);   -- b1 에 1 이 아직 없지만 통과
insert into b1 values(1, 1);
commit;                        -- 여기서 검사, 성공
```

부모가 끝내 들어오지 않으면 `COMMIT` 이 오류를 낸다. 애플리케이션이 커밋 예외를 문장 예외와 다르게 처리하고 있다면 이 오류가 엉뚱한 위치에서 잡힌다. `@Transactional` 메서드라면 본문의 `try-catch` 가 아니라 메서드 밖에서 예외가 나온다. 커밋 전에 확인하고 싶으면 `SET CONSTRAINTS a1_b IMMEDIATE` 를 실행한다. 그 자리에서 밀린 검사를 수행하고 위반이면 오류를 낸다.

평소에는 즉시 검사하고 특정 배치에서만 미루려면 `DEFERRABLE INITIALLY IMMEDIATE` 로 만들고 배치 안에서 `SET CONSTRAINTS ALL DEFERRED` 를 쓴다.

지연 가능 속성은 유일 제약에도 있다. 정렬 순번을 `update u set ord = ord + 1` 로 미는 문장은 보통 유일 제약이면 행마다 검사하다 중복 오류가 난다. `unique deferrable` 로 만들면 문장 끝에 검사해 성공한다. 대가로 이 제약은 `ON CONFLICT` 의 기준이 될 수 없고 외래 키의 대상도 될 수 없다. MySQL 은 지연 제약을 지원하지 않으며 `NO ACTION` 이 `RESTRICT` 와 같게 동작한다.

## 6. 자식 인덱스가 없으면 부모 삭제가 느리다

PostgreSQL 과 Oracle 은 외래 키를 만들어도 자식 컬럼에 인덱스를 만들지 않는다. 부모를 지울 때 자식이 있는지 확인하려면 매번 자식 테이블 전체를 읽어야 한다. 부모 1만 행, 자식 100만 행에서 자식이 없는 부모 100행을 지웠다.

| 자식 인덱스 | 외래 키 트리거 시간 | 전체 |
|---|---|---|
| 없음 | 4,496 ms (호출 100회) | 4,497 ms |
| 있음 | 1.0 ms (호출 100회) | 1.1 ms |

행당 약 45ms 로, 순차 스캔 한 번의 시간이다. 부모 삭제가 드문 테이블이라면 드러나지 않다가 오래된 데이터를 정리하는 배치에서 터진다. 지울 자식이 하나도 없어도 비용은 같다.

MySQL InnoDB 는 인덱스가 없으면 자동으로 만든다. MySQL 에서 다른 DB 로 옮길 때 이 인덱스가 빠지기 쉽다. Oracle 은 성능 외에 잠금 문제가 더해진다. 인덱스 없는 외래 키에서 부모 키를 변경하거나 삭제하면 자식 테이블에 전체 테이블 잠금이 걸린다고 문서에 나온다.

PostgreSQL 에서 인덱스 없는 외래 키는 다음 질의로 찾는다. 외래 키 컬럼이 인덱스의 앞부분과 일치하는지를 본다.

```sql
select c.conrelid::regclass as child, c.conname
from pg_constraint c
where c.contype = 'f'
  and not exists (
    select 1 from pg_index i
    where i.indrelid = c.conrelid
      and (i.indkey::int2[])[0:cardinality(c.conkey) - 1] @> c.conkey);
```

모든 외래 키에 인덱스가 필요하지는 않다. 코드 테이블처럼 부모를 지우지 않고 자식 쪽 조건으로도 쓰지 않는다면 쓰기 비용만 늘어난다.

## 7. 운영 테이블에 외래 키 추가하기

그냥 추가하면 기존 데이터를 모두 검사하는 동안 양쪽 테이블에 쓰기를 막는 잠금이 유지된다. PostgreSQL 은 두 단계로 나눌 수 있다.

```sql
alter table ch2 add constraint ch2_fk
  foreign key(pid) references par not valid;      -- 1.2 ms
alter table ch2 validate constraint ch2_fk;       -- 101 ms (100만 행)
```

`NOT VALID` 는 "기존 행을 검사하지 않았다"는 표시일 뿐이고, 추가한 순간부터 새로 쓰는 행은 검사한다. 추가 직후 없는 부모를 넣으면 바로 실패한다. `pg_locks` 로 확인한 잠금은 다음과 같다.

| 단계 | 자식 테이블 | 부모 테이블 | 쓰기 |
|---|---|---|---|
| `ADD ... NOT VALID` | `ShareRowExclusiveLock` | `ShareRowExclusiveLock` | 막힘, 짧음 |
| `VALIDATE` | `ShareUpdateExclusiveLock` | `RowShareLock` | 허용 |
| `DROP CONSTRAINT` | `AccessExclusiveLock` | `AccessExclusiveLock` | 읽기도 막힘 |

첫 단계도 잠금을 얻기까지 기다리는 동안 뒤에 온 쓰기를 줄 세운다. `lock_timeout` 을 짧게 걸고 실패하면 재시도한다.

검증 단계에서 고아 행이 있으면 오류가 난다. 미리 `LEFT JOIN ... WHERE p.id IS NULL` 로 찾아 정리한다. Oracle 에서는 `ENABLE NOVALIDATE` 가 같은 역할을 한다.

대량 적재 때 `session_replication_role = replica` 로 검사를 끄는 방법은 조심해야 한다. 이 설정으로 부모 없는 999 를 넣으면 그대로 저장되고 제약은 여전히 유효한 상태로 표시된다. 나중에 `VALIDATE` 를 실행해도 이미 검증된 제약이라 다시 검사하지 않는다.

## 8. 자식을 넣으면 부모 행이 잠긴다

자식을 넣는 동안 부모가 지워지면 안 되므로 부모 행에 `FOR KEY SHARE` 잠금을 건다. `pgrowlocks` 로 보면 자식 `INSERT` 직후 부모 행에 `For Key Share` 가 나타난다. 이 상태에서 다른 세션이 부모에 한 작업의 결과다.

| 부모 행에 대한 작업 | 결과 |
|---|---|
| 키가 아닌 컬럼 `UPDATE` | 통과 |
| `SELECT ... FOR NO KEY UPDATE` | 통과 |
| `SELECT ... FOR UPDATE` | 대기 |
| `DELETE` | 대기 |

주문 행을 `FOR UPDATE` 로 잡고 처리하는 코드는 그 주문의 명세를 넣는 다른 트랜잭션과 서로 막는다. 키를 바꿀 의도가 없다면 `FOR NO KEY UPDATE` 로 충분하고 자식 삽입과 충돌하지 않는다. JPA 의 비관적 쓰기 잠금은 방언에 따라 생성되는 구문이 다르므로 실제 SQL 을 로그로 확인해야 한다.

두 트랜잭션이 같은 부모에 자식을 넣고 이어서 그 부모를 `FOR UPDATE` 로 잡으면 교착 상태가 된다. 서로 상대의 `KEY SHARE` 가 풀리기를 기다리기 때문이다. 부모를 먼저 잠그고 자식을 넣는 순서로 통일하면 사라진다.

외래 키는 읽기에 도움을 주기도 한다. PostgreSQL 은 여러 컬럼으로 조인할 때 외래 키 정보로 행 수를 더 정확히 추정한다. 다만 결과에 부모 컬럼을 쓰지 않는 `INNER JOIN` 을 외래 키 근거로 제거하지는 않는다. 같은 질의를 `LEFT JOIN` 으로 쓰면 부모의 유일성만으로 조인이 제거되어 자식만 읽었다.

## 9. 외래 키를 두지 않을 때

샤딩으로 부모와 자식이 다른 서버에 있거나 서비스마다 DB 가 나뉘면 외래 키를 걸 수 없다. 이때 사라지는 것은 고아 행 방지와 동시 삭제에 대한 보호다. 애플리케이션이 부모를 조회한 뒤 자식을 넣는 방식은 그 사이의 삭제를 막지 못한다. 부모를 물리 삭제하지 않고 상태로 표시하는 정책과 고아 행을 찾는 정기 점검 질의가 함께 있어야 한다.

| 증상 | 확인할 것 | 조치 |
|---|---|---|
| 부모 삭제가 느림 | `Trigger for constraint` 시간 | 자식 컬럼 인덱스 |
| 외래 키가 있는데 잘못된 참조 | 복합 키의 `NULL` | `NOT NULL`, `MATCH FULL` |
| 커밋에서 외래 키 오류 | `INITIALLY DEFERRED` 여부 | `SET CONSTRAINTS ... IMMEDIATE` |
| 부모 행에서 잠금 대기 | 자식 삽입 트랜잭션 | `FOR NO KEY UPDATE` |
| 제약 추가 중 쓰기 정지 | 한 번에 검증했는지 | `NOT VALID` 후 `VALIDATE` |
| `TRUNCATE` 거부 | 참조하는 테이블 | 자식과 함께 지정 |

`TRUNCATE ... CASCADE` 는 참조하는 모든 테이블을 비운다. 시험에서 부모만 비우려던 명령이 자식 두 테이블을 함께 비웠다. 외래 키의 `ON DELETE` 설정과 무관하게 작동하므로 운영에서는 대상 테이블을 직접 나열한다.

## 참고

- PostgreSQL 16, Constraints (Foreign Keys): https://www.postgresql.org/docs/16/ddl-constraints.html
- PostgreSQL 16, CREATE TABLE (REFERENCES, DEFERRABLE): https://www.postgresql.org/docs/16/sql-createtable.html
- PostgreSQL 16, ALTER TABLE (NOT VALID, VALIDATE CONSTRAINT): https://www.postgresql.org/docs/16/sql-altertable.html
- PostgreSQL 16, Explicit Locking (Row-Level Locks): https://www.postgresql.org/docs/16/explicit-locking.html
- Oracle Database 19c Concepts, Data Integrity 및 Locks and Foreign Keys: https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html
- MySQL 8.4 Reference Manual, FOREIGN KEY Constraints: https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html
