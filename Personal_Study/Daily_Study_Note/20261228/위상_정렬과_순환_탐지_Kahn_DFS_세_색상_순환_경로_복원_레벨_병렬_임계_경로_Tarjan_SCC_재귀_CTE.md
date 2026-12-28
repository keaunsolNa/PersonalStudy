Notion 원본: https://www.notion.so/4445a06fd6d3818f955cfa836ee2473a

# 위상 정렬과 순환 탐지: Kahn 진입 차수와 DFS 세 색상, 순환 경로 복원, 레벨 병렬 실행, 임계 경로, Tarjan SCC, 재귀 깊이 한계와 SQL 재귀 CTE 구현

> 2026-12-28 신규 주제 · 확장 대상: 자료구조&알고리즘(그래프·DFS·BFS)

## 학습 목표

- Kahn 알고리즘과 DFS 세 색상 방식을 구현하고 순환 판정이 일치하는지 무작위 시험으로 검증한다.
- 순환이 있다는 사실이 아니라 순환을 이루는 경로를 복원해 오류 메시지에 싣는다.
- 레벨 분할과 임계 경로로 병렬 실행의 최소 시간을 계산한다.
- 재귀 DFS 가 무너지는 깊이를 측정하고 명시적 스택으로 바꾼다.

## 1. 의존 관계를 순서로 바꾸는 문제

위상 정렬은 방향 그래프의 정점을 모든 간선이 앞에서 뒤로 향하도록 늘어놓는 일이다. 빌드 도구의 모듈 순서, 스프링 빈 생성 순서, 배치 작업의 선후 관계, 외래 키가 있는 테이블의 적재 순서가 모두 같은 문제다. 순환이 없는 그래프에서만 답이 있고, 답은 보통 여러 개다.

구현에서 가장 먼저 정할 것은 간선 방향이다. "A 가 B 에 의존한다"를 `A -> B` 로 저장하면 정렬 결과가 실행 순서의 반대로 나온다. 이 문서의 Java 코드는 간선 `u -> v` 를 "`u` 가 끝나야 `v` 를 시작한다"로 통일했다. 결과는 OpenJDK 21 에서 실행해 얻었다.

## 2. Kahn 알고리즘은 진입 차수를 줄여 간다

아직 처리되지 않은 선행 작업의 수를 정점마다 세어 두고, 0 이 된 정점을 큐에서 꺼낸다. 꺼낼 때 후속 정점의 수를 하나씩 줄인다.

```java
static List<Integer> kahn(List<List<Integer>> graph) {
	int size = graph.size();
	int[] inDegree = new int[size];
	for (List<Integer> outs : graph) {
		for (int next : outs) {
			inDegree[next]++;
		}
	}
	ArrayDeque<Integer> ready = new ArrayDeque<>();
	for (int i = 0; i < size; i++) {
		if (inDegree[i] == 0) {
			ready.add(i);
		}
	}
	List<Integer> order = new ArrayList<>(size);
	while (!ready.isEmpty()) {
		int current = ready.poll();
		order.add(current);
		for (int next : graph.get(current)) {
			if (--inDegree[next] == 0) {
				ready.add(next);
			}
		}
	}
	return order;   // size 보다 짧으면 순환이 있다
}
```

간선 `5->2, 5->0, 4->0, 4->1, 2->3, 3->1` 에 적용하면 `[4, 5, 2, 0, 3, 1]` 이 나온다. 정점과 간선을 한 번씩만 보므로 시간은 `O(V + E)` 다.

순환이 있으면 순환 안의 정점은 진입 차수가 0 이 되지 않아 큐에 들어가지 못한다. 그래서 결과 길이가 정점 수보다 짧다. 이 비교를 빠뜨리면 일부 작업이 조용히 사라진 순서를 정상 결과로 쓰게 된다.

남은 정점을 순환이라고 보고하면 부정확하다. `0->1->2->3->1, 3->4, 0->5` 에서 Kahn 의 결과는 `[0, 5]` 이고 남는 것은 1, 2, 3, 4 다. 그런데 4 는 순환에 속하지 않고 순환 뒤에 있을 뿐이다. 정확한 원인을 알려 주려면 다음 절의 방법이 필요하다.

같은 간선이 두 번 들어와도 결과는 맞다. 진입 차수도 두 번 늘고 줄일 때도 두 번 줄기 때문이다. 다만 진입 차수는 `Set` 으로 중복을 제거해 세고 순회는 `List` 로 하는 식으로 자료구조를 섞으면 차수가 음수가 되면서 순서가 틀어진다.

