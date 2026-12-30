Notion 원본: https://www.notion.so/4465a06fd6d3815084f2f275fde52d44

# Java 컬렉션 순회 중 수정과 불변 컬렉션: ConcurrentModificationException 판정 규칙, 예외 없이 틀리는 경로, removeIf 비용, List.of·unmodifiableList·toList 차이, subList 뷰

> 2026-12-30 신규 주제 · 확장 대상: JAVA(컬렉션 프레임워크)

## 학습 목표

- `modCount` 와 `cursor` 로 어떤 순회 중 삭제가 예외를 내는지 예측한다.
- 예외 없이 원소를 건너뛰는 코드를 찾아 고친다.
- 조건 삭제를 `Iterator.remove`, 역순 루프, `removeIf` 로 작성하고 비용을 비교한다.
- 수정 불가 컬렉션을 뷰와 복사본으로 나누고 null 허용 여부까지 구분한다.

## 1. 확인 환경

OpenJDK 21.0.13 에서 실행했다. 시간은 예열 뒤 중앙값이며 JMH 측정이 아니므로 배율만 참고한다. 예외가 난 위치는 스택 트레이스의 첫 줄로 확인했다.

## 2. 같은 코드인데 4만 예외가 나지 않는다

`[1, 2, 3, 4, 5]` 를 향상된 for 문으로 돌면서 값 하나를 지웠다.

```java
for (Integer value : list) {
	if (value == target) {
		list.remove(value);
	}
}
```

| 지운 값 | 결과 |
|---|---|
| 1, 2, 3 | `ConcurrentModificationException` |
| 4 | 정상 종료, `[1, 2, 3, 5]` |
| 5 | `ConcurrentModificationException` |

끝에서 두 번째만 통과하고, 마지막은 다시 실패한다. `ArrayList.Itr` 의 두 메서드를 보면 이유가 나온다.

```java
public boolean hasNext() {
	return cursor != size;
}

public E next() {
	checkForComodification();   // modCount != expectedModCount 이면 예외
	// ...
}
```

4를 지우는 시점의 `cursor` 는 4다. 삭제로 `size` 가 4가 되면 `hasNext()` 가 `false` 를 돌려주고 루프가 끝난다. 검사는 `next()` 안에 있으므로 실행되지 않는다. 5를 지울 때는 `cursor` 가 5, `size` 가 4다. 비교가 `<` 가 아니라 `!=` 라서 `hasNext()` 는 `true` 이고 `next()` 에서 예외가 난다.

통과했다고 옳은 것도 아니다. 4를 지운 경우 방문한 값은 `[1, 2, 3, 4]` 뿐이다. 5는 검사받지 못했다. 5도 조건에 맞았다면 지워지지 않은 채 정상 종료했을 것이다. 두 건짜리 테스트 데이터에서 첫 원소를 지우면 바로 이 조건이 되어, 테스트는 통과하고 운영에서 예외가 난다.

## 3. 무엇이 구조 변경인가

`modCount` 는 원소 수를 바꾸는 연산에서 증가한다. 경계에 있는 연산을 확인했다.

| 순회 중 연산 | 결과 |
|---|---|
| `ArrayList.set` | 정상 |
| `ArrayList.sort` | 예외. 크기는 같지만 `modCount` 를 올린다 |
| `HashMap.put` 기존 키 | 정상 |
| `HashMap.put` 새 키 | 예외 |
| `Map.Entry.setValue` | 정상 |
| 접근 순서 `LinkedHashMap.get` | 예외. 읽기가 연결 순서를 바꾼다 |
| `computeIfAbsent` 람다 안에서 같은 맵 `put` | 예외 |

여섯 번째가 의외다. `new LinkedHashMap<>(16, 0.75f, true)` 로 만든 LRU 캐시를 `keySet()` 으로 돌면서 `get` 을 부르면 읽기만 했는데 예외가 난다. 통계를 찍으려던 코드가 여기에 걸린다. `entrySet()` 으로 돌면 `get` 이 필요 없다.

