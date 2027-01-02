Notion 원본: https://www.notion.so/4495a06fd6d3811d84e7f70468af6c46

# 분리 집합(Union-Find): 경로 압축과 크기 기준 합치기, 중복 고객 묶기와 더미 값 사고, Kruskal, 차이를 저장하는 변형, 되돌리기, SQL 로 연결 요소 구하기

> 2027-01-02 신규 주제 · 확장 대상: 자료구조&알고리즘(그래프), SQL 재귀

## 학습 목표

- "같은 묶음인가"를 묻는 문제를 분리 집합으로 바꾼다.
- 두 가지 최적화가 각각 무엇을 막는지 측정값으로 설명한다.
- 전화번호나 이메일로 중복 데이터를 묶을 때 생기는 과잉 병합을 방지한다.
- 삭제가 필요하거나 데이터가 DB 에 있을 때 다른 방법을 고른다.

## 1. 어떤 문제에 쓰는가

원소들이 묶음으로 나뉘어 있고, 할 일이 두 가지뿐일 때 쓴다. 두 원소의 묶음을 합치는 일과, 두 원소가 같은 묶음인지 묻는 일이다. 고객 A 와 B 의 전화번호가 같고 B 와 C 의 이메일이 같으면 셋은 한 사람이다. 관계가 하나씩 추가되고 그때마다 묶음을 알아야 한다면 매번 그래프를 다시 탐색할 수 없다.

묶음마다 대표 원소를 하나 두고, 나머지는 부모를 따라가면 대표에 닿게 한다. 배열 하나로 표현된다.

```java
public final class UnionFind {
	private final int[] parent;
	private final int[] size;
	private int count;

	public UnionFind(int n) {
		parent = new int[n];
		size = new int[n];
		count = n;
		for (int i = 0; i < n; i++) {
			parent[i] = i;
			size[i] = 1;
		}
	}

	public int find(int x) {
		while (parent[x] != x) {
			parent[x] = parent[parent[x]];
			x = parent[x];
		}
		return x;
	}

	public boolean union(int a, int b) {
		int rootA = find(a);
		int rootB = find(b);
		if (rootA == rootB) {
			return false;
		}
		if (size[rootA] < size[rootB]) {
			int temp = rootA;
			rootA = rootB;
			rootB = temp;
		}
		parent[rootB] = rootA;
		size[rootA] += size[rootB];
		count--;
		return true;
	}

	public int count() {
		return count;
	}
}
```

`union` 의 반환값이 유용하다. `false` 는 이미 연결되어 있었다는 뜻이고, 무방향 그래프에서는 그 간선이 순환을 만든다는 뜻이다. `count` 는 남은 묶음의 수다.

가장 흔한 버그는 `parent[a] = b` 처럼 대표가 아닌 원소를 직접 잇는 것이다. `a` 만 떨어져 나와 옮겨지고 원래 묶음의 나머지는 남는다. 반드시 `find` 를 거친 대표끼리 잇는다. `parent[a] == parent[b]` 로 같은 묶음인지 비교하는 코드도 같은 부류의 실수다.

## 2. 두 가지 최적화

최적화가 없으면 나무가 한 줄로 길어질 수 있다. 크기 기준 합치기는 작은 쪽을 큰 쪽 아래에 붙인다. 어떤 원소의 깊이가 1 늘어날 때마다 묶음 크기가 두 배 이상이 되므로 깊이는 log₂ n 을 넘지 못한다. 경로 압축은 `find` 가 지나간 길을 줄인다. 위 코드는 한 번에 한 칸씩 할아버지로 옮기는 방식이다.

OpenJDK 21.0.13 에서 두 입력으로 비교했다. 사슬은 이미 커진 묶음을 계속 새 원소 아래에 붙이는 최악의 순서이고, 무작위는 n 개 원소에 2n 번 합치기와 n 번 찾기를 한다. 두 번째 실행의 값이다.

| 입력 | 최적화 | 시간 | 부모를 따라간 횟수 | 표본 최대 깊이 |
|---|---|---|---|---|
| 사슬 5만 | 없음 | 6,284ms | 37.5억 | 49,999 |
| 사슬 5만 | 경로 압축 | 37ms | 10만 | 49,949 |
| 사슬 5만 | 크기 기준 | 0.3ms | 10만 | 1 |
| 무작위 10만 | 없음 | 16,811ms | 32.9억 | 16,917 |
| 무작위 100만 | 경로 압축 | 384ms | 972만 | 4 |
| 무작위 100만 | 크기 기준 | 302ms | 780만 | 7 |
| 무작위 100만 | 둘 다 | 257ms | 390만 | 2 |

