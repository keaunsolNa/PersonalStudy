Notion 원본: https://www.notion.so/4475a06fd6d381c38529c59182087200

# TypeScript 함수 객체 타이핑: Function 타입의 any 반환, call·apply·bind 의 제네릭·오버로드 유실, 호출 시그니처와 프로퍼티를 가진 함수, 래퍼 함수의 추론

> 2026-12-31 신규 주제 · 확장 대상: Javascript(함수, this), TypeScript 함수 타입

## 학습 목표

- `Function` 을 구체적인 함수 타입으로 바꾸고 어느 상한을 쓸지 고른다.
- `call`, `apply`, `bind` 가 타입 정보를 잃는 조건을 예측한다.
- 프로퍼티가 붙은 함수를 단언 없이 타이핑한다.
- 제네릭, 오버로드, `this` 를 보존하는 래퍼 함수를 작성한다.

## 1. 확인 환경

TypeScript 7.1.2 `--strict --target es2022`, Node 22.24.0 에서 확인했다. 이후 예제는 다음 함수를 함께 쓴다.

```ts
function add(a: number, b: string): string { return a + b; }
function ident<T>(v: T): T { return v; }
function over(a: string): string;
function over(a: number): number;
function over(a: any): any { return a; }
```

## 2. Function 은 any 로 가는 통로다

```ts
const f: Function = add;
const r = f(1, 2, 3);   // 오류 없음, r 은 any
r.whatever.x;           // 오류 없음
```

`Function` 타입의 값은 어떤 인자로든 호출할 수 있고 결과는 `any` 다. 여기까지는 흔히 알려진 내용이고, 클래스도 받아들인다는 점이 더 위험하다.

```ts
const g: Function = class {};
g();   // 컴파일 통과, 런타임 TypeError
```

클래스 생성자는 `new` 없이 호출할 수 없다. Node 에서 `Class constructor K cannot be invoked without 'new'` 로 실패한다. 콜백을 `Function` 으로 받으면 이 실수를 걸러 주지 못한다. 반대로 `new g()` 는 `Type 'Function' has no construct signatures` 로 막힌다.

`Function` 에서 구체 타입으로 돌아오는 대입도 막힌다. `const h: (x: number) => void = f` 는 TS2322 다. 그래서 한번 `Function` 으로 받으면 이후 코드가 단언을 부르게 된다. 같은 일이 내로잉에서도 일어난다.

```ts
function isFn(x: unknown) {
	if (typeof x === "function") {
		x(1);   // x 는 Function, 결과는 any
	}
}
```

`unknown` 을 `typeof` 로 좁힌 결과가 `Function` 이다. 외부에서 받은 값이면 호출 결과를 `const result: unknown = x(1)` 로 받아 `any` 가 퍼지는 것을 막는다.

## 3. 모든 함수를 받는 상한 고르기

| 타입 | `add` 대입 | 직접 호출 | 클래스 대입 |
|---|---|---|---|
| `Function` | 가능 | 가능, 결과 `any` | 가능 |
| `(...args: any[]) => unknown` | 가능 | 가능, 인자 미검사 | 불가 |
| `(...args: unknown[]) => unknown` | 불가 | 가능 | 불가 |
| `(...args: never[]) => unknown` | 가능 | 인자를 넣으면 오류 | 불가 |

세 번째가 안전해 보이지만 거의 아무 함수도 받지 못한다. 매개변수는 반공변이라 `unknown` 을 받을 수 있는 함수여야 하고, `add` 는 `number` 만 받으므로 TS2322 다.

네 번째는 반대로 모든 함수를 받는다. `never` 는 모든 타입에 할당되기 때문이다. 대신 직접 호출하면 `1` 을 `never` 에 넣을 수 없다는 TS2345 가 난다. 단, 인자 없이 `f()` 로 부르는 것은 통과한다. 나머지 매개변수는 0개도 허용하기 때문이다.

제네릭 제약에는 이 형태가 잘 맞는다. 함수 자체는 `F` 로 정확히 잡히고, 본문에서는 인자를 제대로 구한 뒤에만 호출하도록 강제된다.

