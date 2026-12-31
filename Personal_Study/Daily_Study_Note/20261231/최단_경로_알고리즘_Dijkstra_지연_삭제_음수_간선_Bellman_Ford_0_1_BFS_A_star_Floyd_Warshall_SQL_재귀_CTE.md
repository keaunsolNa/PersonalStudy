Notion 원본: https://www.notion.so/4475a06fd6d381eda4dae4ce6951bad1

# 최단 경로 알고리즘: Dijkstra 의 지연 삭제와 음수 간선 실패, Bellman-Ford 와 환승 제한, 0-1 BFS, A* 휴리스틱 허용성, Floyd-Warshall 반복 순서, SQL 재귀 CTE 의 한계

> 2026-12-31 신규 주제 · 확장 대상: 자료구조&알고리즘(그래프, 우선순위 큐)

## 학습 목표

- 간선 가중치와 질의 형태를 보고 알고리즘을 고른다.
- `PriorityQueue` 로 Dijkstra 를 구현하고 낡은 항목을 올바르게 버린다.
- 음수 간선과 간선 수 제한에서 틀리는 구현을 찾아낸다.
- A* 의 휴리스틱이 최적 경로를 깨는 조건을 실측으로 확인한다.

## 1. 확인 환경

OpenJDK 21.0.13, PostgreSQL 16.16 에서 실행했다. 시간은 일곱 번 반복한 중앙값이며 JMH 측정이 아니므로 배율만 참고한다. 구현의 정확성은 정점 2~13개의 무작위 그래프 2,000개에서 Bellman-Ford 결과와 비교했고 불일치는 0건이었다.

그래프는 배열 네 개로 표현한다. 간선 객체를 만들지 않아 캐시 효율이 좋다.

```java
static int[] head;   // 정점의 첫 간선, 없으면 -1
static int[] next;   // 같은 정점의 다음 간선
static int[] to;
static int[] weight;
```

## 2. 완화라는 하나의 연산

최단 경로 알고리즘은 대부분 같은 연산을 다른 순서로 적용한다.

```java
if (dist[u] + weight[e] < dist[v]) {
	dist[v] = dist[u] + weight[e];
	prev[v] = u;
}
```

Dijkstra 는 확정된 거리가 가장 짧은 정점부터, Bellman-Ford 는 모든 간선을 반복해서, 0-1 BFS 는 덱의 앞뒤를 이용해 적용한다. 순서의 근거가 무엇인지 알면 언제 틀리는지도 알 수 있다.

구현에서 먼저 걸리는 것은 무한대 값이다. `Integer.MAX_VALUE + 5` 는 -2147483644 라서 도달하지 못한 정점을 거친 경로가 가장 짧은 경로로 뽑힌다. 거리를 `long` 으로 두고 `dist[u]` 가 무한대면 건너뛴다. Dijkstra 는 도달한 정점만 큐에 들어가 이 문제가 가려지지만, 모든 간선을 훑는 Bellman-Ford 와 Floyd-Warshall 에서는 바로 드러난다.

## 3. Dijkstra 와 낡은 항목 버리기

```java
static long[] dijkstra(int source, int target) {
	long[] dist = new long[n];
	Arrays.fill(dist, Long.MAX_VALUE);
	dist[source] = 0;
	PriorityQueue<long[]> queue = new PriorityQueue<>((a, b) -> Long.compare(a[0], b[0]));
	queue.add(new long[] {0, source});
	while (!queue.isEmpty()) {
		long[] current = queue.poll();
		int u = (int) current[1];
		if (current[0] != dist[u]) {
			continue;                     // 더 짧은 거리로 이미 처리됨
		}
		if (u == target) {
			break;                        // 꺼낸 시점에 확정
		}
		for (int e = head[u]; e >= 0; e = next[e]) {
			long candidate = current[0] + weight[e];
			if (candidate < dist[to[e]]) {
				dist[to[e]] = candidate;
				queue.add(new long[] {candidate, to[e]});
			}
		}
	}
	return dist;
}
```

`PriorityQueue` 에는 값을 낮추는 연산이 없다. `remove(Object)` 는 선형 시간이라 쓰지 않고, 새 항목을 하나 더 넣은 뒤 꺼낼 때 낡은 것을 버린다. 정점 20만, 간선 100만인 무작위 그래프에서 28만 8천 번을 꺼냈고 그중 9만 번이 낡은 항목이었다. 큐의 최대 크기는 13만 9천이었다.

