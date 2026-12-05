Notion 원본: https://www.notion.so/42d5a06fd6d38125a16cd66eea040056

# 체크섬과 CRC-32: 단순 합의 한계, GF(2) 다항식 나눗셈과 반사 알고리즘, 테이블 구현과 증분 계산, 버스트 오류 검출 보장, 선형성과 위조 가능성, Adler-32·CRC-32C 변형, Java CRC32 와 gzip 트레일러

> 2026-12-05 신규 주제 · 확장 대상: Network(오류 검출), 자료구조&알고리즘(비트 연산), JAVA(java.util.zip)

## 학습 목표

- 바이트 합 체크섬이 놓치는 오류 유형을 예제로 확인하고 CRC 가 이를 잡는 원리를 다항식 나눗셈으로 서술한다.
- CRC-32 의 비트 단위 구현과 256항목 테이블 구현을 작성해 검사값 `CBF43926` 으로 대조한다.
- CRC 가 보장하는 검출 범위(단일 비트, 32비트 이하 버스트)와 보장하지 않는 범위(의도적 변조)를 구분한다.
- `java.util.zip.CRC32`·`CRC32C`·`CheckedInputStream` 을 스트림 검증에 적용하고 gzip 트레일러를 해석한다.

## 1. 바이트 합은 순서를 보지 못한다

가장 단순한 체크섬은 모든 바이트를 더한 값이다. 덧셈은 교환 법칙이 성립하므로 바이트 순서가 바뀌어도 결과가 같다. 아래 코드와 이후 모든 결과는 OpenJDK 21.0.13 에서 확인했다.

```java
byte[] s1 = "ab".getBytes(), s2 = "ba".getBytes();
int sum1 = 0, sum2 = 0;
for (byte b : s1) sum1 += b;
for (byte b : s2) sum2 += b;
System.out.println(sum1 + " " + sum2);  // 195 195
```

한 바이트가 1 늘고 다른 바이트가 1 줄어드는 오류도 합을 바꾸지 않는다. 전송 오류는 연속한 비트가 함께 깨지는 버스트 형태가 많아서 이런 상쇄가 실제로 일어난다. Adler-32 는 합을 두 개 유지해 순서 정보를 넣는다. `a` 는 바이트의 누적 합, `b` 는 매 단계 `a` 값의 누적 합이며 둘 다 65521(2^16 보다 작은 최대 소수)로 나눈 나머지다.

```java
static int adler(byte[] d) {
	int a = 1, b = 0;
	for (byte x : d) {
		a = (a + (x & 0xFF)) % 65521;
		b = (b + a) % 65521;
	}
	return (b << 16) | a;
}
// adler("ab") = 012600C4, adler("ba") = 012700C4
```

`b` 에는 앞쪽 바이트일수록 여러 번 더해지므로 순서가 바뀌면 값이 달라진다. 계산이 덧셈뿐이라 빠르고 zlib 스트림 형식이 이 값을 쓴다. 약점은 짧은 입력이다. `adler("a")` 는 `00620062` 로 32비트 중 상위 비트가 거의 쓰이지 않는다. 합이 65521 을 넘어 접히기 전까지는 출력이 좁은 범위에 몰리므로 수백 바이트 이하의 메시지에서는 충돌 확률이 32비트 값에서 기대하는 수준보다 높다.

## 2. CRC 는 GF(2) 다항식 나눗셈의 나머지다

CRC 는 메시지 비트열을 계수가 0 또는 1 인 다항식으로 보고, 미리 정한 생성 다항식으로 나눈 나머지를 검사값으로 쓴다. 계수 연산은 GF(2), 곧 올림 없는 덧셈이라 덧셈과 뺄셈이 모두 XOR 이다. 나눗셈 과정은 "최상위 비트가 1 이면 생성 다항식을 XOR 하고 한 칸 민다"의 반복이 된다.

CRC-32(IEEE 802.3) 의 생성 다항식은 33비트이고 최상위 항을 뺀 32비트 표현이 `0x04C11DB7` 이다. 이더넷이 각 바이트의 최하위 비트부터 전송하는 데 맞춰, 소프트웨어 구현은 비트 순서를 뒤집은 반사형을 쓴다. 반사형에서는 다항식이 `0xEDB88320` 이 되고 시프트 방향이 오른쪽이다. 여기에 두 가지 보정이 붙는다. 레지스터를 `0xFFFFFFFF` 로 시작하고, 마지막에 전 비트를 반전한다. 초깃값이 0 이면 메시지 앞에 붙은 0 바이트가 나머지를 바꾸지 못해 선행 0 의 추가·삭제를 검출하지 못하기 때문이다.

