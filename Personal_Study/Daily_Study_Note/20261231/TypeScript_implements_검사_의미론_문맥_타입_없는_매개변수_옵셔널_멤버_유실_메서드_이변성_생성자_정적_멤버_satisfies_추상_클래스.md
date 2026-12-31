Notion 원본: https://www.notion.so/4475a06fd6d381ba98e9dc94859f39f7

# TypeScript implements 검사 의미론: 문맥 타입이 없는 매개변수, 사라지는 옵셔널 멤버, 메서드 표기의 이변성, 생성자·정적 멤버 검사, 추상 클래스와의 차이

> 2026-12-31 신규 주제 · 확장 대상: Javascript(클래스), TypeScript 구조적 타이핑

## 학습 목표

- `implements` 가 검사하는 것과 검사하지 않는 것을 구분한다.
- 인터페이스를 구현했는데도 `any` 매개변수와 멤버 유실이 생기는 이유를 찾는다.
- 생성자와 정적 멤버의 계약을 `satisfies` 로 검사한다.
- 인터페이스, 추상 클래스, 클래스 `implements` 중 하나를 근거를 갖고 고른다.

## 1. 확인 환경과 한 줄 요약

TypeScript 7.1.2 에서 `--strict --target es2022` 로 컴파일했다. 오류 번호는 모두 실제 출력이다.

`implements` 는 클래스의 타입을 바꾸지 않는다. 클래스 본문을 먼저 독립적으로 해석하고, 완성된 인스턴스 타입이 인터페이스에 할당 가능한지 마지막에 확인한다. Java 처럼 "이 타입을 물려받는다"로 읽으면 아래의 모든 현상이 버그처럼 보인다. "이 할당이 되는지 여기서 확인해 달라"는 주석에 가깝다고 읽으면 전부 설명된다.

컴파일 결과에도 흔적이 없다.

```ts
interface R { run(): void }
class A implements R { run() {} }
abstract class B { abstract run(): void }
class C extends B { run() {} }
```

```js
class A { run() { } }
class B { }
class C extends B { run() { } }
```

`extends B` 는 남고 `implements R` 과 추상 메서드는 사라진다. 따라서 런타임에 `x instanceof R` 을 물을 방법은 없다. `instanceof` 가 필요하면 추상 클래스를 써야 한다.

## 2. 매개변수 타입이 내려오지 않는다

```ts
interface Handler {
	handle(id: string, opts?: { dry: boolean }): boolean;
	name?: string;
}

class A1 implements Handler {
	handle(id) { return true; }
	// TS7006: Parameter 'id' implicitly has an 'any' type.
}
```

인터페이스에 `id: string` 이 적혀 있어도 클래스 메서드에는 문맥 타입으로 전달되지 않는다. 같은 모양을 객체 리터럴로 쓰면 결과가 다르다.

```ts
const h = {
	handle(id) { return id.length > 0; },   // id: string 으로 추론
} satisfies Handler;
```

객체 리터럴은 기대 타입이 있는 표현식이고, 클래스 멤버는 선언이다. 문맥 타이핑은 표현식에만 작동한다. 추상 클래스를 `extends` 해도 마찬가지여서 `abstract run(id: string)` 을 `run(id) {}` 로 구현하면 똑같이 TS7006 이 난다.

`strict` 가 꺼진 프로젝트에서는 오류조차 없이 `id` 가 `any` 가 된다. 인터페이스를 구현했으니 안전하다고 믿는 코드가 실제로는 본문 전체에서 검사를 잃는다. 레거시 저장소에서 `noImplicitAny` 를 켤 때 구현 클래스에 오류가 몰리는 이유 중 하나다.

시그니처를 반복해서 적기 싫으면 두 가지 우회가 있다.

```ts
class S1 {
	handle: Handler["handle"] = (id, opts) => opts?.dry ?? id === "";
}

class S2 {
	handle(...[id, opts]: Parameters<Handler["handle"]>): ReturnType<Handler["handle"]> {
		return !!opts && id !== "";
	}
}
```

첫 번째는 프로퍼티에 대입하는 화살표 함수라서 표현식이고, 문맥 타입을 받는다. 대신 프로토타입이 아니라 인스턴스마다 함수가 생기고, 서브클래스에서 `super.handle()` 을 부를 수 없다. 두 번째는 프로토타입 메서드를 유지하지만 읽기 어렵다. 구현체가 한두 개면 타입을 그대로 다시 적는 편이 낫다.

## 3. 구현하지 않은 멤버는 클래스에 없다

