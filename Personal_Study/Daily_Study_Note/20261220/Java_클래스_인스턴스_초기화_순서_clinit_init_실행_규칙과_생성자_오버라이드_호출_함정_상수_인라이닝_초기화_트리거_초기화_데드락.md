Notion 원본: https://www.notion.so/43c5a06fd6d3819e8402d91327557ba2

# Java 클래스·인스턴스 초기화 순서: clinit 과 init 의 실행 규칙, 생성자에서 오버라이드 메서드 호출 함정, 상수 변수 인라이닝, 초기화 트리거와 지연 초기화, 전방 참조, ExceptionInInitializerError, 클래스 초기화 데드락

> 2026-12-20 신규 주제 · 확장 대상: JAVA(클래스·상속·static), JVM(클래스 로딩)

## 학습 목표

- 부모·자식 클래스의 static 초기화, 필드 초기화, 초기화 블록, 생성자 본문이 실행되는 순서를 로그와 바이트코드로 확인한다.
- 생성자에서 오버라이드된 메서드를 호출했을 때 하위 클래스 필드가 기본값으로 보이는 과정을 재현한다.
- 클래스 초기화를 일으키는 사용과 일으키지 않는 사용(상수 변수, 배열 생성, 클래스 리터럴)을 구분한다.
- 초기화 실패 뒤의 `NoClassDefFoundError` 와 두 클래스가 서로를 기다리는 초기화 데드락을 스레드 상태로 진단한다.

## 1. 초기화는 클래스 단위와 인스턴스 단위로 나뉜다

컴파일러는 초기화 코드를 두 개의 특수 메서드로 모은다. static 필드 초기화식과 static 블록은 `<clinit>` 에, 인스턴스 필드 초기화식과 인스턴스 블록은 각 생성자에 해당하는 `<init>` 에 들어간다. `<clinit>` 은 클래스당 한 번, `<init>` 은 객체를 만들 때마다 실행된다. 아래 결과는 OpenJDK 21.0.13 에서 실행했다.

```java
static class Parent {
	static int ps = mark("1 Parent static field");
	static { log("2 Parent static block"); }
	int pf = mark("5 Parent instance field");
	{ log("6 Parent instance block"); }
	Parent() { log("7 Parent ctor"); show(); }
	void show() { log("Parent.show"); }
}

static class Child extends Parent {
	static int cs = mark("3 Child static field");
	static { log("4 Child static block"); }
	int cf = mark("8 Child instance field");
	final String name = "child";
	final String made = String.valueOf("made");
	int count = 42;
	{ log("9 Child instance block"); }
	Child() { super(); log("10 Child ctor count=" + count); }
	@Override void show() { log("  Child.show count=" + count + " name=" + name + " made=" + made); }
}
```

```text
== new Child()
1 Parent static field
2 Parent static block
3 Child static field
4 Child static block
5 Parent instance field
6 Parent instance block
7 Parent ctor
  Child.show count=0 name=child made=null
8 Child instance field
9 Child instance block
10 Child ctor count=42
== 두 번째 new Child()
5 Parent instance field
...
```

규칙은 세 줄로 정리된다. 클래스 초기화는 상위 클래스가 먼저이고 한 클래스 안에서는 소스에 적힌 순서다. 인스턴스 초기화는 상위 클래스 생성자 호출이 가장 먼저이고, 그다음 이 클래스의 필드 초기화식과 초기화 블록이 소스 순서대로, 마지막에 생성자 본문이 실행된다. 두 번째 `new Child()` 에서는 1~4 가 다시 나오지 않는다.

## 2. 필드 초기화식은 생성자 안으로 복사된다

`javap -c -p` 로 `Child` 의 생성자를 보면 순서가 코드 배치로 드러난다.

