Notion 원본: https://www.notion.so/4215a06fd6d38188a966d6f6defc66f6

# TypeScript 함수 타입 할당 가능성: 매개변수 개수(arity) 규칙, 옵셔널·rest 매개변수 호환, void 반환 타입의 대입 규칙과 콜백 함정

> 2026-11-23 신규 주제 · 확장 대상: TypeScript(함수 타입·구조적 타이핑), Javascript(콜백·배열 메서드)

## 학습 목표

- 함수 호출과 함수 대입에서 매개변수 개수 검사가 반대 방향으로 동작하는 결과를 컴파일 에러로 확인한다
- 옵셔널·rest 매개변수가 섞인 함수 타입의 대입 가능 여부를 조건부 타입 테스트로 판정한다
- `void` 반환 타입에 값을 반환하는 함수가 대입되는 조건과 대입되지 않는 조건을 구분한다
- `map(parseInt)`, `forEach(async ...)` 처럼 규칙이 허용해서 생기는 런타임 오동작을 재현하고 차단 수단을 고른다

## 1. 호출은 개수를 맞춰야 하고, 대입은 적어도 된다

함수를 직접 호출할 때 인자 개수가 다르면 에러다. 그런데 함수를 함수 타입 변수에 대입할 때는 매개변수가 더 적은 함수가 그대로 들어간다. 아래 선언을 TypeScript 7.0.2 의 `tsc --strict --noEmit` 으로 검사했다.

```typescript
type Cb = (a: number, b: string) => void;
export const f0: Cb = () => {};
export const f1: Cb = (a) => {};
export const f2: Cb = (a, b) => {};
export const f3: Cb = (a, b, c: boolean) => {};
export const f4: Cb = (a, b, c?: boolean) => {};
f0(1);
function g0() {}
g0(1);
```

| 줄 | 결과 |
| --- | --- |
| `f0`, `f1`, `f2` | 통과 |
| `f3` (필수 매개변수 3개) | TS2322 `Target signature provides too few arguments. Expected 3 or more, but got 2.` |
| `f4` (세 번째가 옵셔널) | 통과 |
| `f0(1)` | TS2554 `Expected 2 arguments, but got 1.` |
| `g0(1)` | TS2554 `Expected 0 arguments, but got 1.` |

`f0` 는 매개변수가 없는 함수지만 타입이 `Cb` 이므로 호출할 때는 `Cb` 의 시그니처를 따라 인자 2개를 요구한다. 대입 검사의 질문은 "이 함수를 `Cb` 로 호출해도 안전한가" 다. `Cb` 로 호출하는 쪽은 항상 인자 2개를 넘기고, JavaScript 함수는 남는 인자를 무시하므로 매개변수가 0~2개인 함수는 모두 안전하다. 반대로 필수 매개변수가 3개인 `f3` 은 세 번째 인자를 받지 못한 채 실행되므로 거부된다. 에러 메시지의 "Target signature provides too few arguments" 는 대입 대상 타입이 넘겨 줄 인자가 모자라다는 뜻이다.

이 규칙이 없으면 `[1, 2, 3].forEach((x) => ...)` 를 쓸 수 없다. `forEach` 의 콜백 타입은 `(value, index, array) => void` 인데, 세 매개변수를 모두 선언하도록 강제하면 거의 모든 콜백에 쓰지 않는 매개변수가 붙는다. 런타임의 `Function.prototype.length` 도 선언된 필수 매개변수 개수만 세며, Node.js 22 에서 `(a, b) => {}` 는 2, `(a, b = 1) => {}` 는 1, `(...r) => {}` 는 0 을 반환했다.

## 2. 옵셔널 매개변수의 호환

옵셔널 매개변수는 "넘어오지 않을 수 있음" 을 뜻하므로 타입이 `T | undefined` 로 넓어진다. 대입 방향에 따라 결과가 갈린다.

```typescript
type Opt = (a?: number) => void;
type Req = (a: number) => void;
export const o1: Opt = (a: number) => {};
export const q1: Req = (a?: number) => {};
export const s5: () => void = (a?: number) => {};
export const s6: () => void = (a: number) => {};
```

`o1` 은 TS2322 가 났고 상세 메시지는 `Type 'number | undefined' is not assignable to type 'number'` 였다. `Opt` 로 호출하는 쪽은 인자를 생략할 수 있는데 대입된 함수는 `number` 가 반드시 온다고 가정하기 때문이다. `q1` 은 통과한다. 옵셔널을 받을 수 있는 함수는 항상 값이 오는 호출에도 문제가 없다. `s5` 는 통과, `s6` 은 `Expected 1 or more, but got 0` 으로 실패했다. `o1` 의 에러는 `strictFunctionTypes` 가 켜져 있을 때만 나며, `--strictFunctionTypes false` 로 다시 검사하자 사라졌다.

