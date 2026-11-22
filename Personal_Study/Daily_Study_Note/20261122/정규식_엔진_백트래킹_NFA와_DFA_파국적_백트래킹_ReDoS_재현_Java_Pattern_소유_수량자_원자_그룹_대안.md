Notion 원본: https://www.notion.so/4205a06fd6d38111a275e2b9f3e6c694

# 정규식 엔진과 ReDoS: 백트래킹 NFA 와 DFA 의 차이, 파국적 백트래킹 재현, Java Pattern 의 소유 수량자·원자 그룹, 입력 길이 제한과 RE2 계열 대안

> 2026-11-22 신규 주제 · 확장 대상: 자료구조&알고리즘(오토마타·시간 복잡도), JAVA(java.util.regex), Validator(입력 검증)

## 학습 목표

- 같은 정규식을 백트래킹 탐색과 상태 집합 시뮬레이션으로 실행해 단계 수 차이를 센다
- 중첩 수량자와 겹치는 대안이 만드는 지수·다항 시간을 Python 3.13 과 Java 21 에서 입력 길이별로 측정한다
- 소유 수량자와 원자 그룹으로 백트래킹을 끊고, 그 결과 매칭 의미가 달라지는 경우를 실행으로 구분한다
- 검증용 정규식의 취약 구조를 고치고, 길이 제한·데드라인·선형 시간 엔진 중 방어 수단을 고른다

## 1. 같은 언어, 두 가지 실행 방식

정규식이 표현하는 정규 언어는 유한 오토마타로 인식할 수 있다. 길이 m 인 정규식은 상태가 O(m) 개인 NFA 로 바뀌고(Thompson 구성), NFA 는 "지금 있을 수 있는 상태의 집합" 을 한 글자씩 전진시키면 입력 길이 n 에 대해 O(nm) 에 끝난다. 상태 집합을 미리 계산해 표로 만든 것이 DFA 이고, 실행은 O(n) 이지만 상태 수가 최악의 경우 2^m 까지 늘어난다. RE2 와 Rust regex 는 이 집합 시뮬레이션(필요한 DFA 상태만 그때그때 만드는 lazy DFA 포함)을 쓴다.

Java `java.util.regex`, Python `re`, JavaScript, PCRE 는 다른 길을 택했다. 갈림길마다 한쪽을 먼저 시도하고, 실패하면 돌아와 다른 쪽을 시도하는 깊이 우선 탐색이다. 역참조·전후방 탐색·캡처 그룹 우선순위를 구현하기 쉽지만, 실패가 확정될 때까지 모든 경로를 다 걸어야 한다. 두 방식을 `(a+)+$` 하나에 대해 직접 세어 보았다.

```python
def backtrack_steps(text):
    # (a+)+$ 백트래킹: 그룹 한 번이 먹을 길이를 긴 것부터 모두 시도
    steps = 0

    def group(i):
        nonlocal steps
        j = i
        while j < len(text) and text[j] == "a":
            j += 1
        for end in range(j, i, -1):
            steps += 1
            if end == len(text):
                return True
            if group(end):
                return True
        return False

    return group(0), steps


def simulate_steps(text):
    # 같은 언어의 NFA(0 -a-> 1, 1 -a-> 1, 1 수락)의 상태 집합을 한 글자씩 전진
    steps = 0
    states = {0}
    for ch in text:
        nxt = set()
        for state in states:
            steps += 1
            if ch == "a":
                nxt.add(1)
        states = nxt
        if not states:
            break
    return 1 in states, steps


for n in (4, 8, 12, 16, 20):
    text = "a" * n + "!"
    print(n, backtrack_steps(text), simulate_steps(text))
```

```text
4 (False, 15) (False, 5)
8 (False, 255) (False, 9)
12 (False, 4095) (False, 13)
16 (False, 65535) (False, 17)
20 (False, 1048575) (False, 21)
```

입력은 `a` n 개 뒤에 `!` 를 붙인 문자열이다. 백트래킹은 정확히 2^n - 1 단계, 집합 시뮬레이션은 n + 1 단계다. 두 방식의 답은 같고 걸리는 일의 양만 다르다.

## 2. 경로 수가 폭발하는 구조

