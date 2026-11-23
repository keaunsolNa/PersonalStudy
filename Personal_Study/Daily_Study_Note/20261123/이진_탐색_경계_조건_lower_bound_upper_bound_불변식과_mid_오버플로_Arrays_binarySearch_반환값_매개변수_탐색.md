Notion 원본: https://www.notion.so/4215a06fd6d381bf94dbcc533e3fe544

# 이진 탐색의 경계 조건: lower_bound·upper_bound 반열린 구간 불변식, mid 오버플로와 무한 루프, Arrays.binarySearch 반환값 해석, 전제 조건 위반, 매개변수 탐색과 실수 탐색

> 2026-11-23 신규 주제 · 확장 대상: 자료구조&알고리즘(탐색), JAVA(Arrays·Collections·TreeMap)

## 학습 목표

- 반열린 구간 불변식으로 lower_bound·upper_bound 를 구현하고 무작위 테스트로 선형 탐색 결과와 대조한다
- `Arrays.binarySearch` 의 음수 반환값에서 삽입 위치를 복원하고 중복 키에서 반환 인덱스가 보장되지 않는 점을 확인한다
- `(lo + hi) / 2` 오버플로와 `lo = mid` 무한 루프를 재현하고 원인을 구간 축소 조건으로 설명한다
- 정렬 기준 불일치, 연결 리스트 입력, 실수 구간에서 이진 탐색이 틀리거나 느려지는 조건을 실행 결과로 구분한다

## 1. 아이디어는 단순하고 경계는 어렵다

정렬된 배열의 가운데 원소와 키를 비교해 절반을 버리는 과정을 반복한다는 설명은 한 문장이면 끝난다. 그런데 직접 구현하면 `lo <= hi` 와 `lo < hi`, `hi = mid` 와 `hi = mid - 1`, `mid` 의 내림과 올림 조합에서 한 칸 차이로 틀리거나 끝나지 않는 코드가 나온다. Jon Bentley 는 《Programming Pearls》에서 전문 프로그래머에게 이진 탐색을 작성하게 했을 때 대다수가 버그를 냈다고 적었다. 틀리지 않는 방법은 조합을 외우는 것이 아니라, 루프가 도는 동안 변하지 않는 조건(불변식)을 먼저 정하고 모든 줄을 그 조건에 맞추는 것이다. 이 문서의 코드와 수치는 Java 21.0.13 에서 단일 파일 실행(`java B.java`)으로 확인했다.

## 2. 반열린 구간으로 구현하는 lower_bound 와 upper_bound

"키가 있는가" 보다 "조건을 처음 만족하는 위치는 어디인가" 로 문제를 정의하면 중복·부재·삽입 위치가 한 번에 해결된다. lower_bound 는 `a[i] >= key` 인 첫 인덱스, upper_bound 는 `a[i] > key` 인 첫 인덱스다. 없으면 둘 다 `a.length` 를 반환한다.

```java
/** 첫 번째 a[i] >= key 인 i. 없으면 a.length. */
static int lowerBound(int[] a, int key) {
	int lo = 0, hi = a.length;
	while (lo < hi) {
		int mid = lo + ((hi - lo) >>> 1);
		if (a[mid] < key) {
			lo = mid + 1;
		} else {
			hi = mid;
		}
	}
	return lo;
}

/** 첫 번째 a[i] > key 인 i. 없으면 a.length. */
static int upperBound(int[] a, int key) {
	int lo = 0, hi = a.length;
	while (lo < hi) {
		int mid = lo + ((hi - lo) >>> 1);
		if (a[mid] <= key) {
			lo = mid + 1;
		} else {
			hi = mid;
		}
	}
	return lo;
}
```

