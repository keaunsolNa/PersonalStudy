Notion 원본: https://www.notion.so/42a5a06fd6d38130a0a7e059cbc052aa

# URL 퍼센트 인코딩: RFC 3986 예약·비예약 문자와 컴포넌트별 규칙, application/x-www-form-urlencoded 의 + 와 %20, Java URLEncoder·URI·URLDecoder 차이, JavaScript encodeURI·encodeURIComponent·URLSearchParams, 이중 인코딩과 문자셋 불일치 진단

> 2026-12-03 신규 주제 · 확장 대상: WEB(URL 구조), REST_API(쿼리 파라미터), Network(HTTP 요청 라인)

## 학습 목표

- 퍼센트 인코딩이 문자가 아닌 바이트에 적용된다는 점을 UTF-8 과 MS949 결과 비교로 확인한다.
- RFC 3986 문자 분류를 구분하고, 컴포넌트마다 인코딩 대상이 달라지는 이유를 정리한다.
- Java 와 JavaScript 인코딩 API 의 출력 차이를 실행 결과로 비교한다.
- `+` 유실, 이중 인코딩(`%2520`), 문자셋 불일치를 증상으로 구분한다.

출력은 모두 JDK 21.0.13(`java -Dstdout.encoding=UTF-8`), Node v22.23.5 에서 실행한 결과이고, 실행하지 못한 내용은 "미검증" 으로 표시했다.

## 1. 퍼센트 인코딩은 바이트 단위 연산이다

`%XX` 는 문자 하나가 아니라 옥텟 하나다. 문자열을 어떤 문자셋으로 바이트화했는지가 결과를 결정한다. `한` 은 UTF-8 로 `ED 95 9C` 3바이트, MS949(CP949)·EUC-KR 로 `C7 D1` 2바이트다. `é` 는 UTF-8 로 `%C3%A9` 이고 CP949 에는 없는 문자다.

`encodeURIComponent` 는 UTF-8 고정이지만 Java `URLEncoder`·`URLDecoder` 는 문자셋을 인자로 받는다.

```java
import java.net.URLDecoder;
import java.net.URLEncoder;
import java.nio.charset.Charset;
import java.nio.charset.StandardCharsets;

public class EncoderDemo {
	public static void main(String[] args) {
		Charset utf8 = StandardCharsets.UTF_8;
		Charset ms949 = Charset.forName("MS949");

		System.out.println(URLEncoder.encode("한글", utf8));
		System.out.println(URLEncoder.encode("한글", ms949));
		System.out.println(URLDecoder.decode("%ED%95%9C%EA%B8%80", ms949));
		System.out.println(URLDecoder.decode("%C7%D1%B1%DB", utf8));

		System.out.println(URLEncoder.encode("a b*c~d+e/f-_.", utf8));
		System.out.println(encodeComponent("a b*c~d+e/f"));
		System.out.println(URLDecoder.decode("a+b%2Bc%20d", utf8));
		System.out.println(URLDecoder.decode("%ED%95", utf8).length());
		for (String broken : new String[] {"100%", "%zz"}) {
			try {
				URLDecoder.decode(broken, utf8);
			} catch (IllegalArgumentException e) {
				System.out.println(e.getMessage());
			}
		}
	}

	static String encodeComponent(String value) {
		return URLEncoder.encode(value, StandardCharsets.UTF_8)
			.replace("+", "%20")
			.replace("*", "%2A")
			.replace("%7E", "~");
	}
}
```

```text
%ED%95%9C%EA%B8%80
%C7%D1%B1%DB
�븳湲�
�ѱ�
a+b*c%7Ed%2Be%2Ff-_.
a%20b%2Ac~d%2Be%2Ff
a b+c d
1
URLDecoder: Incomplete trailing escape (%) pattern
URLDecoder: Illegal hex characters in escape (%) pattern - Error at index 0 in: "zz"
```

3~4번째 줄의 깨진 모양이 진단 단서다. UTF-8 바이트를 MS949 로 읽으면 낯선 한글·한자가, MS949 바이트를 UTF-8 로 읽으면 대체 문자(U+FFFD)가 나온다. 한글 한 글자가 `%XX` 3개면 UTF-8, 2개면 MS949/EUC-KR 이다.

