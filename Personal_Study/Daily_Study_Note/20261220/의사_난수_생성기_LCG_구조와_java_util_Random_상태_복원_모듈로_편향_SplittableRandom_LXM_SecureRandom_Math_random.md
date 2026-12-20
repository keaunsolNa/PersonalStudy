Notion 원본: https://www.notion.so/43c5a06fd6d381809756ed7dad1db133

# 의사 난수 생성기: LCG 구조와 java.util.Random 의 48비트 상태, 출력 두 개로 상태 복원, 모듈로 편향과 거부 샘플링, 스레드 경합과 ThreadLocalRandom, LXM·SplittableRandom, SecureRandom 과 Math.random 의 경계

> 2026-12-20 신규 주제 · 확장 대상: 자료구조&알고리즘(해시·확률), JAVA(java.util), Javascript(Math)

## 학습 목표

- `java.util.Random` 의 시드 스크램블과 선형 합동 전이를 손으로 계산해 API 출력과 일치시킨다.
- 연속한 `nextInt()` 두 개로 내부 상태를 복원해 다음 값을 예측하고, 보안 용도에 쓸 수 없는 이유를 수치로 제시한다.
- `% n` 범위 축소의 편향을 작은 생성기와 큰 경계값으로 재현하고 거부 샘플링 방식과 비교한다.
- 용도별로 `Random`, `ThreadLocalRandom`, `SplittableRandom`, `SecureRandom`, `crypto.randomInt` 를 선택하는 기준을 측정값과 함께 정리한다.

## 1. 의사 난수 생성기는 상태 전이 함수다

의사 난수 생성기(PRNG)는 고정 크기의 상태, 상태를 다음 상태로 바꾸는 전이 함수, 상태에서 출력을 뽑는 출력 함수로 이루어진다. 무작위성은 어디에도 없다. 시드가 같으면 수열이 같다. 아래 결과는 OpenJDK 21.0.13 에서 실행했다.

```java
Random a = new Random(42), b = new Random(42);
System.out.println(a.nextInt() + " " + a.nextInt() + " | " + b.nextInt() + " " + b.nextInt());
// -1170105035 234785527 | -1170105035 234785527
```

`java.util.Random` 은 48비트 상태의 선형 합동 생성기(LCG)다. 전이는 `state = (state * 0x5DEECE66D + 0xB) mod 2^48` 이고, 생성자는 시드를 승수와 XOR 해 초기 상태로 삼는다. `nextInt()` 는 전이를 한 번 수행한 뒤 상위 32비트를 돌려준다. 이 규칙만으로 API 출력을 재현할 수 있다.

```java
static final long MULT = 0x5DEECE66DL, ADD = 0xBL, MASK = (1L << 48) - 1;

long s = (42L ^ MULT) & MASK;
s = (s * MULT + ADD) & MASK; int m1 = (int) (s >>> 16);
s = (s * MULT + ADD) & MASK; int m2 = (int) (s >>> 16);
System.out.println(m1 + " " + m2);
// -1170105035 234785527
```

곱셈 한 번, 덧셈 한 번, 마스크 한 번이 전부라서 빠르고, 상태 공간 2^48 을 전부 도는 최대 주기를 가진다. 이 알고리즘은 `Random` 의 문서에 명세로 적혀 있어 구현을 바꿀 수 없다. 같은 시드에 같은 수열이 나온다는 것이 호환성 계약이기 때문이다.

## 2. LCG 의 하위 비트는 주기가 짧다

출력 함수가 상위 비트만 쓰는 데에는 이유가 있다. 모듈러스가 2의 거듭제곱인 LCG 에서 상태의 하위 k 비트는 주기가 2^k 다. 전이를 16번 돌리며 상태의 최하위 비트와 하위 2비트를 찍었다.

```java
long x = 12345;
for (int i = 0; i < 16; i++) { x = (x * MULT + ADD) & MASK; /* x & 1, x & 3 출력 */ }
// 최하위 비트: 0101010101010101
// 하위 2비트: 0 3 2 1 0 3 2 1 0 3 2 1 0 3 2 1
```