불변식은 "답은 항상 `[lo, hi]` 안에 있고, `lo` 왼쪽은 모두 조건 거짓, `hi` 부터 오른쪽은 모두 조건 참" 이다. `hi` 의 초깃값이 `a.length - 1` 이 아니라 `a.length` 인 이유는 "조건을 만족하는 원소가 없음" 도 답의 후보이기 때문이다. `a[mid] < key` 면 `mid` 는 답이 될 수 없으므로 `lo = mid + 1`, 아니면 `mid` 가 답일 수 있으므로 `hi = mid` 로 남긴다. `lo < hi` 인 동안 `mid` 는 `lo` 이상 `hi` 미만이므로 `a[mid]` 접근은 범위를 벗어나지 않고, 두 분기 모두 구간 길이를 최소 1 줄이므로 반드시 끝난다. 두 함수의 차이는 비교 연산자 한 글자다.

무작위 테스트로 검증했다. 길이 0~39, 값 범위 -5~14 의 정렬 배열과 임의의 키로 10만 회 반복하면서, 선형 탐색으로 구한 기댓값과 두 함수의 결과가 같은지, 그리고 `Arrays.binarySearch` 의 반환값이 4절의 규약과 일치하는지를 각각 단정했다. 결과는 `pass=200000 fail=0` 이었다. 값 범위를 좁게 잡아 중복과 빈 배열, 범위 밖 키가 자주 나오게 한 것이 핵심이다.

두 경계가 있으면 파생 연산이 모두 나온다.

| 구하려는 것 | 식 |
| --- | --- |
| 키의 존재 여부 | `i = lowerBound(a, k)`, `i < n && a[i] == k` |
| 키의 개수 | `upperBound(a, k) - lowerBound(a, k)` |
| k 이하인 마지막 원소 | `upperBound(a, k) - 1` (음수면 없음) |
| k 미만인 원소 수 | `lowerBound(a, k)` |
| 범위 `[x, y]` 의 원소 수 | `upperBound(a, y) - lowerBound(a, x)` |

## 3. mid 계산의 오버플로

`int mid = (lo + hi) / 2` 는 `lo + hi` 가 `Integer.MAX_VALUE`(약 21.4억)를 넘으면 음수가 된다.

```java
int lo = 1_500_000_000, hi = 2_000_000_000;
(lo + hi) / 2;        // -397483648
lo + (hi - lo) / 2;   // 1750000000
(lo + hi) >>> 1;      // 1750000000
(lo + hi) >> 1;       // -397483648
```

음수 인덱스는 `ArrayIndexOutOfBoundsException` 으로 이어진다. JDK 의 `Arrays.binarySearch` 도 이 버그를 9년 가까이 갖고 있다가 수정됐고(JDK-5045582), Joshua Bloch 가 2006년 글에서 경위를 공개했다. 원소가 2^30 개 이상인 배열에서만 드러나므로 테스트로 발견하기 어렵다. 배열 인덱스가 아니라 값의 범위를 탐색하는 8절의 매개변수 탐색에서는 `lo`, `hi` 가 처음부터 큰 수라서 훨씬 쉽게 터진다. 해법은 `lo + (hi - lo) / 2` 다. `>>> 1`(부호 없는 시프트)도 두 값이 음수가 아닐 때는 맞지만, 부호 있는 시프트 `>> 1` 은 틀린다. 음수 범위를 탐색할 수 있다면 `lo + (hi - lo) / 2` 만 안전하다.

## 4. Arrays.binarySearch 의 반환값

표준 라이브러리 함수는 "찾았는가" 와 "어디에 넣어야 하는가" 를 정수 하나로 반환한다.

```java
int[] d = {1, 3, 3, 3, 3, 3, 3, 7, 9};
Arrays.binarySearch(d, 3);    // 4
Arrays.binarySearch(d, 4);    // -8  -> 삽입 위치 7
Arrays.binarySearch(d, 0);    // -1  -> 삽입 위치 0
Arrays.binarySearch(d, 100);  // -10 -> 삽입 위치 9
```