최적화가 없으면 무작위 입력에서도 무너진다. 10만 개에 17초가 걸렸다. 어느 하나만 적용해도 실용적이고 둘을 합치면 이동 횟수가 다시 절반이 된다.

사슬에서 경로 압축만 적용한 줄의 깊이 49,949가 눈에 띈다. 압축은 지나간 길만 줄인다. 이 실험은 한쪽 끝만 찾았으므로 나머지는 그대로 긴 사슬이다. 누군가 깊은 원소를 처음 찾는 순간 한 번의 비용이 크게 튄다. 크기 기준은 이런 순간이 아예 없다. 하나만 고른다면 크기 기준이 예측하기 쉽다.

둘을 함께 쓰면 연산 하나의 평균 비용이 역아커만 함수 수준이 된다(Tarjan, 1975). 실제 크기의 입력에서는 4를 넘지 않는 값이라 상수로 봐도 된다.

## 3. 재귀로 쓰지 않는다

교재에는 재귀 한 줄짜리 `find` 가 많다.

```java
int find(int x) {
	return parent[x] == x ? x : (parent[x] = find(parent[x]));
}
```

사슬 모양의 입력에서 기본 스택 크기로 실행하니 길이 16,000에서 `StackOverflowError` 가 났다. 크기를 두 배씩 늘리며 확인했으므로 경계는 8,000과 16,000 사이다. 크기 기준 합치기가 있으면 깊이가 20 안팎이라 재귀여도 안전하지만, 그 전제가 빠진 코드와 구분하기 어렵다. 반복문 형태를 기본으로 둔다.

## 4. 중복 고객 묶기

키가 하나면 `GROUP BY` 로 끝난다. 키가 둘 이상이고 그중 하나만 같아도 동일인으로 본다면 연결이 연쇄된다.

| id | email | phone |
|---|---|---|
| A | a@x | 010-1 |
| B | b@x | 010-1 |
| C | b@x | 010-3 |
| D | d@x | 없음 |
| E | 없음 | 없음 |
| F | 없음 | 없음 |

A 와 C 는 공통 값이 없지만 B 를 통해 이어진다. 모든 쌍을 비교할 필요는 없다. 키마다 처음 나온 행을 기억하고, 같은 키가 다시 나오면 그 행과 합친다.

```java
static Collection<List<String>> merge(List<Customer> customers) {
	UnionFind sets = new UnionFind(customers.size());
	Map<String, Integer> firstSeen = new HashMap<>();
	for (int i = 0; i < customers.size(); i++) {
		for (String key : keysOf(customers.get(i))) {
			Integer previous = firstSeen.putIfAbsent(key, i);
			if (previous != null) {
				sets.union(previous, i);
			}
		}
	}
	Map<Integer, List<String>> groups = new LinkedHashMap<>();
	for (int i = 0; i < customers.size(); i++) {
		groups.computeIfAbsent(sets.find(i), root -> new ArrayList<>())
			.add(customers.get(i).id());
	}
	return groups.values();
}
// [[A, B, C], [D], [E], [F]]
```

`keysOf` 는 `"E:" + 이메일`, `"P:" + 전화번호` 처럼 종류를 붙여 돌려준다. 접두어가 없으면 우연히 값이 같은 다른 종류의 키가 합쳐진다. 값이 없으면 키를 만들지 않는다. 빈 문자열을 키로 만들면 E 와 F 가 한 사람이 된다.

행 수에 비례하는 시간에 끝나고, 묶은 뒤 각 행을 한 번씩 훑어 결과를 만든다.

## 5. 과잉 병합

이 방법의 약점은 연쇄 그 자체다. 잘못된 연결 하나가 두 묶음 전체를 합친다. 전화번호 칸에 `000-0000` 을 적어 둔 세 고객을 넣으니 모두 한 묶음이 됐다. 대표 전화, 가족이 함께 쓰는 번호, 부서 공용 메일도 같은 결과를 낸다.