```ts
function register<F extends (...args: never[]) => unknown>(fn: F): F {
	return fn;
}
register(add);        // F 는 (a: number, b: string) => string
register(class {});   // TS2345
```

표준 `Parameters<T>` 와 `ReturnType<T>` 의 제약은 `(...args: any) => any` 다. `never[]` 제약을 가진 `F` 도 여기에 넣을 수 있어 함께 써도 문제가 없다.

## 4. call 과 apply 는 언제 검사되는가

`strictBindCallApply` 가 켜져 있으면 세 메서드의 인자를 원래 함수에 맞춰 검사한다. `strict` 에 포함된다.

```ts
add.call(null, 1, 2);        // TS2345: number 는 string 에 할당 불가
add.call(null, 1);           // TS2554: Expected 3 arguments, but got 2.
add.apply(null, [1]);        // TS2345: Source has 1 element(s) but target requires 2.
```

개수 오류 메시지는 `this` 인자를 포함해서 센다. 매개변수가 두 개인 함수인데 세 개가 필요하다고 나오는 이유다.

옵션을 끄면 전부 `any` 다. `strict` 를 켠 채 이 옵션만 끄고 `add.call(null, 1, 2, 3).foo.bar` 와 `add.bind(null, "bad")` 를 컴파일했더니 오류가 하나도 없었다. 오래된 설정 파일에 `"strictBindCallApply": false` 가 남아 있다면 되살릴 가치가 크다.

구현은 `lib.es5.d.ts` 에 있는 평범한 제네릭이다. 화살표 함수와 일반 함수의 값은 `CallableFunction` 으로, 클래스는 `NewableFunction` 으로 취급되고 거기에 다음 선언이 있다.

```ts
interface CallableFunction extends Function {
	call<T, A extends any[], R>(this: (this: T, ...args: A) => R, thisArg: T, ...args: A): R;
	bind<T>(this: T, thisArg: ThisParameterType<T>): OmitThisParameter<T>;
	// 인자를 받는 bind, apply 오버로드 생략
}
```

특별한 컴파일러 규칙이 아니라 추론이므로, 추론이 못 하는 일은 `call` 도 못 한다.

## 5. 제네릭과 오버로드가 사라지는 지점

```ts
const a: number = ident.call(null, 1);
// TS2322: Type 'unknown' is not assignable to type 'number'.

over.call(null, "a");
// TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
```

`call` 이 `A` 와 `R` 을 추론할 때 `ident` 의 `T` 는 아직 정해지지 않은 상태라 `unknown` 으로 굳는다. 오버로드에서는 마지막 시그니처 하나만 추론에 쓰인다. `over("a")` 는 되는데 `over.call(null, "a")` 는 안 되는 결과가 여기서 나온다. 마지막 시그니처를 가장 넓게 두라는 관례가 `Parameters`, `ReturnType` 뿐 아니라 `call` 에도 이득인 이유다.

`bind` 는 인자를 미리 묶느냐에 따라 갈린다.

```ts
const b1 = ident.bind(null);
const n: number = b1(1);     // 통과, 제네릭 유지

const b2 = over.bind(null);
b2("a"); b2(1);              // 둘 다 통과, 오버로드 유지
```

`this` 만 묶는 `bind` 는 타입 `T` 전체를 받아 `OmitThisParameter<T>` 를 돌려준다. 이 타입은 명시적인 `this` 매개변수가 없으면 원래 타입을 그대로 반환하므로 손실이 없다. 부분 적용은 `(this: T, ...args: [...A, ...B]) => R` 로 분해해서 추론한다. 옵셔널 매개변수는 이 과정에서도 유지되어, `opt(a: number, b?: string)` 에서 `opt.bind(null, 1)` 의 결과는 `()` 와 `("x")` 를 모두 받고 숫자는 거절했다.

부분 적용이 필요하면 화살표 함수가 더 예측 가능하다. `(b: string) => add(1, b)` 는 어느 시그니처를 고를지 호출 시점에 정해지므로 오버로드도 정상으로 해석된다.

## 6. this 는 선언해야 검사된다