## 2. RFC 3986 문자 분류와 컴포넌트별 안전 집합

| 분류 | 문자 | 성격 |
| --- | --- | --- |
| unreserved | `A-Z a-z 0-9 - . _ ~` | 인코딩할 필요가 없다. `%7E` 와 `~` 는 동등하다 |
| gen-delims | `: / ? # [ ] @` | 스킴·권한·경로·쿼리·프래그먼트의 경계 |
| sub-delims | `! $ & ' ( ) * + , ; =` | 컴포넌트 내부에서 구분자로 쓸 수 있는 문자 |

예약 문자는 구분자로 쓰면 그대로 두고 데이터로 쓰면 인코딩한다. 어떤 문자가 구분자인지는 컴포넌트마다 다르므로 안전 집합은 하나로 정해지지 않는다.

| 컴포넌트 | 문법상 그대로 올 수 있는 문자 | 데이터일 때 인코딩할 문자 |
| --- | --- | --- |
| path segment | unreserved, sub-delims, `:` `@` | `/` `?` `#` `%` 공백, 비 ASCII |
| query | 위 문자 + `/` `?` | `#` `%` 공백. 키·값 안의 `&` `=` `+` 는 form 관례 때문에 인코딩 |
| fragment | query 와 동일 | `#` `%` 공백 |

`&` 와 `=` 는 RFC 3986 문법에서 의미가 없고, 키-값 구조는 form-urlencoded 관례가 부여한다. URL 전체를 인코딩하는 함수로는 값 안의 `&` 를 보호할 수 없으므로 값 단위로 인코딩한 뒤 조립한다.

## 3. application/x-www-form-urlencoded 의 + 와 %20

공백을 `+` 로 적는 규칙은 HTML 폼 직렬화에만 있고, RFC 3986 에서 `+` 는 sub-delim 일 뿐이다. 그런데 서버는 대개 쿼리 문자열을 form 규칙으로 파싱하므로 데이터인 `+` 를 인코딩하지 않으면 공백이 된다.

```javascript
const raw = "tz=2026-12-03T10:00:00+09:00&sig=ab+/cd==";
console.log(JSON.stringify([...new URLSearchParams(raw)]));
console.log(new URLSearchParams({tz: "+09:00", sig: "ab+/cd=="}).toString());
console.log(new URLSearchParams({q: "a b*c~d-_.!'()한"}).toString());
console.log(decodeURIComponent("a+b%2Bc%20d"));
```

```text
[["tz","2026-12-03T10:00:00 09:00"],["sig","ab /cd=="]]
tz=%2B09%3A00&sig=ab%2B%2Fcd%3D%3D
q=a+b*c%7Ed-_.%21%27%28%29%ED%95%9C
a+b+c d
```

오프셋 `+09:00` 은 ` 09:00` 이 되어 날짜 파싱이 실패하고, Base64 의 `+` 는 공백이 되어 서명 검증이 실패한다. 값은 `%2B` 로 보내고, Base64 는 URL-safe 변형(`-`, `_`)을 쓴다. 마지막 줄처럼 `decodeURIComponent` 는 `+` 를 공백으로 바꾸지 않는다. 경로의 `+` 는 항상 리터럴이고 경로의 공백은 `%20` 이어야 한다.

## 4. Java URLEncoder 와 URLDecoder

`URLEncoder` 는 URL 인코더가 아니라 form-urlencoded 인코더다. 1절 출력 5번째 줄에서 공백은 `+`, `*` 는 그대로, `~` 는 `%7E`, `+` 는 `%2B`, `/` 는 `%2F` 다. 그대로 두는 문자는 영숫자와 `- _ . *` 뿐이며 `!'()&=?#:@` 는 모두 인코딩된다. unreserved 와 비교하면 `*` 가 더 있고 `~` 가 빠진다.