```text
Init$Child();
   0: aload_0
   1: invokespecial #1    // Method Init$Parent."<init>":()V
   4: aload_0
   5: ldc           #7    // String 8 Child instance field
   7: invokestatic  #9    // Method Init.mark:(Ljava/lang/String;)I
  10: putfield      #15   // Field cf:I
  13: aload_0
  14: ldc           #21   // String child
  16: putfield      #23   // Field name:Ljava/lang/String;
  ...
  28: aload_0
  29: bipush        42
  31: putfield      #37   // Field count:I
  34: ldc           #40   // String 9 Child instance block
  36: invokestatic  #42   // Method Init.log:(Ljava/lang/String;)V
  39: aload_0
  40: getfield      #37   // Field count:I
  ...
  51: return
```

`int count = 42;` 는 선언 시점에 값이 들어가는 것이 아니라 `super()` 호출 뒤에 놓인 `putfield` 명령이다. 객체가 할당된 직후의 모든 필드는 기본값(`0`, `false`, `null`)이고, 상위 클래스 생성자가 도는 동안 하위 클래스 필드는 그 상태로 남아 있다. 생성자가 여러 개면 `this(...)` 로 위임하지 않는 생성자마다 같은 초기화 코드가 복사된다. `this(...)` 로 시작하는 생성자에는 복사되지 않아 필드 초기화가 두 번 실행되지 않는다.

## 3. 생성자에서 오버라이드된 메서드를 부르면 기본값이 보인다

1장 출력의 `Child.show count=0 name=child made=null` 줄이 이 문제다. `Parent` 생성자가 `show()` 를 호출하면 가상 메서드 디스패치에 따라 `Child.show` 가 실행된다. 그 시점은 `Child` 의 필드 초기화 코드(오프셋 4 이후)가 실행되기 전이다. `count` 는 `42` 가 아니라 `0` 이고, `final` 인 `made` 조차 `null` 이다. `final` 필드는 한 번만 대입된다는 보장일 뿐 대입 전 관찰을 막지 않는다.

`name` 만 `child` 로 보이는 이유는 다른 데 있다. `final String name = "child"` 는 컴파일 타임 상수로 초기화된 `final` 변수, 즉 상수 변수다. 컴파일러는 `show` 안의 `name` 읽기를 필드 접근이 아니라 문자열 상수 `"child"` 로 바꿔 넣는다. 필드 자체는 그 시점에 `null` 이지만 읽는 코드가 필드를 보지 않는다.

실무에서 이 문제는 템플릿 메서드 형태로 나타난다. 상위 클래스 생성자가 `init()`, `configure()`, `validate()` 같은 훅을 부르고, 하위 클래스가 자기 필드를 쓰는 구현으로 재정의하면 NPE 나 0 값 계산이 생긴다. 대응은 다음 중 하나다.

- 생성자에서는 `private`, `final`, `static` 메서드만 호출한다. 이 셋은 재정의되지 않는다.
- 훅 호출을 생성 뒤로 옮긴다. 정적 팩터리 메서드에서 `new` 후에 `init()` 을 부르거나, Spring 빈이면 `@PostConstruct` 에 둔다.
- 하위 클래스가 필요한 값을 필드가 아니라 상위 생성자 인자로 넘긴다.

Java 22 부터 미리보기로 들어온 유연한 생성자 본문(JEP 447 계열)은 `super(...)` 앞에서 필드를 대입할 수 있게 해 이 문제를 언어 차원에서 줄이지만, 이 문서의 실행 환경인 21 에서는 `super()` 가 생성자의 첫 문장이어야 한다.

## 4. 클래스 초기화는 처음 사용할 때 일어난다

클래스 로딩과 초기화는 별개 단계다. 초기화는 인스턴스 생성, static 메서드 호출, 상수 변수가 아닌 static 필드 접근, 하위 클래스 초기화, 리플렉션 `Class.forName(name)` 이 처음 일어날 때 실행된다. 다음은 초기화를 일으키지 않는다.

```java
static class Lazy { static { log("  Lazy initialized"); } }

Lazy[] arr = new Lazy[1];              log("array created");
Class<?> c = Lazy.class;               log("class literal: " + c.getSimpleName());
Class.forName("Init$Lazy", false, Init.class.getClassLoader());  log("forName(false)");
Class.forName("Init$Lazy");            log("forName");
```

```text
array created
class literal: Lazy
forName(false)
  Lazy initialized
forName
```

배열 생성, 클래스 리터럴, `initialize=false` 인 `forName` 은 클래스를 로드만 한다. 한 인자 `forName` 은 초기화까지 한다. JDBC 4 이전에 `Class.forName("oracle.jdbc.OracleDriver")` 한 줄로 드라이버가 등록되던 것은 드라이버 클래스의 static 블록이 `DriverManager.registerDriver` 를 호출했기 때문이다.

지연 초기화 홀더 관용구는 이 규칙에 기대고 있다.

```java
static class Holder { static final Object INSTANCE = mark("  Holder.INSTANCE created"); }

log("before");
Object o = Holder.INSTANCE;
```

```text
before
  Holder.INSTANCE created
```

`Holder` 는 `INSTANCE` 를 처음 읽을 때 초기화된다. JVM 은 클래스 초기화를 클래스별 초기화 락으로 한 번만 실행되도록 보장하므로 `synchronized` 나 `volatile` 없이 스레드 안전한 지연 싱글턴이 된다. 초기화가 끝난 뒤의 접근에는 동기화 비용이 없다.

## 5. 상수 변수는 초기화를 일으키지 않고 호출부에 복사된다

static 필드 접근이 항상 초기화를 일으키는 것은 아니다.

```java
static class Consts {
	static final int A = 10;        // 상수 변수
	static final Integer B = 20;    // 상수 변수 아님 (박싱)
	static final String C = "c";    // 상수 변수
	static { log("  Consts initialized"); }
}

log("A=" + Consts.A); log("C=" + Consts.C); log("B=" + Consts.B);
```

```text
A=10
C=c
  Consts initialized
B=20
```

`A` 와 `C` 를 읽을 때는 `Consts` 가 초기화되지 않았다. 기본 타입이나 `String` 의 `final` 변수가 상수식으로 초기화되면 컴파일러가 사용처에 값을 직접 넣기 때문이다. 호출부 바이트코드에는 `Consts` 에 대한 참조가 남지 않는다. `Integer B = 20` 은 `Integer.valueOf(20)` 호출이 필요하므로 상수 변수가 아니고, 읽는 순간 초기화가 일어난다.

인라이닝의 부작용은 부분 재컴파일에서 나온다. 라이브러리 jar 의 `static final int MAX = 10` 을 `20` 으로 바꿔 jar 만 교체하면, 이미 컴파일된 호출부 클래스에는 `10` 이 박혀 있어 값이 바뀌지 않는다. 공개 상수가 버전마다 달라질 수 있으면 `static final int MAX = Integer.parseInt("10")` 처럼 상수식이 아닌 초기화식을 쓰거나 메서드로 노출한다. `static final String VERSION` 을 다른 모듈에서 읽는 코드가 이 문제의 전형이다.

## 6. 소스 순서가 값을 결정한다

한 클래스 안의 초기화는 소스에 적힌 순서대로 실행된다. 컴파일러는 뒤에 선언된 필드를 초기화식에서 단순 이름으로 읽는 것을 막는다.

```java
public class Fwd2 { static int a = b + 1; static int b = 5; }
// error: illegal forward reference
```

이 검사는 단순 이름 직접 참조만 잡는다. 메서드를 거치면 통과하고 기본값이 읽힌다.

```java
static class Fwd {
	static int a = peek();
	static int b = 5;
	static int peek() { return b; }
}
// a=0 b=5
```

같은 원리로 자기 자신의 인스턴스를 static 필드에 담는 클래스가 깨진다.

```java
static class Self {
	static final Self ONE = new Self();
	static int base = 100;
	static final int FIXED = 7;
	final int v;
	Self() { v = base + FIXED; }
}
// ONE.v=7 base=100
```