키가 없으면 `-(삽입 위치) - 1` 을 반환한다. 1 을 더 빼는 이유는 삽입 위치 0 과 "인덱스 0 에서 찾음" 을 구분하기 위해서다. 삽입 위치는 `-(r + 1)` 또는 비트 반전 `~r` 로 복원한다. `r < 0` 대신 `r == -1` 로 실패를 판정하는 코드는 삽입 위치가 0 일 때만 맞는 버그다.

키가 여러 개면 어느 인덱스가 반환될지 보장되지 않는다(Javadoc 명시). 위 예에서 3 은 인덱스 1~6 에 있고 반환값은 4 였다. 같은 입력에 `lowerBound` 는 1, `upperBound` 는 7, 개수는 6 이다. 첫 번째나 마지막 위치가 필요하면 반환된 인덱스에서 선형으로 이동하지 말고 2절의 함수를 쓴다. 중복이 많으면 선형 이동이 O(n) 이 된다.

## 5. 끝나지 않는 루프

닫힌 구간 `[lo, hi]` 로 "k 이하인 마지막 위치" 를 구하려고 `lo = mid` 를 쓰면 흔히 다음 코드가 된다.

```java
int lo = 0, hi = a.length - 1;
while (lo < hi) {
	int mid = (lo + hi) / 2;
	if (a[mid] <= key) {
		lo = mid;
	} else {
		hi = mid - 1;
	}
}
```

`{1, 2}` 에서 키 1 과 키 2 로 실행하자 둘 다 반복 횟수 보호 장치(1,000회)에 걸려 종료되지 않았다. 구간 길이가 2 일 때 `mid` 는 내림되어 `lo` 와 같고, `lo = mid` 는 구간을 줄이지 못한다. 규칙은 하나다. `lo = mid` 로 줄이는 구현은 `mid` 를 올림(`lo + (hi - lo + 1) / 2`)으로, `hi = mid` 로 줄이는 구현은 내림으로 계산해야 매 반복에서 구간이 줄어든다. 2절처럼 "첫 참 위치" 형태로 통일하고 "마지막 거짓 위치" 는 결과에서 1 을 빼는 방식이 실수를 줄인다. 구현을 검증할 때는 길이 0, 1, 2 인 배열을 반드시 포함한다.

## 6. 비교 횟수와 전제 조건

`lowerBound` 에 비교 횟수 카운터를 넣고 크기별로 10만 번씩 탐색했다.

| n | 최대 비교 횟수 | 평균 | log2(n) |
| --- | --- | --- | --- |
| 1,000 | 10 | 9.98 | 9.97 |
| 1,000,000 | 20 | 19.95 | 19.93 |
| 100,000,000 | 27 | 26.66 | 26.58 |

원소가 10만 배 늘어도 비교는 17회 늘 뿐이다. 다만 비교 횟수가 비용의 전부는 아니다. 큰 배열에서는 매 비교가 서로 멀리 떨어진 메모리를 읽어 캐시 미스가 나고, 분기 방향을 예측하기도 어렵다. 원소가 수십 개 이하면 선형 탐색이 더 빠를 수 있고, B-Tree 가 노드 하나에 키 수백 개를 담는 것도 디스크·캐시 접근 횟수를 줄이려는 같은 이유다.

이진 탐색은 "탐색에 쓰는 순서로 정렬되어 있다" 는 전제가 깨지면 예외 없이 틀린 답을 낸다.

```java
int[] un = {5, 1, 9, 3, 7};
Arrays.binarySearch(un, 1);  // -1 (있는데 못 찾음)
Arrays.binarySearch(un, 9);  // 2  (우연히 찾음)

String[] names = {"kim", "Lee", "park", "Choi"};
Arrays.sort(names, String.CASE_INSENSITIVE_ORDER);       // [Choi, kim, Lee, park]
Arrays.binarySearch(names, "Lee", String.CASE_INSENSITIVE_ORDER); // 2
Arrays.binarySearch(names, "Lee");                       // -2
```

