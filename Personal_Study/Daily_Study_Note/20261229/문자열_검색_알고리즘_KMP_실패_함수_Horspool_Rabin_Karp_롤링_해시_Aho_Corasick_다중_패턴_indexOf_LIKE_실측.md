Notion 원본: https://www.notion.so/4455a06fd6d3810391e8d0c7a41459eb

# 문자열 검색 알고리즘: 단순 탐색의 최악 비용, KMP 실패 함수, Horspool 건너뛰기, Rabin-Karp 롤링 해시, Aho-Corasick 다중 패턴, indexOf 와 LIKE 실측

> 2026-12-29 신규 주제 · 확장 대상: 자료구조&알고리즘(문자열)

## 학습 목표

- 단순 탐색이 `O(nm)` 이 되는 입력을 만들고 비교 횟수를 센다.
- KMP 실패 함수를 손으로 계산하고 겹치는 매칭까지 찾는 구현을 작성한다.
- 패턴 길이와 알파벳 크기에 따라 Horspool 과 Rabin-Karp 의 유불리를 판단한다.
- 금칙어 1,000개 검사를 `indexOf` 반복과 Aho-Corasick 으로 비교한다.

## 1. 문제와 기준선

길이 n 인 본문에서 길이 m 인 패턴의 위치를 찾는다. 가장 단순한 방법은 모든 시작 위치에서 패턴을 앞에서부터 맞춰 보는 것이다.

```java
static int naive(String text, String pattern) {
	for (int i = 0; i + pattern.length() <= text.length(); i++) {
		int j = 0;
		while (j < pattern.length() && text.charAt(i + j) == pattern.charAt(j)) {
			j++;
		}
		if (j == pattern.length()) {
			return i;
		}
	}
	return -1;
}
```

최악은 `O(nm)` 이지만 일반적인 글에서는 대부분 첫 글자나 둘째 글자에서 어긋나므로 사실상 `O(n)` 이다. 이 성질 때문에 표준 라이브러리는 대개 단순 탐색을 다듬어 쓴다. 다른 알고리즘이 필요한 조건을 아는 것이 이 주제의 핵심이다.

이 문서의 Java 구현은 OpenJDK 21.0.13 에서 실행했다. 세 글자 알파벳으로 만든 무작위 본문과 패턴 20만 쌍에서 단순 탐색, KMP, Horspool, Rabin-Karp, Aho-Corasick 의 결과를 `String.indexOf` 기준과 대조했고 불일치는 0건이었다.

## 2. 비교 횟수로 본 최악 입력

글자 비교 횟수를 세어 세 가지 입력을 돌렸다. 첫 번째는 `a` 10만 개 뒤에 `b` 를 붙인 본문에서 `a` 1,000개와 `b` 로 된 패턴을 찾는다.

| 입력 | 단순 탐색 | KMP | Horspool |
|---|---|---|---|
| 본문 `aaa…ab`, 패턴 `aaa…ab` | 99,100,001 | 199,001 | 100,001 |
| 본문 `aaa…a`, 패턴 `baa…a` | 99,000 | 100,000 | 99,099,000 |
| 무작위 27글자 본문, 17글자 패턴 | 103,840 | 103,691 | 7,877 |

단순 탐색은 첫 입력에서 약 1억 번 비교한다. Horspool 은 두 번째 입력에서 같은 수준으로 무너진다. KMP 만 어떤 입력에서도 본문 길이의 두 배를 넘지 않는다. 반면 평범한 본문에서는 Horspool 이 본문의 8% 만 보고 끝난다. 최악 보장과 평균 성능이 서로 다른 알고리즘에 있다는 것이 표의 요점이다.

반복이 많은 데이터는 드물지 않다. 0 으로 채운 바이너리, 구분선으로 가득한 로그, 염기서열이 그렇다. 외부 사용자가 본문과 패턴을 둘 다 정할 수 있으면 의도적으로 최악 입력을 만들 수도 있다.

## 3. KMP: 이미 맞춘 부분을 다시 보지 않는다

KMP 는 불일치가 났을 때 본문 위치를 되돌리지 않는다. 지금까지 맞춘 j 글자는 패턴의 앞부분이므로, 그 안에서 앞부분과 뒷부분이 겹치는 최대 길이만 알면 패턴을 얼마나 밀지 정해진다. 이 길이를 미리 계산한 배열이 실패 함수다.