```ts
class A2 implements Handler {
	handle(id: string) { return true; }
}

new A2().name;                       // TS2339: Property 'name' does not exist on type 'A2'.
new A2().handle("a", { dry: true }); // TS2554: Expected 1 arguments, but got 2.
```

옵셔널 멤버는 없어도 할당 가능하므로 `implements` 검사는 통과한다. 하지만 클래스 타입에 멤버가 추가되지는 않는다. 두 번째 인자도 같다. 매개변수가 적은 함수는 많은 함수 타입에 할당할 수 있어 검사는 통과하고, `A2` 를 직접 쓰는 쪽은 한 개만 받는 메서드를 본다.

여기서 나오는 실무 문제는 조용한 기능 누락이다. 인터페이스에 `opts` 를 추가해도 기존 구현체는 오류 없이 컴파일되고, 전달된 `dry: true` 는 무시된다. 미리 보기를 요청했는데 실제로 삭제가 실행되는 식이다. 의미가 달라지는 옵션은 별도 메서드나 필수 필드로 추가해야 컴파일러가 구현체를 찾아 준다.

오타도 비슷하게 새어 나간다. 옵셔널 멤버의 이름을 잘못 적으면 새 멤버를 하나 만든 것으로 처리된다. 클래스에는 객체 리터럴의 초과 프로퍼티 검사가 없다. 모든 옵셔널 멤버를 반드시 구현하게 하려면 `Required` 를 쓴다.

```ts
class R1 implements Required<Handler> {
	handle(id: string) { return true; }
	// TS2420 ... Property 'name' is missing in type 'R1' but required in type 'Required<Handler>'.
}
```

모든 멤버가 옵셔널인 타입에는 약한 타입 검사가 작동한다. `{ a?: number; b?: string }` 을 구현하면서 `c` 만 선언하면 TS2559 가 난다. 하지만 겹치는 이름이 하나라도 있으면 나머지 오타는 통과한다. `Partial<Handler>` 를 구현한 클래스에 `name` 과 `handel()` 을 넣었더니 오류가 없었다. 본문이 빈 클래스도 통과했다.

## 4. 필드 추론은 인터페이스를 보지 않는다

```ts
interface Mode { mode: "a" | "b" }

class B1 implements Mode { mode = "a"; }                  // TS2416: string 은 "a" | "b" 에 할당 불가
class B2 implements Mode { readonly mode = "a"; }         // 통과, 타입은 "a"
class B3 implements Mode { mode: Mode["mode"] = "a"; }    // 통과, 타입은 "a" | "b"
```

`B1` 은 가변 필드라서 `"a"` 가 `string` 으로 확장된 뒤 비교된다. 오류 메시지는 값이 틀렸다고 말하지만 원인은 추론 순서다. `B2` 는 확장이 일어나지 않아 통과하고, 타입이 `"a"` 로 고정된다. 나중에 값을 바꿀 필드라면 `B3` 처럼 적는다. 인덱스 접근 타입으로 적으면 인터페이스가 바뀔 때 따라간다.

`readonly` 는 어느 방향으로도 지켜지지 않는다.

```ts
interface ReadId { readonly id: string }
class C1 implements ReadId { id = "x"; }
new C1().id = "changed";                              // 허용

interface MutId { id: string }
class C3 implements MutId { readonly id: string = "x"; }  // 허용
class C4 implements MutId { get id() { return "x"; } }    // 허용
```

`C1` 은 읽기 전용 계약을 구현했지만 구현체 자체는 가변이다. 반대로 `C4` 는 게터만 있어서 `MutId` 타입 변수로 대입하면 런타임에 `TypeError` 가 난다. 할당 가능성 검사가 `readonly` 를 비교하지 않기 때문에 생기는 구멍이고, `implements` 는 그 규칙을 그대로 쓴다.

접근 제어자는 비교한다. 구현 멤버를 `private` 으로 두면 `Property 'id' is private in type 'C5' but not in type 'MutId'` 로 실패한다.

## 5. 메서드 표기와 프로퍼티 표기는 검사 강도가 다르다

```ts
interface MethodStyle { handle(id: string): boolean }
interface PropStyle { handle: (id: string) => boolean }

class A3 implements MethodStyle { handle(id: "x") { return true; } }  // 통과
class A4 implements PropStyle { handle(id: "x") { return true; } }    // TS2416
```