최하위 비트는 0 과 1 이 번갈아 나오고 하위 2비트는 길이 4 의 고정 패턴이다. 승수와 증분이 홀수이면 곱셈과 덧셈에서 하위 비트의 결과가 상위 비트의 영향을 받지 않기 때문이다. `Random` 은 하위 16비트를 버려 이 약점을 가린다. 직접 만든 LCG 나 C 의 `rand()` 구현 일부처럼 상태를 그대로 내보내는 생성기에서 `rand() % 2` 로 동전을 던지면 앞·뒤가 정확히 교대한다.

## 3. 출력 두 개면 다음 값을 예측할 수 있다

`nextInt()` 는 48비트 상태 중 상위 32비트를 그대로 노출한다. 모르는 것은 하위 16비트뿐이다. 후보 65,536개를 전부 넣어 보고, 전이 후 상위 32비트가 두 번째 출력과 일치하는 것을 고르면 상태가 확정된다.

```java
Random victim = new Random();              // 시드를 모른다
int o1 = victim.nextInt(), o2 = victim.nextInt();

long found = -1;
for (long low = 0; low < 65536; low++) {
	long cand = ((o1 & 0xFFFFFFFFL) << 16) | low;
	long next = (cand * MULT + ADD) & MASK;
	if ((int) (next >>> 16) == o2) { found = next; break; }
}
long st = (found * MULT + ADD) & MASK;
System.out.println("predicted=" + (int) (st >>> 16) + " actual=" + victim.nextInt());
// predicted=1388055600 actual=1388055600  (탐색 485마이크로초)
```

출력 두 개를 관찰한 뒤 0.5밀리초 만에 세 번째 값을 맞혔다. 이후의 모든 값도 같은 방법으로 계산된다. 통계적 품질이 좋은 생성기와 예측 불가능한 생성기는 다른 성질이다. `Random` 으로 만든 비밀번호 재설정 토큰, 세션 식별자, 인증번호, 임시 파일 이름은 앞선 값 몇 개를 본 공격자가 다음 값을 계산할 수 있다. `nextInt(bound)` 나 `nextLong()` 처럼 출력이 가공되어도 필요한 관찰 수가 조금 늘 뿐 구조는 같다. 시드가 `System.nanoTime()` 기반이라는 점도 방어가 되지 않는다. 위 공격은 시드를 추측하지 않고 상태를 직접 복원한다.

## 4. 나머지 연산은 분포를 기울인다

생성기 출력 범위가 원하는 범위의 배수가 아니면 `% n` 은 일부 값을 더 자주 만든다. 3비트 생성기(0~7)를 3으로 나눈 나머지를 세면 `[3, 3, 2]` 다. 0 과 1 이 2 보다 1.5배 자주 나온다. 1바이트(0~255)를 `% 6` 으로 주사위에 대응시키면 `43,43,43,43,42,42` 다. 범위가 클수록 편향은 커진다.

```java
Random r = new Random(1);
int bound = 1_500_000_000, n = 2_000_000, lowHalf = 0;
for (int i = 0; i < n; i++) { if ((r.nextInt() >>> 1) % bound < bound / 2) lowHalf++; }
// 모듈로: 하위 절반 비율 0.6503
// r.nextInt(bound) 사용 시: 0.4998
```

31비트 값(약 21.5억 가지)을 15억으로 나누면 0~6.47억 구간은 두 번, 나머지는 한 번 대응된다. 균등하다면 0.5 여야 할 하위 절반의 비율이 0.65 가 된다. `nextInt(bound)` 는 이를 거부 샘플링으로 해결한다. `bound` 의 배수가 되지 않는 꼬리 구간의 값이 나오면 버리고 다시 뽑는다. 재시도 횟수는 확률적이지만 최악의 경우에도 기대 시도 횟수가 2 미만이다. `bound` 가 2의 거듭제곱이면 상위 비트를 그대로 잘라 쓰는 빠른 경로를 탄다.

직접 나머지를 쓰는 코드에는 함정이 하나 더 있다.

```java
System.out.println(Math.abs(Integer.MIN_VALUE) % 10);       // -8
System.out.println(Math.floorMod(Integer.MIN_VALUE, 10));   // 2
```

`Math.abs(random.nextInt()) % n` 은 2^32 번에 한 번 음수 인덱스를 만든다. `Integer.MIN_VALUE` 의 절댓값은 `int` 로 표현되지 않아 그대로 음수가 나오기 때문이다. 재현이 거의 불가능한 `ArrayIndexOutOfBoundsException` 의 원인이 된다. 범위가 필요하면 `nextInt(bound)` 또는 `nextInt(origin, bound)` 를 쓰고 나머지 연산을 직접 하지 않는다.