`failure[i]` 는 `pattern[0..i]` 에서 자기 자신을 제외하고 접두사이면서 접미사인 가장 긴 길이다.

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| 글자 | a | b | a | b | a | c | a |
| failure | 0 | 0 | 1 | 2 | 3 | 0 | 1 |

`ababa` 까지 맞춘 뒤 `c` 자리에서 어긋나면, 접미사 `aba` 가 접두사 `aba` 와 같으므로 세 글자는 맞은 상태로 두고 네 번째 글자부터 다시 본다.

```java
static int[] failure(String pattern) {
	int[] fail = new int[pattern.length()];
	int k = 0;
	for (int i = 1; i < pattern.length(); i++) {
		while (k > 0 && pattern.charAt(i) != pattern.charAt(k)) {
			k = fail[k - 1];
		}
		if (pattern.charAt(i) == pattern.charAt(k)) {
			k++;
		}
		fail[i] = k;
	}
	return fail;
}
```

`while` 이 중첩돼 있지만 전체는 `O(m)` 이다. `k` 는 반복마다 최대 1 늘고, `while` 은 `k` 를 줄이기만 하므로 줄어드는 총량이 늘어난 총량을 넘지 못한다. 탐색 본체의 `O(n)` 도 같은 논리다.

```java
static List<Integer> kmp(String text, String pattern) {
	List<Integer> result = new ArrayList<>();
	int[] fail = failure(pattern);
	int k = 0;
	for (int i = 0; i < text.length(); i++) {
		while (k > 0 && text.charAt(i) != pattern.charAt(k)) {
			k = fail[k - 1];
		}
		if (text.charAt(i) == pattern.charAt(k)) {
			k++;
		}
		if (k == pattern.length()) {
			result.add(i - k + 1);
			k = fail[k - 1];
		}
	}
	return result;
}
```

매칭 뒤에 `k = 0` 이 아니라 `fail[k - 1]` 로 돌아가야 겹치는 매칭을 찾는다. `aaaaa` 에서 `aa` 를 찾으면 `[0, 1, 2, 3]` 이 나온다. 0 으로 초기화하면 `[0, 2]` 만 나온다. 빈 패턴은 `failure[-1]` 접근이 되므로 호출 전에 걸러야 한다.

본문 위치가 뒤로 가지 않는 성질은 스트림에서 값을 한다. 소켓에서 경계 문자열을 찾을 때 상태 `k` 하나만 들고 있으면 버퍼가 나뉘어도 이어서 탐색한다. 반면 `indexOf` 를 버퍼마다 부르면 경계에 걸친 매칭을 놓친다.

실패 함수는 검색 밖에서도 쓰인다. 길이 n 문자열의 최소 반복 단위는 `n - failure[n - 1]` 이 n 을 나누어떨어뜨릴 때 그 값이다.

## 4. Horspool: 뒤에서부터 보고 건너뛴다

Boyer-Moore 계열은 패턴의 마지막 글자부터 비교한다. 창의 마지막 본문 글자가 패턴에 아예 없으면 패턴 길이만큼 통째로 민다. Horspool 은 여기서 규칙 하나만 남긴 단순판이다.

```java
static int horspool(String text, String pattern) {
	int m = pattern.length();
	int n = text.length();
	if (m == 0) {
		return 0;
	}
	Map<Character, Integer> shift = new HashMap<>();
	for (int i = 0; i < m - 1; i++) {
		shift.put(pattern.charAt(i), m - 1 - i);
	}
	int i = 0;
	while (i <= n - m) {
		int j = m - 1;
		while (j >= 0 && text.charAt(i + j) == pattern.charAt(j)) {
			j--;
		}
		if (j < 0) {
			return i;
		}
		i += shift.getOrDefault(text.charAt(i + m - 1), m);
	}
	return -1;
}
```

표를 만들 때 마지막 글자를 빼는 것(`i < m - 1`)이 중요하다. 포함하면 이동량이 0 이 되어 무한 반복한다.

이동량은 패턴이 길고 알파벳이 클수록 커진다. 17글자 패턴에서 비교 횟수가 8% 로 준 이유다. 두세 글자 패턴이나 네 글자 알파벳인 DNA 에서는 이득이 작다. 한글 본문은 글자 종류가 많아 유리하지만 `char` 65,536칸 배열을 만들면 표 초기화 비용이 탐색보다 클 수 있다. 위 코드가 맵을 쓴 이유이고, 바이트 단위로 바꿔 256칸 배열을 쓰는 방법도 있다.