비교 한 줄을 빼먹어도 답은 맞는다. 그래서 테스트로 잡히지 않는다. 같은 그래프에서 완화 횟수는 99만에서 144만으로 늘고 시간은 600ms 에서 680ms 로 별 차이가 없었다. 거리가 계속 갱신되도록 만든 그래프에서는 다르다. 정점 2,000개, 간선 200만 개에서 완화 횟수가 13억 회로 늘었다. 원래는 간선마다 한 번씩인 200만 회 이하면 된다. 특정 입력에서만 멈춘 것처럼 보이는 장애가 된다.

경로 자체가 필요하면 완화할 때 `prev[v] = u` 를 기록하고 목표에서 거꾸로 따라간 뒤 뒤집는다. 비용이 같은 경로가 여럿이면 완화 순서에 따라 결과가 달라진다. 화면에 경로를 보여 주는 기능이라면 정점 번호 같은 보조 기준을 넣어 같은 입력에 같은 경로가 나오게 한다. 그렇지 않으면 간선 저장 순서만 바뀌어도 테스트가 깨진다.

조기 종료 위치도 중요하다. 목표에 처음 도달해 큐에 넣는 순간 멈추면 틀린다. 더 긴 경로로 먼저 발견됐을 수 있기 때문이다. 꺼낼 때 확인한다.

비교자를 `(a, b) -> (int) (a[0] - b[0])` 로 쓰면 큰 거리 차이에서 부호가 뒤집힌다. `Long.compare` 를 쓴다.

## 4. 힙이 항상 빠르지는 않다

이진 힙 방식은 `O((V + E) log V)`, 배열을 매번 훑는 방식은 `O(V² + E)` 다.

| 그래프 | 힙 | 배열 탐색 |
|---|---|---|
| 정점 2만, 간선 10만 | 23ms | 1,289ms |
| 정점 3천, 모든 쌍 연결(900만) | 42.5ms | 37.4ms |

희소 그래프에서는 50배 이상 차이가 나고, 완전 그래프에서는 배열이 약간 앞섰다. 도로망이나 의존 관계처럼 실무 그래프는 대개 희소하므로 기본은 힙이다. 모든 쌍의 비용이 행렬로 주어지는 문제라면 배열 방식이 더 짧고 할당도 없다.

## 5. 음수 간선에서 틀리는 방식

간선이 `0→1 (2)`, `0→2 (5)`, `2→1 (-4)`, `1→3 (1)` 인 그래프를 돌렸다.

| 구현 | 0에서 각 정점까지 |
|---|---|
| 방문 배열을 쓰는 Dijkstra | 0, **2**, 5, **3** |
| 3절의 지연 삭제 방식 | 0, 1, 5, 2 |
| Bellman-Ford | 0, 1, 5, 2 |

방문 배열 방식은 정점 1을 거리 2로 확정한 뒤 `2→1` 을 무시한다. "꺼낸 정점의 거리는 더 줄지 않는다"는 전제가 음수에서 무너진다. 예외 없이 그럴듯한 숫자가 나오는 점이 나쁘다.

지연 삭제 방식은 갱신될 때마다 다시 넣으므로 이 예에서 답이 맞았다. 하지만 이것을 음수 지원으로 보면 안 된다. 최악의 경우 처리 횟수가 지수적으로 늘 수 있고, 음수 사이클이 있으면 끝나지 않으며, 3절의 조기 종료도 성립하지 않는다.

모든 간선에 같은 값을 더해 양수로 만드는 방법은 틀린다. 간선 수가 많은 경로가 더 많이 늘어나 순위가 바뀐다. 정점마다 보정값을 두는 Johnson 알고리즘이 올바른 변환이다.

입력 검증이 가장 싸다. 간선을 추가하는 메서드에서 음수면 `IllegalArgumentException` 을 던진다.

## 6. Bellman-Ford: 느리지만 물어볼 수 있는 것이 다르다