쿼리 값에서는 이 차이가 무해하다. 문제는 경로 세그먼트와 서명 계산이다. 경로의 `a+b` 는 리터럴 `+` 로 해석되고, RFC 3986 방식 인코딩을 서명 기준으로 삼는 프로토콜에서는 `+`, `*`, `%7E` 를 보정해야 한다(`encodeComponent`, 6번째 줄).

`URLDecoder` 는 `+` 를 무조건 공백으로 바꾼다. 컨테이너가 이미 디코딩한 파라미터를 다시 넣으면 정상 전달된 `+` 까지 공백이 된다. 형식이 깨진 `%`(`100%`, `%zz`)는 `IllegalArgumentException` 이고, 형식은 맞지만 문자셋에 맞지 않는 바이트(`%ED%95`)는 예외 없이 U+FFFD 한 글자가 된다.

## 5. java.net.URI: 생성자에 따라 인코딩 여부가 다르다

단일 인자 생성자와 `URI.create` 는 이미 인코딩된 문자열을 파싱만 한다. 다중 인자 생성자는 각 컴포넌트에서 허용되지 않는 문자를 인코딩(quote)한다.

```java
import java.net.URI;
import java.net.URISyntaxException;

public class UriDemo {
	public static void main(String[] args) throws URISyntaxException {
		try {
			URI.create("http://h/a b");
		} catch (IllegalArgumentException e) {
			System.out.println(e.getMessage());
		}
		System.out.println(new URI("http", "h", "/a b/한%", "q=a b&r=1+1", null).toASCIIString());
		System.out.println(new URI("http", "h", "/a%20b", "q=%ED%95%9C", null));
		System.out.println(new URI("http", "h", "/p", "q=a&b=c#d", null));

		URI parsed = new URI("http://h/a%20b/%ED%95%9C%2Fx?q=%ED%95%9C%26a+b");
		System.out.println(parsed.getRawPath() + " -> " + parsed.getPath());
		System.out.println(parsed.getRawQuery() + " -> " + parsed.getQuery());

		System.out.println(new URI("http://h/%2f").equals(new URI("http://h/%2F")));
		System.out.println(new URI("http://h/%7Euser").equals(new URI("http://h/~user")));
	}
}
```

```text
Illegal character in path at index 10: http://h/a b
http://h/a%20b/%ED%95%9C%25?q=a%20b&r=1+1
http://h/a%2520b?q=%25ED%2595%259C
http://h/p?q=a&b=c%23d
/a%20b/%ED%95%9C%2Fx -> /a b/한/x
q=%ED%95%9C%26a+b -> q=한&a+b
true
false
```

`URI.create` 는 공백, `{`, 세로선에서 `IllegalArgumentException` 을 던지고, `new URI("http://h/100%")` 는 `URISyntaxException: Malformed escape pair` 다. 한글은 통과하며 `toASCIIString()` 을 호출해야 `%ED%95%9C` 로 바뀐다.

다중 인자 생성자의 함정은 세 가지다. `%` 를 항상 `%25` 로 바꾸므로 인코딩된 문자열을 넘기면 `%20` 이 `%2520` 이 된다(3번째 줄). 쿼리를 통째로 받아서 값 안의 `&`, `=`, `+` 를 인코딩하지 않는다(`q=a&b=c#d` 에서 `#` 만 `%23`). `+` 를 그대로 두므로 form 규칙 서버에서 `1+1` 은 `1 1` 이 된다. 값을 먼저 인코딩하고 단일 인자 생성자로 조립하는 편이 안전하다.

`getPath()` 는 디코딩된 값, `getRawPath()` 는 원문이다. `%2F` 가 풀린 `/a b/한/x` 는 세그먼트 경계를 잃었다. 분리는 raw 값에서 하고 디코딩은 조각별로 한다. `getQuery()` 도 마찬가지다.

Spring `UriComponentsBuilder` 는 `encode()` 를 먼저 호출하면 URI 변수 값을 예약 문자까지 인코딩하고, `build(true)` 는 이미 인코딩된 입력임을 선언한다. 미검증(공식 문서 기준)이다.

## 6. JavaScript: encodeURI, encodeURIComponent, URLSearchParams, URL

