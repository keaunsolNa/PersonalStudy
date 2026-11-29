Notion 원본: https://www.notion.so/4275a06fd6d3816ab97ae1327c8d9eae

# Base64 인코딩의 비트 구조: 3바이트 → 4문자 변환과 패딩 규칙, URL-safe·MIME 변형, Java Base64 디코더의 엄격성과 Node.js 의 관대함, 크기 계산, 스트리밍 청크 경계, 비정규 인코딩

> 2026-11-28 신규 주제 · 확장 대상: WEB(HTTP 헤더·데이터 URI), JAVA(java.util.Base64), 통신_네트워크(전송 인코딩)

## 학습 목표

- 3바이트 입력을 6비트 단위 4문자로 변환하는 과정을 비트 단위로 계산하고 패딩 개수를 입력 길이로 결정한다
- Basic·URL-safe·MIME 세 변형의 알파벳·줄바꿈·패딩 차이를 Java 인코더 출력으로 비교한다
- Java 디코더가 거부하는 입력과 Node.js 가 조용히 받아들이는 입력을 예외 메시지로 구분한다
- 인코딩 후 크기를 공식으로 계산하고, 청크 단위 인코딩에서 경계를 3바이트 배수로 맞춰야 하는 이유를 재현한다

## 1. 변환 단위: 24비트를 6비트 넷으로

Base64 는 바이트 3개(24비트)를 6비트 4개로 나누고, 각 6비트 값(0~63)을 64개 문자 중 하나로 바꾼다. 알파벳은 `A–Z`(0~25), `a–z`(26~51), `0–9`(52~61), `+`(62), `/`(63) 이다. 문자열 `Man` 을 손으로 변환하면 다음과 같다.

| 단계 | 값 |
| --- | --- |
| 바이트(16진) | `4d 61 6e` |
| 비트열 | `01001101 01100001 01101110` |
| 6비트 분할 | `010011 010110 000101 101110` |
| 십진 | 19, 22, 5, 46 |
| 문자 | `T`, `W`, `F`, `u` |

OpenJDK 21.0.13 의 `Base64.getEncoder().encodeToString("Man".getBytes())` 는 `TWFu` 를 반환했고 `HexFormat.of().formatHex("Man".getBytes())` 는 `4d616e` 였다. 경계값도 확인된다. `{0, 0, 0}` 은 `AAAA`, `{0xff, 0xff, 0xff}` 는 `////` 다.

Base64 는 암호화가 아니고 압축도 아니다. 키가 없으며 누구나 되돌릴 수 있다. JWT 의 헤더 `eyJhbGciOiJIUzI1NiJ9` 를 `Base64.getUrlDecoder()` 로 디코딩하면 `{"alg":"HS256"}` 이 그대로 나온다. 페이로드도 같은 방식이므로 JWT 에 넣은 값은 서명으로 위변조만 막을 뿐 내용은 공개된다. HTTP Basic 인증의 `Authorization: Basic ...` 값도 `사용자:비밀번호` 를 Base64 로 바꾼 것뿐이라 TLS 없이는 평문 전송과 같다.

## 2. 패딩: 입력 길이를 3으로 나눈 나머지

입력이 3의 배수가 아니면 마지막 그룹의 비트가 모자란다. 모자란 비트는 0 으로 채우고, 출력 길이를 4의 배수로 맞추기 위해 `=` 를 붙인다.

| 입력 | 마지막 그룹 바이트 수 | 인코딩 | 패딩 제거 |
| --- | --- | --- | --- |
| `M` | 1 | `TQ==` | `TQ` |
| `Ma` | 2 | `TWE=` | `TWE` |
| `Man` | 3 | `TWFu` | `TWFu` |
| `Many` | 1 | `TWFueQ==` | `TWFueQ` |