거리가 먼 원소끼리 비슷하다는 보장도 없다. A 와 B 가 90% 비슷하고 B 와 C 가 90% 비슷하다고 A 와 C 가 비슷한 것은 아니다. 유사도로 이은 관계를 분리 집합에 넣으면 묶음이 사슬처럼 자란다.

운영에 넣기 전에 세 가지를 확인한다.

- 한 키에 연결된 행 수의 분포를 본다. 상위 몇 개가 비정상적으로 크면 더미 값이다. 상한을 넘는 키는 연결에서 뺀다.
- 묶음 크기의 분포를 본다. 가장 큰 묶음을 눈으로 확인하면 대부분의 사고가 드러난다.
- 어떤 키 때문에 합쳐졌는지를 저장한다. `union` 이 `true` 를 돌려줄 때 `(previous, i, key)` 를 남기면 된다. 분리 집합은 결과만 알고 이유를 모르므로, 이 기록 없이는 잘못 합친 것을 설명할 수도 되돌릴 수도 없다.

대표 원소의 번호를 그대로 고객 번호로 쓰지 않는다. 대표는 합치는 순서와 크기에 따라 달라진다. 묶음 안의 가장 작은 id 처럼 입력 순서와 무관한 규칙으로 정해야 배치를 다시 돌려도 같은 결과가 나온다.

## 6. 연결이 추가될 때마다 묻는다면

그래프 탐색으로도 묶음은 구할 수 있다. 데이터가 고정되어 있고 한 번만 구하면 된다면 BFS 와 차이가 거의 없고, 경로까지 얻을 수 있어 탐색이 나을 때도 있다.

차이는 연결이 늘어나는 도중에 계속 물을 때 난다. 정점 2,000개에 간선 3,000개를 하나씩 넣으며 그때마다 묶음 수를 구했다. 매번 BFS 를 다시 하면 197ms 에서 323ms, 분리 집합은 2ms 이하였고 답은 모두 같았다. 간선이 늘면 BFS 쪽은 간선 수의 제곱에 가깝게 커진다.

분리 집합이 답하지 못하는 질문도 분명하다. 두 원소가 어떤 경로로 이어졌는지, 거리가 얼마인지, 방향이 있는 연결에서 도달할 수 있는지는 알 수 없다. 방향 그래프의 순환 탐지에 쓰면 틀린다. `A→B`, `A→C`, `B→D`, `C→D` 는 순환이 아닌데 마지막 간선에서 `union` 이 `false` 를 돌려준다.

## 7. Kruskal 최소 신장 트리

간선을 비용 순으로 정렬하고, 서로 다른 묶음을 잇는 간선만 고른다. 순환 검사를 `union` 의 반환값이 대신한다.

```java
edges.sort(Comparator.comparingInt(Edge::cost));
UnionFind sets = new UnionFind(vertexCount);
long total = 0;
for (Edge edge : edges) {
	if (sets.union(edge.from(), edge.to())) {
		total += edge.cost();
	}
}
boolean connected = sets.count() == 1;
```

정점 7개의 완전 그래프 500개를 무작위로 만들어 Prim 알고리즘의 합과 비교하니 모두 같았다. 마지막 줄의 확인을 빠뜨리면 끊어진 그래프에서 일부만 이은 비용을 답으로 내게 된다.

묶음이 k 개 남았을 때 멈추면 단일 연결 군집화가 된다. 5절의 사슬 문제는 여기서도 그대로 나타난다.

## 8. 부모와의 차이를 함께 저장하기

"A 는 B 보다 5 크다" 같은 상대 정보가 쌓이고 모순을 찾아야 할 때는 부모까지의 차이를 함께 둔다.

```java
int find(int x) {
	if (parent[x] == x) {
		return x;
	}
	int root = find(parent[x]);
	diff[x] += diff[parent[x]];
	parent[x] = root;
	return root;
}

/** value[a] - value[b] == w 를 추가한다. 모순이면 false. */
boolean relate(int a, int b, long w) {
	int rootA = find(a);
	int rootB = find(b);
	if (rootA == rootB) {
		return diff[a] - diff[b] == w;
	}
	parent[rootA] = rootB;
	diff[rootA] = w + diff[b] - diff[a];
	return true;
}
```

`relate(0,1,5)`, `relate(1,2,3)` 뒤에 `relate(0,2,8)` 은 참, `relate(0,2,9)` 는 거짓이었다. 정답을 미리 정해 둔 무작위 관계 2,000벌에 일부러 틀린 관계를 섞어 비교했고 판정이 모두 맞았다. 환율이나 단위 변환표의 모순 검사, 장부 간 차액 추적에 쓸 수 있다.

