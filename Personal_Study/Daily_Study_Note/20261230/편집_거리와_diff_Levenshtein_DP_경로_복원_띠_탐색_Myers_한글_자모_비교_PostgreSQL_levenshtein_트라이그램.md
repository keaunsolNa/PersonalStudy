Notion 원본: https://www.notion.so/4465a06fd6d381118677c4a05c7737d6

# 편집 거리와 diff: Levenshtein DP 표와 경로 복원, 두 행 메모리, 임계값 띠 탐색, Myers O(ND), 한글 자모 단위 비교, PostgreSQL levenshtein 과 트라이그램 후보 추출

> 2026-12-30 신규 주제 · 확장 대상: 자료구조&알고리즘(동적 계획법·문자열)

## 학습 목표

- 편집 거리 점화식을 세우고 표에서 실제 편집 순서를 복원한다.
- 메모리를 두 행으로 줄였을 때 잃는 것을 구분한다.
- 임계값이 있는 검색을 띠 탐색으로 줄이고 속도를 측정한다.
- 줄 단위 diff 가 큰 파일에서도 빠른 이유를 Myers 알고리즘으로 추적한다.

## 1. 문제 정의

한 문자열을 다른 문자열로 바꾸는 데 필요한 최소 연산 수가 편집 거리다. 연산은 삽입, 삭제, 치환이고 각각 비용이 1이다. 오타 허용 검색, 이름 중복 후보 찾기, 파일 비교가 모두 이 문제의 변형이다.

실험은 Python 3, OpenJDK 21.0.13, PostgreSQL 16.16 에서 했다. 세 글자 알파벳으로 만든 6만 쌍에서 전체 표, 두 행, 띠 탐색, 재귀, 경로 복원, Myers 를 서로 대조했고 불일치는 0건이었다. 이 문서의 Java 구현은 정의를 그대로 옮긴 재귀 구현과 10만 쌍에서 대조해 역시 0건이었다.

## 2. 점화식과 표

`d[i][j]` 를 앞 문자열의 첫 `i` 글자를 뒤 문자열의 첫 `j` 글자로 바꾸는 거리로 둔다. 마지막 연산은 셋 중 하나다.

```
d[i][0] = i,  d[0][j] = j
d[i][j] = min(
    d[i-1][j]   + 1,                      // 삭제
    d[i][j-1]   + 1,                      // 삽입
    d[i-1][j-1] + (a[i-1] == b[j-1] ? 0 : 1)  // 유지 또는 치환
)
```

`kitten` 을 `sitting` 으로 바꾸는 표다.

| | 시작 | s | i | t | t | i | n | g |
|---|---|---|---|---|---|---|---|---|
| 시작 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| k | 1 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| i | 2 | 2 | 1 | 2 | 3 | 4 | 5 | 6 |
| t | 3 | 3 | 2 | 1 | 2 | 3 | 4 | 5 |
| t | 4 | 4 | 3 | 2 | 1 | 2 | 3 | 4 |
| e | 5 | 5 | 4 | 3 | 2 | 2 | 3 | 4 |
| n | 6 | 6 | 5 | 4 | 3 | 3 | 2 | 3 |

오른쪽 아래 값 3이 답이다. 점화식을 재귀로 그대로 옮기면 같은 칸을 반복해서 푼다. 완전히 다른 10글자 쌍에서 호출 횟수가 12,146,179번이었다. 서로 다른 칸은 121개뿐이다. 겹치는 부분 문제를 한 번만 푸는 것이 동적 계획법의 전부다.

메모이제이션을 붙인 재귀도 답은 같지만 깊이가 두 길이의 합까지 간다. 2,000글자 쌍에서 Python 은 `RecursionError` 로 끝났다. 표를 채우는 반복문은 이 문제가 없다.

## 3. 경로 복원

거리만으로는 무엇이 바뀌었는지 알 수 없다. 오른쪽 아래에서 시작해 값이 어느 이웃에서 왔는지 거꾸로 따라간다.

```python
def path(a, b, d):
    i, j, ops = len(a), len(b), []
    while i or j:
        if i and j and d[i][j] == d[i-1][j-1] + (a[i-1] != b[j-1]):
            ops.append(("=" if a[i-1] == b[j-1] else "S", a[i-1], b[j-1]))
            i, j = i - 1, j - 1
        elif i and d[i][j] == d[i-1][j] + 1:
            ops.append(("D", a[i-1], ""))
            i -= 1
        else:
            ops.append(("I", "", b[j-1]))
            j -= 1
    return ops[::-1]
```