여기서 콜백 타입을 설계할 때의 지침이 나온다. 라이브러리가 콜백에 인덱스를 항상 넘겨 준다면 콜백 타입은 `(item: T, index: number) => void` 로 쓴다. `index?: number` 로 쓰면 "호출하는 쪽이 인덱스를 생략할 수도 있다" 는 뜻이 되어, 핸들러 작성자가 `undefined` 를 처리해야 한다. 인덱스를 쓰지 않는 핸들러는 1절의 규칙으로 이미 대입 가능하므로 옵셔널로 만들 이유가 없다.

## 3. rest 매개변수의 호환과 불건전성

rest 매개변수는 개수가 정해지지 않은 매개변수 목록으로 취급되고, 검사는 타입만 본다.

```typescript
type Rest = (...args: number[]) => void;
export const s1: Rest = (a: number, b: number) => {};
export const s2: (a: number, b: number) => void = (...args: number[]) => {};
export const s3: Rest = (a: string) => {};
export const s4: () => void = (...args: number[]) => {};
```

`s3` 만 타입 불일치(TS2322)로 실패하고 나머지는 통과했다. `s1` 은 건전하지 않다. `Rest` 타입은 인자 0개 호출을 허용하는데 대입된 함수는 2개를 요구한다. 실제로 `s1()` 을 실행하면 `a`, `b` 가 모두 `undefined` 이고 `a + b` 는 `NaN` 이었다. 컴파일러는 rest 매개변수를 "옵셔널 매개변수가 무한히 이어진 것" 처럼 다루면서, 필수 매개변수와의 대응은 느슨하게 허용한다. 래퍼 함수를 `(...args: any[]) => any` 로 받는 패턴이 편한 이유이자 위험한 이유다.

`Parameters<F>["length"]` 로 개수 정보를 타입 수준에서 꺼내면 컴파일러가 보는 모습이 드러난다. `(a: number, b: string) => void` 는 `2`, `(a: number, b?: string) => void` 는 `1 | 2`, rest 가 있는 함수는 `number` 다.

## 4. 조건부 타입으로 확인한 할당 가능성

대입 가능 여부는 `S extends T ? true : false` 로 타입 수준에서 단정할 수 있다. `Equal`·`Expect` 헬퍼로 아래 16개 단정을 작성했고 `tsc --strict --noEmit` 이 에러 없이 통과했다(16건 통과, 0건 실패).

| 원본 (대입되는 쪽) | 대상 | 결과 |
| --- | --- | --- |
| `() => void` | `(a: number) => void` | true |
| `(a: number) => void` | `() => void` | false |
| `() => number` | `() => void` | true |
| `() => void` | `() => number` | false |
| `() => void` | `() => undefined` | false |
| `void` | `undefined` | false |
| `undefined` | `void` | true |
| `(...a: number[]) => void` | `(a: number, b: number) => void` | true |
| `(a: number, b: number) => void` | `(...a: number[]) => void` | true |
| `(a?: number) => void` | `(a: number) => void` | true |
| `(a: number) => void` | `(a?: number) => void` | false |

나머지 5건은 3절의 `Parameters<F>["length"]` 4건과 `ReturnType<() => void>` 가 `void` 라는 단정이다. 처음에 `void | undefined` 가 `void` 와 같다는 단정도 넣었는데 실패해서 제외했다. 유니온에서 `undefined` 가 `void` 로 흡수되지 않는다는 뜻이다.

## 5. void 반환 타입: 값을 반환해도 대입된다

반환 타입이 `void` 인 함수 타입에는 값을 반환하는 함수를 대입할 수 있다. 4절의 `(() => number) extends (() => void)` 가 `true` 인 이유다.

```typescript
type V = () => void;
export const v1: V = () => 123;
export const r1 = v1();
export function fv(): void { return 123; }
if (v1()) {}
export const r2: number = v1();
export const u1: () => undefined = v1;
export function fu(): undefined {}
export function fn2(): number {}
```

| 줄 | 결과 |
| --- | --- |
| `v1` | 통과. 런타임에 `v1()` 은 `123` 을 반환 |
| `r1` | 타입이 `void` 로 방출됨 |
| `fv` | TS2322 `Type 'number' is not assignable to type 'void'` |
| `if (v1())` | TS1345 `An expression of type 'void' cannot be tested for truthiness` |
| `r2` | TS2322 `Type 'void' is not assignable to type 'number'` |
| `u1` | TS2322 `Type 'void' is not assignable to type 'undefined'` |
| `fu` | 통과 (TypeScript 5.1 부터 `undefined` 반환 함수는 `return` 생략 가능) |
| `fn2` | TS2355 `A function whose declared type is neither 'undefined', 'void', nor 'any' must return a value` |

