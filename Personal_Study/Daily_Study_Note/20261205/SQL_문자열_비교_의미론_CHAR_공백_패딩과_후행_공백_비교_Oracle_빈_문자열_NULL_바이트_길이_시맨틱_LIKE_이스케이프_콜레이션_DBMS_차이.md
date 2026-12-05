Notion 원본: https://www.notion.so/42d5a06fd6d381ed944cd0288185e4e1

# SQL 문자열 비교 의미론: CHAR 공백 패딩과 후행 공백 비교, VARCHAR 길이 초과 처리, Oracle 의 빈 문자열 NULL 과 바이트 길이 시맨틱, LIKE 이스케이프와 패딩 함정, 콜레이션·대소문자 비교의 DBMS 차이

> 2026-12-05 신규 주제 · 확장 대상: Oracle(문자 타입·NLS), SQLD(데이터 타입), MySQL·PostgreSQL 비교

## 학습 목표

- `CHAR(n)` 과 `VARCHAR(n)` 의 저장·비교·연결에서 후행 공백이 처리되는 방식을 실행 결과로 구분한다.
- Oracle 의 공백 채움 비교와 비채움 비교가 선택되는 조건, 빈 문자열이 NULL 이 되는 규칙을 조건식에 적용한다.
- `LIKE` 가 `CHAR` 컬럼의 패딩을 무시하지 않는 문제와 이스케이프 지정 방법을 DBMS 별로 짚는다.
- 길이 시맨틱(문자·바이트)과 콜레이션이 한글 데이터 저장과 대소문자 비교에 주는 영향을 대조한다.

## 1. CHAR(n) 은 공백을 채워 저장하고 비교에서 무시한다

`CHAR(n)` 은 고정 길이 타입이라 짧은 값의 뒤를 공백으로 채워 저장한다. 표준 SQL 은 이 패딩이 비교 결과에 영향을 주지 않도록 정했고, 그 결과 `CHAR` 값은 저장 형태와 비교 의미가 어긋난다. 아래 결과는 PostgreSQL 16.15(데이터베이스 콜레이션 `C.UTF-8`)에서 실행했다. Oracle 과 MySQL 의 동작은 각 공식 문서를 근거로 적었고 이 문서에서 실행하지는 않았다.

```sql
SELECT 'a'::char(3) = 'a  '::char(3)  AS c1,   -- t
       'a'::char(3) = 'a'::varchar    AS c2,   -- t
       'a'::varchar = 'a  '::varchar  AS c3,   -- f
       'a'::char(3) = 'a  '::text     AS c4;   -- f

SELECT length('a'::char(3))        AS len,    -- 1
       octet_length('a'::char(3))  AS oct,    -- 3
       'a'::char(3) || 'b'         AS cat;    -- ab
```

저장된 바이트는 3 인데 `length` 는 1 을 돌려주고 연결 결과는 `ab` 다. PostgreSQL 은 `CHAR` 값을 다른 문자열 타입으로 변환할 때 후행 공백을 제거하므로, 함수와 연산자 대부분에서 패딩이 사라진 값이 쓰인다. `c4` 가 거짓인 이유도 같다. `char` 쪽이 `text` 로 변환되며 `'a'` 가 되고, 상대인 `text` 값 `'a  '` 의 공백은 유의하므로 둘이 다르다. 비교 상대의 타입에 따라 같은 리터럴의 판정이 바뀐다.

유일 제약도 비교 의미를 따른다.

```sql
CREATE TEMP TABLE uc (c char(3) UNIQUE);
INSERT INTO uc VALUES ('a'), ('a ');
-- ERROR:  duplicate key value violates unique constraint "uc_c_key"
-- DETAIL:  Key (c)=(a  ) already exists.

CREATE TEMP TABLE u (v varchar(3) UNIQUE);
INSERT INTO u VALUES ('a'), ('a ');   -- 2행 삽입
```

`VARCHAR` 에서는 `'a'` 와 `'a '` 가 서로 다른 값이라 둘 다 들어간다. 사용자 입력을 그대로 넣는 코드 컬럼이 `VARCHAR` 면 눈으로 구분되지 않는 중복 키가 생긴다. 입력 경계에서 `TRIM` 하거나 `CHECK (v = rtrim(v))` 제약으로 막는다.

## 2. 길이 초과 값의 처리는 세 갈래다

선언 길이를 넘는 값은 상황에 따라 오류, 조용한 절단, 공백만 절단으로 갈린다.

```sql
CREATE TEMP TABLE t (c char(3), v varchar(3));

INSERT INTO t VALUES ('abcd', 'a');
-- ERROR:  value too long for type character(3)

INSERT INTO t VALUES ('a    ', 'a    ');   -- 성공
SELECT length(v) FROM t;                   -- 3

SELECT 'ab'::varchar(1);                   -- a
```