`ONE` 의 생성자는 `<clinit>` 의 첫 문장으로 실행되고 그때 `base` 는 아직 `0` 이다. `FIXED` 는 상수 변수라 `7` 로 인라이닝되어 있다. 결과는 `107` 이 아니라 `7` 이다. 싱글턴이나 enum 상수의 생성자가 같은 클래스의 static 컬렉션(예: 코드→상수 조회용 `Map`)에 자신을 등록하려 할 때 `NullPointerException` 이 나는 것이 이 경우다. enum 상수는 항상 다른 static 필드보다 먼저 초기화된다. 조회 맵은 static 블록에서 `values()` 를 돌며 채우거나 중첩 홀더 클래스에 둔다.

## 7. 인터페이스는 필요할 때만 초기화된다

클래스 초기화는 상위 클래스를 먼저 초기화하지만 구현한 인터페이스는 원칙적으로 초기화하지 않는다. 예외는 `default` 메서드를 선언한 인터페이스다.

```java
interface WithDefault { int X = mark("  WithDefault.X init"); default void d() {} }
interface NoDefault { int Y = mark("  NoDefault.Y init"); }
static class Impl implements WithDefault, NoDefault { static { log("  Impl initialized"); } }

new Impl(); log("Y=" + NoDefault.Y);
```

```text
  WithDefault.X init
  Impl initialized
  NoDefault.Y init
Y=1
```

`WithDefault` 는 `Impl` 보다 먼저 초기화되었고, `NoDefault` 는 필드 `Y` 를 직접 읽을 때까지 미뤄졌다. 인터페이스 필드는 암묵적으로 `public static final` 이므로 초기화식이 상수식이면 5장의 인라이닝 대상이 되고, `mark(...)` 처럼 메서드 호출이면 인터페이스 초기화 시점에 실행된다.

## 8. 초기화가 실패한 클래스는 다시 초기화되지 않는다

`<clinit>` 에서 예외가 빠져나오면 JVM 은 그 클래스를 오류 상태로 표시한다.

```java
static class Boom { static int x = 1 / Integer.parseInt("0"); }

try { int x = Boom.x; } catch (Throwable t) { log(t + " cause=" + t.getCause()); }
try { int x = Boom.x; } catch (Throwable t) { log(t + " cause=" + t.getCause()); }
```

```text
java.lang.ExceptionInInitializerError cause=java.lang.ArithmeticException: / by zero
java.lang.NoClassDefFoundError: Could not initialize class Init$Boom cause=java.lang.ExceptionInInitializerError: Exception java.lang.ArithmeticException: / by zero [in thread "main"]
```

첫 접근은 원인 예외를 감싼 `ExceptionInInitializerError` 를 던진다. 두 번째부터는 `NoClassDefFoundError: Could not initialize class` 다. 이름과 달리 클래스 파일은 클래스패스에 있다. 운영 로그에서 이 메시지만 보고 jar 누락을 의심하면 원인을 놓친다. 최근 JDK 는 두 번째 오류의 cause 에 최초 예외를 요약해 붙여 주지만(위 출력), 원인의 전체 스택 트레이스는 가장 먼저 발생한 `ExceptionInInitializerError` 에만 있다. 로그를 최초 발생 시각까지 거슬러 올라가 찾아야 한다. static 초기화에서 설정 파일 읽기, 환경 변수 파싱, 외부 연결을 하면 한 번의 실패가 프로세스 수명 동안 고정된다. 실패할 수 있는 작업은 static 초기화 밖으로 빼고, 꼭 필요하면 예외를 잡아 대체값을 넣는다.

## 9. 두 클래스가 서로의 초기화를 기다리면 멈춘다

초기화 락은 클래스마다 있고, 초기화 중인 스레드만 그 클래스를 사용할 수 있다. 서로를 참조하는 두 클래스를 다른 스레드가 동시에 초기화하면 교착된다.

```java
static class A { static { sleep(); System.out.println("A sees " + B.v); } static int v = 1; }
static class B { static { sleep(); System.out.println("B sees " + A.v); } static int v = 2; }

Thread t1 = new Thread(() -> { int x = A.v; }, "t1");
Thread t2 = new Thread(() -> { int x = B.v; }, "t2");
// start 후 join(1500)
```