1바이트(8비트)는 6비트 문자 2개(12비트)가 필요하고 뒤 4비트가 0 으로 채워진다. 2바이트(16비트)는 문자 3개(18비트)에 뒤 2비트가 0 이다. 패딩 문자는 정보를 담지 않는다. 패딩을 뺀 길이를 4 로 나눈 나머지가 2 이면 1바이트, 3 이면 2바이트가 남았다는 것을 알 수 있기 때문이다. 나머지가 1 인 길이는 유효한 인코딩이 아니다. 문자 하나(6비트)로는 바이트 하나를 만들 수 없다.

그래서 패딩 생략 형식이 존재한다. `Base64.getEncoder().withoutPadding()` 이 표의 마지막 열을 출력했다. JWT(RFC 7515)는 URL-safe 알파벳에 패딩을 생략하도록 규정한다. Java 디코더는 패딩이 없는 입력도 받는다. `decode("TWE")` 와 `decode("TWE=")` 는 모두 `Ma` 를 반환했고 `decode("TQ")` 는 `M` 이었다. 반면 잘못된 패딩은 거부한다.

| 입력 | 결과 |
| --- | --- |
| `TWE==` | `IllegalArgumentException: Input byte array has incorrect ending byte at 4` |
| `T` | `IllegalArgumentException: Input byte[] should at least have 2 bytes for base64 bytes` |
| `TWFu=TWFu` | `IllegalArgumentException: Input byte array has wrong 4-byte ending unit` |

## 3. 세 가지 변형

`java.util.Base64` 는 RFC 4648 의 Basic 과 URL-safe, RFC 2045 의 MIME 세 가지를 제공한다. 차이는 62·63번 문자와 줄바꿈이다.

| 변형 | 62, 63번 문자 | 줄바꿈 | 디코더가 알파벳 외 문자를 만나면 |
| --- | --- | --- | --- |
| Basic (`getEncoder`) | `+`, `/` | 없음 | 예외 |
| URL-safe (`getUrlEncoder`) | `-`, `_` | 없음 | 예외 |
| MIME (`getMimeEncoder`) | `+`, `/` | 76자마다 `\r\n` | 무시 |

바이트 `{0xfb, 0xff, 0xbe}` 는 6비트 값이 62, 63, 62, 62 가 되도록 고른 입력이다. Basic 인코더는 `+/++`, URL-safe 인코더는 `-_--` 를 출력했다. 두 디코더는 서로의 알파벳을 받지 않는다. `Base64.getDecoder().decode("-_--")` 는 `Illegal base64 character 2d`, `Base64.getUrlDecoder().decode("+/++")` 는 `Illegal base64 character 2b` 를 던졌다. 메시지의 `2d`, `2b` 는 문제 문자의 16진 코드다. 다른 시스템이 만든 토큰을 디코딩하다 이 예외를 만나면 알파벳 불일치를 먼저 의심한다.

URL-safe 변형이 필요한 이유는 Basic 알파벳이 URL 에서 다른 의미를 갖기 때문이다. `URLEncoder.encode("+/++", "UTF-8")` 은 `%2B%2F%2B%2B` 로 길이가 3배가 되고, 인코딩 없이 쿼리 문자열에 넣으면 수신 측이 `+` 를 공백으로 해석한다. `URLDecoder.decode("a+b/c=", "UTF-8")` 은 `a b/c=` 를 반환했다. 쿼리 파라미터로 받은 Base64 값이 디코딩에 실패하고 값 안에 공백이 보인다면 이 경로로 `+` 가 손상된 것이다. 패딩 `=` 도 쿼리 문자열의 키·값 구분자와 겹치므로 URL 에 싣는 값은 URL-safe 알파벳에 패딩 생략을 함께 쓰는 것이 일반적이다.