`(a+)+` 는 `aaaa` 를 `aaaa`, `aaa·a`, `aa·aa`, `a·a·a·a` 처럼 여러 방법으로 나눌 수 있다. n 글자를 연속 조각으로 나누는 방법은 2^(n-1) 가지다. 매칭이 성공하면 첫 분할에서 끝나므로 문제가 드러나지 않는다. 뒤따르는 `$` 가 `!` 때문에 실패하면 엔진은 "다른 분할로는 될지도 모른다" 고 보고 전부 시도한다. 어떤 분할을 택해도 소비한 문자열은 같으므로 결과도 같지만, 백트래킹 엔진은 그 사실을 기억하지 않는다.

조건은 세 가지가 겹칠 때다. 반복 안에 반복이 있거나 대안끼리 같은 문자열을 받을 수 있고, 그 반복이 같은 구간을 여러 방식으로 덮을 수 있으며, 그 뒤에 실패할 수 있는 요소가 온다. `(a|aa)+$` 는 수량자가 중첩되지 않았지만 `aa` 를 `a·a` 와 `aa` 두 가지로 덮으므로 분할 수가 피보나치 수열로 늘어난다(밑이 약 1.618 인 지수).

지수까지 가지 않아도 위험하다. `\s+$` 를 `search` 로 돌리면 공백 n 개 뒤에 다른 글자가 올 때 시작 위치 n 곳 각각에서 공백을 끝까지 읽고 실패하므로 O(n^2) 이다. `.*` 가 k 번 이어지면 O(n^k) 이다.

## 3. Python 3.13 실측

아래 수치는 모두 이 샌드박스(공유 CPU)에서의 1회 측정이다. 절대값이 아니라 길이에 따른 증가 추세를 본다. 한 번의 측정이 2초를 넘으면 반복을 멈추도록 했다. 측정 대상은 `re.compile(rx).search("a" * n + "!")` 한 번이고 `time.perf_counter()` 로 감쌌다. 패턴은 `(a+)+$`, `(a|aa)+$`, `(?>a+)+$`, `(a++)+$` 네 개다.

```text
pattern: (a+)+$
  n=16 found=False 5.2 ms
  n=18 found=False 19.8 ms
  n=20 found=False 77.6 ms
  n=22 found=False 316.3 ms
  n=24 found=False 1233.6 ms
  n=26 found=False 5162.8 ms
  (limit exceeded, stop)
pattern: (a|aa)+$
  n=20 found=False 3.3 ms
  n=24 found=False 21.0 ms
  n=28 found=False 152.3 ms
  n=32 found=False 959.1 ms
  n=36 found=False 6590.1 ms
  (limit exceeded, stop)
```

`(a+)+$` 는 글자 2개마다 약 4배, `(a|aa)+$` 는 4개마다 약 6.5~7배(1.618^4 ≈ 6.85)로 늘어 2절의 계산과 맞는다. 26글자 입력이 5초를 쓴다. 원자 그룹 `(?>...)` 과 소유 수량자 `a++` 는 Python 3.11 부터 지원되며, 같은 입력에서 n=16·20·24·28 모두 0.0 ms 로 찍혀 출력에서는 생략했다. 다항 시간인 `\s+$` 도 따로 재어 보니 공백 2000·4000·8000·16000 개에서 10.7 → 43.2 → 169.1 → 693.1 ms 로, 길이가 2배가 될 때 4배씩 늘었다.

## 4. Java 21 실측: 기억하는 엔진과 역참조

같은 실험을 Java 21 에서 돌리면 결과가 다르다. `LIMIT_NANOS` 는 2초이고, `(a+)+$`, `(a+)+$|(b)\2`, `(a++)+$|(b)\2`, `(.*a){11}$` 네 패턴을 차례로 넣었다. 빠른 두 패턴은 중간 길이(n=18~26)의 줄을 지면상 뺐고, 그 구간은 모두 0.2 ms 이하였다.