PostgreSQL 의 `strpos` 와 `position` 도 소스 주석에 Boyer-Moore-Horspool 을 쓴다고 적혀 있다.

## 5. Rabin-Karp: 비교를 해시로 바꾼다

길이 m 인 창의 해시를 구하고 패턴 해시와 비교한다. 창을 한 칸 밀 때 빠지는 글자의 기여를 빼고 새 글자를 더하면 `O(1)` 에 갱신된다.

```
hash = (hash - text[i] * base^(m-1)) * base + text[i + m]   (mod p)
```

해시가 같다고 문자열이 같은 것은 아니므로 일치하면 반드시 원문을 비교한다. 이 확인을 빼면 틀린 답이 나온다. Java 의 `String.hashCode` 와 같은 31진 `int` 해시는 특히 위험하다. `"Aa"` 와 `"BB"` 가 충돌하므로 `"AaAaAa"` 와 `"BBBBBB"` 의 해시가 둘 다 1952508096 이다. 이런 조각으로 충돌 문자열을 얼마든지 만들 수 있다.

실험 구현은 `2^61 - 1` 을 모듈로로 쓰고 `Math.multiplyHigh` 로 128비트 곱을 처리했다. 외부 입력을 다루면 `base` 를 실행마다 무작위로 정해 충돌을 미리 만들지 못하게 한다.

단일 패턴 검색에서는 KMP 보다 나은 점이 별로 없다. 길이가 같은 패턴 여러 개를 해시 집합에 넣고 한 번에 찾거나, 두 문서에서 공통으로 나타나는 길이 m 조각을 찾거나, `rsync` 처럼 블록 경계를 밀며 비교할 때 빛난다.

## 6. 실제 시간: 비교 횟수가 전부는 아니다

같은 입력을 예열 30회 뒤 15회 측정한 중앙값이다. JMH 가 아닌 간이 측정이라 배율만 참고한다.

| 구현 | 최악 입력 (`a…ab`) | 무작위 본문 10만 자 |
|---|---|---|
| `String.indexOf` | 11,861 µs | 12.6 µs |
| KMP | 811 µs | 427 µs |
| Horspool (맵) | 892 µs | 67 µs |
| Rabin-Karp | 718 µs | 미측정 |

무작위 본문에서 `indexOf` 는 KMP 보다 약 34배 빠르다. HotSpot 이 이 메서드를 SIMD 명령을 쓰는 내장 코드로 바꿔 여러 글자를 한꺼번에 비교하기 때문이다. 비교 횟수가 13분의 1 인 Horspool 도 맵 조회 비용 때문에 진다. 반면 최악 입력에서는 `indexOf` 가 KMP 보다 약 15배 느리다. 내장 코드도 `O(nm)` 이라는 점은 같다.

결론은 단순하다. 패턴이 하나면 `indexOf` 를 쓴다. 직접 구현은 본문이 스트림이거나, 반복이 심한 데이터이거나, 외부 입력으로 최악을 만들 수 있을 때만 고려한다.

## 7. Aho-Corasick: 패턴이 많을 때

금칙어 1,000개를 찾으려고 `indexOf` 를 1,000번 부르면 본문을 1,000번 훑는다. Aho-Corasick 은 모든 패턴을 트라이에 넣고 KMP 의 실패 함수를 트라이 전체로 확장한다. 각 노드의 실패 링크는 지금 문자열의 접미사 중 트라이에 있는 가장 긴 것을 가리킨다.

구성은 세 단계다. 패턴을 트라이에 넣는다. 너비 우선으로 돌며 실패 링크를 채운다. 부모의 링크가 먼저 정해져야 하므로 순서가 중요하다. 마지막으로 실패 링크가 가리키는 노드의 출력을 합친다.

```java
Deque<Integer> queue = new ArrayDeque<>(go.get(0).values());
while (!queue.isEmpty()) {
	int state = queue.poll();
	for (Map.Entry<Character, Integer> edge : go.get(state).entrySet()) {
		int child = edge.getValue();
		int f = fail.get(state);
		while (f != 0 && !go.get(f).containsKey(edge.getKey())) {
			f = fail.get(f);
		}
		f = go.get(f).getOrDefault(edge.getKey(), 0);
		fail.set(child, f);
		out.get(child).addAll(out.get(f));
		queue.add(child);
	}
}
```

