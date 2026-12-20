Notion 원본: https://www.notion.so/43c5a06fd6d381bd83b6fb98e0969202

# SQL 날짜·시간 타입 의미론: DATE·TIMESTAMP·TIMESTAMP WITH TIME ZONE 저장 모델, BETWEEN 경계와 반열린 구간, 컬럼 가공과 인덱스, 월말 연산과 interval 3필드, ISO 주차, Oracle DATE·ADD_MONTHS 와 MySQL 의 차이

> 2026-12-20 신규 주제 · 확장 대상: Oracle(DATE·날짜 함수), SQLD(데이터 타입·함수), PostgreSQL·MySQL 비교

## 학습 목표

- `timestamp` 와 `timestamptz` 가 저장하는 값의 차이를 세션 시간대를 바꿔 조회한 결과로 구분한다.
- `BETWEEN` 으로 기간을 조회할 때 누락되는 행을 재현하고 반열린 구간 조건으로 고쳐 쓴다.
- 날짜 컬럼을 가공한 조건이 인덱스를 타지 못하는 것을 실행 계획으로 확인하고 식 인덱스의 제약을 짚는다.
- 월 덧셈의 말일 절삭, `interval` 의 월·일·시간 분리, ISO 주차 연도를 실행 결과로 대조하고 Oracle 과의 차이를 정리한다.

## 1. 세 타입이 저장하는 것

날짜·시간 타입은 "달력 위의 표기"를 저장하는 타입과 "시간축 위의 한 점"을 저장하는 타입으로 나뉜다. 아래 결과는 PostgreSQL 16.15, 세션 시간대 `Asia/Seoul` 에서 실행했다. Oracle 과 MySQL 의 동작은 각 공식 문서를 근거로 적었고 이 문서에서 실행하지는 않았다.

```sql
create temp table ev (id int, ts timestamp, tstz timestamptz);
insert into ev values
  (1, '2026-12-20 09:00:00+00', '2026-12-20 09:00:00+00'),
  (2, '2026-12-20 09:00:00',    '2026-12-20 09:00:00');
select * from ev order by id;
```

```text
 id |         ts          |          tstz
----+---------------------+------------------------
  1 | 2026-12-20 09:00:00 | 2026-12-20 18:00:00+09
  2 | 2026-12-20 09:00:00 | 2026-12-20 09:00:00+09
```

`timestamp`(without time zone)는 입력 문자열의 오프셋 `+00` 을 오류 없이 버리고 `09:00` 이라는 표기만 저장한다. `timestamptz` 는 오프셋을 반영해 UTC 시각으로 바꿔 저장하고, 조회할 때 세션 시간대로 변환해 보여 준다. 오프셋이 없는 입력(2번 행)은 세션 시간대의 시각으로 해석한다. 세션 시간대를 `UTC` 로 바꿔 같은 행을 조회하면 차이가 드러난다.

```text
 id |         ts          |          tstz
----+---------------------+------------------------
  1 | 2026-12-20 09:00:00 | 2026-12-20 09:00:00+00
  2 | 2026-12-20 09:00:00 | 2026-12-20 00:00:00+00
```

`ts` 는 그대로이고 `tstz` 는 표시만 달라졌다. 이름과 달리 `timestamptz` 는 시간대를 저장하지 않는다. 저장되는 것은 UTC 기준의 한 시점이고, 입력에 있던 `+09` 나 `Asia/Seoul` 이라는 정보는 남지 않는다. 사건이 일어난 시각(로그인, 결재, 출퇴근 태깅)은 `timestamptz`, 시점이 아닌 달력 값(생년월일, 근무일, 휴가 시작일)은 `date`, "매일 09:00" 같은 지역 벽시계 표기는 `timestamp` 나 `time` 이 맞는다.