```java
private static void measure(String regex) {
	Pattern pattern = Pattern.compile(regex);
	System.out.println("pattern: " + regex);
	for (int length = 16; length <= 28; length += 2) {
		String input = "a".repeat(length) + "!";
		long start = System.nanoTime();
		boolean found = pattern.matcher(input).find();
		long elapsed = System.nanoTime() - start;
		System.out.printf("  n=%d found=%b %.1f ms%n", length, found, elapsed / 1_000_000.0);
		if (elapsed > LIMIT_NANOS) {
			System.out.println("  (limit exceeded, stop)");
			break;
		}
	}
}
```

```text
pattern: (a+)+$
  n=16 found=false 1.0 ms
  n=28 found=false 0.0 ms
pattern: (a+)+$|(b)\2
  n=16 found=false 7.8 ms
  n=18 found=false 14.5 ms
  n=20 found=false 33.5 ms
  n=22 found=false 134.4 ms
  n=24 found=false 612.6 ms
  n=26 found=false 2171.0 ms
  (limit exceeded, stop)
pattern: (a++)+$|(b)\2
  n=16 found=false 0.3 ms
  n=28 found=false 0.1 ms
pattern: (.*a){11}$
  n=16 found=false 16.0 ms
  n=18 found=false 14.1 ms
  n=20 found=false 42.3 ms
  n=22 found=false 134.4 ms
  n=24 found=false 405.9 ms
  n=26 found=false 1023.7 ms
  n=28 found=false 2618.6 ms
  (limit exceeded, stop)
```

교과서 예제 `(a+)+$` 는 Java 21 에서 폭발하지 않았다. `(a|aa)+$`, `(a*)*b`, `(\w+\s?)+$`, `(x+x+)+y` 도 n=30 까지 수 ms 이내였다. 그런데 패턴 어딘가에 역참조가 하나 들어가면(`|(b)\2` 는 이 입력에서 절대 매칭되지 않는 가지다) 같은 `(a+)+$` 가 글자 2개마다 약 4배로 돌아간다. 원인은 추정이다. OpenJDK 9 이후의 `Pattern` 은 그룹 반복 노드가 "이 위치에서 이미 실패했다" 는 사실을 기억해 재시도를 건너뛰고, 역참조가 있으면 같은 위치라도 캡처 내용에 따라 결과가 달라질 수 있어 이 기억을 끈다고 알고 있다. 여기서 확인한 것은 동작뿐이고 JDK 소스는 열어 보지 않았다.

이 결과에서 가져갈 것은 두 가지다. 첫째, "Java 는 안전하다" 가 아니다. 역참조가 있는 패턴, 그리고 `(.*a){11}$` 처럼 횟수 지정 반복이 만드는 고차 다항 시간은 그대로 느리다(28글자에 2.6초). 둘째, 이 완화는 명세가 아니라 구현의 성질이다. Javadoc 은 시간 복잡도를 보장하지 않으므로 JDK 8 이나 다른 런타임으로 옮기면 사라진다.

## 5. 탐욕·게으른·소유 수량자와 원자 그룹

| 표기 | 이름 | 먼저 시도하는 쪽 | 실패 시 되돌림 |
| --- | --- | --- | --- |
| `a+` | 탐욕 | 최대한 많이 | 하나씩 내놓는다 |
| `a+?` | 게으른 | 최소한만 | 하나씩 더 먹는다 |
| `a++` | 소유 | 최대한 많이 | 내놓지 않는다 |
| `(?>a+)` | 원자 그룹 | 그룹 안 규칙대로 | 그룹을 빠져나온 뒤에는 내부 선택을 버린다 |

게으른 수량자는 시도 순서만 바꾼다. 실패하는 입력에서는 결국 같은 경로를 전부 걷기 때문에 ReDoS 방어가 되지 않는다. 백트래킹 자체를 없애는 것은 소유 수량자와 원자 그룹이고, `X++` 는 `(?>X+)` 와 같다. 대신 언어가 달라질 수 있다. 아래는 `find()` 로 찾은 첫 매칭을 출력한 결과다.

```text
a+a on aaa -> 'aaa'
a+?a on aaa -> 'aa'
a++a on aaa -> no match
(?:a|ab)c on abc -> 'abc'
(?>a|ab)c on abc -> no match
(?>ab|a)c on abc -> 'abc'
"[^"]*+" on "hello" tail -> '"hello"'
```