```javascript
const show = (label, fn) => {
	try {
		console.log(label, fn());
	} catch (e) {
		console.log(label, `${e.name}: ${e.message}`);
	}
};
const text = "a b;/?:@&=+$,#-_.!~*'()한";
show("encodeURI         ", () => encodeURI(text));
show("encodeURIComponent", () => encodeURIComponent(text));

const url = new URL("http://h/a b/한'\"<>`{}?q=a b'\"<>`{}#f g'\"<>`{}");
show("path ", () => url.pathname);
show("query", () => url.search);
show("hash ", () => url.hash);
show("setter", () => {
	const u = new URL("http://h/");
	u.pathname = "/a b/c?d#e";
	u.search = "q=a b+c";
	u.searchParams.set("tz", "+09:00");
	return u.href;
});
show("dots", () => new URL("http://h/a/%2e%2e/b/%2F").href);

show("lone %", () => decodeURIComponent("100%"));
show("cp949 ", () => decodeURIComponent("%C7%D1%B1%DB"));
show("lenient", () => JSON.stringify([...new URLSearchParams("a=100%&c=%C7%D1")]));
```

```text
encodeURI          a%20b;/?:@&=+$,#-_.!~*'()%ED%95%9C
encodeURIComponent a%20b%3B%2F%3F%3A%40%26%3D%2B%24%2C%23-_.!~*'()%ED%95%9C
path  /a%20b/%ED%95%9C'%22%3C%3E%60%7B%7D
query ?q=a%20b%27%22%3C%3E`{}
hash  #f%20g'%22%3C%3E%60{}
setter http://h/a%20b/c%3Fd%23e?q=a+b+c&tz=%2B09%3A00
dots http://h/b/%2F
lone % URIError: URI malformed
cp949  URIError: URI malformed
lenient [["a","100%"],["c","��"]]
```

`encodeURI` 는 완성된 URI 가 대상이어서 `; / ? : @ & = + $ , #` 를 건드리지 않는다. 값 하나에 쓰면 `&` 와 `+` 가 남는다. `encodeURIComponent` 는 이들을 인코딩하지만 `! ' ( ) *` 는 남긴다.

`URLSearchParams` 직렬화는 form 규칙이다. 3절 출력처럼 공백은 `+`, `*` 는 유지, `~` 는 `%7E`, `!'()` 는 인코딩된다. Java `URLEncoder` 와 같은 집합이다.

`new URL()` 은 WHATWG 표준의 컴포넌트별 인코드 집합을 쓴다. 같은 입력에서 경로는 `'` 만, 쿼리는 백틱과 `{}` 를, 프래그먼트는 `'` 와 `{}` 를 남겼다. `pathname` 세터는 `?`, `#` 를 `%3F`, `%23` 으로 바꾼다. `search` 에 넣은 `a b+c` 는 `searchParams.set` 호출 한 번에 쿼리 전체가 form 규칙으로 재직렬화되어 `a+b+c` 가 됐다.

디코딩은 엄격함이 다르다. `decodeURIComponent` 는 단독 `%` 와 UTF-8 이 아닌 바이트(MS949 의 `%C7%D1`)에서 `URIError: URI malformed` 를 던진다. `URLSearchParams` 는 예외 없이 `100%` 를 그대로 두고 깨진 바이트를 U+FFFD 로 바꾼다. 전자를 미들웨어에서 `try` 없이 호출하면 잘못된 URL 하나로 500 이 난다.

## 7. 이중 인코딩

이미 인코딩된 문자열을 한 번 더 인코딩하면 `%` 가 `%25` 로 바뀐다.

```javascript
const once = encodeURIComponent("a b&한");
const twice = encodeURIComponent(once);
console.log(once);
console.log(twice);
console.log(encodeURI("http://h/p?q=" + once));

const looksDouble = (s) => /%25[0-9A-Fa-f]{2}/.test(s);
console.log(looksDouble(twice), looksDouble("100%25"), looksDouble("%2541"));
```

