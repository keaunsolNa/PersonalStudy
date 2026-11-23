Notion 원본: https://www.notion.so/4215a06fd6d3810b8b89e49fd59bb48a

# SQL GROUP BY 확장: ROLLUP·CUBE·GROUPING SETS 의 그룹핑 집합 전개, GROUPING 함수로 소계 NULL 구분, 부분 롤업·복합 컬럼, 결합 그룹핑의 중복 행과 DBMS 별 차이

> 2026-11-23 신규 주제 · 확장 대상: Oracle(GROUP BY·집계 함수), SQLD(그룹 함수), MySQL

## 학습 목표

- ROLLUP·CUBE 를 GROUPING SETS 목록으로 전개해 결과 행 수와 집계 수준을 예측한다
- 데이터의 NULL 과 소계 행의 NULL 을 `GROUPING()` 비트값으로 구분해 라벨을 붙인다
- 부분 롤업, 복합 컬럼, 결합 그룹핑이 만드는 집합과 중복 행을 실행 결과로 확인한다
- 소계가 하위 행의 합이 아니라 원본 행의 재집계라는 점을 AVG·COUNT(DISTINCT) 로 검증하고 UNION ALL 방식과 비용을 비교한다

## 1. 여러 집계 수준을 한 번에 구하는 문제

부서·직무별 급여 합계 보고서에는 보통 부서 소계와 전체 합계가 함께 들어간다. 집계 수준이 세 개이므로 `GROUP BY dept, job`, `GROUP BY dept`, 전체 집계를 각각 만들어 `UNION ALL` 로 붙일 수 있지만, 테이블을 세 번 읽고 조건절을 세 번 반복해야 한다. SQL:1999 의 그룹핑 집합(grouping sets)은 한 번의 `GROUP BY` 에 여러 집계 수준을 선언하는 문법이다. 이 문서의 쿼리는 모두 DuckDB 2.0.1(Python 바인딩)에서 실행해 결과를 확인했고, Oracle·PostgreSQL·MySQL 고유 동작은 문서 기준으로 적고 따로 표시했다.

```sql
create table pay(dept varchar, job varchar, yr int, amt int);
insert into pay values
 ('HR','Staff',2025,300),('HR','Staff',2026,320),('HR','Manager',2026,500),
 ('DEV','Staff',2025,400),('DEV','Staff',2026,420),('DEV','Manager',2026,600),
 (NULL,'Staff',2026,250);
```

마지막 행은 부서가 배정되지 않은 사원이다. 4절에서 이 NULL 이 문제를 만든다.

## 2. ROLLUP: 오른쪽부터 한 컬럼씩 접는다

`ROLLUP(a, b)` 는 `(a, b)`, `(a)`, `()` 세 개의 그룹핑 집합을 만든다. 컬럼이 n 개면 n+1 개 수준이고, 나열 순서가 계층을 정한다.

```sql
select dept, job, sum(amt) s, count(*) c
from pay group by rollup(dept, job)
order by dept nulls last, job nulls last;
```

| dept | job | s | c |
| --- | --- | --- | --- |
| DEV | Manager | 600 | 1 |
| DEV | Staff | 820 | 2 |
| DEV | NULL | 1420 | 3 |
| HR | Manager | 500 | 1 |
| HR | Staff | 620 | 2 |
| HR | NULL | 1120 | 3 |
| NULL | Staff | 250 | 1 |
| NULL | NULL | 250 | 1 |
| NULL | NULL | 2790 | 7 |

집계에서 빠진 컬럼은 NULL 로 채워진다. `rollup(dept, job)` 과 `rollup(job, dept)` 는 다른 결과다. 후자는 직무 소계를 만들고 부서 소계는 만들지 않는다. 같은 결과를 `UNION ALL` 세 개로 작성한 쿼리와 행 집합을 비교했고 9행이 모두 일치했다.

## 3. CUBE 와 GROUPING SETS

`CUBE(a, b)` 는 모든 부분집합, 즉 2^n 개 집합을 만든다. `GROUPING SETS` 는 원하는 집합만 직접 나열한다. ROLLUP 과 CUBE 는 GROUPING SETS 의 축약 표기다.

| 표기 | 전개 결과 | 집합 수 |
| --- | --- | --- |
| `ROLLUP(a, b)` | `GROUPING SETS ((a, b), (a), ())` | n+1 |
| `CUBE(a, b)` | `GROUPING SETS ((a, b), (a), (b), ())` | 2^n |
| `GROUPING SETS ((a), (b), ())` | 그대로 | 나열한 만큼 |