## 3. DFS 세 색상으로 순환 경로를 찾는다

DFS 는 정점을 미방문(흰색), 탐색 중(회색), 완료(검은색)로 구분한다. 탐색 중인 정점으로 돌아가는 간선을 만나면 순환이다. 방문 여부만 `boolean` 으로 기록하면 서로 다른 경로가 같은 정점에서 만나는 다이아몬드 모양을 순환으로 오인한다.

회색을 만난 순간 부모를 거슬러 올라가면 경로가 나온다.

```java
static List<Integer> findCycle(List<List<Integer>> graph) {
	int size = graph.size();
	byte[] color = new byte[size];     // 0 미방문, 1 탐색 중, 2 완료
	int[] parent = new int[size];
	int[] edgeIndex = new int[size];
	for (int start = 0; start < size; start++) {
		if (color[start] != 0) {
			continue;
		}
		ArrayDeque<Integer> stack = new ArrayDeque<>();
		stack.push(start);
		color[start] = 1;
		parent[start] = -1;
		while (!stack.isEmpty()) {
			int current = stack.peek();
			if (edgeIndex[current] == graph.get(current).size()) {
				color[current] = 2;
				stack.pop();
				continue;
			}
			int next = graph.get(current).get(edgeIndex[current]++);
			if (color[next] == 0) {
				color[next] = 1;
				parent[next] = current;
				stack.push(next);
			} else if (color[next] == 1) {
				LinkedList<Integer> cycle = new LinkedList<>();
				cycle.addFirst(next);
				for (int node = current; node != next; node = parent[node]) {
					cycle.addFirst(node);
				}
				cycle.addFirst(next);
				return cycle;
			}
		}
	}
	return List.of();
}
```

앞의 그래프에서 `[1, 2, 3, 1]` 을 돌려준다. 순환과 무관한 4 는 포함되지 않는다. 오류 메시지에는 이 경로를 `급여마감 -> 근태확정 -> 급여마감` 처럼 이름으로 바꿔 실어야 사용자가 어느 연결을 끊을지 판단할 수 있다. 스프링이 순환 참조 오류에서 빈 이름을 화살표로 그려 주는 것도 같은 정보다.

정점 8개 이하, 자기 간선과 중복 간선을 포함한 무작위 그래프 20,000개로 Kahn, DFS, 뒤에 나올 SCC 의 순환 판정을 비교했다. 순환 그래프 14,912개를 포함해 불일치는 0건이었고, 복원한 경로의 모든 간선이 실제 그래프에 있었다.

## 4. 재귀 DFS 는 깊이에서 무너진다

위 코드는 재귀 대신 명시적 스택과 `edgeIndex` 배열을 썼다. 재귀 버전은 짧지만 그래프가 길게 이어지면 호출 스택을 다 쓴다. 한 줄로 이어진 그래프에서 기본 스택 크기로 시험했다.

| 연결 길이 | 재귀 DFS | 명시적 스택 |
|---|---|---|
| 5,000 | 정상 | 정상 |
| 10,000 | `StackOverflowError` | 정상 |
| 100,000 | `StackOverflowError` | 정상 |

한계는 스택 크기, 프레임 크기, JIT 컴파일 여부에 따라 달라지므로 "1만이면 터진다"는 상수로 외울 값은 아니다. 사용자가 입력하는 결재선이나 조직도처럼 깊이를 통제할 수 없는 데이터라면 처음부터 반복문으로 작성한다.

명시적 스택으로 옮길 때 흔한 실수는 정점을 꺼내면서 후속 정점을 모두 넣는 방식이다. 이렇게 하면 "탐색 중"과 "대기 중"이 구분되지 않아 세 색상 판정이 깨진다. 정점마다 어느 간선까지 봤는지를 기억하는 `edgeIndex` 가 재귀의 지역 변수를 대신한다.

속도는 두 방식이 비슷하다. 정점 100만, 간선 약 500만인 무작위 비순환 그래프에서 Kahn 790ms, DFS 976ms 였다. 정점 10만에서는 73ms 와 22ms 로 순서가 뒤집혔다. 단일 측정이라 우열보다는 둘 다 1초 안팎이라는 자릿수만 의미가 있다. 선택 기준은 속도가 아니라 필요한 출력이다. 실행 순서와 병렬도가 필요하면 Kahn, 순환 경로가 필요하면 DFS 를 쓴다.

