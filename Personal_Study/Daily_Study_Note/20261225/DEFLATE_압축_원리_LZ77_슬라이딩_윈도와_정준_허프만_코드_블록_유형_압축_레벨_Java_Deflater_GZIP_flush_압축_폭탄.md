Notion 원본: https://www.notion.so/4415a06fd6d3818baf90d5eeb61bba6e

# DEFLATE 압축 원리: LZ77 슬라이딩 윈도와 정준 허프만 코드, 블록 유형, 압축 레벨의 비용, Java Deflater·GZIP 스트림의 flush 와 압축 폭탄 방어

> 2026-12-25 신규 주제 · 확장 대상: 자료구조&알고리즘(허프만 트리·해시 체인), WEB(Content-Encoding), JAVA(java.util.zip)

## 학습 목표

- LZ77 이 반복을 (길이, 거리) 쌍으로 바꾸는 과정을 구현하고 겹치는 복사를 복원한다.
- 부호 길이만으로 허프만 코드를 재구성하는 정준 코드를 계산한다.
- 압축 레벨, 입력 크기, 데이터 배치가 압축률과 속도에 주는 영향을 측정값으로 비교한다.
- `Deflater`, `GZIPOutputStream`, `Inflater` 의 종료·flush·크기 제한 처리를 코드로 작성한다.

## 1. 두 종류의 중복을 차례로 없앤다

gzip, zlib, PNG, ZIP, HTTP 의 `Content-Encoding: gzip` 은 모두 DEFLATE(RFC 1951)를 쓴다. DEFLATE 는 성격이 다른 두 기법을 이어 붙인다. LZ77 은 앞에 나온 문자열의 반복을 참조로 바꾸고, 허프만 부호화는 자주 나오는 기호에 짧은 비트를 준다.

둘 중 어느 쪽이 기여하는지는 데이터가 정한다. 사번·부서·근무일을 담은 JSON 배열 10만 건(8,613,905바이트)으로 재 보면 허프만만 쓴 결과가 5,108,164바이트, 둘을 함께 쓴 레벨 6 결과가 723,761바이트다. 바이트 빈도만으로 계산한 엔트로피 하한은 5,063,996바이트라 허프만 단독으로는 여기서 더 줄일 수 없다. 나머지는 필드 이름이 행마다 반복된다는 구조에서 나왔고, 그것을 잡는 쪽이 LZ77 이다. 수치는 Python 3.13 의 zlib 로 측정했다.

## 2. LZ77: 반복을 (길이, 거리)로 바꾼다

부호기는 지금 위치에서 시작하는 문자열이 최근 32,768바이트 안에 있었는지 찾는다. 3바이트 이상 일치하면 `(길이, 거리)` 를 내보내고, 없으면 문자를 그대로 내보낸다. 길이는 3~258, 거리는 1~32,768 이다.

```python
def lz(d, win=32768, mx=258):
    i, out, tab = 0, [], {}
    while i < len(d):
        bl = bo = 0
        for j in tab.get(d[i:i+3], [])[::-1]:      # 같은 3바이트로 시작하는 과거 위치
            if i - j > win: break
            l = 0
            while l < mx and i + l < len(d) and d[j+l] == d[i+l]: l += 1
            if l > bl: bl, bo = l, i - j
        n = bl if bl >= 3 else 1
        out.append((bl, bo) if bl >= 3 else chr(d[i]))
        for k in range(i, i + n): tab.setdefault(d[k:k+3], []).append(k)
        i += n
    return out

def unlz(o):
    b = bytearray()
    for x in o:
        if isinstance(x, str): b.append(ord(x))
        else:
            for _ in range(x[0]): b.append(b[-x[1]])   # 한 바이트씩 복사
    return bytes(b)
```

```python
lz(b"abcabcabcabcX")          # ['a', 'b', 'c', (9, 3), 'X']
lz(b"aaaaaaaaaa")             # ['a', (9, 1)]
lz(b"blah blah blah blah!")   # ['b', 'l', 'a', 'h', ' ', (14, 5), '!']
```

길이가 거리보다 길 수 있다. `(9, 1)` 은 "한 칸 앞에서 9바이트를 복사하라"는 뜻인데, 복사를 시작할 때는 원본이 1바이트뿐이다. 한 바이트씩 복사하면 방금 쓴 바이트가 다음 원본이 되어 연속 반복이 저절로 풀린다. 복호기를 `memcpy` 로 구현하면 이 겹침에서 깨진다. 세 입력 모두 `unlz(lz(s)) == s` 를 확인했다.