`group by cube(dept, job)` 는 2절의 9행에 직무 소계 2행(`Manager` 1100, `Staff` 1690)이 더해져 11행이 나왔다. 상세 행 없이 차원별 합계만 필요하면 다음처럼 쓴다.

```sql
select dept, job, sum(amt) s
from pay group by grouping sets ((dept), (job), ())
order by grouping(dept, job), dept, job;
```

결과는 부서별 3행(DEV 1420, HR 1120, NULL 250), 직무별 2행, 전체 1행으로 6행이다. CUBE 는 컬럼이 4개면 16개, 6개면 64개 수준을 계산하므로 실제로 쓰는 수준만 GROUPING SETS 로 적는 편이 결과 크기와 비용 면에서 낫다.

## 4. 소계의 NULL 과 데이터의 NULL 구분하기

2절 결과의 7~9번째 행을 보면 `(NULL, Staff)`, `(NULL, NULL, 250)`, `(NULL, NULL, 2790)` 가 섞여 있다. 8번째 행은 "부서 미배정 사원의 소계" 이고 9번째 행은 "전체 합계" 인데 키 컬럼만으로는 구분할 수 없다. `COALESCE(dept, '합계')` 로 라벨을 붙이면 미배정 부서까지 '합계' 로 표시된다. `GROUPING(col)` 은 해당 행에서 그 컬럼이 집계로 접혔으면 1, 그룹 키로 쓰였으면 0 을 반환한다.

```sql
select dept, job, grouping(dept) gd, grouping(job) gj, grouping(dept, job) gid, sum(amt) s
from pay group by rollup(dept, job)
order by gid, dept nulls last, job;
```

| dept | job | gd | gj | gid | s |
| --- | --- | --- | --- | --- | --- |
| DEV | Manager | 0 | 0 | 0 | 600 |
| DEV | Staff | 0 | 0 | 0 | 820 |
| HR | Manager | 0 | 0 | 0 | 500 |
| HR | Staff | 0 | 0 | 0 | 620 |
| NULL | Staff | 0 | 0 | 0 | 250 |
| DEV | NULL | 0 | 1 | 1 | 1420 |
| HR | NULL | 0 | 1 | 1 | 1120 |
| NULL | NULL | 0 | 1 | 1 | 250 |
| NULL | NULL | 1 | 1 | 3 | 2790 |

인자를 여러 개 주면 왼쪽 인자가 상위 비트인 정수가 된다. `grouping(dept, job)` 은 `gd * 2 + gj` 이므로 상세 0, 부서 소계 1, 전체 3 이다(직무 소계가 있다면 2). 미배정 부서의 소계는 `gd = 0` 이라 전체 합계(`gd = 1`)와 구분된다. 라벨은 이 값으로 붙인다.

```sql
select case when grouping(dept) = 1 then '(전체)' else coalesce(dept, '(미배정)') end dept_label,
       case when grouping(job) = 1 then '(소계)' else job end job_label,
       sum(amt) s
from pay group by rollup(dept, job)
order by grouping(dept), dept nulls last, grouping(job), job;
```

결과는 `DEV / (소계) / 1420`, `(미배정) / Staff / 250`, `(미배정) / (소계) / 250`, `(전체) / (소계) / 2790` 처럼 의도대로 나왔다. `GROUPING` 의 인자는 그룹핑 컬럼이어야 한다. `grouping(yr)` 을 넣자 `Binder Error: GROUPING child "yr" must be a grouping column` 이 났다. 정렬에도 `GROUPING` 을 쓰면 소계 위치를 NULL 정렬 규칙에 기대지 않고 정할 수 있다. NULL 의 정렬 위치는 DBMS 마다 기본값이 다르므로 소계 행 위치를 `NULLS LAST` 에 맡기면 이식할 때 깨진다.

특정 수준만 남기려면 `HAVING` 에 쓴다. `group by cube(dept, job) having grouping(dept, job) in (1, 3)` 은 부서 소계 3행과 전체 1행만 반환했다.

## 5. 부분 롤업과 복합 컬럼

ROLLUP 을 일부 컬럼에만 적용하면 나머지 컬럼은 모든 집합에 고정으로 들어간다.

```sql
select dept, job, sum(amt) s from pay group by dept, rollup(job);
```

집합은 `(dept, job)`, `(dept)` 둘이고 전체 합계 행은 생기지 않는다. 결과는 2절에서 마지막 행(2790)만 빠진 8행이었다. 부서별로 페이지가 나뉘는 보고서처럼 전체 합계가 필요 없을 때 쓴다.

괄호로 묶은 컬럼은 하나의 단위로 접힌다.