타입 간 비교는 암묵 변환을 거친다. `date '2026-12-20' = timestamp '2026-12-20 00:00'` 은 참이고, `timestamp '2026-12-20 00:00' = timestamptz '2026-12-20 00:00+09'` 도 서울 세션에서는 참이다. 뒤의 비교는 `timestamp` 를 세션 시간대로 해석한 결과라 세션 설정이 바뀌면 같은 쿼리의 결과가 달라진다.

## 2. AT TIME ZONE 은 방향에 따라 반대 변환이다

`AT TIME ZONE` 은 입력 타입에 따라 결과 타입이 바뀐다.

```sql
select tstz at time zone 'UTC' as to_ts, ts at time zone 'UTC' as to_tstz from ev where id = 2;
```

```text
        to_ts        |        to_tstz
---------------------+------------------------
 2026-12-20 00:00:00 | 2026-12-20 18:00:00+09
```

`timestamptz AT TIME ZONE 'UTC'` 는 그 시점이 UTC 에서 몇 시인지를 `timestamp` 로 돌려준다. `timestamp AT TIME ZONE 'UTC'` 는 그 표기를 UTC 의 시각으로 해석해 `timestamptz` 로 만든다. 같은 문법이 한쪽은 시간대를 떼고 다른 쪽은 붙인다. 근태처럼 "한국 날짜 기준 하루"로 집계하려면 `(tagged_at at time zone 'Asia/Seoul')::date` 로 명시하고 세션 설정에 기대지 않는다. `date_trunc` 도 같다. `date_trunc('day', timestamptz '2026-12-20 03:00+09')` 는 서울 세션에서 `2026-12-20 00:00:00+09`, 세 번째 인자로 `'UTC'` 를 주면 `2026-12-19 09:00:00+09`(UTC 자정)가 된다.

## 3. BETWEEN 은 시각이 있는 컬럼에서 마지막 날을 잃는다

`BETWEEN a AND b` 는 `>= a AND <= b` 다. 날짜 리터럴이 `timestamp` 와 비교되면 자정으로 확장된다.

```sql
create temp table att (id int, at timestamp);
insert into att values
  (1,'2026-12-01 00:00:00'), (2,'2026-12-31 00:00:00'), (3,'2026-12-31 18:30:00'),
  (4,'2026-12-31 23:59:59.500'), (5,'2027-01-01 00:00:00');
```

| 조건 | 반환된 id |
|---|---|
| `at between '2026-12-01' and '2026-12-31'` | 1, 2 |
| `at between '2026-12-01' and '2026-12-31 23:59:59'` | 1, 2, 3 |
| `at >= '2026-12-01' and at < '2027-01-01'` | 1, 2, 3, 4 |
| `at::date between '2026-12-01' and '2026-12-31'` | 1, 2, 3, 4 |

첫 조건은 12월 31일 자정 이후의 행(3, 4)을 전부 놓친다. `23:59:59` 를 붙이는 보정은 소수 초가 있는 4번 행을 놓친다. `23:59:59.999999` 까지 쓰면 맞지만 컬럼 정밀도에 의존하는 값이 쿼리에 박힌다. 정밀도가 다른 DBMS 나 타입으로 옮기면 다시 깨진다. 시작은 포함하고 끝은 제외하는 반열린 구간 `>= 시작 AND < 다음 구간 시작` 은 정밀도와 무관하게 맞고, 연속한 구간끼리 겹치지도 비지도 않는다. 월별 집계를 여러 달 이어 붙일 때 경계 행이 두 번 세어지거나 빠지지 않는다.

기간 겹침 판정도 같은 관례를 따른다. 표준 `OVERLAPS` 는 반열린 구간으로 계산해 `(date '2026-12-01', date '2026-12-10') overlaps (date '2026-12-10', date '2026-12-20')` 이 거짓이다. 휴가처럼 종료일을 포함하는 구간이면 `daterange('2026-12-01','2026-12-10','[]') && daterange('2026-12-10','2026-12-20','[]')` 처럼 경계 포함을 명시해야 참이 된다. 테이블 설계 단계에서 종료 컬럼이 "마지막 날"인지 "다음 날"인지 정해 두지 않으면 조건마다 `+1` 이 붙었다 빠졌다 한다.