초과분이 전부 공백이면 오류 없이 선언 길이까지 잘린다. 표준이 요구하는 동작이다. 명시적 캐스트는 초과분이 공백이 아니어도 오류 없이 자른다. 이것도 표준 동작이며, 애플리케이션이 `CAST(:name AS varchar(10))` 형태로 값을 넘기면 데이터가 경고 없이 잘린다. MySQL 은 `sql_mode` 에 엄격 모드(`STRICT_TRANS_TABLES`)가 없으면 대입에서도 경고만 내고 자른다. 8.0 이후 기본값에는 엄격 모드가 들어 있지만 오래된 설정 파일이 이를 덮어쓴 서버가 남아 있다.

## 3. Oracle 은 양쪽 타입으로 비교 방식을 고른다

Oracle 은 문자 비교에 두 가지 의미론을 둔다. 공백 채움 비교(blank-padded)는 짧은 쪽을 공백으로 늘린 뒤 비교하고, 비채움 비교(nonpadded)는 후행 공백을 유의한 문자로 본다. 선택 규칙은 다음과 같다. 비교하는 양쪽이 모두 `CHAR`, `NCHAR`, 텍스트 리터럴, `USER` 함수 반환값이면 공백 채움 비교를 쓰고, 한쪽이라도 `VARCHAR2` 나 `NVARCHAR2` 면 비채움 비교를 쓴다.

```sql
-- code CHAR(5) 에 'A1' 저장 → 'A1   '
WHERE code = 'A1'        -- 참: CHAR 와 리터럴, 공백 채움 비교
WHERE code = :p_code     -- p_code 가 VARCHAR2 로 바인딩되면 거짓
WHERE code = v_code      -- PL/SQL 변수 v_code VARCHAR2(5) := 'A1' 이면 거짓
```

SQL 도구에서 리터럴로 실행하면 조회되는 조건이, 애플리케이션에서 바인드 변수로 실행하면 0건이 된다. JDBC 의 `setString` 은 값을 `VARCHAR2` 로 보내므로 비채움 비교가 선택되기 때문이다. 이 불일치는 실행 계획이나 통계와 무관하고 타입 규칙만으로 발생한다. 대응은 셋 중 하나다. 컬럼을 `VARCHAR2` 로 바꾸거나, 바인드 값을 선언 길이만큼 `RPAD` 하거나, 드라이버의 고정 길이 바인딩(`OraclePreparedStatement.setFixedCHAR`)을 쓴다. `RTRIM(code) = :p_code` 는 컬럼에 함수를 씌워 일반 인덱스를 못 쓰게 하므로 마지막 수단이다. 신규 설계에서는 길이가 고정된 코드값에도 `VARCHAR2` 를 쓰는 쪽이 이 문제를 원천적으로 없앤다.

## 4. Oracle 의 빈 문자열은 NULL 이다

Oracle 은 길이 0 인 문자열을 NULL 로 취급한다. 표준과 다른 동작이고 PostgreSQL·MySQL 과 결과가 갈린다.

```sql
-- PostgreSQL 16
SELECT '' IS NULL        AS empty_is_null,   -- f
       length('')        AS len0,            -- 0
       'a' || NULL       AS catnull,         -- NULL
       concat('a', NULL) AS concatnull;      -- a
```

| 식 | PostgreSQL | Oracle |
|---|---|---|
| `'' IS NULL` | 거짓 | 참 |
| `LENGTH('')` | 0 | NULL |
| `'a' \|\| NULL` | NULL | `'a'` |
| `col = ''` | 빈 문자열 행 | 항상 UNKNOWN, 0건 |
| `col <> ''` | 비어 있지 않은 행 | 항상 UNKNOWN, 0건 |
| `NOT NULL` 컬럼에 `''` 삽입 | 성공 | ORA-01400 |

Oracle 에서 `WHERE name <> ''` 는 `name <> NULL` 과 같아서 어떤 행도 반환하지 않는다. "값이 있는 행"은 `name IS NOT NULL` 로 쓴다. 반대로 연결 연산자는 Oracle 쪽이 관대해서 NULL 을 빈 문자열처럼 이어 붙인다. Oracle 에서 `first || ' ' || middle || ' ' || last` 로 작성한 식을 PostgreSQL 로 옮기면 `middle` 이 NULL 인 행의 결과 전체가 NULL 이 된다. 이식할 때는 `concat()` 이나 `COALESCE` 를 쓴다. 화면에서 빈 값으로 넘어온 필수 입력이 Oracle 에서는 `NOT NULL` 제약에 걸리고 다른 DBMS 에서는 통과한다는 차이도 같은 규칙에서 나온다.