일곱 번째는 재귀 메모이제이션에서 나온다. `computeIfAbsent` 의 매핑 함수가 같은 맵을 다시 채우면 구조가 바뀐다. JDK 9 부터 `HashMap` 은 이것을 감지해 예외를 던진다. 값을 먼저 계산하고 `put` 하거나 하위 문제부터 채운다.

`forEach` 는 검사 시점이 다르다. 세 원소 리스트의 `list.forEach` 안에서 `add` 를 부르면 첫 번째 호출 직후 멈추고 크기는 4였다. `list.stream().forEach` 는 세 번을 다 실행한 뒤에 예외를 던졌고 크기는 6이었다. 스트림은 끝에서 한 번만 검사한다. 예외를 보고 "아무것도 반영되지 않았다"고 가정하면 안 된다.

## 4. 예외 없이 틀리는 인덱스 루프

```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 2, 3));
for (int i = 0; i < list.size(); i++) {
	if (list.get(i) == 2) {
		list.remove(i);
	}
}
// [1, 2, 3]
```

인덱스 루프에는 이터레이터가 없으니 예외도 없다. `i` 를 지우면 뒤 원소가 한 칸 당겨지는데 `i` 는 증가하므로 연속된 두 번째 2를 건너뛴다. 조건에 맞는 값이 붙어 있을 때만 틀려서 발견이 늦다. 뒤에서부터 돌면 당겨지는 쪽이 이미 본 원소라 `[1, 3]` 이 된다.

`Iterator.remove` 도 올바르다. 이 메서드는 지운 뒤 `cursor` 를 되돌리고 `expectedModCount` 를 맞춘다. `next()` 없이 두 번 연달아 부르면 `IllegalStateException` 이다. 의도를 가장 짧게 드러내는 것은 `removeIf` 다.

```java
list.removeIf(value -> value == 2);
```

## 5. 비용: 하나씩 지우면 제곱이다

절반을 지우는 작업을 크기별로 측정했다.

| 방법 | 1만 건 | 10만 건 | 20만 건 |
|---|---|---|---|
| `Iterator.remove` (`ArrayList`) | 2.3 ms | 221 ms | 901 ms |
| 역순 인덱스 삭제 | 1.5 ms | 107 ms | 457 ms |
| `removeIf` | 0.19 ms | 0.36 ms | 1.3 ms |
| `stream().filter().toList()` | 0.10 ms | 0.41 ms | 0.84 ms |
| `Iterator.remove` (`LinkedList`) | 0.17 ms | 0.51 ms | 1.0 ms |

`ArrayList` 에서 한 건을 지우면 뒤쪽 전체를 `System.arraycopy` 로 당긴다. 크기가 두 배가 되면 시간은 네 배가 된다. `removeIf` 는 다르게 동작한다. 먼저 모든 원소에 조건을 적용해 지울 위치를 비트로 기록하고, 그다음 한 번의 이동으로 남길 원소를 앞으로 모은다. 10만 건에서 약 600배 차이다.

두 단계라는 점은 안전성에도 도움이 된다. 조건식이 중간에 예외를 던지면 리스트는 아직 바뀌지 않은 상태다.

표만 보면 `LinkedList` 가 좋아 보이지만 이 작업에서만 그렇다. 인덱스 접근이 `O(n)` 이고 노드마다 객체가 생긴다. 조건 삭제가 이유라면 `ArrayList` 와 `removeIf` 로 충분하다.

원본을 유지해야 하면 스트림으로 새 리스트를 만든다. 호출자가 넘겨준 리스트를 메서드 안에서 `removeIf` 로 줄이는 것은 호출자의 데이터를 바꾸는 부작용이라 피한다.

## 6. fail-fast 는 스레드 안전 장치가 아니다

1,000건 리스트를 한 스레드가 순회하는 동안 다른 스레드가 한 건을 지우는 실험을 200회 했다. 107회는 예외가 났고 93회는 조용히 끝났다. 삭제가 순회 전후로 비켜 간 경우도 섞여 있지만, 예외를 감지 수단으로 삼을 수 없다는 점은 분명하다. `modCount` 는 `volatile` 이 아니고 API 문서도 최선의 노력으로만 던진다고 적는다.