`kitten` 에서는 k→s 치환, e→i 치환, g 삽입이 나온다. 최소 거리는 하나지만 최소 경로는 여러 개일 수 있다. 어느 분기를 먼저 보느냐가 결과를 정하므로, 화면에 강조 표시를 한다면 우선순위를 고정해야 같은 입력에 같은 결과가 나온다.

## 4. 메모리: 두 행이면 거리는 구한다

한 행을 계산할 때는 바로 윗행만 필요하다.

```java
static int distance(String source, String target) {
	int[] previous = new int[target.length() + 1];
	for (int j = 0; j <= target.length(); j++) {
		previous[j] = j;
	}
	for (int i = 1; i <= source.length(); i++) {
		int[] current = new int[target.length() + 1];
		current[0] = i;
		for (int j = 1; j <= target.length(); j++) {
			int cost = source.charAt(i - 1) == target.charAt(j - 1) ? 0 : 1;
			int gap = Math.min(previous[j], current[j - 1]) + 1;
			current[j] = Math.min(gap, previous[j - 1] + cost);
		}
		previous = current;
	}
	return previous[target.length()];
}
```

2,000글자 쌍을 Python 으로 측정한 최대 메모리는 전체 표가 129.5 MB, 두 행이 0.14 MB 였다. 대신 경로 복원에 쓸 표가 남지 않는다. 경로와 선형 메모리가 모두 필요하면 문제를 반으로 나눠 가운데 통과점을 찾는 Hirschberg 방식을 쓴다. 계산량은 약 두 배가 된다.

시간은 여전히 두 길이의 곱이다. 4,000개 원소의 비교에 Python 구현이 2.7초 걸렸다. 길이가 두 배면 네 배가 된다.

## 5. 임계값이 있으면 대각선 근처만 본다

검색에서 알고 싶은 것은 대개 정확한 거리가 아니라 "2 이하인가"다. 거리가 `k` 이하인 경로는 대각선에서 `k` 칸 넘게 벗어날 수 없다. 벗어나려면 삽입이나 삭제가 그만큼 필요하기 때문이다.

```java
static boolean within(String source, String target, int limit) {
	int n = source.length();
	int m = target.length();
	if (Math.abs(n - m) > limit) {
		return false;
	}
	int infinity = limit + 1;
	int[] previous = new int[m + 1];
	for (int j = 0; j <= m; j++) {
		previous[j] = Math.min(j, infinity);
	}
	for (int i = 1; i <= n; i++) {
		int[] current = new int[m + 1];
		Arrays.fill(current, infinity);
		current[0] = Math.min(i, infinity);
		int best = current[0];
		for (int j = Math.max(1, i - limit); j <= Math.min(m, i + limit); j++) {
			int cost = source.charAt(i - 1) == target.charAt(j - 1) ? 0 : 1;
			int gap = Math.min(previous[j], current[j - 1]) + 1;
			current[j] = Math.min(infinity, Math.min(gap, previous[j - 1] + cost));
			best = Math.min(best, current[j]);
		}
		if (best > limit) {
			return false;
		}
		previous = current;
	}
	return previous[m] <= limit;
}
```

세 가지가 줄인다. 길이 차이가 `limit` 을 넘으면 바로 끝난다. 행마다 최대 `2k + 1` 칸만 채운다. 한 행의 최솟값이 `limit` 을 넘으면 이후 행에서 줄어들 수 없으므로 중단한다. 띠 바깥 칸을 `infinity` 로 채우는 줄을 빼면 기본값 0 이 최솟값으로 뽑혀 거리가 실제보다 작아진다.

10글자 문자열 10만 개를 비교하는 데 전체 계산은 30.7 ms, 띠 탐색은 12.4 ms 였다. 짧은 문자열에서는 두세 배 정도다. 4,000개 원소에서 `k = 10` 이면 Python 기준 2.7초가 0.03초로 줄었다. 길수록 이득이 커진다.

## 6. diff 는 다른 문제를 푼다

파일 비교에는 치환이 없다. 줄을 지우고 넣는 것만 허용하면 최소 연산 수 `D` 는 최장 공통 부분 수열(LCS)과 직접 연결된다.