MIME 변형은 이메일 본문용이다. 100바이트를 인코딩한 결과는 Basic 136자, MIME 138자였고 MIME 출력은 76번째 문자 뒤에 `\r\n` 이 들어가 두 줄이 됐다. MIME 디코더는 알파벳 밖의 문자를 건너뛴다. `getMimeDecoder().decode("TWFu\r\nTW Fu!")` 는 줄바꿈·공백·느낌표를 무시하고 `ManMan` 을 반환했다. PEM 인증서나 `base64` 명령의 기본 출력처럼 줄바꿈이 섞인 입력을 Basic 디코더에 넣으면 `Illegal base64 character a` (0x0a, LF) 로 실패한다. 끝에 공백이 하나 붙은 `"TWFu "` 도 `Illegal base64 character 20` 이다. 설정 파일이나 환경 변수에서 읽은 값은 `strip()` 한 뒤 디코딩하고, 줄바꿈이 섞일 수 있는 입력은 MIME 디코더를 쓴다. 다만 MIME 디코더는 손상된 입력도 조용히 받아들이므로 무결성 검증이 필요한 값에는 쓰지 않는다.

## 4. 런타임별 엄격성 차이

같은 입력을 Node.js 22 에서 디코딩하면 결과가 다르다.

| 입력 | Java Basic 디코더 | Node.js `Buffer.from(s, "base64")` | Node.js `atob(s)` |
| --- | --- | --- | --- |
| `TWE` (패딩 없음) | `Ma` | `Ma` | `Ma` |
| `TW\nFu!!` | 예외 | `Man` | 미실행 |
| `-_--` | 예외 | 바이트 `fb ff be` | `InvalidCharacterError` |

`Buffer.from` 은 알파벳 밖 문자를 무시하고 URL-safe 문자도 Basic 과 섞어 받는다. 예외를 던지지 않으므로 손상된 입력이 다른 바이트열로 디코딩된 채 다음 단계로 넘어간다. 서명 검증 전에 디코딩하는 코드라면 검증 단계에서 걸리지만, 그렇지 않은 경로에서는 입력을 정규식으로 먼저 검사해야 한다. `atob` 은 WHATWG 의 forgiving-base64 알고리즘을 따르며 URL-safe 문자를 거부했다.

`btoa` 는 문자열의 각 문자를 1바이트로 취급하므로 코드 포인트가 255 를 넘는 문자가 있으면 실패한다. `btoa("한글")` 은 `InvalidCharacterError: Invalid character` 를 던졌다. 문자열을 Base64 로 바꾸는 일은 항상 두 단계다. 먼저 문자 인코딩으로 바이트를 만들고, 그 바이트를 Base64 로 바꾼다. 첫 단계의 선택에 따라 결과가 달라진다.

```java
Base64.getEncoder().encodeToString("한글".getBytes(StandardCharsets.UTF_8));
Base64.getEncoder().encodeToString("한글".getBytes(Charset.forName("MS949")));
```

첫 줄은 `7ZWc6riA`, 둘째 줄은 `x9Gx2w==` 다. Node.js 의 `Buffer.from("한글").toString("base64")` 는 UTF-8 을 기본으로 써서 `7ZWc6riA` 를 반환했다. Java 의 `getBytes()` 를 인자 없이 쓰면 JDK 17 이하에서는 플랫폼 기본 문자셋을 따르므로 Windows 한글 환경에서 MS949 바이트가 만들어질 수 있다(JDK 18 부터 기본값이 UTF-8, JEP 400). 송신과 수신이 다른 문자셋을 쓰면 Base64 디코딩은 성공하고 그 뒤 문자열 변환에서 글자가 깨진다. 문자셋은 항상 명시한다.

Node.js 22.23 에는 `Uint8Array.prototype.toBase64` 가 없었다(`typeof` 결과 `undefined`). 브라우저와 서버에서 같은 코드를 쓰려면 런타임 지원 여부를 확인하고 `Buffer` 또는 폴리필로 대체한다.

## 5. 크기 계산

n 바이트의 인코딩 길이는 패딩 포함 `4 × ceil(n / 3)`, 패딩 생략 `ceil(4n / 3)` 이다.