## 5. 결과를 결정적으로 만들기

위상 순서는 여러 개라서 컬렉션 순회 순서가 바뀌면 결과도 바뀐다. `hashCode()` 를 재정의하지 않은 객체를 키로 쓴 `HashMap` 이나 `Map.of` 로 그래프를 만들면 실행할 때마다 순서가 달라질 수 있고, 배포본 비교나 테스트가 불안정해진다.

큐를 `PriorityQueue` 로 바꾸면 준비된 정점 중 가장 작은 것을 먼저 꺼내 사전순으로 가장 앞선 위상 순서를 얻는다. 비용은 `O((V + E) log V)` 로 늘어난다. 입력 순서를 유지하면 충분할 때는 `LinkedHashMap` 과 일반 큐가 더 싸다.

우선순위는 이름 말고도 쓸 수 있다. 준비된 작업 중 오래 걸리는 것을 먼저 꺼내면 다음 절의 병렬 실행에서 전체 시간이 줄어드는 경우가 많다.

## 6. 레벨 분할과 임계 경로

준비된 정점을 한 번에 모두 꺼내면 동시에 실행할 수 있는 묶음이 된다. 2절의 그래프는 `[4, 5]`, `[2, 0]`, `[3]`, `[1]` 네 레벨로 나뉜다.

레벨 단위로 기다리는 방식은 구현이 쉽지만 낭비가 있다. 한 레벨에서 가장 느린 작업이 끝날 때까지 다음 레벨 전체가 멈춘다. 선행 작업이 끝나는 즉시 후속을 시작하면 가능한 최소 시간에 가까워진다. 그 하한이 임계 경로의 길이다.

```java
int[] start = new int[size];
int[] finish = new int[size];
for (int current : kahn(graph)) {
	finish[current] = start[current] + duration[current];
	for (int next : graph.get(current)) {
		start[next] = Math.max(start[next], finish[current]);
	}
}
```

소요 시간을 정점 0부터 `3, 2, 4, 1, 2, 5` 로 두면 종료 시각은 `8, 12, 9, 10, 2, 5` 다. 순차 실행은 17, 작업자가 충분할 때의 최소 시간은 12 다. 경로 `5 -> 2 -> 3 -> 1` 이 임계 경로이고 이 위의 작업을 줄여야 전체가 줄어든다. 정점 0 을 아무리 빠르게 만들어도 12 는 변하지 않는다. CI 파이프라인 최적화에서 가장 긴 단계가 아니라 임계 경로 위의 단계를 봐야 하는 이유다.

즉시 시작 방식을 자바로 옮기면 정점마다 남은 선행 수를 `AtomicInteger` 로 두고, 작업이 끝난 스레드가 `decrementAndGet() == 0` 인 후속을 실행기에 제출한다. 감소한 뒤 값을 따로 읽어 비교하면 두 선행 작업이 동시에 끝났을 때 둘 다 0 을 보고 후속을 두 번 제출할 수 있다. 실패한 작업의 후속을 어떻게 할지도 미리 정해야 한다. 아무 처리도 하지 않으면 후속의 남은 수가 0 이 되지 않아 전체 완료를 기다리는 코드가 영원히 멈춘다.

## 7. 표준 라이브러리의 구현

Python 의 `graphlib.TopologicalSorter` 는 병렬 실행을 염두에 둔 API 를 제공한다. 입력 방향이 Java 코드와 반대라는 점에 주의한다. 딕셔너리의 값은 선행 작업 집합이다.

```python
from graphlib import TopologicalSorter, CycleError

ts = TopologicalSorter({"pay": {"emp", "att"}, "att": {"emp", "cal"}, "emp": {"org"}})
ts.prepare()
while ts.is_active():
    ready = ts.get_ready()
    print(sorted(ready))
    ts.done(*ready)
# ['cal', 'org'] ['emp'] ['att'] ['pay']

try:
    list(TopologicalSorter({"a": {"b"}, "b": {"c"}, "c": {"a"}}).static_order())
except CycleError as e:
    print(e.args)   # ('nodes are in a cycle', ['a', 'c', 'b', 'a'])
```

`get_ready()` 와 `done()` 을 나눈 덕분에 작업이 끝날 때마다 `done` 을 부르면 6절의 즉시 시작 방식이 된다. 예외에는 순환 경로가 담겨 온다. 자바 표준 라이브러리에는 대응하는 클래스가 없다.

## 8. 강한 연결 요소로 순환을 모두 묶기

