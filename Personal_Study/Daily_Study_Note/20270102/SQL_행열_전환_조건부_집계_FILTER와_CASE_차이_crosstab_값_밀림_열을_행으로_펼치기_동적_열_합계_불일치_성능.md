Notion 원본: https://www.notion.so/4495a06fd6d38160b808cfc8cef5b123

# SQL 행열 전환: 조건부 집계와 `FILTER`, 셀 안의 중복과 NULL, crosstab 의 값 밀림, 열을 행으로 펼치기, 동적 열, 합계 불일치, 실행 비용

> 2027-01-02 신규 주제 · 확장 대상: SQLD(집계), Oracle(PIVOT), PostgreSQL

## 학습 목표

- 행을 열로 바꾸는 쿼리에서 한 칸에 여러 행이 모일 때의 처리를 명시한다.
- `sum`, `count`, `avg` 에 `CASE` 를 넣을 때 `ELSE 0` 이 만드는 오답을 찾아낸다.
- 열 합계와 전체 합계가 어긋나는 원인을 쿼리 안에서 드러낸다.
- 열 목록이 변하는 화면을 SQL 과 애플리케이션 중 어디서 처리할지 정한다.

## 1. 예제와 기본형

PostgreSQL 16.16 에서 실행했다. 결과의 `∅` 는 NULL 이다. 급여 항목 테이블을 사원당 한 행으로 바꾸는 상황을 쓴다.

```sql
CREATE TABLE pay(emp int, item text, amt numeric);
INSERT INTO pay VALUES
	(1,'BASE',300),(1,'MEAL',20),(1,'MEAL',5),
	(2,'BASE',280),(2,'OT',50),
	(3,'BASE',310),(3,'MEAL',NULL),
	(4,'CAR',20);

SELECT emp,
	sum(amt) FILTER (WHERE item = 'BASE') AS base,
	sum(amt) FILTER (WHERE item = 'MEAL') AS meal,
	sum(amt) FILTER (WHERE item = 'OT')   AS ot,
	sum(amt) AS total
FROM pay
GROUP BY emp
ORDER BY emp;
```

| emp | base | meal | ot | total |
|---|---|---|---|---|
| 1 | 300 | 25 | ∅ | 325 |
| 2 | 280 | ∅ | 50 | 330 |
| 3 | 310 | ∅ | ∅ | 310 |
| 4 | ∅ | ∅ | ∅ | 20 |

행열 전환은 특별한 기능이 아니라 조건이 붙은 집계다. 그룹마다 한 행이 나오고, 열마다 어떤 행을 모을지 고른다. `FILTER` 는 표준 문법이고 PostgreSQL 이 지원한다. Oracle 19c 와 MySQL 은 지원하지 않으므로 `sum(CASE WHEN item = 'BASE' THEN amt END)` 로 적는다(일반 지식). 계산 결과는 같다.

집계를 쓰지 않고 `CASE` 만 나열하면 원본 행 수만큼 행이 남고 열마다 한 칸씩만 차 있는 표가 된다. 그룹과 집계가 행을 접는 역할을 한다.

## 2. 한 칸에 여러 행이 모일 때

사원 1의 식대는 두 행이다. `sum` 이 25를 만들었지만 그것이 맞는지는 데이터의 뜻에 달려 있다. 집계 함수를 고르는 일이 곧 중복을 어떻게 볼지 정하는 일이다.

문자 값은 더하지 못하니 `max` 를 습관처럼 쓴다.

```sql
SELECT emp,
	max(v) FILTER (WHERE k = 'TEL') AS tel,
	string_agg(v, ',' ORDER BY v) FILTER (WHERE k = 'TEL') AS tels,
	count(*) FILTER (WHERE k = 'TEL') AS n
FROM contact
GROUP BY emp;
-- tel = 010-2, tels = 010-1,010-2, n = 2
```

전화번호가 둘인데 `max` 는 사전순으로 뒤의 것 하나만 보여 준다. 오류도 경고도 없다. 한 칸에 하나만 있어야 하는 데이터라면 원본에 유일 제약을 거는 것이 먼저이고, 걸 수 없다면 `count(*) FILTER (...) > 1` 을 함께 뽑아 중복을 드러낸다.

여러 개를 의도적으로 보여 주려면 번호를 매겨 열로 나눈다.

```sql
SELECT emp,
	max(v) FILTER (WHERE rn = 1) AS tel1,
	max(v) FILTER (WHERE rn = 2) AS tel2
FROM (
	SELECT emp, v, row_number() OVER (PARTITION BY emp ORDER BY v) AS rn
	FROM contact WHERE k = 'TEL'
) t
GROUP BY emp;
```

여기서 `max` 는 안전하다. `rn` 으로 한 행만 남는 것이 보장되기 때문이다. 세 번째 번호부터는 사라지므로 화면에 "외 n건"이 필요한지 따져 본다.