## 5. 실수는 53비트를 균등 간격으로 만든다

`nextDouble()` 은 0 이상 1 미만의 값을 2^-53 간격의 격자에서 고른다. `double` 의 가수부가 53비트이기 때문이다. `Random` 은 32비트씩만 뽑을 수 있어 26비트와 27비트를 이어 붙인다. 명세대로 조립하면 API 결과와 일치한다.

```java
Random d = new Random(7), d2 = new Random(7);
double viaApi = d.nextDouble();
long hi = (long) (d2.nextInt() >>> 6) << 27;
long lo = d2.nextInt() >>> 5;
System.out.println(viaApi + " " + ((hi + lo) * 0x1.0p-53));
// 0.7306990420600421 0.7306990420600421
```

결과에 1.0 은 포함되지 않는다. `(int) (random.nextDouble() * n)` 은 0 이상 n 미만의 정수를 주지만 n 이 2의 거듭제곱이 아니면 4장과 같은 종류의 편향이 미세하게 남고, `n` 이 2^53 에 가까우면 격자 간격보다 범위가 커져 나올 수 없는 정수가 생긴다. 정수 범위는 정수 API 로 뽑는다. JavaScript 의 `Math.floor(Math.random() * n)` 도 같은 구조이고, 안전한 정수 상한이 2^53 - 1(`Number.MAX_SAFE_INTEGER`)이라는 제약을 함께 가진다.

## 6. 공유 Random 은 스레드 경합 지점이다

`Random` 은 스레드 안전하다. 상태를 `AtomicLong` 에 두고 CAS 로 갱신한다. 안전하지만 여러 스레드가 한 인스턴스를 쓰면 CAS 재시도와 캐시 라인 이동이 비용이 된다. 2코어 환경에서 `nextInt()` 호출당 시간을 쟀다(예열 1회 후 측정, 단일 실행이라 절대값보다 비율을 본다).

| 구성 | ns/호출 |
|---|---|
| 단일 스레드 `Random` | 9.2 |
| 단일 스레드 `ThreadLocalRandom` | 0.9 |
| 단일 스레드 `SplittableRandom` | 0.7 |
| 단일 스레드 `SecureRandom` | 97.4 |
| 4스레드가 `Random` 하나 공유 | 81.1 |
| 4스레드 각자 `ThreadLocalRandom` | 0.8 |

공유 `Random` 은 단일 스레드보다 호출당 9배 느려졌고 `ThreadLocalRandom` 과는 100배 차이다. `ThreadLocalRandom.current()` 는 스레드 객체 안에 상태를 두어 동기화가 없다. 사용 규칙은 두 가지다. 인스턴스를 필드에 저장해 다른 스레드와 공유하지 않고 쓰는 자리에서 `current()` 를 호출한다. 시드를 지정할 수 없다(`setSeed` 는 `UnsupportedOperationException`). 재현 가능한 수열이 필요한 테스트에는 맞지 않는다.

`Math.random()` 은 내부적으로 공유 `Random` 인스턴스 하나를 쓰므로 표의 "공유" 행에 해당한다. 요청 처리 경로에서 지터, 샘플링 비율 판정, 재시도 백오프에 `Math.random()` 을 쓰는 서버는 스레드 수가 늘수록 이 지점에서 경합한다.

## 7. Java 17 의 RandomGenerator 와 분할 가능한 생성기

Java 17(JEP 356)은 `RandomGenerator` 인터페이스와 LXM 계열 알고리즘을 추가했다. 실행 환경에서 제공되는 생성기를 나열한 결과의 일부다.

| 이름 | 상태 비트 | 분할 | 점프 |
|---|---|---|---|
| `Random` | 48 | 불가 | 불가 |
| `SplittableRandom` | 64 | 가능 | 불가 |
| `L32X64MixRandom` (기본값) | 96 | 가능 | 불가 |
| `L64X128MixRandom` | 192 | 가능 | 불가 |
| `L128X256MixRandom` | 384 | 가능 | 불가 |
| `Xoshiro256PlusPlus` | 256 | 불가 | 가능 |