두 번째 예가 실무에서 더 흔하다. 정렬은 대소문자를 무시하는 비교자로 하고 탐색은 자연 순서로 하면, 배열에 있는 `"Lee"` 를 찾지 못한다. DB 에서 `ORDER BY` 로 정렬해 온 목록을 Java 에서 이진 탐색할 때도 같은 문제가 생긴다. DB 의 콜레이션과 `String.compareTo` 의 순서가 다르면(대소문자, 한글, NULL 위치) 전제가 깨진다. 정렬에 쓴 `Comparator` 를 탐색에도 그대로 넘기거나, Java 쪽에서 다시 정렬한 뒤 탐색해야 한다.

## 7. 자료구조에 따른 비용과 구간표 조회

이진 탐색의 O(log n) 은 임의 위치 접근이 O(1) 이라는 가정 위에 있다. `Collections.binarySearch` 를 `ArrayList` 와 `LinkedList` 에 각각 200회 호출한 평균 시간이다.

| n | ArrayList | LinkedList |
| --- | --- | --- |
| 4,000 | 1.8 µs | 107.0 µs |
| 200,000 | 2.9 µs | 654.9 µs |

JMH 가 아닌 `System.nanoTime` 측정이고 워밍업을 따로 두지 않았으므로 절댓값보다 자릿수 차이만 본다. `LinkedList` 는 비교 횟수가 같아도 가운데 원소까지 링크를 따라가야 해서 수십~수백 배 느렸다. Javadoc 도 `RandomAccess` 를 구현하지 않은 큰 리스트에서는 반복자 기반으로 동작해 O(n) 링크 순회와 O(log n) 비교를 수행한다고 적고 있다.

값이 속한 구간을 찾는 문제는 "k 이하인 마지막 경계" 탐색이다. 등급표·요율표처럼 하한값으로 정의된 구간표가 여기에 해당한다. `TreeMap.floorEntry` 가 이 연산을 제공한다.

```java
TreeMap<Integer, String> grade = new TreeMap<>();
grade.put(0, "D");
grade.put(60, "C");
grade.put(75, "B");
grade.put(90, "A");
grade.floorEntry(59).getValue();  // D
grade.floorEntry(60).getValue();  // C
grade.floorEntry(89).getValue();  // B
grade.floorEntry(100).getValue(); // A
grade.floorEntry(-1);             // null
```

경계값 60 이 C 에 속하는지 D 에 속하는지가 `floor`(이하)와 `lower`(미만)의 차이이고, 2절의 `upperBound(lows, x) - 1` 도 59 → D, 60 → C, 100 → A 로 같은 결과를 냈다. 구간표가 자주 바뀌지 않으면 정렬 배열과 `upperBound` 가 메모리와 캐시 면에서 유리하고, 삽입·삭제가 잦으면 `TreeMap` 이 맞다. 최솟값보다 작은 입력에서 `floorEntry` 는 `null` 을, 배열 방식은 인덱스 -1 을 내므로 두 경우 모두 하한 미만 입력을 명시적으로 처리해야 한다.

## 8. 매개변수 탐색: 답의 범위를 이진 탐색한다

배열이 없어도 "x 이상이면 가능, 미만이면 불가능" 처럼 판정 결과가 단조인 문제는 답의 범위를 이진 탐색할 수 있다. 최적화 문제를 판정 문제로 바꾸는 기법이다.

```java
/** pred 가 false...false true...true 로 단조일 때 첫 true 위치. */
static long firstTrue(long lo, long hi, LongPredicate pred) {
	while (lo < hi) {
		long mid = lo + ((hi - lo) >>> 1);
		if (pred.test(mid)) {
			hi = mid;
		} else {
			lo = mid + 1;
		}
	}
	return lo;
}
```