`a++a` 는 `a++` 가 `a` 를 모두 가져가 뒤의 `a` 에 줄 것이 없으므로 어떤 입력에도 매칭되지 않는다. `(?>a|ab)c` 는 첫 대안 `a` 가 성공한 순간 `ab` 를 버려 `abc` 를 놓친다. 대안 순서를 `ab|a` 로 바꾸면 매칭된다. 소유 수량자를 의미 변화 없이 쓸 수 있는 조건은 "반복이 받는 문자와 바로 뒤 요소가 받는 문자가 겹치지 않을 때" 다. `"[^"]*+"` 가 그 예로, `[^"]` 는 닫는 따옴표를 먹을 수 없으니 되돌릴 이유가 처음부터 없다.

## 6. 검증용 정규식의 취약 구조와 고치는 법

입력 검증에 자주 보이는 형태는 "토큰 + 선택적 구분자" 를 통째로 반복하는 것이다.

```python
bad = re.compile(r"^([a-zA-Z0-9]+[._-]?)+@example\.com$")
good = re.compile(r"^[a-zA-Z0-9]+(?:[._-][a-zA-Z0-9]+)*@example\.com$")
```

`bad` 는 구분자가 선택적이라 `aaaa` 를 `(a+)+` 와 똑같이 여러 방법으로 나눌 수 있다. `@` 가 없는 입력에서 실측하면 다음과 같다.

```text
n=16 bad=3.6 ms good=0.002 ms
n=20 bad=57.4 ms good=0.007 ms
n=24 bad=977.5 ms good=0.006 ms
n=26 bad=3880.9 ms good=0.005 ms
good n=30000 0.68 ms
```

`good` 은 반복 단위가 반드시 구분자로 시작한다. 영숫자 구간은 한 가지 방법으로만 덮이고 구분자가 조각의 경계를 정하므로 분할의 모호성이 없다. 3만 글자에도 1 ms 미만이다. 고치면서 받아들이는 집합도 달라졌는지 확인해야 한다.

```text
kim@example.com          bad=True good=True
kim.sol@example.com      bad=True good=True
a_b-c.d@example.com      bad=True good=True
kim..sol@example.com     bad=False good=False
.kim@example.com         bad=False good=False
kim@example.org          bad=False good=False
kim.@example.com         bad=True good=False
```

일곱 건 중 `kim.@example.com` 하나가 다르다. 원래 식은 구분자로 끝나는 로컬 파트를 허용했고 고친 식은 거부한다. 의도한 규칙이 어느 쪽인지는 요구사항이 정할 일이므로, 정규식을 고칠 때는 성능 측정과 함께 수용·거부 표본을 나란히 돌려 차이를 드러내는 절차가 필요하다. 일반 원칙은 반복 안의 선택적 요소를 필수로 바꿔 모호성을 없애고, `.` 대신 `[^@\s]` 같은 구체적 문자 클래스를 쓰며, 양끝을 앵커로 고정하는 것이다.

## 7. 입력 길이 제한과 데드라인

패턴을 전부 감사하기 어렵다면 입력 쪽에서 막는다. 가장 싸고 확실한 것은 정규식을 돌리기 전에 길이를 자르는 것이다. 지수 시간 패턴은 30글자로도 초 단위가 되므로 길이 제한만으로는 부족하고, 실행 시간 상한이 함께 있어야 한다.

Java 의 `Matcher` 에는 타임아웃 옵션이 없다. 엔진은 입력을 `CharSequence.charAt` 으로만 읽으므로, 이 호출에 데드라인 검사를 넣은 래퍼로 감싸면 폭주하는 매칭을 중단시킬 수 있다.

```java
static final class DeadlineCharSequence implements CharSequence {
	private final CharSequence delegate;
	private final long deadlineNanos;

	DeadlineCharSequence(CharSequence delegate, long deadlineNanos) {
		this.delegate = delegate;
		this.deadlineNanos = deadlineNanos;
	}

	@Override
	public char charAt(int index) {
		if (System.nanoTime() > deadlineNanos) {
			throw new IllegalStateException("regex deadline exceeded");
		}
		return delegate.charAt(index);
	}

	// length, subSequence, toString 은 delegate 에 위임한다(subSequence 는 같은 데드라인으로 다시 감싼다)
}
```