```text
a%20b%26%ED%95%9C
a%2520b%2526%25ED%2595%259C
http://h/p?q=a%2520b%2526%25ED%2595%259C
true false true
```

발생 경로는 인코딩된 값을 인코딩 API 에 다시 넣는 것이다. `URI` 다중 인자 생성자, 완성된 URL 에 대한 `encodeURI`(3번째 줄), 문자열 URL 을 재인코딩하는 HTTP 클라이언트, 리다이렉트 조립 코드, 프록시의 URI 재작성이 대표적이다.

`%25` 뒤에 16진수 두 자리가 이어지면 이중 인코딩을 의심한다. 다만 `looksDouble("%2541")` 이 `true` 인 것처럼 원래 데이터가 `%41` 이라는 문자열일 수도 있다. 더 안 풀릴 때까지 디코딩하는 보정은 정당한 `%25` 데이터를 훼손하고, 검사 뒤 단계가 한 번 더 디코딩하면 `%252e%252e%252f` 로 경로 검사를 우회당한다. 값은 조립 직전에 한 번만 인코딩하고, 완성된 URL 은 `URI`/`URL` 객체로 전달한다.

## 8. %2F 와 정규화

`%2F` 는 세그먼트 안의 데이터이고 `/` 는 구분자다. 둘은 동등하지 않으므로 예약 문자의 인코딩은 정규화에서 풀지 않는다. 6절 `dots` 출력에서 WHATWG 파서는 `%2e%2e` 를 점 세그먼트로 처리하면서 `%2F` 는 보존했다.

접근 제어를 디코딩 전 경로로 하고 파일 접근을 디코딩 후 경로로 하면 `%2F..%2F` 로 검사를 우회할 수 있다. 공식 문서 기준으로 Tomcat 은 커넥터의 `encodedSolidusHandling` 으로 거부·디코딩·통과를 고르고, Spring Security `StrictHttpFirewall` 은 인코딩된 슬래시와 퍼센트를 기본 거부한다. 버전별 기본값을 포함해 미검증이다. `/` 가 들어갈 수 있는 식별자는 쿼리 파라미터로 옮기는 편이 안전하다.

안전한 정규화는 두 가지다. 16진수 대소문자는 동등하고(대문자 권장), unreserved 의 인코딩(`%7E`)은 풀어도 의미가 같다. Java `URI.equals` 는 앞의 것만 반영해 `%2f` 와 `%2F` 는 `true`, `%7Euser` 와 `~user` 는 `false` 다(5절 마지막 두 줄).

## 9. 점검표

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| `+09:00` 이 ` 09:00` 으로 도착, Base64 서명 검증 실패 | 값의 `+` 미인코딩, 서버는 form 규칙 디코딩 | 값 단위로 인코딩해 `%2B` 전송, URL-safe Base64 |
| 값에 `%20` 이 문자 그대로 보임, 로그에 `%2520` | 인코딩된 값을 재인코딩 | 인코딩 지점을 한 곳으로, 완성된 URL 은 `URI` 객체로 전달 |
| 한글이 낯선 한글·한자로 보임 | UTF-8 바이트를 MS949 로 디코딩 | 디코더 문자셋을 UTF-8 로 지정 |
| 한글이 U+FFFD 이거나 Node 에서 `URIError` | MS949/EUC-KR 바이트를 UTF-8 로 디코딩 | 송신 측을 UTF-8 로 통일 |
| 서명·캐시 키 불일치 | `+` 대 `%20`, `~` 대 `%7E`, `*`, `!'()`, 16진수 대소문자 | 인코딩 규칙과 정규화 절차를 양쪽에 명시 |

## 참고

- RFC 3986, URI Generic Syntax — https://www.rfc-editor.org/rfc/rfc3986
- WHATWG URL Standard, application/x-www-form-urlencoded — https://url.spec.whatwg.org/#application/x-www-form-urlencoded
- Java SE 21 `URLEncoder` — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/URLEncoder.html
- Java SE 21 `URI` — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/URI.html
- MDN `encodeURIComponent()` — https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent
- Spring Framework Reference, URI Links — https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-uri-building.html