## 4. 컬럼을 가공하면 인덱스를 쓰지 못한다

표의 네 번째 조건 `at::date between ...` 은 결과는 맞지만 비용이 다르다. 40만 행에 `at` 인덱스를 만들고 실행 계획을 비교했다.

```sql
create temp table big as
  select g id, timestamp '2026-01-01' + g * interval '1 minute' as at from generate_series(1, 400000) g;
create index big_at on big(at); analyze big;
explain (costs off) select count(*) from big where at >= '2026-06-01' and at < '2026-06-02';
explain (costs off) select count(*) from big where at::date = date '2026-06-01';
explain (costs off) select count(*) from big where to_char(at,'YYYYMMDD') = '20260601';
```

```text
 Aggregate
   ->  Index Only Scan using big_at on big
         Index Cond: ((at >= '2026-06-01 00:00:00'::timestamp without time zone) AND (at < '2026-06-02 00:00:00'::timestamp without time zone))

 Aggregate
   ->  Seq Scan on big
         Filter: ((at)::date = '2026-06-01'::date)

 Aggregate
   ->  Seq Scan on big
         Filter: (to_char(at, 'YYYYMMDD'::text) = '20260601'::text)
```

컬럼에 캐스트나 함수를 씌우면 플래너는 `at` 인덱스의 정렬 순서를 쓸 수 없어 전체를 읽는다. Oracle 의 `TRUNC(col) = :d`, `TO_CHAR(col, 'YYYYMMDD') = :s` 도 같은 이유로 일반 인덱스를 쓰지 못한다. 조건을 컬럼 쪽이 아니라 상수 쪽에서 범위로 바꾸는 것이 기본 해법이다. 쿼리를 고칠 수 없으면 식 인덱스를 만든다. `create index big_at_d on big((at::date))` 뒤에는 두 번째 쿼리가 `Index Scan using big_at_d` 로 바뀌었다.

식 인덱스에는 제약이 있다. 같은 식을 `timestamptz` 컬럼에 쓰면 생성이 거부된다.

```sql
create index bz_d on bz((at::date));   -- at 이 timestamptz
-- ERROR:  functions in index expression must be marked IMMUTABLE
create index bz_d2 on bz(((at at time zone 'Asia/Seoul')::date));   -- 성공
```

`timestamptz` 를 `date` 로 바꾸는 결과는 세션 시간대에 따라 달라지므로 인덱스에 저장할 수 없다. 시간대를 식에 고정하면 결과가 결정적이라 허용된다. 이 오류는 1장의 "세션 설정에 따라 날짜가 달라진다"는 사실을 DBMS 가 강제로 드러내는 지점이다.

## 5. 날짜 산술: 뺄셈의 타입과 월말 절삭

뺄셈의 결과 타입은 피연산자 타입에 따라 다르다. `date '2026-12-20' - date '2026-01-01'` 은 `integer` 353, `date + 30` 은 `date` 2027-01-19 다. `timestamp` 끼리 빼면 `interval` 이다(`19 days 01:30:00`). 일수만 필요하면 `extract(day from ...)` 로 꺼내거나 양쪽을 `date` 로 바꿔 뺀다.

월 단위 덧셈은 대상 월에 그 날짜가 없으면 말일로 자른다.

```sql
select date '2026-01-31' + interval '1 month' a,
       date '2024-02-29' + interval '1 year' c,
       (date '2026-01-31' + interval '1 month') + interval '1 month' d,
       date '2026-01-31' + interval '2 month' e;
```

```text
          a          |          c          |          d          |          e
---------------------+---------------------+---------------------+---------------------
 2026-02-28 00:00:00 | 2025-02-28 00:00:00 | 2026-03-28 00:00:00 | 2026-03-31 00:00:00
```