```sql
select dept, job, yr, sum(amt) s
from pay where dept is not null
group by rollup((dept, job), yr);
```

집합은 `(dept, job, yr)`, `(dept, job)`, `()` 세 개다. `(dept)` 수준은 만들어지지 않는다. 결과는 상세 6행, 부서·직무 소계 4행, 전체 1행(2540)으로 11행이었다. 코드와 이름처럼 항상 함께 움직이는 컬럼(`dept_cd`, `dept_nm`)을 묶을 때 필요하다. 묶지 않고 `rollup(dept_cd, dept_nm, yr)` 로 쓰면 `(dept_cd)` 수준이 추가되어 코드별 소계가 두 번 나온다.

## 6. 결합 그룹핑과 중복 행

`GROUP BY` 에 그룹핑 구문을 쉼표로 여러 개 쓰면 각 구문의 집합끼리 곱집합이 된다.

```sql
select dept, job, grouping(dept, job) gid, sum(amt) s
from pay where dept is not null
group by rollup(dept), rollup(job);
```

`{(dept), ()}` 와 `{(job), ()}` 의 곱이므로 `(dept, job)`, `(dept)`, `(job)`, `()` 가 되어 CUBE 와 같은 9행(gid 0 이 4행, 1 이 2행, 2 가 2행, 3 이 1행)이 나왔다. 차원 계층이 둘 이상일 때(조직 계층 × 기간 계층) 각 계층을 ROLLUP 으로 쓰고 곱하면 모든 조합을 간결하게 표현할 수 있다.

곱집합에 같은 컬럼이 겹치면 동일한 집합이 여러 번 생기고, 결과에 중복 행이 나온다.

```sql
select dept, job, grouping(dept, job) gid, sum(amt) s
from pay where dept = 'HR'
group by rollup(dept, job), rollup(dept);
```

| dept | job | gid | s |
| --- | --- | --- | --- |
| HR | Manager | 0 | 500 |
| HR | Manager | 0 | 500 |
| HR | Staff | 0 | 620 |
| HR | Staff | 0 | 620 |
| HR | NULL | 1 | 1120 |
| HR | NULL | 1 | 1120 |
| HR | NULL | 1 | 1120 |
| NULL | NULL | 3 | 1120 |

`{(dept, job), (dept), ()}` × `{(dept), ()}` 는 6개 조합이고, 중복을 정리하면 `(dept, job)` 2번, `(dept)` 3번, `()` 1번이다. 결과 행 수와 정확히 맞는다. 이 결과를 다시 합산하면 금액이 부풀려진다. 표준의 해법은 `GROUP BY DISTINCT` 로 집합 중복을 제거하는 것이고 PostgreSQL 14 이상이 지원한다(문서 기준). DuckDB 2.0.1 은 `Parser Error: syntax error at or near "distinct"` 로 지원하지 않았다. Oracle 은 중복 집합에 0, 1, 2 순번을 매기는 `GROUP_ID()` 를 제공하므로 `HAVING GROUP_ID() = 0` 으로 거른다(문서 기준, 미검증). 어느 쪽도 없으면 GROUPING SETS 로 직접 풀어 쓰는 것이 확실하다.

## 7. 소계는 하위 행의 합이 아니라 재집계다

소계 행은 이미 계산된 상세 행을 더한 값이 아니라, 해당 수준의 그룹에 속한 원본 행 전체에 집계 함수를 다시 적용한 값이다. 덧셈으로 합칠 수 없는 집계에서 차이가 난다.

```sql
select dept, sum(amt) s, avg(amt) a, count(distinct job) dj
from pay group by rollup(dept)
order by grouping(dept), dept nulls last;
```

| dept | s | a | dj |
| --- | --- | --- | --- |
| DEV | 1420 | 473.33 | 2 |
| HR | 1120 | 373.33 | 2 |
| NULL | 250 | 250.0 | 1 |
| NULL | 2790 | 398.57 | 2 |

전체 평균 398.57 은 부서 평균 세 개의 평균(365.56)이 아니라 7행 전체의 평균이고, 전체 `count(distinct job)` 은 2+2+1 = 5 가 아니라 2 다. 애플리케이션에서 상세 행을 받아 소계를 직접 더하는 방식은 평균·비율·고유 건수에서 틀린 값을 만들기 쉽다. 이 지점이 DB 에서 그룹핑 집합으로 계산하는 실질적인 이유다.

