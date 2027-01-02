Notion 원본: https://www.notion.so/4495a06fd6d381b5870edbdf19d6c951

# 구간 처리 알고리즘: 겹침 판정과 경계 규칙, 병합·차집합·교집합, 스윕 라인 최대 동시 개수, SQL 병합의 LAG 오답, 겹침 검색 인덱스와 배제 제약

> 2027-01-01 신규 주제 · 확장 대상: 자료구조&알고리즘, 면접을 위한 CS 전공지식 노트, SQLD

## 학습 목표

- 두 구간의 겹침을 경계 포함 여부까지 맞게 판정한다.
- 겹치는 구간을 병합하고, 빈 시간과 교집합을 선형 시간에 구한다.
- 동시에 진행 중인 최대 개수를 스윕 라인으로 계산하고 동점 처리 순서를 정한다.
- 같은 문제를 SQL 로 풀 때의 흔한 오답을 찾고 겹침을 제약으로 막는다.

## 1. 확인 환경과 표현

Java 코드는 OpenJDK 21.0.13, SQL 은 PostgreSQL 16.16 에서 실행했다. Java 구현은 길이가 짧은 무작위 구간 9개씩 2만 쌍을 만들어 비트 집합과 전수 탐색 결과에 대조했고 불일치는 0건이었다.

근태 기록, 회의실 예약, 휴가 기간, 가격 적용 기간은 모두 구간 문제다. 먼저 정할 것은 경계다. 이 노트는 시작은 포함하고 끝은 포함하지 않는 반열린 구간 `[s, e)` 를 쓴다. 9시부터 10시와 10시부터 11시가 겹치지 않고, 길이가 `e - s` 로 바로 나오며, 이어 붙여도 틈이나 중복이 생기지 않는다.

종료일을 포함하는 날짜 기간은 저장된 모양이 닫힌 구간이다. 계산하기 전에 종료일에 하루를 더해 반열린 구간으로 바꾼다. PostgreSQL 의 `daterange('2027-01-01', '2027-01-03', '[]')` 는 저장할 때 스스로 `[2027-01-01,2027-01-04)` 로 바꾼다.

```java
record Iv(long s, long e) {
	Iv {
		if (s >= e) {
			throw new IllegalArgumentException("s >= e");
		}
	}
}
```

시작과 끝이 같은 구간을 생성 시점에 막았다. 허용하면 아래 판정식마다 예외를 따져야 한다.

## 2. 겹침 판정은 식 하나다

두 구간의 배치는 여러 모양이 있지만 겹치지 않는 경우는 둘뿐이다. 하나가 끝난 뒤 다른 하나가 시작하는 경우다. 이것을 부정하면 된다.

```java
boolean overlaps = a.s() < b.e() && b.s() < a.e();
```

"a 의 시작이 b 안에 있거나, a 의 끝이 b 안에 있거나" 로 나열하면 a 가 b 를 완전히 감싸는 경우를 빠뜨리기 쉽다. 조회 조건에서도 같은 식을 쓴다. 조회 기간에 걸치는 휴가를 찾을 때 `시작일 BETWEEN :from AND :to` 로 적으면 기간 전에 시작해 기간 안까지 이어지는 휴가가 빠진다.

닫힌 구간이면 부등호가 `<=` 로 바뀐다. 한 코드 안에서 `<` 와 `<=` 가 섞여 있다면 경계 규칙이 두 개라는 신호다.

## 3. 병합

시작 순으로 정렬하고 앞에서부터 이어 붙인다.

```java
static List<Iv> merge(List<Iv> in) {
	List<Iv> sorted = new ArrayList<>(in);
	sorted.sort(Comparator.comparingLong(Iv::s));
	List<Iv> out = new ArrayList<>();
	for (Iv cur : sorted) {
		Iv last = out.isEmpty() ? null : out.getLast();
		if (last != null && cur.s() <= last.e()) {
			out.set(out.size() - 1, new Iv(last.s(), Math.max(last.e(), cur.e())));
		} else {
			out.add(cur);
		}
	}
	return out;
}
```