## 5. MySQL 은 콜레이션이 패딩 여부를 정한다

MySQL 에서 후행 공백 처리는 타입이 아니라 콜레이션의 패드 속성이 결정한다. `utf8mb4_general_ci`, `utf8mb4_unicode_ci` 등 대부분의 콜레이션은 `PAD SPACE` 라서 `CHAR`·`VARCHAR`·`TEXT` 모두 `=` 비교에서 후행 공백을 무시한다. MySQL 8.0 의 기본 콜레이션 `utf8mb4_0900_ai_ci` 를 포함한 UCA 9.0.0 기반 콜레이션은 `NO PAD` 라서 후행 공백이 유의하다. 5.7 에서 8.0 으로 올리면서 콜레이션을 바꾸면 `WHERE code = 'A1 '` 의 결과와 유일 인덱스의 중복 판정이 달라진다. 콜레이션별 속성은 `INFORMATION_SCHEMA.COLLATIONS` 의 `PAD_ATTRIBUTE` 컬럼으로 확인한다.

조회 쪽에도 차이가 있다. MySQL 은 `CHAR` 값을 읽을 때 후행 공백을 제거해서 돌려준다(`PAD_CHAR_TO_FULL_LENGTH` 모드가 꺼진 기본 상태). `CHAR(5)` 에 `'A1 '` 를 넣고 읽으면 `'A1'` 이 나오므로, 공백이 의미를 갖는 값은 `CHAR` 에 저장할 수 없다.

## 6. LIKE 는 패딩을 무시하지 않는다

`=` 의 공백 규칙은 `LIKE` 에 적용되지 않는다. `LIKE` 는 패턴을 문자 단위로 대조하므로 `CHAR` 의 패딩이 그대로 걸린다.

```sql
CREATE TEMP TABLE emp (code char(5), name varchar(10));
INSERT INTO emp VALUES ('A1', 'kim'), ('A1 ', 'lee '), ('a1', 'KIM');

SELECT count(*) FROM emp WHERE code = 'A1';             -- 2
SELECT count(*) FROM emp WHERE code LIKE 'A1';          -- 0
SELECT count(*) FROM emp WHERE code LIKE 'A1%';         -- 2
SELECT count(*) FROM emp WHERE rtrim(code) LIKE 'A1';   -- 2
SELECT count(*) FROM emp WHERE name = 'lee';            -- 0
```

와일드카드가 없는 `LIKE` 를 `=` 대신 쓰는 동적 검색 조건(값이 있으면 `LIKE :v`)이 `CHAR` 컬럼에서 0건을 내는 원인이다. Oracle 과 MySQL 도 `LIKE` 에서는 후행 공백을 유의하게 본다. 마지막 줄은 `VARCHAR` 에 공백이 딸려 들어간 `'lee '` 가 `=` 로 찾아지지 않는 경우다.

패턴 문자 `%` 와 `_` 를 글자 그대로 찾으려면 이스케이프가 필요하다.

```sql
SELECT '500' LIKE '50%'             AS b,   -- t
       '500' LIKE '50\%'            AS c,   -- f
       '50%' LIKE '50#%' ESCAPE '#' AS d;   -- t
```

PostgreSQL 과 MySQL 은 `ESCAPE` 절을 생략하면 역슬래시를 이스케이프 문자로 쓴다. Oracle 에는 기본 이스케이프 문자가 없어서 `ESCAPE` 절을 적지 않으면 역슬래시가 일반 문자로 대조된다. 세 DBMS 에서 같은 뜻이 되려면 `ESCAPE` 절을 항상 명시한다. 사용자 검색어를 `'%' || :q || '%'` 로 감쌀 때 검색어 안의 `%`·`_`·이스케이프 문자를 치환하지 않으면 `_` 한 글자 입력이 전체 행과 일치한다. 이 처리는 바인드 변수 사용과 별개로 필요하다.

## 7. 길이 시맨틱과 콜레이션

`VARCHAR(3)` 의 3 이 무엇을 세는지가 DBMS 마다 다르다. PostgreSQL 과 MySQL 은 문자 수를 센다.

```sql
SELECT char_length('한글') AS chars, octet_length('한글') AS bytes;   -- 2, 6
SELECT '한글abc'::varchar(3);                                         -- 한글a
```