```java
static int bitwise(byte[] data) {
	int crc = 0xFFFFFFFF;
	for (byte b : data) {
		crc ^= (b & 0xFF);
		for (int k = 0; k < 8; k++) {
			crc = (crc & 1) != 0 ? (crc >>> 1) ^ 0xEDB88320 : crc >>> 1;
		}
	}
	return ~crc;
}
// bitwise("123456789") = CBF43926
```

ASCII 문자열 `"123456789"` 의 CRC 는 알고리즘 변형을 식별하는 표준 검사값이다. CRC-32 는 `CBF43926` 이고, 직접 짠 구현이 이 값을 내면 다항식·반사·초깃값·최종 XOR 이 모두 맞은 것이다. `>>>` 를 `>>` 로 쓰면 부호 비트가 채워져 값이 틀어지므로 Java 에서는 반드시 부호 없는 시프트를 쓴다.

## 3. 테이블 구현과 증분 계산

안쪽 8회 반복의 결과는 레지스터의 하위 8비트에만 좌우된다. 256가지 경우를 미리 계산해 두면 바이트당 테이블 조회 한 번과 XOR 두 번으로 줄어든다.

```java
private static final int[] TABLE = new int[256];
static {
	for (int n = 0; n < 256; n++) {
		int c = n;
		for (int k = 0; k < 8; k++) {
			c = (c & 1) != 0 ? (c >>> 1) ^ 0xEDB88320 : c >>> 1;
		}
		TABLE[n] = c;
	}
}

static int update(int crc, byte[] data) {
	int c = ~crc;
	for (byte b : data) {
		c = TABLE[(c ^ b) & 0xFF] ^ (c >>> 8);
	}
	return ~c;
}
// TABLE[1] = 77073096, TABLE[255] = 2D02EF8D
// update(0, "123456789") = CBF43926
// update(update(0, "12345"), "6789") = CBF43926
```

`update` 는 이전 결과를 받아 이어서 계산한다. 들어올 때 반전을 풀고 나갈 때 다시 반전하므로, 조각으로 나눠 호출해도 전체를 한 번에 넣은 것과 같은 값이 나온다. 파일 전체를 메모리에 올리지 않고 버퍼 단위로 검증할 수 있는 근거다.

64MiB 난수 데이터에 대해 위 테이블 구현과 `java.util.zip.CRC32` 를 `System.nanoTime` 으로 측정한 값은 각각 157ms, 6ms 였다. JMH 가 아닌 단순 측정이라 방향만 읽는다. JDK 구현은 HotSpot 인트린식으로 치환되어 올림 없는 곱셈 명령(x86 의 `PCLMULQDQ`)으로 여러 바이트를 한꺼번에 접는다. 직접 구현은 학습과 검증용이고 운영 코드에서는 표준 클래스를 쓴다.

## 4. 검출이 보장되는 오류

오류를 "원본에 XOR 되는 비트열" E 로 보면, 수신 측이 오류를 놓치는 경우는 E 가 생성 다항식의 배수일 때뿐이다. 여기서 보장 범위가 나온다.

- 단일 비트 오류는 항이 하나인 다항식이고, 항이 둘 이상인 생성 다항식의 배수가 될 수 없으므로 전부 검출된다.
- 길이 32비트 이하의 버스트 오류는 차수가 32 미만인 다항식에 x 의 거듭제곱을 곱한 형태다. 차수 32 인 생성 다항식으로 나누어떨어질 수 없으므로 전부 검출된다.
- 그보다 긴 무작위 오류는 2^-32, 약 43억분의 1 확률로 통과한다.

두 번째 항목을 실험으로 확인했다. 64바이트 난수 메시지에 시작 위치와 길이(1~32비트)를 무작위로 고른 버스트를 200만 번 주입했을 때 원본과 같은 CRC 가 나온 횟수는 0 이었다.

검증 방식에는 관용적인 지름길이 있다. 데이터 뒤에 CRC 를 리틀 엔디언으로 붙인 전체에 다시 CRC 를 계산하면 메시지 내용과 무관한 상수가 나온다.