모든 간선을 완화하는 일을 최대 `V - 1` 번 반복한다. 한 바퀴 동안 변화가 없으면 멈춘다. 20만 정점 그래프에서는 16바퀴 만에 끝나 722ms 로 힙 방식의 1.2배에 그쳤다. 이론 최악인 `O(VE)` 와 무작위 그래프의 실제는 차이가 크다. 긴 사슬 모양에서 간선 순서가 거꾸로면 최악에 가까워진다.

`V` 번째 바퀴에서도 거리가 줄면 음수 사이클이 있다. 환율을 `-log(rate)` 로 바꿔 차익 거래를 찾는 문제가 이 성질을 쓴다. 부동소수점 오차로 0에 가까운 사이클이 음수로 보이므로 비교에 허용 오차를 둔다.

두 번째 용도는 간선 수 제한이다. "환승 한 번 이내"처럼 간선을 `K` 개까지만 쓰는 최단 경로는 `K` 바퀴만 돌리면 된다. 여기에 흔한 버그가 있다. 배열 하나를 제자리에서 고치면 한 바퀴 안에서 방금 갱신한 값을 이어서 쓴다. `0→1→2→3` 이 각각 1이고 `0→3` 이 10일 때 한 바퀴 결과가 3이 나왔다. 간선 하나로는 10이어야 한다. 이전 바퀴의 복사본을 읽어야 한다.

```java
for (int round = 1; round <= maxEdges; round++) {
	long[] before = dist.clone();
	for (int[] edge : edges) {
		if (before[edge[0]] != Long.MAX_VALUE) {
			dist[edge[1]] = Math.min(dist[edge[1]], before[edge[0]] + edge[2]);
		}
	}
}
// 1개 이하: 10, 2개 이하: 10, 3개 이하: 3
```

Dijkstra 로 이 문제를 풀려면 상태를 `(정점, 사용한 간선 수)` 로 늘려야 한다. 정점만으로 거리를 확정하면 비싸지만 간선이 적은 경로를 버리게 된다.

## 7. 가중치가 0과 1뿐이면 덱으로 충분하다

모두 1이면 BFS 다. 0과 1이 섞이면 `ArrayDeque` 하나로 같은 효과를 낸다. 가중치 0으로 닿은 정점은 거리가 같으니 앞에, 1은 뒤에 넣는다.

```java
if (weight[e] == 0) {
	deque.addFirst(to[e]);
} else {
	deque.addLast(to[e]);
}
```

덱 안의 거리는 항상 최대 두 종류이고 정렬되어 있다. 로그 인자가 사라져 `O(V + E)` 다. 무작위 그래프 2,000개에서 결과가 모두 일치했다. 부수는 벽의 최소 개수, 방향을 바꾸는 횟수의 최솟값 같은 문제가 이 형태다. 일반 BFS 처럼 발견 즉시 방문 처리를 하면 틀린다. 나중에 0 간선으로 더 짧게 닿을 수 있기 때문이다.

## 8. A*: 목표 방향으로 먼저 간다

큐의 정렬 기준에 목표까지의 추정 거리를 더한다. 추정값이 0이면 Dijkstra 와 같다. 1000×1000 격자에서 가중치 1~10의 간선으로 400칸 떨어진 두 점을 찾았다. 추정값은 맨해튼 거리에 배수를 곱한 것이다.

| 배수 | 찾은 거리 | 확정한 정점 수 |
|---|---|---|
| 0 (Dijkstra) | 1567 | 454,075 |
| 1 | 1567 | 221,150 |
| 2 | 1567 | 102,087 |
| 3 | 1567 | 41,611 |
| 10 | **2206** | 401 |

배수 1은 최소 가중치와 같아 실제 거리를 절대 넘지 않는다. 이 조건을 허용성이라 하고, 지켜지면 최적이 보장된다. 배수 10은 401개만 보고 41% 나쁜 경로를 돌려줬다. 배수 2와 3은 보장이 없는데도 이번에는 최적이었다. 테스트 몇 건이 맞았다고 배수를 올리면 다른 입력에서 조용히 나빠진다.

추정이 정밀할수록 이득이 커진다. 가중치를 5~10으로 좁히고 배수 5를 쓰자 최적을 유지하면서 확정한 정점이 39만 6천에서 4만 5천으로 줄었다. 도로망에서는 직선거리를 최고 제한 속도로 나눈 값이 허용 가능한 추정이다. 평균 속도로 나누면 고속도로 경로에서 실제보다 커져 최적성이 깨진다. 근사로 충분하다면 의도적으로 배수를 올리되 API 이름이나 문서에 최적이 아님을 남긴다.