1월 31일에 한 달을 더하면 2월 28일이다. 여기에 다시 한 달을 더하면 3월 28일이고(`d`), 처음부터 두 달을 더하면 3월 31일이다(`e`). 월 덧셈은 결합법칙이 성립하지 않는다. 매월 말일 지급일, 월 단위 계약 갱신일처럼 반복되는 날짜를 "직전 값 + 1개월"로 누적하면 한 번 28일로 잘린 뒤 계속 28일에 머문다. 기준일을 고정하고 `기준일 + n * interval '1 month'` 로 매번 계산해야 한다. `date + interval` 의 결과가 `timestamp` 라는 점도 표에서 보인다. `date` 가 필요하면 `::date` 로 되돌린다. 해당 월의 말일은 `(date_trunc('month', d) + interval '1 month' - interval '1 day')::date` 로 구하고 2026년 2월 10일에 대해 `2026-02-28` 이 나온다.

`age(date '2026-12-20', date '2024-02-29')` 는 `2 years 9 mons 20 days` 처럼 달력 단위로 분해한 값을 준다. 근속 기간 표시에는 맞지만 `age(date '2026-03-31', date '2026-02-28')` 이 `1 mon 3 days` 인 반면 날짜 차이는 31일이라, 일수 계산에 `age` 를 쓰면 안 된다.

## 6. interval 은 월·일·마이크로초를 따로 가진다

`interval` 은 단일 길이가 아니라 월, 일, 마이크로초 세 필드의 묶음이다. 한 달의 일수와 하루의 시간 수가 달력에 따라 달라지기 때문이다. 서머타임이 있는 시간대에서 차이가 보인다. 세션 시간대를 `America/New_York` 으로 두고 2026년 3월 8일 전환일을 넘겼다.

```sql
select timestamptz '2026-03-07 12:00' + interval '1 day' d1,
       timestamptz '2026-03-07 12:00' + interval '24 hours' h24;
```

```text
           d1           |          h24
------------------------+------------------------
 2026-03-08 12:00:00-04 | 2026-03-08 13:00:00-04
```

`1 day` 는 달력상 다음 날 같은 시각이고 `24 hours` 는 실제 경과 시간이다. 그날은 23시간이라 결과가 한 시간 어긋난다. 한국은 서머타임이 없어 서울 세션에서는 두 결과가 같지만, UTC 로 저장한 데이터를 해외 지사 시간대로 계산하는 순간 차이가 생긴다.

비교 연산은 이 구분을 지운다. `interval '1 day' = interval '24 hours'` 와 `interval '1 month' = interval '30 days'` 는 둘 다 참이다. 비교할 때는 1개월을 30일, 1일을 24시간으로 환산하기 때문이다. `extract(epoch from interval '1 month')` 도 2592000(30일)이다. 덧셈에서는 다르게 동작하는 두 값이 같다고 판정되므로 `interval` 컬럼에 유일 제약이나 `GROUP BY` 를 걸면 의미가 다른 값이 합쳐진다.

## 7. 요일과 주차는 기준이 둘이다

2026년 12월 20일은 일요일이다. `extract(dow ...)` 는 0(일요일=0), `extract(isodow ...)` 는 7(월요일=1, 일요일=7)을 돌려준다. 주차는 연도 경계에서 달력 연도와 어긋난다.

```sql
select extract(week from date '2027-01-01') wk, extract(isoyear from date '2027-01-01') iy,
       to_char(date '2027-01-01','YYYY-IYYY-IW') f;
```

```text
 wk |  iy  |      f
----+------+--------------
 53 | 2026 | 2027-2026-53
```

ISO 8601 주차는 월요일에 시작하고 그 해의 첫 목요일이 포함된 주가 1주차다. 2027년 1월 1일은 금요일이라 2026년의 53주차에 속한다. `to_char(d, 'YYYY-IW')` 처럼 달력 연도 `YYYY` 와 ISO 주차 `IW` 를 섞으면 `2027-53` 이라는 존재하지 않는 주가 만들어지고, 주간 집계에서 1월 초 데이터가 연말 뒤에 정렬된다. ISO 주차에는 반드시 ISO 연도(`IYYY`, `isoyear`)를 짝지어 쓴다. 주 52시간 같은 주 단위 근로시간 집계는 주의 시작 요일이 회사 규정(일요일 시작 또는 월요일 시작)에 따라 달라지므로 `date_trunc('week', d)` 가 월요일 기준이라는 점을 규정과 대조해야 한다.