```
D = len(a) + len(b) - 2 * LCS(a, b)
```

LCS 도 같은 크기의 표로 풀 수 있지만 1만 줄 파일이면 칸이 1억 개다. Myers 알고리즘은 표를 다 채우지 않고 `D` 를 0부터 늘려 가며 각 대각선에서 가장 멀리 간 지점만 기억한다.

```python
def shortest_edit(a, b):
    n, m = len(a), len(b)
    v = {1: 0}
    for d in range(n + m + 1):
        for k in range(-d, d + 1, 2):
            if k == -d or (k != d and v[k - 1] < v[k + 1]):
                x = v[k + 1]          # 아래로: b 의 줄 삽입
            else:
                x = v[k - 1] + 1      # 오른쪽으로: a 의 줄 삭제
            y = x - k
            while x < n and y < m and a[x] == b[y]:
                x, y = x + 1, y + 1   # 같은 줄은 공짜로 전진
            v[k] = x
            if x >= n and y >= m:
                return d
```

핵심은 안쪽 `while` 이다. 같은 줄이 이어지는 동안은 비용 없이 나아간다. 차이가 적으면 바깥 반복이 몇 번 만에 끝난다. 논문의 예인 `ABCABBA` 와 `CBABAC` 에서 `D` 는 5다.

| 입력 | 두 행 DP | Myers |
|---|---|---|
| 1,000개, 10곳 변경 | 149 ms | 0.45 ms |
| 2,000개, 10곳 변경 | 706 ms | 0.81 ms |
| 4,000개, 10곳 변경 | 2,717 ms | 1.18 ms |
| 2,000개, 전부 다름 | 미측정 | 2,413 ms |

비용이 파일 크기와 차이의 곱에 비례한다. 소스 코드처럼 대부분이 같은 입력에서는 압도적이지만, 완전히 다른 파일에서는 이점이 사라진다. 자동 생성 파일이나 압축된 자바스크립트를 비교 대상에서 빼는 이유다. 줄바꿈이 CRLF 에서 LF 로 바뀐 파일도 모든 줄이 달라져 최악 입력이 된다.

실무 도구는 줄을 해시나 정수로 바꿔 비교 비용을 줄이고, 공통 앞뒤를 먼저 잘라 낸다. 직접 구현할 때도 이 두 가지가 가장 효과가 크다.

최소 diff 가 읽기 좋은 diff 는 아니다. 중괄호나 빈 줄처럼 흔한 줄에 우연히 맞물리면 함수 두 개가 뒤섞여 보인다. Git 의 `patience` 와 `histogram` 옵션은 드문 줄을 먼저 고정점으로 삼는다. 결과가 최소가 아닐 수 있는 대신 블록 단위로 묶인다. 이상한 diff 를 만나면 `git diff --diff-algorithm=histogram` 으로 다시 본다.

## 7. 한글 이름 비교: 무엇을 한 글자로 볼 것인가

| 쌍 | 완성형 거리 | 자모 거리 (NFD) |
|---|---|---|
| 홍길동 / 홍길둥 | 1 | 1 |
| 홍길동 / 홍길순 | 1 | 3 |
| 김민수 / 김민서 | 1 | 1 |
| 김민수 / 박민수 | 1 | 3 |
| 이지은 / 이은지 | 2 | 4 |

완성형으로는 오타인 `홍길둥` 과 다른 사람일 `홍길순` 이 똑같이 1이다. 세 글자 이름에서 거리 1은 전체의 3분의 1이라 후보가 쏟아진다. `normalize(NFD)` 로 자모를 풀면 앞의 것은 모음 하나, 뒤의 것은 초성·중성·종성 모두 다른 것으로 갈린다. 자모 거리 1 이하를 오타 후보로 두고 그 이상은 별도 근거를 요구하는 식으로 나눌 수 있다.

인접한 두 글자가 바뀐 오타는 기본 정의에서 2로 센다. `teh` 와 `the` 가 그렇다. 인접 교환을 한 번으로 세는 변형(OSA)을 쓰면 1이 된다. 다만 OSA 는 삼각 부등식을 깨뜨린다. `ca→ac` 가 1, `ac→abc` 가 1인데 `ca→abc` 는 3이다. BK-트리처럼 삼각 부등식으로 가지를 치는 색인에 넣으면 결과가 빠진다.