```ts
class K {
	n = 1;
	inc(by: number) { return this.n + by; }
}
new K().inc.call({}, 1);      // 통과
```

메서드에 `this` 매개변수가 없으면 무엇을 넘겨도 된다. 위 코드는 `undefined + 1` 이 되어 `NaN` 을 돌려준다. 한 단어를 추가하면 세 곳이 모두 검사된다.

```ts
class K2 {
	n = 1;
	inc(this: K2, by: number) { return this.n + by; }
}
new K2().inc.call({}, 1);     // TS2739
const f = new K2().inc;
f(1);                         // TS2684: The 'this' context of type 'void' ...
new K2().inc.bind({});        // TS2769
const ok = new K2().inc.bind(new K2());
ok(1);                        // 통과
```

콜백으로 자주 넘기는 메서드에 붙이면 분리 호출 실수를 컴파일 단계에서 잡는다. 이 매개변수는 출력 JS 에서 지워진다.

타입이 말해 주지 않는 런타임 규칙도 있다. 이미 묶인 함수는 다시 묶이지 않는다. `{ n: 1 }` 에 `bind` 한 함수를 `call({ n: 2 })` 나 `bind({ n: 3 })` 로 불러도 결과는 1이었다. 화살표 함수에 `call` 로 넘긴 `this` 도 무시된다. 두 경우 모두 컴파일 오류가 없다.

`bind` 는 호출할 때마다 새 함수를 만든다. 그래서 다음 해제는 실패한다.

```ts
target.addEventListener("x", this.on.bind(this));
target.removeEventListener("x", this.on.bind(this));   // 다른 함수라 제거되지 않음
```

실제로 이벤트를 보내면 핸들러가 한 번 실행됐다. 묶은 결과를 필드에 저장하거나 `AbortSignal` 로 해제한다.

`apply` 로 배열을 펼치는 코드에는 길이 한계가 있다. `Math.max.apply(null, arr)` 는 이 환경에서 10만 개는 됐고 20만 개는 `RangeError: Maximum call stack size exceeded` 였다. 전개 구문도 인자를 쌓는 방식이 같으므로 큰 배열은 `reduce` 나 루프로 바꾼다.

## 7. 프로퍼티를 가진 함수

호출 시그니처를 가진 인터페이스는 화살표 함수만으로 만족되지 않는다.

```ts
interface Counter {
	(step: number): number;
	count: number;
	reset(): void;
}

const c1: Counter = (s: number) => s;
// TS2739: ... is missing the following properties from type 'Counter': count, reset
```

단언 없이 만드는 방법은 두 가지다.

```ts
const c2: Counter = Object.assign((s: number) => s, {
	count: 0,
	reset() {},
});

function make(): Counter {
	const c = (s: number) => s;
	c.count = 0;
	c.reset = () => { c.count = 0; };
	return c;
}
```

두 번째는 컴파일러가 함수 선언이나 `const` 에 이어지는 프로퍼티 대입을 인식해 타입에 더해 주는 기능이다. 조건이 까다롭다. `let` 으로 선언하거나 변수에 `(x: number) => number` 처럼 타입을 직접 적으면 `Property 'tag' does not exist` 가 난다. 선언 파일에는 네임스페이스 병합으로 나온다.

```ts
export declare function f(x: number): number;
export declare namespace f {
	var memo: Map<string, number>;
}
```

`Object.assign` 방식에는 런타임 함정이 있다. 함수의 `name` 과 `length` 는 쓰기 금지 프로퍼티라서 `Object.assign(fn, { name: "x" })` 는 `Cannot assign to read only property 'name'` 으로 실패한다. 타입은 통과하므로 실행해야 드러난다. 이름을 바꾸려면 `Object.defineProperty(fn, "name", { value: "x" })` 를 쓴다.

함수에 원래 `name: string` 과 `length: number` 가 있다는 점은 반대 방향의 구멍도 만든다.

```ts
const user: { name: string } = () => {};     // 통과
const opt: { timeout?: number } = () => 1;   // TS2559, 약한 타입 검사가 잡음
```