틀리는 곳은 두 군데다. 첫째는 `Math.max` 를 빼고 `cur.e()` 를 쓰는 것이다. 09~12 뒤에 10~11 이 오면 끝이 11로 줄어든다. 둘째는 `<=` 와 `<` 의 선택이다. `<=` 는 맞닿은 구간을 하나로 합친다. 총 시간을 구할 때는 어느 쪽이든 합이 같지만, "연속 근무 4시간마다 휴게" 같은 규칙에서는 합쳐야 맞다.

정렬이 O(n log n), 훑기가 O(n) 이다. 100만 건을 병합하는 데 약 0.46초가 걸렸고 36만 7천여 개로 줄었다. 모든 쌍을 비교하는 방식은 2만 건에서 이미 0.9초였다. 건수가 50배면 비교 횟수는 2,500배다.

합계를 구하기 전에 병합하지 않으면 겹친 시간을 두 번 센다. 아래 SQL 예제의 한 직원은 단순 합이 9시간 30분, 병합 후가 8시간이었다.

## 4. 빈 시간과 교집합

병합된 두 목록은 정렬되어 있고 내부에 겹침이 없으므로 포인터 두 개로 한 번만 훑는다.

```java
static List<Iv> intersect(List<Iv> a, List<Iv> b) {
	List<Iv> out = new ArrayList<>();
	for (int i = 0, j = 0; i < a.size() && j < b.size();) {
		long s = Math.max(a.get(i).s(), b.get(j).s());
		long e = Math.min(a.get(i).e(), b.get(j).e());
		if (s < e) {
			out.add(new Iv(s, e));
		}
		if (a.get(i).e() < b.get(j).e()) {
			i++;
		} else {
			j++;
		}
	}
	return out;
}
```

교집합은 시작의 최댓값과 끝의 최솟값이다. 먼저 끝나는 쪽의 포인터를 옮긴다. 그 구간은 상대의 다음 구간과 만날 수 없기 때문이다. 야간 근로 시간은 근무 구간과 22~06시 구간의 교집합으로 구한다.

차집합은 기준 구간을 왼쪽부터 깎아 나간다.

```java
static List<Iv> subtract(List<Iv> a, List<Iv> b) {
	List<Iv> out = new ArrayList<>();
	int j = 0;
	for (Iv x : a) {
		long from = x.s();
		while (j < b.size() && b.get(j).e() <= from) {
			j++;
		}
		for (int k = j; k < b.size() && b.get(k).s() < x.e(); k++) {
			if (b.get(k).s() > from) {
				out.add(new Iv(from, b.get(k).s()));
			}
			from = Math.max(from, b.get(k).e());
		}
		if (from < x.e()) {
			out.add(new Iv(from, x.e()));
		}
	}
	return out;
}
```

안쪽 반복이 `j` 가 아니라 별도의 `k` 로 움직이는 이유가 있다. 빼는 구간 하나가 기준 구간 두 개에 걸칠 수 있어서, `j` 를 지나쳐 버리면 다음 기준 구간에서 그 구간을 놓친다. 빈 회의 시간은 업무 시간에서 병합한 예약을 뺀 것이고, 실근로 시간은 근무에서 휴게를 뺀 것이다. 두 목록 모두 먼저 병합해 두어야 한다.

## 5. 동시에 몇 개가 진행 중인가

시작을 +1, 끝을 -1 인 사건으로 바꿔 시간 순으로 더한다. 누적의 최댓값이 필요한 회의실 수다.

```java
static int maxConcurrent(List<Iv> in) {
	long[] s = in.stream().mapToLong(Iv::s).sorted().toArray();
	long[] e = in.stream().mapToLong(Iv::e).sorted().toArray();
	int cur = 0;
	int best = 0;
	for (int i = 0, j = 0; i < s.length;) {
		if (e[j] <= s[i]) {
			cur--;
			j++;
		} else {
			cur++;
			i++;
			best = Math.max(best, cur);
		}
	}
	return best;
}
```

시작과 끝을 따로 정렬해도 되는 것은 어느 구간의 끝인지가 개수에 영향을 주지 않기 때문이다.