작업량 `{7, 2, 5, 10, 8}` 을 순서를 유지한 채 2일에 나눠 처리할 때 하루 처리 한도의 최솟값을 구했다. 판정 함수는 "한도가 cap 일 때 2일 안에 끝나는가" 이고, 앞에서부터 한도를 넘지 않게 채우는 탐욕법으로 O(n) 에 계산한다. `firstTrue(1, 32, feasible)` 의 결과는 18 이었고 `feasible(17)` 은 false, `feasible(18)` 은 true 였다(`[7, 2, 5]` 14, `[10, 8]` 18). 탐색 구조는 2절과 같고 배열 접근이 함수 호출로 바뀌었을 뿐이다. 적용 전에 확인할 것은 단조성이다. cap 이 커지면 가능했던 것이 불가능해지지 않는다는 점이 보장되어야 하고, 단조가 아닌 판정 함수에 적용하면 6절의 정렬되지 않은 배열과 마찬가지로 조용히 틀린다. 상한 `hi` 는 반드시 참인 값(여기서는 전체 합 32)으로 잡는다.

실수 구간에서는 종료 조건이 달라진다. `sqrt(2)` 를 구간 `[0, 2]` 에서 탐색했다.

```java
double l = 0, h = 2;
for (int it = 0; it < 60; it++) {
	double m = (l + h) / 2;
	if (m * m < 2) {
		l = m;
	} else {
		h = m;
	}
}
```

60회 반복 후 `l` 은 `1.414213562373095`, `Math.sqrt(2)` 는 `1.4142135623730951`, 구간 폭은 `2.220446049250313E-16` 이었다. 같은 탐색을 `while (h - l > 1e-17)` 조건으로 돌리자 보호 장치로 둔 10,000회까지 끝나지 않았고 폭은 `2.220446049250313E-16` 에서 더 줄지 않았다. 1.41 근처에서 표현 가능한 인접 `double` 의 간격이 그 값이라, 중간값이 양 끝 중 하나와 같아지기 때문이다. 실수 이진 탐색은 오차 기준이 아니라 고정 반복 횟수로 끝내는 것이 안전하다. 반복마다 구간이 절반이 되므로 60회면 초기 폭의 2^-60 까지 줄어 `double` 정밀도를 넘는다.

## 9. 점검 목록

| 항목 | 확인 내용 |
| --- | --- |
| 구간 정의 | 반열린 `[lo, hi)` 인지 닫힌 `[lo, hi]` 인지 한 가지로 고정 |
| 답 후보 | "없음" 을 나타낼 위치(`a.length`)가 초기 구간에 포함되는지 |
| 구간 축소 | 두 분기 모두 구간이 줄어드는지, `lo = mid` 면 mid 올림 |
| mid 계산 | `lo + (hi - lo) / 2` |
| 전제 | 탐색 비교자와 정렬 비교자가 같은지, 판정 함수가 단조인지 |
| 반환값 | 음수 반환을 `< 0` 으로 판정하는지, 중복 시 위치 요구가 있는지 |
| 테스트 | 길이 0·1·2, 전부 같은 값, 범위 밖 키, 선형 탐색과 무작위 대조 |

## 참고

- Java SE 21 API, Arrays.binarySearch: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html
- Java SE 21 API, Collections.binarySearch: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html
- Java SE 21 API, NavigableMap (floorEntry, lowerEntry, ceilingEntry, higherEntry): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/NavigableMap.html
- Joshua Bloch, Extra, Extra - Read All About It: Nearly All Binary Searches and Mergesorts are Broken (2006): https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/
- JDK-5045582, binarySearch fails when size() greater than 1/2 Integer.MAX_VALUE: https://bugs.openjdk.org/browse/JDK-5045582
- cppreference, std::lower_bound / std::upper_bound: https://en.cppreference.com/w/cpp/algorithm/lower_bound
- Jon Bentley, Programming Pearls 2nd Edition, Column 4 (Writing Correct Programs)
- Donald E. Knuth, The Art of Computer Programming Vol. 3, 6.2.1 Searching an Ordered Table