## 3. ELSE 0 의 함정

`CASE` 에 `ELSE 0` 을 붙이는 관습은 `sum` 에서만 무해하다. 식대로 비교했다.

| 식 | 사원 1 | 사원 2 | 사원 3 |
|---|---|---|---|
| `sum(CASE WHEN 식대 THEN amt END)` | 25 | ∅ | ∅ |
| `sum(CASE WHEN 식대 THEN amt ELSE 0 END)` | 25 | 0 | 0 |
| `count(CASE WHEN 식대 THEN 1 END)` | 2 | 0 | 1 |
| `count(CASE WHEN 식대 THEN 1 ELSE 0 END)` | 3 | 2 | 2 |
| `avg(CASE WHEN 식대 THEN amt ELSE 0 END)` | 8.33 | 0.00 | 0.00 |
| `avg(amt) FILTER (WHERE 식대)` | 12.50 | ∅ | ∅ |

`count` 는 NULL 이 아닌 값을 세므로 0도 센다. 식대 건수를 물었는데 전체 행 수가 나온다. `avg` 는 다른 항목까지 분모에 넣는다. `min` 은 0이 최솟값이 된다. `FILTER` 에는 `ELSE` 가 없어 이 실수를 할 수 없다.

사원 3의 식대는 행은 있지만 금액이 NULL 이다. `sum` 만 보면 항목이 없는 사원 2와 구분되지 않는다. "대상이 아님"과 "아직 입력하지 않음"을 구분해야 하는 화면이면 건수 열을 함께 가져온다.

0으로 채우는 일은 바깥에서 `coalesce(sum(...), 0)` 로 한다. 열끼리 더할 때는 꼭 필요하다. `base + meal` 은 사원 2와 3에서 NULL 이 됐고 `coalesce` 를 씌우자 280과 310이 나왔다.

조건이 부정형이면 NULL 을 한 번 더 본다. `FILTER (WHERE item <> 'BASE')` 는 `item` 이 NULL 인 행을 빼놓는다. 세 행으로 시험하니 1건이었고 `IS DISTINCT FROM 'BASE'` 로 바꾸니 2건이 됐다.

## 4. 사라지는 행

열에 쓰는 항목만 읽으려고 `WHERE item IN ('BASE')` 를 더하면 사원 4가 결과에서 없어진다. 그룹은 남아 있는 행으로만 만들어지기 때문이다. `FILTER` 안의 조건은 행을 지우지 않고 `WHERE` 의 조건은 지운다.

모든 사원이 나와야 하는 표는 사원 테이블에서 시작한다.

```sql
SELECT e.emp,
	sum(p.amt) FILTER (WHERE p.item = 'BASE') AS base
FROM employee e
LEFT JOIN pay p ON p.emp = e.emp AND p.item IN ('BASE', 'MEAL')
GROUP BY e.emp;
```

항목 조건을 `ON` 에 두었다는 점이 중요하다. `WHERE` 로 옮기면 외부 조인이 내부 조인으로 변해 급여가 없는 사원이 다시 사라진다.

월별 표에서는 조건의 범위도 확인한다. `extract(month from d) = 1` 은 2026년 1월과 2027년 1월을 한 칸에 더한다. 두 해의 데이터를 넣어 보니 2건이 한 열에 모였다. 연도를 그룹에 넣거나 `d >= '2027-01-01' AND d < '2027-02-01'` 처럼 범위로 적는다.

## 5. 합계가 맞지 않는 표

1절의 사원 4는 열이 모두 비었는데 합계가 20이다. 열 목록에 없는 `CAR` 항목이 있기 때문이다. 항목이 새로 추가되면 모든 행열 전환 쿼리가 이렇게 조용히 낡는다.

나머지를 모으는 열을 하나 두면 드러난다.

```sql
SELECT emp,
	sum(amt) AS total,
	sum(amt) FILTER (WHERE item IN ('BASE','MEAL','OT')) AS listed,
	sum(amt) FILTER (WHERE item NOT IN ('BASE','MEAL','OT')) AS etc
FROM pay
GROUP BY emp;
-- 사원 4: total 20, listed ∅, etc 20
```

`etc` 가 비어 있지 않으면 열 목록을 고쳐야 한다는 신호다. 화면에 "기타"로 보여 주거나 배치에서 검사해 알림을 낸다. 3절처럼 `item` 이 NULL 일 수 있으면 `NOT IN` 에서 빠지므로 `item IS NULL OR` 를 더한다.

전체 합계 행은 `GROUP BY ROLLUP(emp)` 로 붙는다. 이때 각 열의 합계는 원본에서 다시 계산되므로 `avg` 열에서도 "평균의 평균"이 아닌 올바른 값이 나온다.

## 6. 조인으로 만드는 방식

항목마다 같은 테이블을 외부 조인하는 쿼리도 자주 보인다.

```sql
SELECT e.emp, b.amt AS base, m.amt AS meal
FROM employee e
LEFT JOIN pay b ON b.emp = e.emp AND b.item = 'BASE'
LEFT JOIN pay m ON m.emp = e.emp AND m.item = 'MEAL';
```

사원 1이 두 행으로 나왔다. 식대 두 행이 기본급을 복제해 300이 두 번 찍힌다. 밖에서 합치면 기본급이 600이 된다. 이 형태는 `(emp, item)` 이 유일하다는 제약이 있을 때만 쓴다.

120만 행(사원 10만, 12개월)을 12열로 바꾸는 시간을 세 번씩 쟀다. `work_mem` 은 256MB, 병렬은 껐고 `(emp, mon)` 인덱스에 금액을 포함시켰다.

| 방식 | 측정값 |
|---|---|
| `FILTER` 12개 | 1.64초, 1.59초, 1.13초 |
| `CASE` 12개 | 1.34초, 1.52초, 1.39초 |
| 외부 조인 12번 | 3.20초, 1.11초, 1.12초 |
| 스칼라 서브쿼리 12개 | 2.27초, 3.39초, 2.57초 |

`FILTER` 와 `CASE` 의 차이는 측정 흔들림 안에 있다. 외부 조인은 데이터가 메모리에 올라온 뒤에는 밀리지 않았다. 그러니 조건부 집계를 고르는 이유는 속도보다 중복에 안전하고 열을 더하기 쉽다는 점이다. 스칼라 서브쿼리는 꾸준히 느렸고, 전체가 아니라 사원 몇 명만 조회할 때 어울린다.

필요한 달이 둘뿐이면 `WHERE mon IN (1, 2)` 를 함께 적는다. `FILTER` 만 두 개 적은 쿼리는 120만 행을 모두 읽었고, `WHERE` 를 더하자 20만 행만 읽었다. 옵티마이저는 모든 `FILTER` 의 합집합을 `WHERE` 로 끌어올려 주지 않는다.

뷰로 감싼 경우, 그룹 키 조건 `emp = 5` 는 안으로 밀려 들어가 12행만 읽었다. 전환된 열에 거는 조건 `m1 > 990` 은 모든 그룹을 계산한 뒤 9만 9천여 행을 버렸다. 전환된 표를 검색 대상으로 쓰는 화면이라면 원본에서 대상 사원을 먼저 고른다.

## 7. crosstab 의 값 밀림

PostgreSQL 의 `tablefunc` 확장에는 `crosstab` 이 있다. 인자를 하나만 주는 형태는 항목 이름을 보지 않고 나온 순서대로 칸을 채운다.

```sql
SELECT * FROM crosstab(
	$$SELECT emp, item, amt FROM pay ORDER BY 1, 2$$
) AS t(emp int, base numeric, meal numeric, ot numeric);
```

| emp | base | meal | ot |
|---|---|---|---|
| 1 | 300 | 5 | 20 |
| 2 | 280 | 50 | ∅ |
| 3 | 310 | ∅ | ∅ |
| 4 | 20 | ∅ | ∅ |

사원 2의 초과근무 50이 식대 칸에, 사원 4의 차량비 20이 기본급 칸에 들어갔다. 오류는 없다. 모든 사원이 모든 항목을 정확히 한 행씩 가질 때만 맞는 함수다.

항목 목록을 두 번째 인자로 주면 이름으로 짝을 짓는다.

```sql
SELECT * FROM crosstab(
	$$SELECT emp, item, sum(amt) FROM pay GROUP BY 1, 2 ORDER BY 1$$,
	$$VALUES ('BASE'), ('MEAL'), ('OT')$$
) AS t(emp int, base numeric, meal numeric, ot numeric);
```

이 형태도 한 칸에 행이 둘이면 마지막 것만 남긴다. 미리 묶지 않고 실행하면 사원 1의 식대가 25가 아니라 5였다. 목록에 없는 `CAR` 는 말없이 버려진다. 항목 수와 열 정의 수가 다르면 그때는 오류가 난다. 첫 인자를 정렬하지 않으면 같은 사원이 두 행으로 쪼개지는 것도 확인했다. 조건부 집계보다 얻는 것이 적어 새 코드에는 권하지 않는다.

Oracle 의 `PIVOT` 절은 이름으로 짝을 짓고 집계 함수를 요구하므로 밀림은 없다. 대신 `PIVOT` 에 언급하지 않은 모든 열이 암묵적인 그룹 키가 된다. 원본 테이블에 바로 쓰면 일련번호나 등록일시 때문에 행이 접히지 않는다. 필요한 열만 고른 인라인 뷰에 적용한다(Oracle 공식 문서 기준, 이 환경에서는 실행하지 않음).