이름을 가진 객체를 기대하는 자리에 함수를 넘겨도 오류가 없다. `getUser()` 를 `getUser` 로 적은 실수가 통과할 수 있다. 두 번째처럼 모든 멤버가 옵셔널이면 겹치는 이름이 없어 걸린다.

## 8. 값이거나 함수인 매개변수

설정값을 직접 받거나 계산 함수로 받는 API 는 구체 타입일 때와 제네릭일 때가 다르다.

```ts
function u(x: string | (() => string)) {
	return typeof x === "function" ? x() : x;   // 통과
}

function gen<T>(x: T | (() => T)) {
	return typeof x === "function" ? x() : x;
	// TS2349: Not all constituents of type '(() => T) | (T & Function)' are callable.
}
```

`T` 자체가 함수일 가능성이 있으므로 좁힌 결과에 `T & Function` 이 남는다. 컴파일러가 옳다. `T` 가 함수 타입이면 값인지 계산 함수인지 런타임에 구분할 방법이 없다. React 의 `useState` 에 함수를 저장하려면 `() => fn` 으로 한 번 감싸야 하는 것도 같은 모호성이다. API 를 새로 만든다면 `{ value: T } | { compute: () => T }` 로 나누는 편이 낫다. 이미 있는 API 라면 `(x as () => T)()` 단언을 구현 한 곳에만 둔다.

## 9. 정보를 잃지 않는 래퍼

로깅이나 재시도로 함수를 감쌀 때 어떤 형태로 받느냐가 결과를 정한다.

```ts
function logged<A extends unknown[], R>(fn: (...args: A) => R): (...args: A) => R {
	return (...args) => fn(...args);
}

logged(add)(1, 2);                     // TS2345, 검사 유지
const n: number = logged(ident)(1);    // 통과, 제네릭도 유지
logged(over)("a");                     // TS2345, 오버로드는 마지막만 남음
```

매개변수 목록과 반환 타입을 따로 추론하면 제네릭 함수도 살아남는다. 고차 함수가 함수를 돌려주는 형태일 때 컴파일러가 타입 매개변수를 결과로 옮겨 주기 때문이다. 앞의 `call` 은 함수가 아니라 `R` 을 바로 돌려주므로 이 혜택이 없다. `Parameters<F>` 와 `ReturnType<F>` 로 다시 조립하는 방식보다 이쪽을 먼저 쓴다.

메서드를 감쌀 때는 `this` 도 추론한다.

```ts
function wrapped<This, A extends unknown[], R>(fn: (this: This, ...args: A) => R) {
	return function (this: This, ...args: A): R {
		return fn.apply(this, args);
	};
}
```

안쪽을 화살표 함수로 쓰면 `this` 가 래퍼를 만든 시점의 것으로 고정된다. `function` 이어야 호출 시점의 `this` 가 전달된다. 이렇게 만든 메서드를 분리해 부르면 TS2684 로 걸리는 것도 확인했다.

| 상황 | 선택 |
|---|---|
| 콜백 매개변수 | 실제로 넘기는 인자를 적은 함수 타입 |
| 아무 함수나 저장 | `(...args: never[]) => unknown` |
| 함수를 감싸 같은 모양으로 반환 | `<A extends unknown[], R>` |
| 오버로드 함수를 감쌈 | 시그니처별로 화살표 함수 작성 |
| `this` 고정 | 클래스 필드 화살표 함수나 한 번 저장한 `bind` |
| 부분 적용 | 화살표 함수 |

`Function` 을 써야 하는 경우는 거의 없다. `@typescript-eslint/no-unsafe-function-type` 규칙을 켜면 남은 사용처를 찾을 수 있다.

## 참고

- TypeScript Handbook, More on Functions: https://www.typescriptlang.org/docs/handbook/2/functions.html
- TSConfig, strictBindCallApply: https://www.typescriptlang.org/tsconfig/#strictBindCallApply
- TypeScript 3.4 릴리스 노트, Higher order type inference from generic functions: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html
- typescript-eslint, no-unsafe-function-type: https://typescript-eslint.io/rules/no-unsafe-function-type/
- MDN, Function.prototype.bind: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind
- MDN, Function.prototype.apply: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply
