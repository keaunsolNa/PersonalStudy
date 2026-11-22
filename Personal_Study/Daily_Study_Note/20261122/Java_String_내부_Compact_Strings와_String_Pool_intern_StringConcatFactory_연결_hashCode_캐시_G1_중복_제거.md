Notion 원본: https://www.notion.so/4205a06fd6d3811ea503c5f7cf4f9785

# Java String 내부: Compact Strings 와 coder, String Pool 과 intern, invokedynamic 문자열 연결(StringConcatFactory), hashCode 캐시와 G1 String Deduplication

> 2026-11-22 신규 주제 · 확장 대상: JAVA(String·StringBuilder), JVM(힙·GC)

## 학습 목표

- `String` 의 `value`·`coder`·`hash`·`hashIsZero` 필드를 리플렉션으로 읽어 Compact Strings 의 인코딩 선택 규칙을 확인한다
- 컴파일 타임 상수 접기와 `intern` 이 `==` 결과를 바꾸는 경우를 실행 결과로 구분한다
- `javap -c` 로 `+` 연결이 `invokedynamic` 으로 컴파일되는 것을 확인하고, 루프 안 `+=` 의 비용을 측정한다
- `intern` 과 G1 String Deduplication 이 줄이는 대상의 차이를 기준으로 적용 여부를 판단한다

## 1. String 객체의 필드 구성

JDK 9 이후 `java.lang.String` 의 인스턴스 필드는 네 개다. JDK 21 소스 기준 선언은 다음과 같다.

```java
public final class String implements java.io.Serializable, Comparable<String>, CharSequence, Constable, ConstantDesc {
	@Stable
	private final byte[] value;
	private final byte coder;
	private int hash;
	private boolean hashIsZero;

	static final boolean COMPACT_STRINGS;
	@Native static final byte LATIN1 = 0;
	@Native static final byte UTF16 = 1;
}
```

JDK 8 까지 `value` 는 `char[]` 였고 문자 하나가 항상 2바이트를 차지했다. JEP 254(Compact Strings, JDK 9)는 이를 `byte[]` 로 바꾸고, 그 바이트 배열을 어떻게 읽을지를 `coder` 에 기록한다. `coder` 가 `LATIN1`(0)이면 문자당 1바이트, `UTF16`(1)이면 문자당 2바이트다. `hash` 와 `hashIsZero` 는 `hashCode()` 결과를 캐시하는 필드이고 `hashIsZero` 는 JDK 13 에서 추가되었다.

이 노트의 실행 결과는 모두 OpenJDK 21.0.13 에서 얻었다. private 필드를 읽기 위해 `--add-opens java.base/java.lang=ALL-UNNAMED` 옵션을 주고 실행했다.

## 2. Compact Strings: 한 글자가 전체 인코딩을 결정한다

```java
static void describe(String label, String text) throws Exception {
	byte[] value = (byte[])VALUE.get(text);
	System.out.printf("%-10s length=%d coder=%d bytes=%d%n", label, text.length(), CODER.getByte(text), value.length);
}

String ascii = "a".repeat(1000);
describe("ascii", ascii);
describe("latin1", "é".repeat(1000));
describe("mixed", ascii + "가");
describe("korean", "가".repeat(1000));
describe("emoji", "😀");
```

```text
ascii      length=1000 coder=0 bytes=1000
latin1     length=1000 coder=0 bytes=1000
mixed      length=1001 coder=1 bytes=2002
korean     length=1000 coder=1 bytes=2000
emoji      length=2 coder=1 bytes=4
```

인코딩은 문자열 단위로 하나만 선택된다. 모든 문자가 U+0000~U+00FF 범위(ISO-8859-1)에 들어가면 `LATIN1`, 하나라도 벗어나면 전체가 `UTF16` 이다. `mixed` 행이 이 규칙의 비용을 보여 준다. ASCII 1000자 뒤에 한글 한 글자를 붙였더니 배열이 1001바이트가 아니라 2002바이트가 되었다. 한글이 포함된 문자열은 JDK 8 과 같은 크기를 쓰고, Compact Strings 의 절감 효과는 영문·숫자·기호만으로 된 문자열에서만 나온다. 식별자, 코드값, 날짜 문자열, JSON 키, SQL 텍스트처럼 ASCII 가 대부분인 데이터가 힙에 많을수록 이득이 크다.

`UTF16` 은 UTF-8 이 아니다. 한글 한 글자는 UTF-8 로 3바이트지만 `String` 내부에서는 2바이트이고, BMP 밖의 문자인 이모지는 서로게이트 쌍으로 4바이트를 쓰며 `length()` 는 2를 돌려준다. `length()` 가 코드 포인트 수가 아니라 UTF-16 코드 유닛 수라는 점은 JDK 8 과 달라지지 않았다.

`-XX:-CompactStrings` 로 끄면 `ascii` 행이 `coder=1 bytes=2000` 으로 바뀌는 것을 확인했다. 기본값은 `true` 다.

## 3. 리터럴, 컴파일 타임 상수, 그리고 `==`

```java
final String finalPart = "ab";
String plainPart = "ab";
String literal = "abc";
System.out.println("literal == \"ab\" + \"c\"      : " + (literal == "ab" + "c"));
System.out.println("literal == finalPart + \"c\" : " + (literal == finalPart + "c"));
System.out.println("literal == plainPart + \"c\" : " + (literal == plainPart + "c"));
System.out.println("after intern               : " + (literal == (plainPart + "c").intern()));
System.out.println("new String(\"abc\")          : " + (literal == new String("abc")));
```

```text
literal == "ab" + "c"      : true
literal == finalPart + "c" : true
literal == plainPart + "c" : false
after intern               : true
new String("abc")          : false
```

문자열 리터럴은 클래스 파일의 상수 풀에 들어가고, 처음 참조될 때 JVM 의 문자열 풀에 등록된 하나의 객체로 해석된다. 그래서 같은 내용의 리터럴은 어느 클래스에서 쓰든 같은 참조다. 첫 줄과 둘째 줄이 `true` 인 이유는 런타임 동작이 아니라 컴파일러 동작이다. Java 언어 명세 15.29 의 상수 표현식은 `javac` 가 미리 계산해서 `"abc"` 라는 리터럴 하나로 접는다. 리터럴로 초기화한 `final` 지역 변수도 상수 변수이므로 `finalPart + "c"` 역시 접힌다. `final` 이 없는 `plainPart` 는 상수 표현식이 아니어서 런타임에 연결되고 새 객체가 만들어진다.

이 결과에서 가져갈 것은 `==` 로 문자열을 비교해도 되는 조건을 외우는 것이 아니다. 변수에 `final` 을 붙였는지, 값이 리터럴에서 왔는지 DB 에서 왔는지에 따라 `==` 결과가 달라지므로 내용 비교는 항상 `equals` 로 한다는 것이다. 테스트에서는 리터럴끼리 비교해서 통과하고 운영에서는 JDBC 로 읽은 값이 들어와 실패하는 형태의 버그가 이 차이에서 나온다.

## 4. intern 과 StringTable

`intern()` 은 같은 내용의 문자열이 풀에 있으면 그 참조를 돌려주고, 없으면 자신을 풀에 등록한 뒤 자신을 돌려준다. 3절의 넷째 줄이 `true` 인 이유다. 풀의 실체는 HotSpot 네이티브 코드가 관리하는 해시 테이블인 StringTable 이고, 테이블이 가리키는 `String` 객체 자체는 JDK 7 부터 PermGen 이 아닌 일반 Java 힙에 있다. 따라서 interned 문자열도 더 이상 참조되지 않으면 GC 대상이 된다.

`-XX:+PrintStringTableStatistics` 를 주고 1절의 프로그램을 실행하면 종료 시점에 다음이 출력된다.

```text
StringTable statistics:
Number of buckets       :     65536 =    524288 bytes, each 8
Number of entries       :       260 =      4160 bytes, each 16
Number of literals      :       260 =     23632 bytes, avg  90.000
Total footprint         :           =    552080 bytes
Maximum bucket size     :         1
```

버킷 수 65536 은 `-XX:StringTableSize` 의 기본값이다(`-XX:+PrintFlagsFinal` 로 확인). 엔트리가 버킷 수보다 훨씬 많아지면 버킷당 체인이 길어져 `intern` 호출과 리터럴 해석이 느려진다. JDK 11 이후의 StringTable 은 동시 해시 테이블로 바뀌어 부하에 따라 스스로 커지므로 이 옵션은 초기 크기의 의미가 강하다. 이 재조정 동작은 OpenJDK 변경 이력에 근거한 설명이고 이 환경에서 수백만 건을 넣어 재현하지는 않았다.

`intern` 은 `String` 객체 자체를 하나로 합치므로 중복이 많을 때 절감 폭이 가장 크고, 결과끼리는 `==` 비교도 가능하다. 대신 호출마다 해시 계산과 테이블 조회 비용이 들고, 값의 종류가 사실상 무한한 데이터(주민번호, 로그 메시지, 요청 ID)에 쓰면 테이블만 커지고 절감은 없다. 부서 코드나 상태 코드처럼 종류가 수백 개 이하로 닫혀 있는 값을 대량으로 읽어 오래 들고 있는 경우가 맞는 자리다.

## 5. `+` 연결은 invokedynamic 으로 컴파일된다

```java
static String greet(String name, int age) {
	return "name=" + name + ", age=" + age;
}
```

```text
static java.lang.String greet(java.lang.String, int);
  Code:
     0: aload_0
     1: iload_1
     2: invokedynamic #7,  0  // InvokeDynamic #0:makeConcatWithConstants:(Ljava/lang/String;I)Ljava/lang/String;
     7: areturn

BootstrapMethods:
  0: #89 REF_invokeStatic java/lang/invoke/StringConcatFactory.makeConcatWithConstants:(...)
    Method arguments:
      #85 name=\u0001, age=\u0001
```

`javap -c` 와 `javap -v` 출력에서 필요한 부분만 옮겼다. JDK 8 의 `javac` 는 같은 코드를 `new StringBuilder().append(...).append(...).toString()` 으로 풀어 썼다. JEP 280(JDK 9)부터는 인자를 스택에 올리고 `invokedynamic` 한 번만 호출한다. 상수 부분은 `name=\u0001, age=\u0001` 이라는 레시피 문자열로 부트스트랩 메서드에 전달되며 `\u0001` 이 인자가 들어갈 자리다.

연결 전략을 바이트코드에 고정하지 않고 JVM 쪽으로 미룬 것이 핵심이다. 호출 지점이 처음 실행될 때 `StringConcatFactory` 가 인자 타입에 맞는 메서드 핸들 조합을 만들어 연결하고, 이후 호출은 그 핸들을 재사용한다. JDK 21 의 구현은 인자들의 길이와 coder 를 먼저 합산해서 최종 크기의 `byte[]` 를 한 번만 할당하고 뒤에서부터 채운다. `StringBuilder` 방식에서 생기던 내부 버퍼 확장과 `toString()` 의 마지막 복사가 사라진다.

## 6. 루프 안의 `+=` 는 여전히 제곱 비용이다

`invokedynamic` 이 최적화하는 것은 연결 한 번이다. 루프에서 결과를 누적하는 경우는 달라지지 않는다.

```java
static String loopPlus(int count) {
	String result = "";
	for (int i = 0; i < count; i++) {
		result += i;
	}
	return result;
}

static String loopBuilder(int count) {
	StringBuilder builder = new StringBuilder();
	for (int i = 0; i < count; i++) {
		builder.append(i);
	}
	return builder.toString();
}
```

`javap -c` 로 보면 `loopPlus` 의 루프 본문에 `invokedynamic makeConcatWithConstants:(Ljava/lang/String;I)Ljava/lang/String;` 이 그대로 들어 있다. 반복마다 지금까지 누적된 `result` 전체를 새 배열로 복사한다는 뜻이다. 같은 프로세스에서 세 번 반복 측정한 마지막 라운드의 결과는 다음과 같다.