핵심은 같은 시각의 처리 순서다. 반열린 구간에서는 끝을 먼저 처리한다. 반대로 하면 10시에 끝나는 회의와 10시에 시작하는 회의를 동시에 진행 중으로 센다. 6절의 기록에 다른 직원의 09~10 한 건을 더해 SQL 로 계산했을 때 끝을 먼저 처리하면 2, 시작을 먼저 처리하면 3이 나왔다. 닫힌 구간이라면 시작을 먼저 처리하는 것이 맞다.

100만 건에 약 0.16초가 걸렸다. 개수뿐 아니라 어느 방에 배정할지도 필요하면 종료 시각을 담은 최소 힙을 쓴다. 시작 순으로 보면서 가장 빨리 비는 방이 이미 비었으면 재사용하고 아니면 새 방을 연다. 무작위 시험에서 두 방법의 방 개수는 모두 일치했다.

## 6. SQL 로 병합하기

인터넷 예제와 기존 배치에서 자주 보이는 오답부터 본다. 바로 앞 행의 끝과 비교하는 방식이다.

```sql
-- 오답: LAG(e) 는 직전 행만 본다
CASE WHEN s <= lag(e) OVER (PARTITION BY emp ORDER BY s) THEN 0 ELSE 1 END
```

한 직원의 기록이 09~12, 10~11, 11:30~13, 13~14, 15~18 일 때 결과가 이렇게 나왔다.

| 방법 | 병합 결과 |
|---|---|
| `lag(e)` | 09~12, 11:30~14, 15~18 |
| 지금까지의 `max(e)` | 09~14, 15~18 |

세 번째 기록의 직전 행은 10~11 이라 11:30 이 그 뒤에 있는 것처럼 보인다. 첫 번째 기록이 12시까지 이어진다는 사실을 놓쳤다. 짧은 구간이 긴 구간 안에 들어 있는 데이터에서만 틀리므로 간단한 시험 데이터로는 발견되지 않는다.

```sql
WITH marked AS (
	SELECT emp, s, e,
		CASE WHEN s <= max(e) OVER (
			PARTITION BY emp ORDER BY s, e
			ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING
		) THEN 0 ELSE 1 END AS is_start
	FROM iv
), grouped AS (
	SELECT *, sum(is_start) OVER (PARTITION BY emp ORDER BY s, e) AS grp
	FROM marked
)
SELECT emp, min(s) AS s, max(e) AS e
FROM grouped
GROUP BY emp, grp;
```

3절의 `Math.max` 가 `max(e) OVER` 로 바뀐 것이다. 이 형태는 표준 윈도우 함수만 쓰므로 Oracle 에서도 그대로 통한다(일반 지식, 미실행).

PostgreSQL 14 부터는 다중 범위 타입으로 짧게 쓸 수 있다.

```sql
-- 병합
SELECT emp, range_agg(tsrange(s, e)) FROM iv GROUP BY emp;

-- 업무 시간 중 빈 시간
SELECT emp,
	tsmultirange(tsrange('2027-01-04 09:00', '2027-01-04 18:00')) - range_agg(tsrange(s, e))
FROM iv GROUP BY emp;
-- 1 → {[14:00, 15:00)}
```

100만 건을 통째로 병합할 때 윈도우 함수는 0.22초, `range_agg` 는 1.05초였다. 윈도우 쪽은 `(s, e)` 인덱스가 있는 상태에서 쟀다. 대량 배치는 윈도우 함수, 사람별로 몇 건씩 묶는 화면 조회는 `range_agg` 가 읽기 좋다.

## 7. 겹치는 행을 빨리 찾기

`s < :to AND e > :from` 은 범위 조건이 두 개라 B-tree 가 둘 다 좁히지 못한다. 100만 건에서 3시간짜리 조회 구간에 걸치는 약 135건을 찾았다.

| 방법 | 읽은 블록 | 시간 |
|---|---|---|
| `(s, e)` 인덱스, 오래된 구간 조회 | 295 | 3.4ms |
| 같은 조건, 최근 구간 조회 | 11,808 (병렬 전체 스캔) | 31ms |
| 최대 길이 8시간을 이용해 `s > :from - 8시간` 추가 | 5 | 0.06ms |
| `tsrange(s, e)` GiST 인덱스와 `&&` | 138 | 0.24ms |