## 8. 정밀도와 입력 해석

`timestamp` 의 정밀도는 마이크로초(6자리)이고 초과 자릿수는 반올림된다. `timestamp '2026-12-20 10:00:00.1234567'` 은 `.123457` 로 저장된다. 정밀도를 낮춘 타입은 버리지 않고 반올림한다.

```sql
select timestamp(0) '2026-12-20 10:00:00.5' t0, timestamp(0) '2026-12-20 23:59:59.5' t0b;
-- 2026-12-20 10:00:01 | 2026-12-21 00:00:00
```

`23:59:59.5` 가 다음 날 자정이 된다. 애플리케이션이 `23:59:59.999` 를 "그날의 끝"으로 만들어 초 단위 컬럼에 넣으면 다음 날 데이터가 된다. 3장의 반열린 구간을 쓰면 이런 끝 값 자체가 필요 없다.

존재하지 않는 날짜는 거부된다. `date '2026-02-30'` 과 `to_date('2026-02-30','YYYY-MM-DD')` 는 둘 다 `ERROR: date/time field value out of range` 다. 모호한 형식은 설정이 해석한다. `'12/01/2026'::date` 는 `DateStyle` 이 `ISO, MDY` 인 이 서버에서 12월 1일이었고, `DMY` 로 설정된 서버에서는 1월 12일이 된다. 리터럴은 ISO 8601 형식(`YYYY-MM-DD`)만 쓴다.

현재 시각 함수도 의미가 다르다. `now()` 와 `current_timestamp` 는 트랜잭션 시작 시각이라 한 트랜잭션 안에서 몇 번 불러도 같다(`now() = now()` 참, `now() = clock_timestamp()` 거짓). 배치가 한 트랜잭션에서 수만 건을 처리하면서 `now()` 로 처리 시각을 찍으면 전부 같은 값이 된다. 실제 벽시계가 필요하면 `clock_timestamp()` 를 쓴다.

## 9. Oracle 과 MySQL 의 차이

Oracle 의 `DATE` 는 이름과 달리 초 단위 시각을 포함한다. 그래서 3장의 `BETWEEN` 문제가 `DATE` 컬럼에서 그대로 발생하고, `SYSDATE` 로 넣은 값은 자정이 아니다. 날짜만 비교하려고 `TRUNC(col)` 을 쓰면 4장의 인덱스 문제가 된다. 두 `DATE` 의 뺄셈은 일 단위 `NUMBER` 이고 시각 차이는 소수부로 나온다(12시간은 0.5). `DATE + 1` 은 하루 뒤, `DATE + 1/24` 는 한 시간 뒤다.

월 덧셈은 PostgreSQL 과 규칙이 하나 다르다. `ADD_MONTHS` 는 입력이 그 달의 말일이면 결과도 말일로 맞춘다. `ADD_MONTHS(DATE '2026-02-28', 1)` 은 3월 31일이다. PostgreSQL 의 `date '2026-02-28' + interval '1 month'` 는 3월 28일이다. Oracle 에서 PostgreSQL 로 옮긴 급여·계약 로직에서 말일 처리 결과가 달라지는 원인이다. 한편 Oracle 의 `DATE '2026-01-31' + INTERVAL '1' MONTH` 는 말일로 자르지 않고 ORA-01839(지정된 월에 대한 날짜가 부적합)를 낸다.