DFS 는 순환 하나를 찾고 멈춘다. 모듈 의존성을 정리할 때는 얽힌 덩어리를 전부 알아야 한다. 서로 도달할 수 있는 정점의 최대 묶음이 강한 연결 요소(SCC)이고, 크기가 2 이상이면 순환 덩어리다.

Tarjan 알고리즘은 DFS 한 번으로 구한다. 정점마다 방문 번호와, 자신의 하위 탐색에서 닿을 수 있는 스택 위 정점의 가장 작은 번호 `low` 를 기록한다. `low` 가 자기 번호와 같으면 스택에서 자신까지 꺼낸 것이 하나의 SCC 다. 순환이 있는 그래프에 적용하면 `[4], [3, 2, 1], [5], [0]` 이 나온다.

두 가지 성질을 활용할 수 있다. 첫째, SCC 를 한 정점으로 합치면 순환 없는 그래프가 되므로 "덩어리 단위로는" 항상 순서를 정할 수 있다. 상호 참조하는 테이블은 한 덩어리로 묶어 지연 제약으로 적재하고 나머지는 순서대로 적재하는 식이다. 둘째, Tarjan 은 SCC 를 위상 순서의 역순으로 내놓는다. 위 출력에서 4 가 먼저, 0 이 마지막인 이유다.

크기가 1인 SCC 라도 자기 자신을 가리키는 간선이 있으면 순환이다. 이 예외를 빠뜨리면 자기 참조를 놓친다.

## 9. SQL 로 레벨 구하기

의존 관계가 테이블에 있으면 재귀 CTE 로 레벨을 구할 수 있다. PostgreSQL 16 에서 실행한 예다.

```sql
with recursive n as (
  select task t from dep union select need from dep
), r as (
  select t, 0 lv from n where t not in (select task from dep)
  union all
  select d.task, r.lv + 1 from r join dep d on d.need = r.t
)
select t, max(lv) lv from r group by t order by 2, 1;
-- cal 0, org 0, emp 1, att 2, pay 3
```

레벨은 가장 긴 경로로 정해지므로 `max` 가 필요하다. 이 질의는 경로마다 행을 만들기 때문에 다이아몬드가 겹치면 행 수가 지수적으로 늘어난다. 수십 개 작업의 배치 정의에는 충분하지만 큰 그래프는 간선을 읽어 애플리케이션에서 Kahn 으로 처리하는 편이 낫다.

순환이 있으면 위 질의는 끝나지 않는다. PostgreSQL 14 부터는 `CYCLE cur SET c USING path` 절로 막고 경로까지 얻는다. `org -> pay` 간선을 추가해 확인하면 `{(pay),(att),(emp),(org)}` 와 `{(pay),(emp),(org)}` 두 경로가 나온다. Oracle 은 `CONNECT BY NOCYCLE` 과 `CONNECT_BY_ISCYCLE` 로 비슷한 정보를 준다(미실행, 공식 문서 기준).

의존 관계를 저장하는 화면이라면 조회할 때보다 저장할 때 검사하는 것이 낫다. 간선 `u -> v` 를 추가하기 전에 `v` 에서 `u` 로 갈 수 있는지만 확인하면 된다. 두 사용자가 동시에 서로 반대 방향의 간선을 저장하면 각각은 통과하고 합치면 순환이 되므로, 같은 그래프의 저장은 잠금으로 직렬화해야 한다.

| 필요한 것 | 방법 |
|---|---|
| 실행 순서 | Kahn |
| 항상 같은 순서 | Kahn 과 우선순위 큐 |
| 동시에 실행할 묶음 | 레벨 분할 |
| 최소 소요 시간 | 임계 경로 |
| 순환 원인 표시 | DFS 세 색상과 부모 추적 |
| 순환 덩어리 전체 | Tarjan SCC |

## 참고

- A. B. Kahn, Topological sorting of large networks, Communications of the ACM 5(11), 1962: https://doi.org/10.1145/368996.369025
- R. Tarjan, Depth-First Search and Linear Graph Algorithms, SIAM Journal on Computing 1(2), 1972: https://doi.org/10.1137/0201010
- Cormen 외, Introduction to Algorithms 4th Edition, 20장 Elementary Graph Algorithms
- Python 3 Documentation, graphlib: https://docs.python.org/3/library/graphlib.html
- PostgreSQL 16, WITH Queries (Cycle Detection): https://www.postgresql.org/docs/16/queries-with.html