Oracle 의 `VARCHAR2(3)` 은 `NLS_LENGTH_SEMANTICS` 기본값이 `BYTE` 라서 3바이트다. `AL32UTF8` 데이터베이스에서 한글은 글자당 3바이트이므로 `VARCHAR2(3)` 에 `'한글'` 을 넣으면 ORA-12899(value too large for column)가 난다. `VARCHAR2(3 CHAR)` 로 선언하면 문자 수 기준이 되지만 컬럼당 상한 4000바이트(`MAX_STRING_SIZE=STANDARD`)는 그대로라 `VARCHAR2(4000 CHAR)` 에 한글 1334자 이상은 들어가지 않는다. `KO16MSWIN949` 에서 `AL32UTF8` 로 이관할 때 한글이 2바이트에서 3바이트로 늘어 기존 `BYTE` 길이 컬럼이 넘치는 것이 대표적인 장애다.

대소문자와 정렬 순서는 콜레이션이 정한다.

```sql
SELECT 'A' = 'a' AS ci, 'abc' LIKE 'ABC' AS lk, 'abc' ILIKE 'ABC' AS ilk;   -- f, f, t
SELECT 'Z' < 'a' AS b, 'a' < 'B' AS c;                                       -- t, f  (C 콜레이션)
SELECT x FROM (VALUES ('10'), ('9'), ('2'), ('100')) v(x) ORDER BY x;        -- 10, 100, 2, 9
```

PostgreSQL 과 Oracle 은 기본 비교가 대소문자를 구분하고, MySQL 은 기본 콜레이션이 `_ci` 라서 `'A' = 'a'` 가 참이다. 코드 포인트 순서인 `C` 콜레이션에서는 대문자 전체가 소문자보다 앞서고, 언어 콜레이션(`en_US`, ICU)에서는 `a < B` 가 참이 된다. 같은 `ORDER BY` 가 데이터베이스 생성 옵션에 따라 다른 순서를 낸다. `lower(name) = 'kim'` 방식의 대소문자 무시 검색은 함수 기반 인덱스(`CREATE INDEX ON emp (lower(name))`)가 있어야 인덱스를 탄다. 숫자를 문자열 컬럼에 저장하면 마지막 줄처럼 `'10'` 이 `'9'` 보다 앞선다. 범위 조건 `code BETWEEN '1' AND '9'` 에 `'10'` 이 포함되는 것도 같은 문자 단위 비교의 결과다.

## 8. 진단 요약

| 증상 | 원인 | 조치 |
|---|---|---|
| 리터럴로는 조회되는데 바인드 변수로는 0건 (Oracle) | `CHAR` 컬럼과 `VARCHAR2` 바인드의 비채움 비교 | 컬럼을 `VARCHAR2` 로, 또는 `RPAD`·`setFixedCHAR` |
| `CHAR` 컬럼의 `LIKE 'A1'` 이 0건 | `LIKE` 는 패딩을 대조 | `=` 사용 또는 패턴 끝에 `%` |
| `WHERE col <> ''` 가 0건 (Oracle) | 빈 문자열이 NULL | `IS NOT NULL` |
| 이식 후 연결 결과가 NULL | `\|\|` 의 NULL 전파 | `concat()` 또는 `COALESCE` |
| 보이지 않는 중복 키 | `VARCHAR` 의 후행 공백 | 입력 `TRIM`, `CHECK` 제약 |
| 8.0 업그레이드 후 `=` 결과 변화 (MySQL) | `PAD SPACE` 에서 `NO PAD` 콜레이션으로 변경 | `PAD_ATTRIBUTE` 확인, 데이터 정리 |
| ORA-12899 (한글) | `BYTE` 길이 시맨틱 | `VARCHAR2(n CHAR)` |
| `_` 검색이 전부 일치 | 패턴 문자 미이스케이프 | 치환 후 `ESCAPE` 절 명시 |
| `'10'` 이 `'9'` 앞에 정렬 | 문자 단위 비교 | 숫자 타입 사용 또는 캐스트 정렬 |

## 참고

- PostgreSQL 16 Documentation, Character Types: https://www.postgresql.org/docs/16/datatype-character.html
- PostgreSQL 16 Documentation, Pattern Matching (LIKE): https://www.postgresql.org/docs/16/functions-matching.html
- Oracle Database SQL Language Reference 19c, Data Type Comparison Rules: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Data-Type-Comparison-Rules.html
- Oracle Database SQL Language Reference 19c, Nulls: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Nulls.html
- Oracle Database Globalization Support Guide 19c, Length Semantics: https://docs.oracle.com/en/database/oracle/oracle-database/19/nlspg/choosing-character-set.html
- MySQL 8.0 Reference Manual, The CHAR and VARCHAR Types: https://dev.mysql.com/doc/refman/8.0/en/char.html
- MySQL 8.0 Reference Manual, Collation Pad Attributes: https://dev.mysql.com/doc/refman/8.0/en/charset-binary-collations.html#charset-binary-collations-pad-attributes