| 입력 바이트 | 패딩 포함 | 패딩 생략 |
| --- | --- | --- |
| 1 | 4 | 2 |
| 2 | 4 | 3 |
| 3 | 4 | 4 |
| 100 | 136 | 134 |
| 1,000 | 1,336 | 1,334 |
| 1,000,000 | 1,333,336 | 1,333,334 |

증가율은 약 33.3% 다. MIME 변형은 76자마다 2바이트가 더 붙어 약 36.8% 가 된다. 이 수치가 설계에 영향을 주는 지점은 다음과 같다.

- JSON 본문에 파일을 Base64 로 싣는 API 는 요청 크기 제한을 원본 크기의 4/3 배 이상으로 잡아야 한다. 10MB 파일은 약 13.4MB 문자열이 된다. 서버는 이 문자열과 디코딩한 바이트 배열을 동시에 메모리에 올리므로 파일 한 건당 원본의 2.3배 이상을 쓴다. 큰 파일은 multipart 나 사전 서명 URL 업로드가 적합하다.
- 데이터 URI(`data:image/png;base64,...`)로 이미지를 HTML·CSS 에 넣으면 요청 수는 줄지만 전송량이 33% 늘고 별도 캐싱이 되지 않는다. 수 KB 이하의 아이콘에 한정하는 것이 일반적이다.
- 고정 길이 키의 표현 길이를 비교하면 32바이트 값은 Base64 44자, URL-safe 패딩 생략 43자, 16진수 64자였다. DB 컬럼 길이를 정할 때 이 값을 쓴다.

이중 인코딩도 크기로 드러난다. `Man` 을 두 번 인코딩하면 `VFdGdQ==` 가 되고, 한 번 디코딩한 결과가 `TWFu` 처럼 다시 Base64 로 보이는 문자열이면 송신 측이 두 번 인코딩한 것이다. 크기가 원본의 약 1.78배(4/3 의 제곱)인지로도 확인할 수 있다.

## 6. 스트리밍과 청크 경계

Base64 는 3바이트 단위로 독립적이다. 청크를 따로 인코딩해 이어 붙이려면 마지막을 제외한 모든 청크가 3의 배수 길이여야 한다.

```java
Base64.Encoder e = Base64.getEncoder();
String bad = e.encodeToString("Ma".getBytes()) + e.encodeToString("n".getBytes());
String ok = e.encodeToString("Man".getBytes()) + e.encodeToString("y".getBytes());
```

`bad` 는 `TWE=bg==` 이고 디코딩하면 `Input byte array has incorrect ending byte at 4` 로 실패했다. 중간에 패딩이 끼어들었기 때문이다. `ok` 는 `TWFueQ==` 로 `Many` 전체를 한 번에 인코딩한 것과 같았다. 파일을 버퍼 단위로 읽어 인코딩할 때 버퍼 크기를 3의 배수(예: 3 × 1024)로 잡으면 이 조건이 만족된다. 디코딩 쪽은 4의 배수 문자 단위로 끊는다.

경계를 직접 관리하지 않으려면 `Encoder.wrap(OutputStream)` 을 쓴다. 래핑된 스트림은 3바이트가 차지 않은 나머지를 내부에 보관한다.

```java
ByteArrayOutputStream out = new ByteArrayOutputStream();
OutputStream os = Base64.getEncoder().wrap(out);
os.write("Many".getBytes());
os.flush();
```

`flush()` 직후 `out` 의 내용은 `TWFu` 였고 `os.close()` 를 호출한 뒤에야 `TWFueQ==` 가 됐다. 마지막 그룹과 패딩은 `close()` 에서 기록된다. `close()` 를 빠뜨리면 끝이 잘린 출력이 만들어지고, 길이가 우연히 3의 배수인 테스트 데이터에서는 드러나지 않는다. try-with-resources 로 닫는다. `"Ma"`, `"n"`, `"y"` 를 세 번에 나눠 `write` 해도 닫은 뒤 결과는 `TWFueQ==` 로 같았다.

## 7. 비정규 인코딩

1바이트 입력의 둘째 문자는 하위 4비트가 0 이어야 한다. 디코더가 이 비트를 검사하지 않으면 서로 다른 문자열이 같은 바이트로 디코딩된다.

```java
Base64.getDecoder().decode("TQ==");
Base64.getDecoder().decode("TR==");
```

둘 다 `[77]` 을 반환했다. `Q` 는 16(`010000`), `R` 은 17(`010001`) 이고 버려지는 하위 비트만 다르다. 디코딩한 값을 다시 인코딩하면 `TQ==` 가 나온다. RFC 4648 3.5절은 디코더가 이런 입력을 거부할 수 있다고만 하고 강제하지 않으며, `java.util.Base64` 는 받아들인다.

이 성질은 Base64 문자열 자체를 식별자로 쓸 때 문제가 된다. 토큰 문자열을 그대로 캐시 키, 차단 목록 키, 중복 요청 판정 키로 쓰면 한 문자만 바꾼 변형이 같은 바이트로 디코딩되면서 키는 달라진다. 패딩 유무(`TQ` 와 `TQ==`)도 같은 변형을 만든다. 키로 쓸 값은 디코딩한 바이트 또는 디코딩 후 재인코딩한 정규 문자열로 만든다. 서명 검증은 디코딩된 바이트에 대해 수행하되, 비교는 문자열이 아닌 바이트 배열에 `MessageDigest.isEqual` 을 쓴다.

## 8. 점검표

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| `Illegal base64 character 2d` 또는 `5f` | URL-safe 입력을 Basic 디코더로 처리 | `getUrlDecoder` |
| `Illegal base64 character a` 또는 `20` | 줄바꿈·공백 포함 | `strip()` 또는 `getMimeDecoder` |
| 쿼리 파라미터 값에 공백이 섞임 | `+` 가 공백으로 해석 | URL-safe 변형 사용 또는 퍼센트 인코딩 |
| 디코딩은 되는데 한글이 깨짐 | 바이트 변환 문자셋 불일치 | 양쪽 모두 UTF-8 명시 |
| 디코딩 결과가 다시 Base64 문자열 | 이중 인코딩 | 송신 측 인코딩 단계 확인 |
| 출력 끝이 잘림 | `wrap` 스트림 미종료 | try-with-resources |
| 청크 결합 후 디코딩 실패 | 청크 경계가 3바이트 배수가 아님 | 버퍼 크기를 3의 배수로 |
| 같은 토큰이 다른 키로 저장됨 | 비정규 인코딩·패딩 차이 | 디코딩 바이트 기준으로 키 생성 |

## 참고

- RFC 4648, The Base16, Base32, and Base64 Data Encodings: https://www.rfc-editor.org/rfc/rfc4648
- RFC 2045, MIME Part One (6.8 Base64 Content-Transfer-Encoding): https://www.rfc-editor.org/rfc/rfc2045
- RFC 7515, JSON Web Signature (Appendix C, base64url without padding): https://www.rfc-editor.org/rfc/rfc7515
- RFC 2397, The "data" URL scheme: https://www.rfc-editor.org/rfc/rfc2397
- Java SE 21 API, java.util.Base64: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Base64.html
- JEP 400, UTF-8 by Default: https://openjdk.org/jeps/400
- Node.js Documentation, Buffers and character encodings: https://nodejs.org/api/buffer.html#buffers-and-character-encodings
- WHATWG Infra Standard, forgiving-base64 decode: https://infra.spec.whatwg.org/#forgiving-base64-decode
- MDN, Window.btoa() (The Unicode problem): https://developer.mozilla.org/en-US/docs/Web/API/Window/btoa