첫 두 줄은 같은 쿼리다. 시작이 조회 끝보다 이른 행을 모두 훑어야 하므로 뒤쪽 날짜를 물을수록 느려진다. 운영에서는 항상 최근 날짜를 조회하니 데이터가 쌓이는 만큼 느려진다.

구간의 최대 길이를 안다면 시작의 하한을 추가하는 것이 가장 빠르다. 근무 기록은 24시간을 넘지 않는다는 식의 업무 규칙이 있으면 쓸 수 있고, 그 규칙을 CHECK 로 보장해야 결과가 누락되지 않는다. 길이가 제각각이면 GiST 가 맞다. Oracle 에는 이에 해당하는 범위 타입 인덱스가 없어 최대 길이 방법이 현실적이다(일반 지식).

## 8. 겹침을 저장 시점에 막기

"겹치는 행이 있는지 조회하고 없으면 저장" 은 동시에 두 요청이 오면 둘 다 통과한다. PostgreSQL 은 배제 제약으로 막는다.

```sql
CREATE EXTENSION btree_gist;
CREATE TABLE booking (
	room   int,
	during tsrange NOT NULL CHECK (NOT isempty(during)),
	EXCLUDE USING gist (room WITH =, during WITH &&)
);
```

9~10시 다음에 10~11시는 들어가고 9:30~9:40 은 `conflicting key value violates exclusion constraint` 로 거절됐다. `isempty` 검사를 함께 둔 이유는 시작과 끝이 같은 범위가 `empty` 로 저장되고 아무것과도 겹치지 않아, 제약을 몇 번이고 통과하기 때문이다.

배제 제약이 없는 DB 에서는 잠글 대상을 정한다. 방이나 직원의 부모 행을 `SELECT ... FOR UPDATE` 로 잠근 뒤 겹침을 조회하고 저장한다. 겹침 조회 결과를 잠그는 것은 소용없다. 아직 없는 행은 잠글 수 없다.

표준 SQL 의 `OVERLAPS` 연산자는 경계 규칙이 조금 다르다. 맞닿은 두 구간은 겹치지 않는다고 답하지만, 길이가 0인 구간이 상대의 시작점에 있으면 겹친다고 답했다. 시작과 끝을 뒤집어 넣어도 오류 없이 바꿔서 계산한다. `tsrange` 는 뒤집힌 입력을 오류로 거절하고 길이 0을 빈 범위로 본다. 한 시스템에서 둘을 섞지 않는다.

## 9. 가장 많이 고르기, 그리고 정리

겹치지 않게 최대한 많은 회의를 고르는 문제는 정렬 기준이 답을 가른다. 무작위 2만 회에서 전수 탐색과 비교했다.

| 먼저 고르는 기준 | 최적이 아니었던 횟수 |
|---|---|
| 끝나는 시각이 빠른 순 | 0 |
| 길이가 짧은 순 | 1,000 |
| 시작하는 시각이 빠른 순 | 6,587 |

끝이 가장 빠른 것을 고르면 남는 시간이 가장 많다. 최적해의 첫 구간을 이것으로 바꿔도 개수가 줄지 않으므로 항상 안전한 선택이다. 회의마다 중요도가 다르면 이 탐욕법은 성립하지 않고 동적 계획법이 필요하다.

문제를 받으면 질문 순서를 고정한다. 끝을 포함하는가, 맞닿은 것을 합치는가, 길이 0이 들어올 수 있는가, 구간의 최대 길이가 정해져 있는가. 앞의 셋이 부등호를, 마지막이 인덱스 전략을 정한다.

## 참고

- PostgreSQL 16, Range Types: https://www.postgresql.org/docs/16/rangetypes.html
- PostgreSQL 16, Range/Multirange Functions and Operators: https://www.postgresql.org/docs/16/functions-range.html
- PostgreSQL 16, Date/Time Functions (OVERLAPS): https://www.postgresql.org/docs/16/functions-datetime.html
- PostgreSQL 16, btree_gist: https://www.postgresql.org/docs/16/btree-gist.html
- Cormen 외, Introduction to Algorithms, 4판, 15.1 An activity-selection problem
- Kleinberg, Tardos, Algorithm Design, 4장 Greedy Algorithms (Interval Scheduling, Interval Partitioning)