## 9. 모든 쌍: Floyd-Warshall 의 반복 순서

```java
for (int k = 0; k < n; k++) {
	for (int i = 0; i < n; i++) {
		for (int j = 0; j < n; j++) {
			dist[i][j] = Math.min(dist[i][j], dist[i][k] + dist[k][j]);
		}
	}
}
```

경유지 `k` 가 가장 바깥이어야 한다. `i, j, k` 순서로 바꾸고 정점 7개짜리 무작위 그래프 1,000개를 돌렸더니 518개에서 답이 달랐다. 작은 예제는 절반 가까이 맞으므로 눈으로 확인하면 놓친다. "앞의 `k` 개 정점만 경유할 때의 최단 거리"를 단계별로 채우는 점화식이라 순서를 바꿀 수 없다.

정점 1,000개에 2.3초가 걸렸다. 세제곱이므로 5,000개면 약 125배인 5분 안팎으로 추정된다. 희소 그래프라면 정점마다 Dijkstra 를 돌리는 편이 빠르고 병렬화도 쉽다.

## 10. SQL 재귀로 풀 때

작은 조직도나 노선표라면 DB 안에서 끝내고 싶어진다.

```sql
WITH RECURSIVE p(node, cost, path) AS (
	SELECT 1, 0, ARRAY[1]
	UNION ALL
	SELECT e.b, p.cost + e.w, p.path || e.b
	FROM p
	JOIN edge e ON e.a = p.node
	WHERE e.b <> ALL (p.path)
)
SELECT DISTINCT ON (node) node, cost, path
FROM p
ORDER BY node, cost;
```

정점 4개, 간선 6개에서는 정답이 나왔다. 하지만 이것은 최단 경로 알고리즘이 아니라 단순 경로 전부를 나열한 뒤 고르는 것이다. 재귀 항에서는 정점별 최솟값을 유지할 수 없어 가지를 치지 못한다. 정점 9개를 모두 연결하자 중간 행이 109,601개가 됐고 226ms 가 걸렸다. 정점이 하나 늘 때마다 약 9배, 10배로 커진다. 깊이 제한을 걸 수 있는 계층 조회에만 쓰고, 일반 그래프는 간선을 읽어 애플리케이션에서 계산하거나 pgRouting 같은 확장을 쓴다.

| 조건 | 선택 |
|---|---|
| 가중치 없음 | BFS |
| 가중치 0과 1 | 0-1 BFS |
| 음수 없음, 한 출발점 | Dijkstra + 이진 힙 |
| 음수 없음, 한 쌍, 좌표 있음 | A* |
| 음수 있음, 사이클 탐지 | Bellman-Ford |
| 간선 수 제한 | Bellman-Ford K바퀴, 이전 배열 복사 |
| 사이클 없는 방향 그래프 | 위상 순서대로 한 번 완화, 음수도 가능 |
| 정점 수백 개, 모든 쌍 | Floyd-Warshall |

구현을 검증할 때는 느리지만 단순한 Bellman-Ford 를 기준으로 두고 작은 무작위 그래프 수천 개를 비교한다. 이 문서의 구현도 그 방식으로 확인했다. 손으로 만든 예제 몇 개로는 반복 순서 오류도, 제자리 갱신 오류도 드러나지 않는다.

## 참고

- Cormen 외, Introduction to Algorithms 4판, 22장 Single-Source Shortest Paths, 23장 All-Pairs Shortest Paths
- Dijkstra, A Note on Two Problems in Connexion with Graphs, 1959: https://doi.org/10.1007/BF01386390
- Hart, Nilsson, Raphael, A Formal Basis for the Heuristic Determination of Minimum Cost Paths, 1968: https://doi.org/10.1109/TSSC.1968.300136
- Java SE 21 API, PriorityQueue: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/PriorityQueue.html
- PostgreSQL 16, WITH Queries: https://www.postgresql.org/docs/16/queries-with.html
- pgRouting Documentation: https://docs.pgrouting.org/