출력 합치기를 빠뜨리면 포함 관계의 패턴을 놓친다. `he`, `she`, `his`, `hers` 로 `ushers` 를 검사하면 `she@1`, `he@2`, `hers@2` 가 나와야 하는데, 합치지 않으면 `she` 노드에서 `he` 가 보고되지 않는다.

8글자 무작위 단어 1,000개를 10만 자 본문에서 찾은 결과는 `indexOf` 반복이 14.6 ms, Aho-Corasick 이 3.2 ms 였다. 해시 맵 기반의 소박한 구현인데도 4.6배 빠르다. 노드는 6,530개였다. 패턴이 몇십 개 이하면 `indexOf` 반복이 더 빠를 수 있다. 패턴 수에 비례하는 쪽과 본문 길이에만 비례하는 쪽의 교차점은 데이터로 재야 한다.

금칙어 필터에는 전처리가 결과를 더 좌우한다. 대소문자와 유니코드 정규화를 패턴과 본문에 똑같이 적용하고, 원문 위치가 필요하면 정규화 전후 인덱스 대응을 보관한다.

## 8. DB 의 부분 문자열 검색

`LIKE '%abcde%'` 는 앞이 고정되지 않아 B-Tree 를 쓰지 못한다. 행마다 문자열 검색을 하게 되므로 알고리즘보다 읽는 행 수가 비용을 정한다. 64글자 문자열 20만 행을 PostgreSQL 16.16 에서 측정했다.

| 방식 | 계획 | 시간 |
|---|---|---|
| 인덱스 없음 | Seq Scan, 199,989행 탈락 | 42.1 ms |
| `pg_trgm` GIN 인덱스 | Bitmap Index Scan, 후보 16행 | 0.49 ms |

```sql
CREATE EXTENSION pg_trgm;
CREATE INDEX ON doc USING gin (body gin_trgm_ops);
```

트라이그램 인덱스는 세 글자 조각의 역색인이다. 후보 16행 중 5행은 조각은 다 있지만 순서가 달라 원문 재확인에서 떨어졌다. Rabin-Karp 에서 해시 일치 뒤 원문을 비교하는 것과 같은 구조다. 두 글자 패턴 `'%ab%'` 에서는 완전한 조각이 나오지 않아 순차 스캔으로 돌아갔다. 한글 검색은 두 글자 단어가 많아 이 한계에 자주 걸린다. 그때는 2-gram 색인이나 형태소 분석기를 가진 검색 엔진을 검토한다.

## 9. 고르는 기준

| 상황 | 선택 |
|---|---|
| 패턴 하나, 메모리에 있는 본문 | `String.indexOf` |
| 스트림에서 경계 찾기 | KMP |
| 반복이 심하거나 적대적인 입력 | KMP |
| 긴 패턴, 큰 알파벳, 내장 함수 없음 | Horspool |
| 같은 길이의 패턴 여러 개, 중복 조각 찾기 | Rabin-Karp |
| 패턴 수백 개 이상 | Aho-Corasick |
| 다수 행에서 부분 문자열 | 트라이그램 또는 n-gram 색인 |

구현을 검증할 때는 알파벳을 두세 글자로 줄인 무작위 테스트가 효과적이다. 겹침과 부분 일치가 자주 생겨 실패 함수의 오류가 빨리 드러난다. 26글자 무작위 문자열은 거의 매칭되지 않아 틀린 구현도 통과한다.

## 참고

- Knuth, Morris, Pratt, "Fast Pattern Matching in Strings", SIAM Journal on Computing, 1977
- Horspool, "Practical Fast Searching in Strings", Software: Practice and Experience, 1980
- Karp, Rabin, "Efficient Randomized Pattern-Matching Algorithms", IBM Journal of Research and Development, 1987
- Aho, Corasick, "Efficient String Matching: An Aid to Bibliographic Search", Communications of the ACM, 1975
- Java SE 21 API, String.indexOf: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html
- PostgreSQL 16, pg_trgm: https://www.postgresql.org/docs/16/pgtrgm.html