| count | 결과 길이 | `+=` 누적 | StringBuilder |
|---|---|---|---|
| 10,000 | 38,890 | 25ms | 230us |
| 20,000 | 88,890 | 129ms | 244us |
| 40,000 | 188,890 | 498ms | 413us |

`+=` 쪽은 입력이 두 배가 될 때 시간이 약 네 배씩 늘어 제곱 비용의 형태를 보이고, `StringBuilder` 는 40,000건에서도 1ms 미만이다. JMH 가 아닌 `System.nanoTime()` 단순 측정이고 CPU 2개짜리 컨테이너에서 얻은 값이므로 절대 수치보다 증가 형태만 근거로 삼는다. 기준은 단순하다. 한 문장 안에서 끝나는 연결은 `+` 가 가장 읽기 쉽고 빠르며, 반복문에서 누적하는 연결은 `StringBuilder` 나 `String.join`, `Collectors.joining` 을 쓴다.

## 7. hashCode 캐시와 hashIsZero

```java
String fresh = new String("hello".toCharArray());
hashState("before", fresh);
fresh.hashCode();
hashState("after", fresh);
String zero = new String("Aa".toCharArray()).replace("Aa", "f5a5a608");
hashState("zero-before", zero);
System.out.println("hashCode=" + zero.hashCode());
hashState("zero-after", zero);
```

```text
before       hash=0 hashIsZero=false
after        hash=99162322 hashIsZero=false
zero-before  hash=0 hashIsZero=false
hashCode=0
zero-after   hash=0 hashIsZero=true
```

`String` 은 불변이므로 해시를 한 번 계산하면 다시 계산할 필요가 없다. `hashCode()` 는 `hash` 가 0이 아니면 그 값을 바로 돌려준다. 문제는 실제 해시값이 0인 문자열이다. `"f5a5a608"` 이 그런 예이고, JDK 12 까지는 이런 문자열의 `hashCode()` 를 호출할 때마다 전체를 다시 계산했다. JDK 13 에서 추가된 `hashIsZero` 가 "계산해 보니 0이었다" 를 기록해서 이 경우도 캐시한다.

두 필드는 `volatile` 이 아니고 동기화도 없다. 여러 스레드가 동시에 계산하면 같은 값을 중복 계산해서 각자 쓸 뿐이고 결과가 같으므로 안전하다. `HashMap` 의 키로 `String` 이 널리 쓰이는 데에는 이 캐시가 조회 비용을 키 길이와 무관하게 만든다는 점이 깔려 있다. 캐시는 객체 단위이므로 매 요청마다 새로 만들어지는 문자열 키에는 효과가 없다.

## 8. substring 은 복사한다

```java
String big = "x".repeat(1_000_000);
String small = big.substring(0, 10);
```

```text
same array=false small bytes=10
substring(0) same object=true
tail       length=100 coder=0 bytes=100
```

JDK 7u6 이전의 `substring` 은 원본의 `char[]` 를 공유하고 `offset`·`count` 만 다르게 가졌다. 호출은 O(1) 이었지만 100만 자 문자열에서 잘라 낸 10자가 살아 있는 동안 원본 배열 전체가 수거되지 않는 누수가 있었다. 지금은 항상 필요한 범위만 새 배열로 복사하고, 출력처럼 `small` 의 배열은 10바이트다. 전체 범위를 요청하는 `substring(0)` 은 복사 없이 자기 자신을 돌려준다.

셋째 줄은 `"가" + "x".repeat(100)` 에서 첫 글자를 잘라 낸 결과다. 원본은 `UTF16` 이지만 잘라 낸 부분이 전부 Latin-1 범위이므로 새 문자열은 `coder=0` 으로 다시 압축되었다. 이 재압축 시도는 `UTF16` 문자열의 `substring` 마다 일어나므로, 한글 문서를 한 글자씩 `substring` 으로 훑는 코드는 복사와 압축 검사 비용을 매번 치른다. 그런 순회는 `charAt` 이나 `codePoints()` 로 한다.

## 9. G1 String Deduplication 과 intern 의 차이, 적용 기준