부호기가 느린 이유와 복호기가 빠른 이유도 여기서 보인다. 부호기는 후보 위치를 여러 개 비교하고, 복호기는 지시대로 복사만 한다. zlib 는 3바이트 해시로 과거 위치를 연결한 체인을 쓰고, 압축 레벨이 체인을 몇 개까지 따라갈지를 정한다.

## 3. 허프만 코드는 길이만 저장한다

허프만 알고리즘은 빈도가 낮은 두 노드를 반복해서 합쳐 접두사 코드를 만든다. `abracadabra` 의 빈도는 a 5, b 2, r 2, c 1, d 1 이다. 부호 길이는 a 가 1비트, 나머지가 3비트로 나왔고 총 23비트다. 엔트로피로 계산한 하한 22.44비트에 가깝고 ASCII 88비트보다 훨씬 짧다.

트리를 그대로 저장하면 오버헤드가 크다. DEFLATE 는 트리 대신 각 기호의 부호 길이만 저장하고, 양쪽이 같은 규칙으로 코드를 재구성한다. 이를 정준 허프만 코드라고 한다.

```python
def canonical(L):                 # L: 기호 -> 부호 길이
    code = prev = 0; out = {}
    for l, s in sorted((l, s) for s, l in L.items()):   # 길이순, 같은 길이는 기호순
        code <<= (l - prev)
        out[s] = format(code, f"0{l}b")
        code += 1; prev = l
    return out

canonical({'a': 1, 'b': 3, 'c': 3, 'd': 3, 'r': 3})
# {'a': '0', 'b': '100', 'c': '101', 'd': '110', 'r': '111'}
```

짧은 코드부터 번호를 매기고 길이가 늘 때 왼쪽으로 민다. 길이 배열이 같으면 결과가 하나로 정해지므로 길이만 보내면 충분하다. 부호 길이는 크래프트 부등식을 만족해야 하고, 위 예에서 `1/2 + 4 * 1/8 = 1` 로 빈틈없이 찬다. DEFLATE 는 부호 길이를 15비트로 제한해 복호 표의 크기를 묶는다.

실제 형식은 표를 두 개 쓴다. 하나는 리터럴 0~255, 블록 끝 256, 길이 257~285 를 한 알파벳으로 묶고, 다른 하나는 거리용이다. 리터럴과 길이가 한 표에 있어 복호기가 기호를 읽는 순간 둘을 구분한다.

## 4. 블록 유형 세 가지

출력은 블록의 연속이고 각 블록은 3비트 헤더로 시작한다. 첫 비트 `BFINAL` 이 마지막 블록 여부, 다음 두 비트 `BTYPE` 이 방식이다.

| BTYPE | 방식 | 쓰이는 경우 |
|---|---|---|
| 0 | 무압축 | 이미 압축됐거나 무작위인 데이터 |
| 1 | 고정 허프만 표 | 짧은 입력 (표를 보낼 필요 없음) |
| 2 | 동적 허프만 표 | 일반적인 입력 |

`b"a"` 를 압축하면 `4b0400` 3바이트, `BFINAL` 1, `BTYPE` 1 이다. `b"abracadabra"` 11바이트는 고정 표로 13바이트가 되어 오히려 커졌다. 3절에서 23비트라고 계산한 것은 최적 표가 공짜라고 가정한 값이고, 짧은 입력에서는 표를 실어 보내는 비용이 이득보다 크다.

무작위 10만 바이트는 100,057바이트가 되었다. 압축기가 무압축 블록을 골라 손해를 0.06% 로 막은 것이다. 모든 입력을 줄이는 무손실 압축은 존재할 수 없으므로 이 안전장치가 형식에 들어 있다. 반대로 0 으로 채운 1MiB 는 1,033바이트, 약 1,015배로 줄었다. 최대 길이 258 짜리 참조를 몇 비트로 표현하는 것이 한계라 DEFLATE 의 이론적 최대 비율은 약 1032:1 이다.

DEFLATE 자체에는 길이도 체크섬도 없다. zlib 은 2바이트 헤더와 Adler-32 를, gzip 은 10바이트 헤더와 CRC-32, 원본 길이 8바이트를 덧붙인다. 빈 입력의 gzip 이 20바이트인 이유다. HTTP 의 `deflate` 는 이름과 달리 zlib 형식을 뜻해 구현마다 혼선이 있었고, 실무에서는 `gzip` 을 쓴다.

## 5. 레벨을 올리면 부호화만 느려진다

1절의 JSON 8.6MB 를 레벨별로 압축한 결과다(3회 중 최솟값, 복원은 1회).

| 레벨 | 크기 | 비율 | 압축 | 복원 |
|---|---|---|---|---|
| 1 | 990,253 | 8.7 | 14ms | 10ms |
| 3 | 856,083 | 10.1 | 21ms | 6ms |
| 6 | 723,761 | 11.9 | 69ms | 5ms |
| 9 | 651,259 | 13.2 | 169ms | 5ms |