```java
int crc = update(0, d);
byte[] e = Arrays.copyOf(d, d.length + 4);
for (int i = 0; i < 4; i++) e[d.length + i] = (byte) (crc >>> (8 * i));
System.out.printf("%08X%n", update(0, e));  // 2144DF1C
```

나머지를 붙인 값은 생성 다항식으로 나누어떨어지고, 초깃값과 최종 반전의 영향만 상수로 남는다. 하드웨어 수신기는 저장된 CRC 를 따로 떼어 비교하지 않고 프레임 전체를 흘려보낸 뒤 레지스터가 이 상수인지만 본다.

## 5. 선형성: 우연은 잡지만 고의는 못 잡는다

CRC 는 XOR 에 대해 선형(정확히는 아핀)이다. 길이가 같은 세 메시지에 대해 다음이 성립한다.

```java
byte[] x = "AAAA".getBytes(), y = "BBBB".getBytes(), z = "CCCC".getBytes(), w = new byte[4];
for (int i = 0; i < 4; i++) w[i] = (byte) (x[i] ^ y[i] ^ z[i]);
System.out.println((update(0, x) ^ update(0, y) ^ update(0, z)) == update(0, w));  // true
```

공격자는 이 성질로 메시지의 원하는 비트를 뒤집으면서 CRC 가 어떻게 변할지 원본을 모르고도 계산할 수 있다. 원하는 CRC 가 나오도록 임의 위치에 4바이트를 끼워 넣는 일도 연립 방정식 풀이로 끝난다. WEP 이 CRC-32 를 무결성 검사값으로 쓰고 스트림 암호로 덮었다가, 암호문의 비트를 뒤집고 CRC 차이를 같이 XOR 하는 방식으로 변조가 가능했던 것이 이 성질 때문이다.

용도는 다음과 같이 나뉜다. 전송·저장 중 우연한 손상 검출에는 CRC 를 쓴다. 다운로드 파일이 배포본과 같은지 확인하는 용도에는 SHA-256 같은 암호학적 해시를 쓴다. 제3자가 변조하지 못했음을 확인하려면 비밀 키가 들어간 HMAC 이나 서명이 필요하다. CRC 를 캐시 키나 중복 판정에 쓰는 것도 피한다. 32비트 출력은 생일 역설에 따라 약 7만 7천 개 항목에서 충돌 확률이 50% 에 이른다.

## 6. 변형과 사용처

CRC 는 다항식, 반사 여부, 초깃값, 최종 XOR 의 조합으로 정의되므로 "CRC-32" 라는 이름만으로는 알고리즘이 정해지지 않는다. 검사값으로 구분한다.

| 이름 | 다항식(정방향) | `"123456789"` 검사값 | 사용처 |
|---|---|---|---|
| CRC-32 (IEEE) | `0x04C11DB7` | `CBF43926` | 이더넷 FCS, gzip, ZIP, PNG |
| CRC-32C (Castagnoli) | `0x1EDC6F41` | `E3069283` | iSCSI, ext4 메타데이터, Kafka 레코드 배치, PostgreSQL WAL |
| Adler-32 | 다항식 아님 | `091E01DE` | zlib 스트림 |

CRC-32C 는 같은 32비트에서 더 긴 메시지까지 큰 최소 해밍 거리를 유지하도록 고른 다항식이고, x86 SSE4.2 의 `crc32` 명령과 ARMv8 CRC 확장이 이 다항식을 직접 계산한다. 저장 시스템과 메시지 브로커가 CRC-32C 를 택한 배경이다. 서로 다른 시스템의 값을 대조할 때 한쪽이 CRC-32, 다른 쪽이 CRC-32C 면 데이터가 멀쩡해도 값이 다르다.

gzip 파일은 끝 8바이트에 원본 데이터의 CRC-32 와 원본 길이(2^32 로 나눈 나머지)를 리틀 엔디언으로 적는다. `"123456789"` 를 압축한 결과의 마지막 8바이트는 다음과 같다.

```text
26 39 f4 cb  09 00 00 00
└ CRC-32 = 0xCBF43926 ┘ └ ISIZE = 9 ┘
```

압축 스트림의 비트 하나를 뒤집고 `GZIPInputStream` 으로 읽으면 끝까지 읽은 시점에 예외가 난다.

```text
java.util.zip.ZipException: Corrupt GZIP trailer
```