## 8. 열을 행으로 펼치기

반대 방향은 `LATERAL` 과 `VALUES` 로 한다.

```sql
SELECT w.emp, v.mon, v.amt
FROM wide w
CROSS JOIN LATERAL (VALUES (1, w.m1), (2, w.m2), (3, w.m3)) AS v(mon, amt)
WHERE v.amt IS NOT NULL;
```

빈 칸은 NULL 행으로 나오므로 남길지 정한다. Oracle 의 `UNPIVOT` 은 기본이 제외이고 `INCLUDE NULLS` 로 바꾼다(공식 문서). 두 DB 를 오가며 쿼리를 옮길 때 행 수가 달라지는 원인이다.

열의 타입이 섞이면 `VALUES types integer and text cannot be matched` 오류가 난다. 한쪽으로 형변환한다. 열이 많으면 `jsonb_each_text(to_jsonb(w) - 'emp')` 로 열 이름까지 자동으로 펼칠 수 있지만 값이 모두 텍스트가 된다. 이관 검증처럼 열 단위 비교가 목적일 때 편하다.

`UNION ALL` 로 열마다 한 번씩 읽는 방법도 같은 결과를 낸다. 10만 행 4열에서 테이블을 네 번 읽는데도 28ms 로, 158ms 가 걸린 `LATERAL` 보다 빨랐다. 메모리에 다 올라온 작은 테이블이라 그렇다. 원본이 테이블이 아니라 무거운 서브쿼리라면 그 서브쿼리를 네 번 실행하는 셈이므로 `LATERAL` 이 유리하다.

## 9. 열 목록이 변할 때

SQL 은 실행 전에 열의 개수와 타입이 정해져야 한다. 항목이 데이터로 관리되면 문장을 만들어야 한다.

```sql
SELECT format(
	'SELECT emp, %s FROM pay GROUP BY emp ORDER BY emp',
	string_agg(
		format('sum(amt) FILTER (WHERE item = %L) AS %I', item, item),
		', ' ORDER BY item))
FROM (SELECT DISTINCT item FROM pay) t;
```

값은 `%L`, 열 이름은 `%I` 로 감싼다. 항목 이름에 따옴표가 있어도 안전하게 처리됐다. 직접 이어 붙이면 사용자가 등록한 항목 이름이 SQL 주입 경로가 된다. 열 이름은 63바이트에서 잘린다. 한글 30자를 별칭으로 쓰니 21자로 줄었고, 앞부분이 같은 두 항목은 같은 이름이 될 수 있다. 별칭은 코드로 두고 표시 이름은 따로 내려준다.

열이 변하는 결과는 받는 쪽도 어렵다. DTO 를 만들 수 없고 캐시된 실행 계획도 항목이 바뀔 때마다 새로 생긴다. 대안은 세 가지다.

- 행 그대로 내려주고 화면이나 서비스에서 전환한다. 열이 수십 개 이하이고 페이지 단위로 읽는다면 가장 단순하다.
- `jsonb_object_agg(item, amt)` 로 한 열에 담는다. 같은 키가 둘이면 마지막 값만 남아 사원 1의 식대가 5가 됐으므로 먼저 합산한다.
- 엑셀처럼 열이 꼭 필요한 출력만 동적 SQL 로 만든다.

급여 대장처럼 항목 순서와 표시 이름이 관리되는 화면이면 첫 번째가 유지보수에 유리하다. 항목 마스터를 따로 내려주고 그 순서로 열을 그리면, 항목이 추가돼도 쿼리를 고치지 않는다.

## 10. 점검 쿼리

전환 쿼리를 배포하기 전에 원본과 총합을 맞춰 본다. 중복과 누락이 모두 여기서 걸린다.

```sql
SELECT emp, item, count(*) FROM pay
GROUP BY emp, item HAVING count(*) > 1;

SELECT DISTINCT item FROM pay
WHERE item IS NULL OR item NOT IN ('BASE', 'MEAL', 'OT');
```

첫 쿼리에서 행이 나오면 칸마다 집계 함수의 뜻을 다시 확인한다. 둘째 쿼리에서 행이 나오면 표에 나타나지 않는 금액이 있다.

## 참고

- PostgreSQL 16, Aggregate Expressions 의 FILTER: https://www.postgresql.org/docs/16/sql-expressions.html#SYNTAX-AGGREGATES
- PostgreSQL 16, tablefunc: https://www.postgresql.org/docs/16/tablefunc.html
- PostgreSQL 16, format: https://www.postgresql.org/docs/16/functions-string.html#FUNCTIONS-STRING-FORMAT
- PostgreSQL 16, Identifiers: https://www.postgresql.org/docs/16/sql-syntax-lexical.html
- Oracle 19c, SELECT 의 pivot_clause 와 unpivot_clause: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html