`A3` 는 `"x"` 만 받는 메서드인데 모든 문자열을 받는다는 계약을 통과한다. 메서드 표기로 선언된 매개변수는 `strictFunctionTypes` 아래에서도 양방향으로 비교된다. 배열처럼 변성을 엄격히 따지면 쓸 수 없게 되는 타입을 위한 예외다.

판정을 가르는 것은 인터페이스 쪽 표기다. `A4` 는 클래스에서 메서드로 구현했지만 인터페이스가 프로퍼티 표기라서 오류가 났다. 그러므로 플러그인이나 핸들러처럼 여러 팀이 구현하는 인터페이스는 프로퍼티 표기로 선언하면 구현체 전체의 검사가 강해진다. ESLint 의 `@typescript-eslint/method-signature-style` 규칙이 이것을 강제한다.

반환 타입에는 `void` 예외가 있다. `run(): void` 를 `run() { return 3; }` 이나 `async run()` 으로 구현해도 통과한다. 문제는 후자다. 인터페이스를 통해 호출하는 쪽은 Promise 가 돌아온다는 것을 모르므로 기다리지 않고, 거부되면 처리되지 않은 거부가 된다. 비동기 구현을 허용할 계획이면 `void | Promise<void>` 로 적고 호출부가 `await` 하게 만든다.

오버로드도 느슨하다. 인터페이스가 `f(a: string): string; f(a: number): number` 를 요구할 때 `f(a: any): any` 하나로 통과한다. 그 클래스를 직접 쓰면 오버로드가 아니라 `any` 가 보인다. 클래스에도 오버로드 시그니처를 다시 선언해야 한다.

## 6. 생성자와 정적 멤버는 대상이 아니다

`implements` 가 비교하는 것은 인스턴스 타입이다. 생성자 시그니처와 정적 멤버는 클래스 값, 즉 `typeof Class` 쪽에 속한다.

```ts
interface ServiceCtor {
	new (url: string): { call(): number };
	create(): unknown;
}

class S implements ServiceCtor {      // TS2420: Property 'create' is missing in type 'S'
	static create() { return 1; }
	constructor(url: string) {}
	call() { return 1; }
}
```

`static create` 가 있는데도 인스턴스에 `create` 가 없다고 한다. 클래스 값을 검사하려면 선언 뒤에 한 줄을 붙인다.

```ts
class Good {
	static create() { return new Good("u"); }
	constructor(readonly url: string) {}
	call() { return 1; }
}
Good satisfies ServiceCtor;

class Bad {
	constructor(readonly n: number) {}
	call() { return 1; }
}
Bad satisfies ServiceCtor;   // TS2741: Property 'create' is missing in type 'typeof Bad'
```

`const Good: ServiceCtor = class { ... }` 도 검사는 된다. 다만 변수 타입이 `ServiceCtor` 로 넓어져 `url` 같은 추가 멤버가 사라지고, `Good` 을 타입 이름으로 쓸 수도 없다. `satisfies` 문장은 둘 다 잃지 않는다. 출력 JS 에 `Good;` 이라는 의미 없는 식이 남지만 부작용은 없다. 린트의 `no-unused-expressions` 에 걸리면 예외 처리가 필요하다.

## 7. 클래스도 implements 할 수 있다

클래스 이름은 인스턴스 타입으로 쓰이므로 `implements` 뒤에 올 수 있다. 테스트 대역을 만들 때 유용하다.

```ts
class Svc {
	constructor(readonly url: string) {}
	call(): number { return fetchCount(this.url); }
}

class FakeSvc implements Svc {
	url = "fake";
	call() { return 2; }
}
```

`extends Svc` 와 달리 원본 생성자가 실행되지 않고 코드도 가져오지 않는다. `Svc` 에 메서드가 추가되면 `FakeSvc` 에서 바로 오류가 난다.

비공개 멤버가 하나라도 있으면 이 방법은 막힌다.

```ts
class P { private secret = 1; protected q = 2; open() { return 1; } }

class Q implements P { open() { return 1; } }
// TS2720: Class 'Q' incorrectly implements class 'P'. Did you mean to extend 'P' ...

class Q2 implements Pick<P, keyof P> { open() { return 2; } }   // 통과
```

`keyof P` 에는 공개 멤버만 들어가므로 `Pick` 이 공개 표면만 뽑아낸다. 여기까지는 되지만 `Q2` 를 `P` 자리에 넘길 수는 없다. `#token` 을 가진 클래스로 확인하면 `Property '#token' is missing in type 'Fake' but required in type 'Svc'` 로 거절된다. 결국 소비하는 쪽의 매개변수가 `P` 가 아니라 인터페이스나 `Pick<P, keyof P>` 여야 대역을 주입할 수 있다. NestJS 처럼 클래스를 주입 토큰으로 쓰는 구조에서 비공개 필드가 있는 서비스를 대역으로 바꿀 때 단언이 필요해지는 이유다.