`void` 는 "반환값이 없다" 가 아니라 "반환값을 쓰지 않겠다" 는 호출자 쪽 약속이다. 그래서 함수 타입의 반환 위치에 있을 때는 어떤 반환 타입이든 받아들이고, 대신 호출 결과는 `void` 로 굳어서 조건식에도 대입에도 쓸 수 없다. 반면 함수 선언에 `: void` 를 직접 적은 `fv` 는 구현자가 "반환하지 않는다" 고 선언한 것이므로 값 반환이 에러다. 같은 `void` 가 문맥 타입으로 들어올 때와 선언 주석으로 쓰일 때 다르게 동작한다.

이 관대함이 필요한 대표 사례가 `[1, 2].forEach((x) => out.push(x))` 다. `push` 는 새 길이(`number`)를 반환하므로 화살표 함수의 반환 타입은 `number` 인데, 규칙이 없다면 중괄호로 감싸 `{ out.push(x); }` 로 써야 한다. 제네릭 추론에서는 값이 그대로 흐른다. `declare function run<T>(f: () => T): T` 에 `run(() => {})` 를 넘기면 `T` 는 `void` 로 추론됐다.

관대함은 `void` 가 반환 타입 자리에 직접 있을 때만 적용된다. 한 겹 안으로 들어가면 일반 할당 규칙이다.

```typescript
export async function pv(): Promise<void> { return 1; }
export const pv2: () => Promise<void> = async () => 1;
export const arr: void[] = [1, 2];
```

세 줄 모두 TS2322 였다. `pv2` 의 메시지는 `Type 'Promise<number>' is not assignable to type 'Promise<void>'` 다. 비동기 콜백 타입을 `() => Promise<void>` 로 선언하면 값을 반환하는 `async` 함수를 그대로 넘길 수 없다는 점은 API 설계에서 알아 둘 만하다.

## 6. 규칙이 허용해서 생기는 런타임 오동작

두 규칙이 겹치면 컴파일은 통과하지만 의도와 다르게 동작하는 코드가 나온다. 첫째는 매개변수가 더 많은 함수를 콜백으로 넘기는 경우다.

```typescript
export const p = ["1", "2", "3"].map(parseInt);
export const p2 = ["1", "2", "3"].map((s) => parseInt(s, 10));
```

`p` 의 타입은 `number[]` 로 방출되고 에러가 없다. 실행 결과는 `[ 1, NaN, NaN ]` 이었고, `["10", "10", "10", "10"].map(parseInt)` 는 `[ 10, NaN, 2, 3 ]` 이었다. `map` 이 넘기는 두 번째 인자(인덱스)가 `parseInt(string, radix)` 의 진법으로 들어가기 때문이다. 0 은 진법 자동 판별이라 10 이 나오고, 1 은 유효하지 않은 진법이라 `NaN`, 2 와 3 은 각각 이진수·삼진수 `"10"` 이다. `(string, number?) => number` 는 `(string, number, string[]) => unknown` 에 타입상 완전히 맞으므로 타입 검사로는 막을 수 없다. 옵셔널 매개변수가 있는 함수를 콜백 자리에 이름만 넘기지 않고 화살표 함수로 감싸는 습관이 유일한 방어다. 라이브러리 함수에 옵셔널 매개변수가 나중에 추가되어도 같은 문제가 생긴다.

둘째는 `void` 콜백에 `async` 함수를 넘기는 경우다.

```typescript
const ids: number[] = [];
const results = [1, 2, 3].forEach(async (x) => { await null; ids.push(x); });
console.log(ids, results);
export const v3: () => void = async () => {};
```

출력은 `[] undefined` 였다. `forEach` 는 콜백이 반환한 `Promise` 를 버리므로 기다리지 않고 다음 줄로 넘어간다. `Promise<void>` 를 반환하는 함수가 `() => void` 에 대입되는 것은 5절의 규칙 그대로이고, `v3` 도 에러가 없었다. 콜백 안에서 예외가 나면 처리되지 않은 거부(unhandled rejection)가 된다. 순차 실행이 필요하면 `for...of` 와 `await` 를, 병렬 실행이 필요하면 `await Promise.all(items.map(async ...))` 를 쓴다. typescript-eslint 의 `no-misused-promises`(`checksVoidReturn`)와 `no-floating-promises` 가 이 패턴을 보고한다. 규칙 동작은 문서 기준이며 이번에 실행해 검증하지는 않았다.

## 7. 콜백 개수만 다른 오버로드를 만들지 않는다