레벨 6 에서 9 로 가면 크기가 10% 줄고 시간은 2.4배가 된다. 복원 시간은 레벨과 거의 무관하다. 한 번 압축해 여러 번 내려받는 정적 파일은 빌드 때 최고 레벨로 만들어 두고, 요청마다 압축하는 API 응답은 1~6 을 쓴다. 이미 압축한 결과를 다시 압축하면 723,761 에서 723,928바이트로 늘었다. JPEG, PNG, ZIP 응답에 gzip 을 거는 것은 CPU 낭비다.

작은 응답은 이득이 없다. 같은 JSON 의 앞부분을 잘라 gzip 한 크기는 100바이트가 107, 1,000바이트가 230, 10,000바이트가 1,063이었다. 웹 서버의 최소 압축 크기 설정은 이 손익 분기를 반영한다.

## 6. 데이터 배치가 압축률을 바꾼다

LZ77 은 32KB 창 안의 반복만 본다. 같은 정보를 어떻게 늘어놓느냐가 결과를 좌우한다.

윈도를 줄이면 512바이트에서 1,198,710, 2KB 에서 757,648, 32KB 에서 723,430바이트였다. 이 데이터의 반복 주기는 한 행(약 86바이트)이라 2KB 만 되어도 대부분 잡힌다. 행이 길거나 반복이 멀리 떨어진 데이터에서는 창 크기의 영향이 더 커지고, zstd 나 brotli 가 더 큰 창으로 이득을 보는 지점이 된다.

행마다 따로 압축하면 반복을 볼 수 없다. 1,000행 85,158바이트를 행별로 압축한 합계는 89,390바이트로 원본보다 컸고, 이어 붙여 한 번에 압축하면 7,554바이트였다. 메시지 큐에서 배치 단위 압축이 메시지 단위 압축보다 효율적인 이유다. 행별 압축이 꼭 필요하면 미리 공유한 사전을 쓴다. 첫 20행을 사전으로 주면 합계가 25,691바이트로 줄었다. 사전은 압축 데이터에 포함되지 않으므로 양쪽이 같은 버전을 갖고 있어야 한다.

같은 JSON 을 열 단위(`{"empNo":[...],"deptCd":[...]}`)로 바꾸면 원문이 3,913,960바이트, 압축 후 545,667바이트로 행 단위보다 25% 작다. 비슷한 값이 모이면 반복과 빈도 편중이 모두 강해진다. 컬럼 지향 파일 형식의 압축률이 높은 이유와 같다.

## 7. Java 의 Deflater 와 GZIP 스트림

`Deflater` 는 버퍼가 찰 때까지만 출력하므로 `finished()` 가 참이 될 때까지 반복한다. 네이티브 메모리를 쓰므로 `end()` 를 반드시 부른다.

```java
Deflater deflater = new Deflater(Deflater.DEFAULT_COMPRESSION, true);   // true: 헤더 없는 raw DEFLATE
try {
	deflater.setInput(input);
	deflater.finish();
	byte[] buffer = new byte[8192];
	while (!deflater.finished()) {
		int count = deflater.deflate(buffer);
		output.write(buffer, 0, count);
	}
} finally {
	deflater.end();
}
```

`nowrap` 인자가 양쪽에서 맞아야 한다. raw 로 압축한 데이터를 `new Inflater()` 로 풀면 `incorrect header check` 가 난다.

잘린 입력은 예외가 아니다. 절반만 넣은 `Inflater` 는 11바이트를 돌려준 뒤 `inflate` 가 계속 `0` 을, `finished()` 는 `false`, `needsInput()` 은 `true` 를 반환했다. `while (!inflater.finished())` 만 도는 코드는 여기서 무한 루프에 빠진다. `inflate` 가 0 이고 `needsInput()` 이면 잘린 데이터로 처리하고 빠져나온다. `GZIPInputStream` 은 같은 상황에서 `EOFException: Unexpected end of ZLIB input stream` 을 던져 준다.

`GZIPOutputStream` 의 `flush()` 는 기본 설정에서 압축기 안에 쌓인 데이터를 내보내지 않는다. 12,000바이트를 쓰고 `flush()` 한 시점의 출력은 헤더 10바이트뿐이었고 `finish()` 후에 69바이트가 되었다. 서버 전송 이벤트처럼 중간 전달이 필요하면 생성자의 `syncFlush` 를 `true` 로 준다.