`(a+)+$|(b)\2` 에 `a` 40개와 `!` 를 넣고 데드라인을 200 ms 로 주었더니 다음과 같이 끝났다.

```text
regex deadline exceeded after 200 ms
```

`charAt` 마다 `System.nanoTime()` 을 부르는 비용이 정상 경로에 얹히므로, 호출 횟수를 세어 일정 간격으로만 시계를 보거나 `Thread.currentThread().isInterrupted()` 를 검사하고 바깥에서 `Future.cancel(true)` 로 끊는 변형을 쓴다. 어느 쪽이든 임시방편이고, 걸린 요청을 버릴 뿐 패턴의 결함은 남는다.

## 8. 선형 시간 엔진과 그 대가

이 절은 문서 근거이며 이 환경에서 실행하지 않았다. RE2(C++), 그 Java 포팅인 RE2J, Go `regexp`, Rust `regex` 는 1절의 집합 시뮬레이션 계열이어서 매칭 시간이 입력 길이에 선형임을 보장한다. 사용자가 정규식을 직접 입력하는 검색·필터 기능처럼 패턴을 통제할 수 없는 곳에는 이 계열이 맞다.

대가는 기능이다. 역참조(`\1`)는 정규 언어를 벗어나므로 지원하지 않고, 전후방 탐색도 지원하지 않는다. 소유 수량자와 원자 그룹은 백트래킹이 없으니 의미가 없다. RE2J 는 `java.util.regex` 와 비슷한 API 를 제공하지만 문법이 같지는 않으므로, 패턴을 옮길 때는 6절처럼 수용·거부 표본으로 회귀를 확인한다.

## 9. Bean Validation @Pattern 에 주는 영향

`@Pattern(regexp = ...)` 은 요청 본문의 필드, 곧 외부인이 정하는 문자열에 정규식을 적용한다. 패턴은 개발자가 고정하지만 입력은 공격자가 고르므로 ReDoS 의 전형적인 진입점이다. 이 절의 프레임워크 동작은 Jakarta Bean Validation 명세와 Hibernate Validator 문서 근거이며 이 환경에서 실행하지 않았다.

같은 필드에 `@Size(max = 50)` 과 `@Pattern` 을 함께 붙여도 두 제약의 평가 순서는 보장되지 않고, 기본 동작은 모든 제약을 평가해 위반을 모으는 것이다. 길이 검사가 정규식보다 먼저 실패하게 하려면 `@GroupSequence` 로 그룹 순서를 지정하거나, 역직렬화 단계나 서블릿 컨테이너의 요청 크기 제한으로 긴 입력을 미리 걸러야 한다. 4절의 측정대로 Java 21 은 역참조 없는 중첩 수량자를 견디지만, 그 성질에 기대지 말고 `@Pattern` 에 넣는 식 자체를 6절 방식으로 모호성 없이 쓰고, 실패하는 긴 입력으로 시간을 재는 단위 테스트를 함께 두는 편이 런타임 버전에 덜 흔들린다.

## 참고

- Java SE 21 API, `java.util.regex.Pattern` (수량자·원자 그룹 문법): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Pattern.html
- Python 문서, `re` 모듈 (3.11 의 소유 수량자·원자 그룹): https://docs.python.org/3/library/re.html
- Russ Cox, Regular Expression Matching Can Be Simple And Fast: https://swtch.com/~rsc/regexp/regexp1.html
- RE2 문법 문서 (지원하지 않는 구문 목록): https://github.com/google/re2/wiki/Syntax
- RE2J 저장소: https://github.com/google/re2j
- Rust `regex` 크레이트 문서 (시간 복잡도 보장): https://docs.rs/regex/latest/regex/
- OWASP, Regular expression Denial of Service - ReDoS: https://owasp.org/www-community/attacks/Regular_expression_Denial_of_Service_-_ReDoS
- Jakarta Bean Validation 3.0 명세 (그룹과 그룹 시퀀스): https://jakarta.ee/specifications/bean-validation/3.0/jakarta-bean-validation-spec-3.0.html