Java 의 `charAt` 은 UTF-16 단위다. 이모지는 두 단위라서 이모지 하나를 바꾼 거리가 2로 나올 수 있다. 사용자 입력에 이모지가 섞이면 `codePoints().toArray()` 로 바꿔 비교한다.

어떤 경우든 거리로 동일인을 확정하지 않는다. 후보를 줄이는 데 쓰고 생년월일이나 사번 같은 다른 값으로 확인한다.

## 8. DB 에서 쓰기

PostgreSQL 은 `fuzzystrmatch` 확장에 `levenshtein` 을 제공한다. 행마다 계산해야 하므로 색인을 타지 않는다. 10글자 문자열 20만 행에서 거리 2 이하를 찾았다.

| 조건 | 시간 |
|---|---|
| `levenshtein(nm, q) <= 2` | 59 ms |
| `levenshtein_less_equal(nm, q, 2) <= 2` | 35 ms |
| `nm % q AND levenshtein_less_equal(nm, q, 2) <= 2` | 0.6 ms |

```sql
CREATE EXTENSION fuzzystrmatch;
CREATE EXTENSION pg_trgm;
CREATE INDEX ON nm USING gin (nm gin_trgm_ops);

SELECT id FROM nm
WHERE nm % 'jonathansn'
  AND levenshtein_less_equal(nm, 'jonathansn', 2) <= 2;
```

둘째 줄은 5절의 임계값 방식이다. 셋째 줄은 트라이그램 색인으로 후보를 줄이고 정확한 거리로 거른다. 약 100배 빠르지만 같은 질의가 아니다. `abcdefghij` 와 `abXdefgYij` 는 편집 거리가 2인데 트라이그램 유사도가 0.294 라서 기본 임계값 0.3 에서 탈락한다. 글자 하나가 바뀌면 그 글자를 포함한 세 조각이 모두 깨지기 때문이다. 누락이 허용되지 않으면 `pg_trgm.similarity_threshold` 를 낮추고 실제 데이터로 재현율을 잰다.

한글 이름에는 더 불리하다. `홍길동` 과 `홍길순` 의 유사도는 0.33 이다. 세 글자에서는 한 글자만 달라도 임계값 근처까지 떨어진다. 이름 검색이라면 자모로 푼 컬럼을 따로 두고 그 위에 색인을 만드는 방법을 검토한다.

`levenshtein` 의 인자는 255글자까지다. 256글자를 넣으면 `argument exceeds maximum length of 255 characters` 오류가 난다. 메모나 본문 비교에는 쓸 수 없다. Oracle 에는 `UTL_MATCH.EDIT_DISTANCE` 가 있으나 이번에 실행하지 않았고, 한글처럼 여러 바이트인 문자에서 어떤 단위로 세는지는 쓰기 전에 확인이 필요하다.

## 9. 고르는 기준

| 상황 | 선택 |
|---|---|
| 짧은 문자열 한 쌍의 거리 | 두 행 DP |
| 무엇이 바뀌었는지 표시 | 전체 표 + 경로 복원 |
| 임계값 이하인지만 판정 | 띠 탐색 |
| 대부분 같은 긴 파일 | Myers |
| 수십만 행에서 유사 이름 | 트라이그램 후보 + 임계값 거리 |
| 한글 오타 | 자모 분해 후 거리 |

구현 검증에는 두세 글자 알파벳의 짧은 무작위 문자열과 재귀 정의를 쓴다. 재귀는 느리지만 점화식 그 자체라 틀릴 여지가 적다. 띠 탐색은 `limit` 을 거리보다 크게, 같게, 작게 두는 세 경우를 모두 포함해야 경계 오류가 드러난다.

## 참고

- Wagner, Fischer, "The String-to-String Correction Problem", Journal of the ACM, 1974
- Hirschberg, "A Linear Space Algorithm for Computing Maximal Common Subsequences", Communications of the ACM, 1975
- Myers, "An O(ND) Difference Algorithm and Its Variations", Algorithmica, 1986
- Git Documentation, git-diff (--diff-algorithm): https://git-scm.com/docs/git-diff
- PostgreSQL 16, fuzzystrmatch: https://www.postgresql.org/docs/16/fuzzystrmatch.html
- PostgreSQL 16, pg_trgm: https://www.postgresql.org/docs/16/pgtrgm.html