두 스레드가 하나의 `ArrayList` 에 1만 건씩 `add` 하는 실험은 200회 중 14회가 원소를 잃었고 2회가 예외였다. 184회는 멀쩡했다. 재현율이 낮아 테스트로 걸러지지 않는 종류의 결함이다.

`Collections.synchronizedList` 로 감싸도 순회는 보호되지 않는다. 메서드 하나하나만 잠그므로 `for` 문 전체는 직접 `synchronized (list)` 로 묶어야 한다. 묶지 않은 순회에서 예외를 확인했다.

동시 컬렉션은 약속이 다르다. `ConcurrentHashMap` 의 이터레이터는 순회 중 삭제를 허용하고 예외를 던지지 않지만, 순회 도중의 변경이 보일 수도 안 보일 수도 있다. `CopyOnWriteArrayList` 는 이터레이터를 만든 순간의 배열을 본다. 세 건을 돌면서 매번 `add` 해도 정확히 세 번 돌고 결과는 6건이었다. 그 이터레이터의 `remove` 는 `UnsupportedOperationException` 이다.

쓰기 비용은 크다. `CopyOnWriteArrayList` 에 5만 건을 하나씩 넣는 데 726 ms 가 걸렸고 `ArrayList` 는 0.25 ms 였다. 추가할 때마다 배열 전체를 복사하기 때문이다. 리스너 목록처럼 거의 바뀌지 않고 자주 도는 곳에만 쓴다.

## 7. 수정 불가의 두 종류: 뷰와 복사본

```java
List<Integer> source = new ArrayList<>(List.of(1, 2));
List<Integer> view = Collections.unmodifiableList(source);
List<Integer> copy = List.copyOf(source);
source.add(3);
// view = [1, 2, 3], copy = [1, 2]
```

`unmodifiableList` 는 쓰기 메서드를 막은 창이다. 원본을 가진 쪽이 바꾸면 그대로 비친다. 게터에서 내부 리스트를 이렇게 돌려주면 호출자는 못 바꾸지만, 호출자가 들고 있는 결과가 나중에 달라질 수 있다. 다른 스레드가 순회 중이면 예외도 전파된다.

생성자에서 받은 리스트에는 반대 방향의 문제가 있다. `this.items = Collections.unmodifiableList(items)` 는 넘긴 쪽이 원본을 바꾸면 객체 상태가 바뀐다. 방어적 복사가 목적이면 `List.copyOf(items)` 다. 이미 `List.of` 로 만든 리스트면 `copyOf` 는 복사하지 않고 같은 참조를 돌려주므로 비용 걱정이 적다.

둘 다 얕다. `List.of(inner)` 로 감싼 안쪽 `ArrayList` 에 원소를 추가하면 바깥에서도 보인다. 원소까지 불변이어야 하면 원소를 record 나 불변 타입으로 만든다.

## 8. 비슷해 보이는 네 가지

| 항목 | `List.of` / `copyOf` | `unmodifiableList` | `Stream.toList()` | `Arrays.asList` |
|---|---|---|---|---|
| `add` | 예외 | 예외 | 예외 | 예외 |
| `set` | 예외 | 예외 | 예외 | 허용, 원본 배열도 바뀜 |
| null 원소 | NPE | 원본대로 | 허용 | 허용 |
| `contains(null)` | NPE | `false` | `false` | `false` |
| 원본과의 관계 | 독립 | 뷰 | 독립 | 배열의 뷰 |

null 규칙이 가장 자주 문제를 만든다. `List.of(1).contains(null)` 은 `false` 가 아니라 `NullPointerException` 이다. 허용 코드 목록을 `List.of("A", "B")` 로 바꾸는 리팩터링이 요청값이 null 일 때 예외를 새로 만든다. `Map.of(...).get(null)` 과 `getOrDefault(null, x)` 도 마찬가지다.

`Stream.toList()` 와 `Collectors.toUnmodifiableList()` 도 다르다. 전자는 `[1, null]` 을 그대로 담고 후자는 NPE 를 던진다. `collect(Collectors.toList())` 를 `toList()` 로 일괄 치환할 때는 다른 문제가 생긴다. 현재 구현에서 전자는 `ArrayList` 라 이후의 `add` 나 `sort` 가 동작했지만 후자는 예외다. 결과를 수정하는 코드가 있으면 `Collectors.toCollection(ArrayList::new)` 로 의도를 적는다.