```text
t1=RUNNABLE t2=RUNNABLE
  t1 at Dead$A.<clinit>(Dead.java:2)
  t1 at Dead.lambda$main$0(Dead.java:6)
```

`t1` 은 `A` 를 초기화하다가 `B` 가 필요해 `t2` 의 완료를 기다리고, `t2` 는 반대다. 두 스레드는 1.5초 뒤에도 끝나지 않았고 "A sees", "B sees" 는 출력되지 않았다. 주의할 점은 스레드 상태가 `BLOCKED` 가 아니라 `RUNNABLE` 로 보인다는 것이다. 초기화 대기는 자바 모니터가 아니라 JVM 내부에서 처리되므로 `jstack` 의 데드락 탐지("Found one Java-level deadlock")에 잡히지 않는다. 스레드 덤프에서 `<clinit>` 프레임에 멈춘 `RUNNABLE` 스레드가 여럿 보이면 이 경우를 의심한다. 단일 스레드에서는 같은 순환 참조가 교착 없이 지나간다. 초기화 중인 스레드가 같은 클래스를 다시 요청하면 미완성 상태를 그대로 보여 주기 때문이며, 그 결과가 6장의 기본값 관찰이다.

흔한 형태는 상위 클래스의 static 필드가 하위 클래스 인스턴스를 만드는 구조다. `class Base { static final Base DEFAULT = new Impl(); }` 에서 한 스레드가 `Base` 를, 다른 스레드가 `Impl` 을 먼저 건드리면 교착된다. 하위 클래스 초기화는 상위 클래스 초기화를 요구하기 때문이다. 기본 구현 인스턴스는 별도 홀더 클래스나 팩터리 메서드로 옮긴다.

## 10. 진단 요약

| 증상 | 원인 | 해결 |
|---|---|---|
| 재정의한 메서드에서 필드가 `0`·`null` | 상위 생성자가 하위 초기화 전에 호출 | 생성자에서 재정의 가능 메서드 호출 금지, 생성 후 초기화 |
| `final` 필드가 `null` 로 관찰됨 | 대입 전 읽기는 막지 않음 | 위와 동일 |
| jar 교체 후에도 상수가 옛 값 | 상수 변수 인라이닝 | 호출부 재컴파일, 또는 비상수식 초기화 |
| static 필드가 기본값으로 계산됨 | 소스 순서상 뒤에 있는 필드를 메서드로 읽음 | 선언 순서 조정 |
| enum·싱글턴 생성자에서 NPE | static 컬렉션보다 인스턴스가 먼저 생성 | static 블록에서 채우기, 홀더 클래스 |
| `NoClassDefFoundError: Could not initialize class` | 이전 `<clinit>` 실패 | 최초 `ExceptionInInitializerError` 로그 확인 |
| `<clinit>` 에서 멈춘 `RUNNABLE` 스레드 | 클래스 초기화 순환 대기 | 순환 static 참조 제거, 홀더로 분리 |
| static 블록이 실행되지 않음 | 배열·리터럴·상수 접근은 초기화 안 함 | 초기화 트리거 확인 |

## 참고

- The Java Language Specification, Java SE 21, §12.4 Initialization of Classes and Interfaces: https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.4
- The Java Language Specification, Java SE 21, §12.5 Creation of New Class Instances: https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.5
- The Java Language Specification, Java SE 21, §8.3.3 Restrictions on Field References in Initializers: https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.3.3
- The Java Language Specification, Java SE 21, §4.12.4 final Variables (constant variable): https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.12.4
- The Java Virtual Machine Specification, Java SE 21, §5.5 Initialization: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html#jvms-5.5
- JEP 447: Statements before super(...) (Preview): https://openjdk.org/jeps/447
- Joshua Bloch, Effective Java 3rd Edition, Item 19 (상속을 고려해 설계하고 문서화하라), Item 83 (지연 초기화는 신중히 사용하라)