시간대 타입의 대응도 이름과 어긋난다. Oracle 의 `TIMESTAMP WITH TIME ZONE` 은 시간대 정보를 값과 함께 저장한다. PostgreSQL 의 `timestamptz` 에 가까운 것은 저장 시 정규화하고 세션 시간대로 보여 주는 `TIMESTAMP WITH LOCAL TIME ZONE` 이다. `SYSDATE`·`SYSTIMESTAMP` 는 DB 서버 운영체제의 시간대를, `CURRENT_DATE`·`CURRENT_TIMESTAMP` 는 세션 시간대를 따른다. 문자열과 `DATE` 를 비교하면 `NLS_DATE_FORMAT` 으로 암묵 변환되므로 세션 설정에 따라 같은 SQL 이 ORA-01861 을 내거나 다른 날짜로 해석된다. `TO_DATE(:s, 'YYYY-MM-DD')` 나 `DATE '2026-12-20'` 리터럴로 형식을 고정한다.

MySQL 은 `DATETIME` 이 시간대 변환 없는 표기 저장, `TIMESTAMP` 가 UTC 로 변환해 저장하고 세션 `time_zone` 으로 보여 주는 타입이다. `TIMESTAMP` 의 범위는 2038-01-19 03:14:07 UTC 까지다. 만료일이나 장기 계약 종료일을 `TIMESTAMP` 에 두면 범위를 넘는다. 엄격 모드가 꺼진 서버는 `'2026-02-30'` 같은 잘못된 날짜를 `0000-00-00` 으로 바꿔 저장하므로 `sql_mode` 에 `STRICT_TRANS_TABLES` 와 `NO_ZERO_DATE` 가 있는지 확인한다.

## 10. 진단 요약

| 증상 | 원인 | 해결 |
|---|---|---|
| 기간 조회에서 마지막 날 데이터 누락 | `BETWEEN` 끝 값이 자정으로 확장 | `>= 시작 AND < 다음 날` |
| 서버·세션마다 일자 집계가 다름 | `timestamptz` 의 날짜 변환이 세션 시간대 의존 | `AT TIME ZONE` 으로 시간대 명시 |
| 날짜 조건이 전체 스캔 | 컬럼에 캐스트·함수 적용 | 범위 조건으로 변경, 또는 식 인덱스 |
| `functions in index expression must be marked IMMUTABLE` | 시간대 의존 식 | 식에 시간대 고정 |
| 말일 반복 일정이 28일로 고정 | 월 덧셈 누적 | 기준일 + n개월로 계산 |
| Oracle 이관 후 말일 결과 차이 | `ADD_MONTHS` 말일 보정 규칙 | 말일 여부를 명시적으로 처리 |
| 연초 데이터가 `YYYY-53` 주차 | 달력 연도와 ISO 주차 혼용 | `IYYY-IW` 로 통일 |
| "그날의 끝" 값이 다음 날로 저장 | 정밀도 축소 시 반올림 | 반열린 구간 사용 |
| 배치 처리 시각이 모두 동일 | `now()` 는 트랜잭션 시작 시각 | `clock_timestamp()` |

## 참고

- PostgreSQL 16 Documentation, Date/Time Types: https://www.postgresql.org/docs/16/datatype-datetime.html
- PostgreSQL 16 Documentation, Date/Time Functions and Operators: https://www.postgresql.org/docs/16/functions-datetime.html
- PostgreSQL 16 Documentation, Indexes on Expressions: https://www.postgresql.org/docs/16/indexes-expressional.html
- PostgreSQL 16 Documentation, Range Types: https://www.postgresql.org/docs/16/rangetypes.html
- Oracle Database 19c SQL Language Reference, Datetime Data Types: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Data-Types.html
- Oracle Database 19c SQL Language Reference, ADD_MONTHS: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ADD_MONTHS.html
- Oracle Database 19c Globalization Support Guide, Datetime Data Types and Time Zone Support: https://docs.oracle.com/en/database/oracle/oracle-database/19/nlspg/datetime-data-types-and-time-zone-support.html
- MySQL 8.0 Reference Manual, The DATE, DATETIME, and TIMESTAMP Types: https://dev.mysql.com/doc/refman/8.0/en/datetime.html
- ISO 8601-1:2019, Date and time — Representations for information interchange