1절의 규칙 때문에 콜백 매개변수 개수로 오버로드를 나누는 것은 의미가 없고, 오히려 추론을 망친다.

```typescript
export function ov(cb: (x: number) => void): void;
export function ov(cb: (x: number, y: number) => void): void;
export function ov(cb: (...a: number[]) => void) {}
ov((x, y) => {});
```

호출 줄에서 `x` 와 `y` 모두 TS7006(`Parameter implicitly has an 'any' type`)이 났다. 오버로드 후보가 둘이라 콜백 매개변수의 문맥 타입이 정해지지 않은 것이다. 두 번째 시그니처 하나만 남기면 매개변수가 1개인 콜백도 대입 가능하므로 호출자 입장에서 잃는 것이 없고, 추론도 정상으로 돌아온다. TypeScript 문서의 선언 파일 작성 지침(Do's and Don'ts)도 콜백 개수만 다른 오버로드를 쓰지 말고 최대 개수 시그니처 하나만 쓰라고 권한다.

## 8. 메서드 표기와 프로퍼티 표기: 엄격함은 대상 쪽 선언이 정한다

매개변수 타입의 방향 검사(`strictFunctionTypes`)는 개수 규칙과 별개지만 함께 판단해야 한다. `MouseEvent` 만 처리하는 함수를 `Event` 를 넘기는 자리에 넣을 수 있는지 네 가지로 확인했다.

```typescript
interface Handler { handle(e: MouseEvent): void }
export const h1: Handler = { handle(e: Event) {} };
declare const narrow: (e: MouseEvent) => void;
export const h3: (e: Event) => void = narrow;
declare const mNarrow: { handle(e: MouseEvent): void };
export const h4: { handle(e: Event): void } = mNarrow;
export const h5: { handle: (e: Event) => void } = mNarrow;
```

`h3` 과 `h5` 는 TS2322(`Type 'Event' is missing the following properties from type 'MouseEvent'`)였고 `h1` 과 `h4` 는 통과했다. 원본 `mNarrow` 가 같은데 결과가 다른 이유는 대상 타입의 표기 때문이다. 대상이 메서드 표기(`handle(e: Event): void`)면 양방향 검사가 적용되어 좁은 매개변수 함수도 들어가고, 프로퍼티 표기(`handle: (e: Event) => void`)면 엄격하게 검사한다. `--strictFunctionTypes false` 에서는 `h3`, `h5` 에러가 모두 사라졌다. 콜백을 담는 인터페이스를 직접 정의할 때는 프로퍼티 표기로 써야 좁은 핸들러가 넓은 자리에 들어가는 실수를 컴파일러가 잡는다.

## 9. 정리

| 상황 | 컴파일러 동작 | 대응 |
| --- | --- | --- |
| 매개변수가 적은 함수를 대입 | 허용 (안전) | 콜백 타입에 옵셔널을 붙이지 않는다 |
| 필수 매개변수가 더 많은 함수를 대입 | TS2322 | 호출하는 쪽 시그니처를 늘리거나 래퍼 작성 |
| 옵셔널 매개변수가 있는 함수를 콜백으로 전달 | 허용 (위험) | 화살표 함수로 감싸 인자를 명시 |
| 고정 매개변수 함수를 rest 타입에 대입 | 허용 (불건전) | rest 타입을 튜플로 좁힌다 |
| 값 반환 함수를 `() => void` 에 대입 | 허용 | 반환값이 필요하면 `unknown` 이나 구체 타입 사용 |
| `async` 함수를 `() => void` 에 대입 | 허용 (위험) | `no-misused-promises`, 콜백 타입을 `Promise<void>` 로 |
| `Promise<number>` 를 `Promise<void>` 에 대입 | TS2322 | 반환을 버리거나 타입을 맞춘다 |

## 참고

- TypeScript Handbook, Type Compatibility (Comparing two functions): https://www.typescriptlang.org/docs/handbook/type-compatibility.html
- TypeScript Handbook, More on Functions (Optional Parameters in Callbacks, Return type void): https://www.typescriptlang.org/docs/handbook/2/functions.html
- TypeScript Declaration Files, Do's and Don'ts (Callback Types, Overloads and Callbacks): https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html
- TypeScript FAQ (Why are functions with fewer parameters assignable to functions that take more parameters?): https://github.com/microsoft/TypeScript/wiki/FAQ
- TypeScript 2.6 릴리스 노트 (Strict function types): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-6.html
- TypeScript 5.1 릴리스 노트 (Easier Implicit Returns for undefined-Returning Functions): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-1.html
- MDN, parseInt(): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt
- typescript-eslint, no-misused-promises: https://typescript-eslint.io/rules/no-misused-promises/