`RandomGenerator.getDefault()` 는 `L32X64MixRandom` 을 돌려주었다. LXM 은 LCG 하나와 xor 기반 생성기 하나의 상태를 합친 뒤 혼합 함수를 거쳐 출력한다. LCG 단독의 하위 비트 약점과 3장의 상태 노출이 출력 혼합으로 가려지고 주기가 길다. 그래도 암호학적 생성기는 아니다. 상태 크기만큼의 출력을 관찰하면 원리적으로 복원할 수 있는 구조다.

"분할"은 병렬 작업을 위한 기능이다. 한 생성기를 여러 스레드가 나눠 쓰면 6장의 경합이 생기고, 스레드마다 `new Random(seed + i)` 로 만들면 수열 사이의 상관이 통계적으로 보장되지 않는다. `split()` 은 부모와 통계적으로 독립인 자식 생성기를 만든다. `SplittableRandom` 의 `ints()`·`doubles()` 스트림을 `parallel()` 로 돌리면 분할이 자동으로 일어난다. 몬테카를로 시뮬레이션이나 대량 테스트 데이터 생성처럼 시드 하나로 병렬 실행 결과를 재현해야 할 때 쓴다. "점프"는 수열을 2^64 이상 건너뛴 위치로 옮겨 겹치지 않는 구간을 각 작업자에게 배정하는 방식이다.

## 8. SecureRandom 은 예측 불가능성을 보장한다

`SecureRandom` 은 운영체제의 엔트로피 원천에서 시드를 받고, 출력에서 내부 상태를 역산할 수 없도록 설계된 생성기다. 이 환경(Linux)의 기본 구현을 확인했다.

```java
SecureRandom sr = new SecureRandom();
System.out.println(sr.getAlgorithm() + " " + SecureRandom.getInstanceStrong().getAlgorithm());
// NativePRNG NativePRNGBlocking
```

기본 생성자의 `NativePRNG` 는 `/dev/urandom` 을 읽는다. `getInstanceStrong()` 이 돌려주는 `NativePRNGBlocking` 은 `/dev/random` 을 읽는 구현이라, 엔트로피가 부족한 구형 커널의 컨테이너나 가상 머신에서 호출이 오래 멈출 수 있다. 토큰·키 생성에는 기본 생성자로 충분하고 `getInstanceStrong()` 은 장기 보관 키처럼 문서가 요구하는 경우에만 쓴다. 비용은 6장의 표에서 호출당 97ns 로 `ThreadLocalRandom` 의 100배다. 토큰 하나에 수백 나노초는 문제가 되지 않지만 시뮬레이션 내부 루프에는 맞지 않는다.

시드를 직접 주면 보장이 사라질 수 있다.

```java
SecureRandom s1 = SecureRandom.getInstance("SHA1PRNG"); s1.setSeed(1L);
SecureRandom s2 = SecureRandom.getInstance("SHA1PRNG"); s2.setSeed(1L);
System.out.println(s1.nextLong() == s2.nextLong());   // true
```

`SHA1PRNG` 는 첫 출력 전에 `setSeed` 가 호출되면 그 값만으로 초기화된다. 고정값이나 현재 시각을 시드로 주면 `Random` 과 다를 바 없이 재현된다. `SecureRandom` 에는 시드를 주지 않는다. `UUID.randomUUID()` 는 내부에서 `SecureRandom` 을 쓰는 버전 4 UUID 를 만든다(`version()` 4, `variant()` 2). 128비트 중 122비트가 무작위다.

## 9. JavaScript 의 경계도 같다

`Math.random()` 은 ECMAScript 명세가 알고리즘을 정하지 않은 구현 정의 함수이고 시드를 줄 수 없다. V8 은 xorshift128+ 를 쓴다고 공개했고, 이 알고리즘은 출력 몇 개로 상태를 복원할 수 있다. 3장과 같은 이유로 토큰, 인증번호, 추첨에 쓰면 안 된다. 암호학적 난수는 별도 API 다. Node 22.23.5 에서 다음 호출이 모두 동작했다.

```javascript
import crypto from 'node:crypto';
crypto.randomInt(0, 6);                        // 0 이상 6 미만, 편향 없는 정수
crypto.randomUUID();                           // 36자 버전 4 UUID
crypto.getRandomValues(new Uint32Array(2));    // 브라우저와 공통인 Web Crypto API
```