JEP 192(JDK 8u20)의 String Deduplication 은 GC 가 살아남은 `String` 객체를 살피다가 내용이 같은 것들의 `value` 배열을 하나로 합치는 기능이다. `-XX:+UseStringDeduplication` 으로 켜며 기본값은 꺼짐이다.

```java
List<String> holders = new ArrayList<>();
for (int i = 0; i < 4; i++) {
	holders.add(new String(("payload-" + (i % 2)).toCharArray()));
}
String first = holders.get(0);
String third = holders.get(2);
// 상태 출력 → System.gc() 5회 → 상태 출력
```

```text
--- -XX:+UseG1GC
before: equals=true sameObject=false sameArray=false
after : equals=true sameObject=false sameArray=false
--- -XX:+UseG1GC -XX:+UseStringDeduplication -Xlog:stringdedup=info
before: equals=true sameObject=false sameArray=false
[0.121s][info][stringdedup] Concurrent String Deduplication 327 (inspected), 185/8912.0B (new unknown), 85/2632.0B (deduped), ...
after : equals=true sameObject=false sameArray=true
```

옵션을 켠 실행에서만 GC 이후 두 문자열의 `value` 배열이 같은 참조가 되었다. `sameObject` 는 끝까지 `false` 다. 합쳐지는 것은 배열이고 `String` 객체는 각자 남는다.

| 구분 | `intern()` | String Deduplication |
|---|---|---|
| 합치는 대상 | `String` 객체 전체 | `value` 배열만 |
| 적용 방식 | 코드에서 명시적으로 호출 | JVM 옵션, 코드 변경 없음 |
| 비용을 치르는 곳 | 호출한 애플리케이션 스레드 | GC 이후의 동시 중복 제거 스레드 |
| `==` 비교 | 결과끼리 가능 | 불가능 |
| 대상 선정 | 호출한 문자열 전부 | 일정 횟수 GC 에서 살아남은 문자열 |

대상 선정 기준은 `-XX:StringDeduplicationAgeThreshold` 이고 기본값 3을 `-XX:+PrintFlagsFinal` 로 확인했다. 금방 죽는 문자열에는 비용을 쓰지 않는다는 뜻이다. JDK 18 부터 Serial·Parallel·ZGC 에서도 같은 옵션을 지원한다는 것은 릴리스 노트에 근거한 내용이고 이 환경에서는 G1 으로만 실행했다. 절감률과 일시 정지 시간에 미치는 영향도 실제 워크로드로 측정하지 않았다.

판단 순서는 다음과 같이 잡는다. 먼저 힙 덤프나 `jcmd <pid> GC.class_histogram` 으로 `byte[]` 와 `String` 이 힙에서 차지하는 비중과 중복 정도를 확인한다. 중복이 장수명 문자열에 몰려 있고 코드를 바꾸기 어렵다면 String Deduplication 을 켜고 `-Xlog:stringdedup` 로 제거량을 본다. 값의 종류가 닫혀 있고 읽는 지점이 한두 곳이면 그 지점에서 정규화(`intern` 또는 자체 맵)하는 편이 객체 헤더까지 줄인다. 문자열 대부분이 요청 수명 안에서 죽는다면 둘 다 효과가 없고, 그때는 문자열을 만드는 양 자체를 줄이는 쪽이 맞다.

## 참고

- JEP 254: Compact Strings: https://openjdk.org/jeps/254
- JEP 280: Indify String Concatenation: https://openjdk.org/jeps/280
- JEP 192: String Deduplication in G1: https://openjdk.org/jeps/192
- Java SE 21 API, `java.lang.String`: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html
- Java SE 21 API, `java.lang.invoke.StringConcatFactory`: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/StringConcatFactory.html
- Java Language Specification 21, 15.29 Constant Expressions: https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.29
- OpenJDK 21 소스, `java/lang/String.java`: https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/lang/String.java
- OpenJDK 21 소스, `java/lang/invoke/StringConcatFactory.java`: https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/lang/invoke/StringConcatFactory.java
- JDK 18 릴리스 노트 (Serial·Parallel·ZGC 의 String Deduplication 지원): https://www.oracle.com/java/technologies/javase/18-relnote-issues.html