입력이 0건일 때의 동작도 일반 `GROUP BY` 와 다르다. `where 1 = 0` 조건으로 `group by rollup(dept)` 를 실행하자 `NULL | NULL | 0`(sum 은 NULL, count 는 0) 한 행이 나왔다. 빈 그룹핑 집합 `()` 은 `GROUP BY` 없는 전체 집계와 같아서 입력이 없어도 한 행을 만든다. 화면에서 "조회 결과 없음" 을 행 수 0 으로 판단한다면 합계 행 하나 때문에 빈 표가 그려진다.

집계 결과에 윈도우 함수를 겹쳐 비율을 낼 수도 있다. `round(100.0 * sum(amt) / max(sum(amt)) over (), 1)` 을 추가하자 전체 합계 행이 100.0, DEV 소계가 55.9, HR 소계가 44.1 로 계산됐다. 전체 합계 행이 항상 최댓값이라는 점을 이용한 것이고, 금액이 음수일 수 있으면 `GROUPING` 값으로 전체 행을 직접 골라야 한다.

## 8. UNION ALL 방식과 비용 비교

500만 행 테이블(부서 50, 직무 20, 연도 25 종류)에서 세 컬럼의 CUBE(8개 집합, 결과 446행)를 측정했다. 각 쿼리를 5회 실행한 중앙값이다.

| 쿼리 | 중앙값 |
| --- | --- |
| `group by cube(dept, job, yr)` | 101 ms |
| 8개 `GROUP BY` 를 `UNION ALL` 로 결합 | 403 ms |
| `group by dept, job, yr` (최하위 수준만) | 90 ms |

CUBE 가 최하위 수준 집계 하나와 거의 같은 시간에 끝났고 `UNION ALL` 은 약 4배였다. `EXPLAIN` 출력에는 `__grouping_sets_cte` 라는 이름의 CTE 노드가 보였다. 가장 세밀한 집계를 한 번 만들고 상위 수준을 그 결과에서 다시 접는 방식으로 추정되지만 내부 구현까지 확인하지는 않았다. 수치는 측정 환경(클라우드 컨테이너, 인메모리 컬럼형 엔진)에 한정된 값이다. Oracle 처럼 행 기반 엔진에서는 실행 계획의 `SORT GROUP BY ROLLUP` 이나 `GENERATE CUBE` 단계 유무와 정렬·해시 작업 영역 사용량을 직접 확인해야 하며, `COUNT(DISTINCT)` 가 섞이면 상위 수준을 하위 결과에서 재사용할 수 없어 비용이 달라질 수 있다.

## 9. DBMS 별 지원 차이

| 기능 | Oracle | PostgreSQL | MySQL 8 | DuckDB 2.0.1 |
| --- | --- | --- | --- | --- |
| `ROLLUP(...)` | 지원 | 지원 (9.5+) | `GROUP BY a, b WITH ROLLUP` | 지원 (실행 확인) |
| `CUBE`, `GROUPING SETS` | 지원 | 지원 (9.5+) | 미지원 | 지원 (실행 확인) |
| `GROUPING()` | 지원 | 지원 | 지원 (8.0.1+) | 지원 (실행 확인) |
| 비트 결합 함수 | `GROUPING_ID()` | `GROUPING(a, b)` | `GROUPING(a, b)` | `GROUPING(a, b)`, `GROUPING_ID()` |
| 중복 집합 제거 | `GROUP_ID()` | `GROUP BY DISTINCT` (14+) | 해당 없음 | 미지원 (파서 에러 확인) |

DuckDB 열을 제외한 내용은 각 제품 문서 기준이며 이번에 실행해 검증하지는 않았다. MySQL 의 `WITH ROLLUP` 문법은 DuckDB 에서 `syntax error at or near "with"` 로 거부됐다. 쿼리를 여러 DBMS 에서 돌려야 한다면 가장 넓게 통하는 형태는 `ROLLUP(...)` 함수 표기와 `GROUPING()` 조합이고, MySQL 을 포함해야 하면 CUBE 와 GROUPING SETS 는 `UNION ALL` 로 풀어야 한다.

## 참고

- PostgreSQL 문서, GROUPING SETS, CUBE, and ROLLUP: https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUPING-SETS
- PostgreSQL 문서, Aggregate Functions (Grouping Operations): https://www.postgresql.org/docs/current/functions-aggregate.html
- Oracle Database Data Warehousing Guide, SQL for Aggregation in Data Warehouses: https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/sql-aggregation-data-warehouses.html
- Oracle Database SQL Language Reference, GROUPING_ID / GROUP_ID: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/GROUPING_ID.html
- MySQL 8.0 Reference Manual, GROUP BY Modifiers: https://dev.mysql.com/doc/refman/8.0/en/group-by-modifiers.html
- DuckDB 문서, GROUPING SETS: https://duckdb.org/docs/stable/sql/query_syntax/grouping_sets