예외가 나는 조건에도 차이가 있다. `List.of(1).removeIf(x -> false)` 는 지울 것이 없어도 예외다. 반면 `Arrays.asList(1, 2).remove((Object) 7)` 은 찾지 못해서 `false` 를 돌려준다. 후자는 값이 존재하는 날에만 터진다.

`Arrays.asList(new int[]{1, 2, 3})` 의 크기는 3이 아니라 1이다. `T` 에 기본형이 들어갈 수 없어 배열 자체가 원소 하나가 된다. `IntStream.of(arr).boxed().toList()` 를 쓴다.

중복은 컴파일이 아니라 실행 중에 걸린다. `Set.of(1, 1)` 과 `Map.of("a", 1, "a", 2)` 는 `IllegalArgumentException` 이다. 상수로 쓰면 클래스 초기화 실패로 이어진다.

`Set.of` 와 `Map.of` 의 순회 순서는 실행마다 바뀐다. 같은 코드를 세 번 돌리자 `[a, b, c, d, e]`, `[d, c, b, a, e]`, `[e, d, c, b, a]` 가 나왔다. JVM 시작 때 정한 값으로 순서를 섞어 순서 의존 코드를 일찍 드러내려는 설계다. 메시지나 SQL 을 조립하는 데 쓰면 결과가 매번 달라지므로 순서가 필요하면 `LinkedHashMap` 이나 `List` 를 쓴다.

## 9. subList 는 복사본이 아니다

```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 3, 4, 5));
list.subList(1, 3).clear();   // list = [1, 4, 5]
```

`subList` 는 원본 구간에 대한 뷰다. 구간 삭제에는 유용하다. `set` 도 원본에 반영된다. 대신 뷰를 만든 뒤 원본에 `add` 하면 뷰는 못 쓰게 된다. 이후 `size()` 만 불러도 `ConcurrentModificationException` 이 난다. 순회가 없는데 이 예외가 보이면 `subList` 를 의심한다.

뷰는 원본 배열 전체를 붙잡는다. 100만 건에서 앞 10건을 `subList(0, 10)` 으로 잘라 캐시에 넣으면 100만 건이 회수되지 않는다. 보관할 값이면 `List.copyOf(list.subList(0, 10))` 으로 끊는다.

JDK 21 의 `reversed()` 도 뷰다. `[1, 2, 3]` 의 역순 뷰에 0을 `add` 하면 원본의 맨 앞에 들어가 `[0, 1, 2, 3]` 이 된다.

## 10. 고르는 기준

| 하려는 일 | 선택 |
|---|---|
| 조건 삭제 | `removeIf` |
| 삭제하면서 다른 처리 | `Iterator.remove`, 건수가 많으면 두 단계로 분리 |
| 맵 값 일괄 변경 | `replaceAll` 또는 `Entry.setValue` |
| 생성자에서 받은 목록 보관 | `List.copyOf` |
| 내부 목록을 읽기 전용으로 공개 | 최신 상태가 필요하면 뷰, 스냅샷이면 `copyOf` |
| null 이 올 수 있는 스트림 결과 | `Stream.toList()` |
| 순회가 많고 변경이 드문 공유 목록 | `CopyOnWriteArrayList` |

`ConcurrentModificationException` 은 이름 때문에 멀티스레드 문제로 오해받지만 대부분은 한 스레드의 순회 중 수정이다. 스택 트레이스의 첫 줄이 `ArrayList$Itr` 이면 순회, `ArrayList$SubList` 면 무효가 된 뷰, `HashMap.computeIfAbsent` 면 매핑 함수의 재진입이다.

## 참고

- Java SE 21 API, ArrayList: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html
- Java SE 21 API, ConcurrentModificationException: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ConcurrentModificationException.html
- Java SE 21 API, List (Unmodifiable Lists): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html
- Java SE 21 API, CopyOnWriteArrayList: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html
- Java SE 21 API, Stream.toList: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html
- JEP 269, Convenience Factory Methods for Collections: https://openjdk.org/jeps/269
- JEP 431, Sequenced Collections: https://openjdk.org/jeps/431