```java
GZIPOutputStream gzip = new GZIPOutputStream(output, 512, true);
gzip.write(event);
gzip.flush();      // 지금까지의 데이터가 실제로 나간다
```

동기 flush 는 `00 00 ff ff` 로 끝나는 빈 무압축 블록을 넣어 바이트 경계를 맞춘다. 창은 유지되므로 앞 내용을 계속 참조할 수 있다. 6절의 1,000행을 행마다 flush 하면 16,724바이트로, 한 번에 압축한 7,554 의 2.2배지만 행별 독립 압축 89,390 보다는 훨씬 작다.

## 8. 압축이 만드는 보안 문제

첫째는 압축 폭탄이다. 0 으로 채운 100MiB 는 101,941바이트로 압축되었다. 업로드 크기 제한 1MB 를 통과한 파일이 서버 메모리에서 1GB 로 불어날 수 있다. 헤더의 원본 길이는 공격자가 조작할 수 있으므로 실제로 푼 바이트를 세어 끊는다.

```java
static byte[] readLimited(InputStream in, int max) throws IOException {
	byte[] out = in.readNBytes(max + 1);
	if (out.length > max) {
		throw new IOException("decompressed size exceeds " + max);
	}
	return out;
}
```

상한 10,000,000 을 주고 위 폭탄을 풀면 예외로 끝났고, 정상 데이터 12,000바이트는 그대로 통과했다. ZIP 파일은 항목 수와 전체 합계에도 상한을 둔다.

둘째는 길이 유출이다. 비밀값과 공격자가 넣은 문자열이 한 응답에서 함께 압축되면, 추측이 맞을수록 반복이 길어져 결과가 짧아진다. `csrf=7f3a9c` 가 들어 있는 본문 뒤에 추측 값을 붙여 압축한 크기는 다음과 같았다.

| 추측 | 압축 크기 |
|---|---|
| `7f3a9c` (정답) | 50 |
| `7f3a00` | 52 |
| `7f0000` | 54 |
| `zqxwvy` | 56 |

TLS 는 내용을 숨기지만 길이는 숨기지 않으므로 이 차이가 관측된다. CRIME 과 BREACH 공격의 원리다. 신호에는 잡음이 있다. 같은 실험에서 `000000` 은 자체 반복 때문에 52바이트로 `7f3a00` 과 같았다. 실제 공격은 요청을 많이 보내 잡음을 걷어 낸다. 방어는 요청마다 CSRF 토큰을 난수로 마스킹하거나, 비밀값이 든 응답에 사용자 입력을 반영하지 않거나, 그 응답만 압축을 끄는 것이다. Spring Security 6 은 기본으로 토큰을 마스킹한다.

## 9. 적용 판단

| 상황 | 권장 |
|---|---|
| API JSON 응답 | gzip 1~6, 1KB 안팎 미만은 제외 |
| 정적 자산 | 빌드 때 최고 레벨로 사전 압축 |
| 이미지·동영상·ZIP | 압축하지 않음 |
| 작은 메시지 다수 | 배치 압축 또는 공유 사전 |
| 스트리밍 응답 | `syncFlush`, flush 횟수 최소화 |
| 외부에서 받은 압축 파일 | 푼 크기·항목 수 상한 |
| Base64 로 감싼 바이너리 | 감싸기 전에 압축 |

마지막 항목은 순서 문제다. 무작위 10만 바이트를 Base64 로 바꾸면 133,336바이트이고 이를 압축하면 100,463바이트로 원래 크기로 돌아갈 뿐이다. 허프만이 6비트 정보를 담은 8비트 문자를 다시 6비트로 줄이는 것이다. 압축 가능한 원본이라면 Base64 가 3바이트 경계로 반복을 흐트러뜨리므로 먼저 압축하고 나중에 감싼다.

## 참고

- RFC 1951, DEFLATE Compressed Data Format Specification version 1.3: https://datatracker.ietf.org/doc/html/rfc1951
- RFC 1950, ZLIB Compressed Data Format Specification version 3.3: https://datatracker.ietf.org/doc/html/rfc1950
- RFC 1952, GZIP file format specification version 4.3: https://datatracker.ietf.org/doc/html/rfc1952
- RFC 9110, HTTP Semantics, 8.4.1 Content Codings: https://www.rfc-editor.org/rfc/rfc9110#section-8.4.1
- zlib Technical Details (최대 압축 비율): https://zlib.net/zlib_tech.html
- Java SE 21 API, java.util.zip.Deflater: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/zip/Deflater.html
- Ziv, Lempel, "A Universal Algorithm for Sequential Data Compression", IEEE Transactions on Information Theory, 1977
- Huffman, "A Method for the Construction of Minimum-Redundancy Codes", Proceedings of the IRE, 1952