`diff` 를 더하는 줄이 `parent[x] = root` 보다 앞에 있어야 한다. 순서를 바꾸면 이미 대표로 바뀐 부모의 0을 더하게 된다. 크기 기준 합치기가 없어 재귀 깊이가 커질 수 있으므로 큰 입력이면 크기 비교를 더하고 부호를 뒤집는 처리를 추가한다.

## 9. 삭제와 되돌리기

분리 집합은 연결을 끊지 못한다. 경로 압축이 지나온 구조를 지우기 때문이다. 상황에 따라 우회한다.

직전 작업만 취소하면 되는 경우에는 경로 압축을 빼고 크기 기준만 쓴다. `union` 할 때 붙인 대표와 붙은 대표를 스택에 쌓고, 취소할 때 부모와 크기를 되돌린다. 원소 4개에서 두 번 합치고 한 번 되돌리니 묶음 수가 2에서 3으로 돌아왔고 연결도 풀렸다. 찾기 비용은 log₂ n 으로 묶인다.

삭제 순서를 미리 아는 경우에는 거꾸로 한다. 모든 삭제가 끝난 상태에서 시작해 삭제된 간선을 역순으로 추가하면 일반 분리 집합으로 풀린다. 장애가 차례로 번질 때 언제 망이 끊겼는지를 사후 분석하는 경우가 그렇다.

아무 때나 끊어야 한다면 영향을 받은 묶음만 다시 계산한다. 중복 고객 병합을 취소하는 기능이 이에 해당하는데, 5절에서 남긴 병합 이유에서 해당 키를 빼고 그 묶음의 행만 모아 다시 `merge` 를 돌리면 된다.

## 10. 데이터가 DB 에 있을 때

PostgreSQL 16.16 에서 4절의 표로 확인했다. 한 번의 자기 조인으로는 부족하다. 자신과 이어진 행 중 가장 작은 id 를 구하면 3번 고객의 결과가 2가 되어 1번 묶음과 갈라진다. 연쇄를 끝까지 따라가야 한다.

```sql
WITH RECURSIVE edge AS (
	SELECT a.id AS a, b.id AS b
	FROM cust a JOIN cust b ON a.email = b.email OR a.phone = b.phone
), reach(id, other) AS (
	SELECT id, id FROM cust
	UNION
	SELECT r.id, e.b FROM reach r JOIN edge e ON e.a = r.other
)
SELECT id, min(other) AS grp FROM reach GROUP BY id;
-- 1,2,3 은 grp 1, 나머지는 자기 자신
```

결과는 맞지만 모든 원소 쌍을 만든다. 1,000개가 한 줄로 이어진 데이터에서 중간 결과가 100만 행이 되고 1.5초가 걸렸다. 묶음이 크면 제곱으로 늘어난다.

작은 번호를 이웃에게 퍼뜨리는 반복 갱신은 행이 늘지 않는 대신 가장 긴 사슬만큼 반복한다. 같은 데이터에서 999번 반복하고 10.8초가 걸렸다. 짧은 사슬이 대부분인 실제 중복 데이터라면 몇 번 만에 끝난다.

수십만 행까지는 키와 id 만 애플리케이션으로 읽어 분리 집합으로 묶고, 결과 `(id, 묶음 번호)` 를 임시 테이블에 넣어 조인하는 방법이 단순하고 빠르다. 원소당 정수 두 개라 1,000만 행이어도 배열은 80MB 다. 실제로는 키를 담는 해시 맵이 훨씬 크므로 그쪽을 기준으로 메모리를 잡는다.

## 참고

- R. E. Tarjan, Efficiency of a Good But Not Linear Set Union Algorithm, JACM 1975: https://doi.org/10.1145/321879.321884
- R. E. Tarjan, J. van Leeuwen, Worst-case Analysis of Set Union Algorithms, JACM 1984: https://doi.org/10.1145/62.2160
- CLRS, Introduction to Algorithms, Data Structures for Disjoint Sets 장
- R. Sedgewick, K. Wayne, Algorithms 4판, 1.5 Union-Find: https://algs4.cs.princeton.edu/15uf/
- PostgreSQL 16, WITH Queries: https://www.postgresql.org/docs/16/queries-with.html