## 8. 구현할 수 있는 타입과 여러 개를 구현할 때

멤버를 정적으로 알 수 있는 객체 타입이면 `type` 별칭이나 인터섹션도 된다. 유니온과 타입 매개변수는 안 된다.

| 대상 | 결과 |
|---|---|
| `type I = { a: number } & { b: string }` | 통과 |
| 판별 유니온 | TS2422 |
| 타입 매개변수 `T` | TS2422 |
| `Required<Handler>`, `Pick<P, K>` | 통과 |

두 인터페이스의 같은 이름 멤버가 서로 다른 타입이면 드러나는 위치가 달라진다. `class M implements IA, IB` 에서 `v` 가 각각 `string`, `number` 이면 클래스 쪽에서 TS2416 이 난다. `interface J extends IA, IB` 는 인터페이스 선언에서 TS2320 이 난다. 후자가 원인에 더 가까우므로 함께 구현될 인터페이스는 하나로 합쳐 두면 진단이 빨라진다.

클래스와 이름이 같은 인터페이스를 선언하면 `implements` 와 전혀 다른 일이 벌어진다.

```ts
class Merge { go() { return this.extra; } }
interface Merge { extra: number }
new Merge().extra.toFixed();   // 컴파일 통과, 런타임 TypeError
```

선언 병합으로 멤버가 타입에만 추가된다. 구현 여부를 검사하지 않고 `strictPropertyInitialization` 도 이 멤버를 보지 않는다. 믹스인 타이핑에 쓰이는 기법이지만, `implements` 를 쓰려다 이름을 같게 지은 경우라면 검사가 통째로 꺼진 셈이다. `no-unsafe-declaration-merging` 규칙으로 막는다.

## 9. override 와의 관계, 그리고 선택 기준

`noImplicitOverride` 는 인터페이스 구현에 관여하지 않는다. 인터페이스 멤버에 `override` 를 붙이면 상속한 클래스가 없다는 TS4112 가 난다. 구현이 있는 부모 메서드를 재정의할 때는 표기가 없으면 TS4114 다. 추상 메서드를 처음 구현하는 경우는 표기 없이도 통과했다.

인터페이스에서 메서드를 지웠을 때 차이가 나타난다. 부모 클래스에서 지우면 `override` 가 붙은 자식에서 오류가 난다. 인터페이스에서 지우면 구현체의 메서드는 아무 오류 없이 남아 죽은 코드가 된다. 인터페이스를 줄일 때는 구현체를 직접 검색해야 한다.

| 기준 | 인터페이스 | 추상 클래스 |
|---|---|---|
| 런타임 존재 | 없음 | 있음, `instanceof` 가능 |
| 공통 구현 | 불가 | 가능 |
| 여러 개 결합 | 가능 | 하나만 |
| DI 토큰 | 별도 심볼 필요 | 클래스 자체를 사용 |
| 누락된 추상 멤버 | TS2420 | TS2515 |
| 구현체 없는 객체 리터럴 | 할당 가능 | 비공개 멤버가 없으면 할당 가능 |

`implements` 를 생략해도 프로그램의 타입 안전성은 그대로다. 실제로 쓰는 자리에서 할당 검사가 다시 일어난다. 그래도 붙이는 이유는 오류 위치 때문이다. 없으면 구현체를 등록하는 먼 파일에서 긴 메시지로 드러나고, 있으면 잘못 적은 메서드에서 드러난다. 구현 의도를 읽는 사람에게 알리고, 편집기의 "구현으로 이동"이 확실히 잡히는 점도 이득이다.

## 참고

- TypeScript Handbook, Classes (implements Clauses, Cautions): https://www.typescriptlang.org/docs/handbook/2/classes.html
- TypeScript Handbook, Type Compatibility: https://www.typescriptlang.org/docs/handbook/type-compatibility.html
- TypeScript Handbook, Declaration Merging: https://www.typescriptlang.org/docs/handbook/declaration-merging.html
- TSConfig, noImplicitOverride: https://www.typescriptlang.org/tsconfig/#noImplicitOverride
- typescript-eslint, method-signature-style: https://typescript-eslint.io/rules/method-signature-style/
- typescript-eslint, no-unsafe-declaration-merging: https://typescript-eslint.io/rules/no-unsafe-declaration-merging/