`crypto.randomInt` 는 내부에서 거부 샘플링을 하므로 4장의 편향이 없다. `crypto.getRandomValues(new Uint8Array(1))[0] % 6` 처럼 직접 나머지를 쓰면 암호학적 원천을 쓰고도 편향이 다시 생긴다. 재현 가능한 수열이 필요한 테스트는 `Math.random` 을 대체할 시드형 생성기(예: 직접 구현한 mulberry32, `seedrandom` 패키지)를 주입한다.

## 10. 선택 기준과 테스트 재현성

용도가 생성기를 정한다. 공격자가 값을 예측해 이득을 볼 수 있으면 `SecureRandom`·`crypto` 다. 서버의 지터·샘플링·부하 분산처럼 예측되어도 무방하고 호출이 잦으면 `ThreadLocalRandom` 이다. 시드로 결과를 재현해야 하는 시뮬레이션과 테스트는 `new Random(seed)` 나 `SplittableRandom(seed)` 를 만들어 인자로 넘긴다.

재현성을 얻으려면 코드가 생성기를 직접 만들지 않고 주입받아야 한다. `Collections.shuffle(list)` 는 호출마다 결과가 다르지만 `Collections.shuffle(list, new Random(3))` 은 `[1, 2, 3, 4, 5, 6]` 을 항상 `[6, 4, 2, 5, 1, 3]` 으로 섞는다. 무작위 입력을 쓰는 테스트는 실패 시 시드를 로그에 남겨야 같은 입력으로 다시 실행할 수 있다. 단 `Random` 이외의 알고리즘은 JDK 버전 사이의 수열 동일성이 `Random` 만큼 엄격히 명세되어 있지 않으므로, 기대값을 고정한 테스트에는 알고리즘 이름을 명시해 생성한다.

| 증상 | 원인 | 해결 |
|---|---|---|
| 토큰·인증번호가 추측됨 | `Random`·`Math.random` 의 상태 복원 | `SecureRandom`, `crypto.randomInt` |
| 특정 값이 더 자주 나옴 | `% n` 모듈로 편향 | `nextInt(bound)`, `crypto.randomInt` |
| 드물게 음수 인덱스 | `Math.abs(Integer.MIN_VALUE)` | `nextInt(bound)`, `Math.floorMod` |
| 스레드 증가 시 난수 호출이 느려짐 | 공유 `Random` 의 CAS 경합 | `ThreadLocalRandom.current()` |
| 컨테이너 기동 중 멈춤 | `getInstanceStrong()` 의 블로킹 원천 | 기본 `new SecureRandom()` |
| `SecureRandom` 값이 재현됨 | `SHA1PRNG` 에 고정 시드 | `setSeed` 호출 제거 |
| 병렬 시뮬레이션 결과가 재현되지 않음 | 스레드별 임의 시드 | `SplittableRandom.split()` |
| 무작위 테스트 실패를 재현 못 함 | 시드 미기록 | 생성기 주입, 시드 로그 |

## 참고

- Java SE 21 API, java.util.Random: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Random.html
- Java SE 21 API, java.util.random 패키지 (RandomGenerator, LXM 알고리즘 설명): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/random/package-summary.html
- Java SE 21 API, java.security.SecureRandom: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/security/SecureRandom.html
- JEP 356: Enhanced Pseudo-Random Number Generators: https://openjdk.org/jeps/356
- Guy L. Steele Jr., Sebastiano Vigna, "LXM: Better Splittable Pseudorandom Number Generators (and Almost as Fast)", OOPSLA 2021
- Donald E. Knuth, The Art of Computer Programming, Volume 2: Seminumerical Algorithms, 3rd Edition, §3.2.1 (The Linear Congruential Method)
- Daniel Lemire, "Fast Random Integer Generation in an Interval", ACM TOMACS 2019
- V8 Blog, "There's Math.random(), and then there's Math.random()": https://v8.dev/blog/math-random
- Node.js Documentation, crypto.randomInt: https://nodejs.org/api/crypto.html#cryptorandomintmin-max-callback
- RFC 9562, Universally Unique IDentifiers (UUIDs): https://www.rfc-editor.org/rfc/rfc9562