검증은 트레일러를 읽을 때 이뤄지므로 스트림을 끝까지 소비하지 않으면 손상을 모른 채 앞부분 데이터를 쓰게 된다. 앞부분만 읽고 닫는 코드는 무결성 검사를 건너뛴다.

## 7. Java API 사용

`java.util.zip` 의 `CRC32`, `CRC32C`(JDK 9 추가), `Adler32` 는 모두 `Checksum` 인터페이스를 구현한다. `update` 를 여러 번 호출해 증분 계산하고 `getValue` 로 읽는다.

```java
CRC32 c = new CRC32();
c.update(data, 0, 5);
c.update(data, 5, 4);
long v = c.getValue();
System.out.println(v + " " + (int) v + " " + Long.toHexString(v));
// 3421780262 -873187034 cbf43926
```

`getValue` 는 부호 없는 32비트 값을 `long` 에 담아 돌려준다. `int` 로 받으면 최상위 비트가 1 인 값이 음수가 되고, 이 값을 DB 의 `INTEGER` 컬럼이나 JSON 숫자로 내보낸 뒤 상대 시스템의 부호 없는 값과 비교하면 절반의 경우에 불일치가 난다. 저장은 `long`(DB 는 `BIGINT`) 또는 8자리 16진 문자열로 통일하고, `int` 에서 되돌릴 때는 `Integer.toUnsignedLong` 을 쓴다.

스트림을 읽으면서 계산하려면 `CheckedInputStream` 으로 감싼다.

```java
try (CheckedInputStream in = new CheckedInputStream(Files.newInputStream(path), new CRC32C())) {
	in.transferTo(out);
	long actual = in.getChecksum().getValue();
	if (actual != expected) {
		throw new IOException("checksum mismatch: " + Long.toHexString(actual));
	}
}
```

읽기와 계산이 한 번의 순회로 끝나므로 대용량 파일을 두 번 읽지 않는다. 다만 이 구조에서는 데이터가 이미 `out` 으로 나간 뒤에 불일치를 알게 된다. 임시 파일에 쓰고 검증이 끝난 뒤 원자적으로 이름을 바꾸는 식으로 "검증 전 데이터"가 소비되지 않게 한다. `Checksum` 구현체는 스레드 안전하지 않으므로 인스턴스를 스레드 간에 공유하지 않는다.

## 8. 진단 요약

| 증상 | 원인 | 조치 |
|---|---|---|
| 직접 구현 값이 `CBF43926` 과 다름 | 반사·초깃값·최종 XOR 누락, 또는 `>>` 사용 | 2절 구현과 항목별 대조, `>>>` 사용 |
| 양쪽 시스템 CRC 불일치(데이터 정상) | CRC-32 와 CRC-32C 혼용 | `"123456789"` 검사값으로 변형 식별 |
| 음수 체크섬 저장 | `getValue()` 를 `int` 로 축소 | `long`·16진 문자열, `Integer.toUnsignedLong` |
| `Corrupt GZIP trailer` | 압축 데이터 손상 또는 잘린 파일 | 재전송, 전송 구간의 텍스트 모드 변환 확인 |
| gzip 손상을 감지 못함 | 스트림을 끝까지 읽지 않음 | EOF 까지 소비 후 사용 |
| 변조된 파일이 CRC 검증 통과 | CRC 는 선형이라 위조 가능 | SHA-256 대조 또는 HMAC·서명 |
| 짧은 키에서 Adler-32 충돌 다발 | 짧은 입력에서 출력 분포가 좁음 | CRC-32C 또는 해시 함수로 교체 |

## 참고

- Ross N. Williams, A Painless Guide to CRC Error Detection Algorithms: https://www.zlib.net/crc_v3.txt
- RFC 1952, GZIP file format specification version 4.3: https://www.rfc-editor.org/rfc/rfc1952
- RFC 1950, ZLIB Compressed Data Format Specification (Adler-32): https://www.rfc-editor.org/rfc/rfc1950
- RFC 3720, iSCSI (CRC-32C): https://www.rfc-editor.org/rfc/rfc3720
- Java SE 21 API, java.util.zip.CRC32: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/zip/CRC32.html
- Java SE 21 API, java.util.zip.CRC32C: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/zip/CRC32C.html
- Philip Koopman, CRC Polynomial Zoo: https://users.ece.cmu.edu/~koopman/crc/
- Catalogue of parametrised CRC algorithms: https://reveng.sourceforge.io/crc-catalogue/
