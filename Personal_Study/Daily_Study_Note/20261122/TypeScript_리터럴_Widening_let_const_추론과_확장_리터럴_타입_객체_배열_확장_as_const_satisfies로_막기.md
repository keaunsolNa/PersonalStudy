Notion 원본: https://www.notion.so/4205a06fd6d38124b9c5e22b2b14b302

# TypeScript 리터럴 확장(Widening): let·const 추론과 확장 리터럴 타입, 객체·배열 리터럴의 확장, null·undefined 확장, as const·satisfies·const 타입 매개변수로 막는 법

> 2026-11-22 신규 주제 · 확장 대상: Javascript(let·const), TypeScript(타입 추론·리터럴 타입)

## 학습 목표

- `const` 와 `let` 선언에서 리터럴 타입이 유지되거나 넓어지는 규칙을 선언 파일 방출 결과로 확인한다
- 객체·배열 리터럴, 함수 반환, 클래스 필드, 제네릭 추론에서 확장이 일어나는 위치를 구분한다
- `null`·`undefined`·빈 배열 초기값이 컴파일러 옵션에 따라 다르게 추론되는 결과를 재현한다
- 타입 주석, `as const`, `satisfies`, `const` 타입 매개변수 중 상황에 맞는 확장 차단 수단을 고른다

## 1. 확장은 "나중에 다른 값이 들어올 자리" 에서 일어난다

`"GET"` 이라는 표현식의 타입은 `string` 이 아니라 리터럴 타입 `"GET"` 이다. 그런데 `let method = "GET"` 의 타입이 `"GET"` 으로 굳으면 `method = "POST"` 가 에러가 되어 `let` 을 쓰는 의미가 없어진다. 그래서 컴파일러는 값이 바뀔 수 있는 자리에 리터럴이 들어갈 때 타입을 기반 원시 타입으로 넓힌다. 이것이 리터럴 확장(widening)이다. 아래 선언을 `tsc --strict --declaration --emitDeclarationOnly`(TypeScript 7.0.2)로 방출해 추론 결과를 확인했다.

```typescript
export const c1 = "GET";
export let l1 = "GET";
export let l2 = c1;
export const c2: "GET" = "GET";
export let l3 = c2;
export const c3 = "GET" as "GET";
export let l3b = c3;
```

```typescript
export declare const c1 = "GET";
export declare let l1: string;
export declare let l2: string;
export declare const c2: "GET";
export declare let l3: "GET";
export declare const c3: "GET";
export declare let l3b: "GET";
```

`l2` 와 `l3` 의 차이가 핵심이다. 둘 다 `"GET"` 타입의 `const` 를 `let` 에 대입했는데 `l2` 는 `string`, `l3` 은 `"GET"` 이다. TypeScript 2.1 에서 리터럴 타입을 항상 추론하도록 바꾸면서(PR #10676, #11126) 리터럴 타입을 두 종류로 나눴기 때문이다. 리터럴 표현식에서 추론으로 생긴 타입은 확장 리터럴 타입(widening literal type)이고, 타입 주석이나 단언처럼 사용자가 직접 적은 리터럴 타입은 비확장 리터럴 타입이다. 화면에는 둘 다 `"GET"` 으로 보이지만, 확장 리터럴 타입은 가변 위치로 흘러들어 갈 때 넓어지고 비확장 리터럴 타입은 그대로 남는다. 두 종류의 구분은 PR 설명에 근거한 것이고, 위 출력은 그 설명과 일치한다.

## 2. 원시 리터럴 종류별 확장 결과

문자열 외의 리터럴도 같은 규칙을 따른다. 다음 선언을 같은 방식으로 방출했다.

```typescript
export let n1 = 1, b1 = true, g1 = 10n;
export const n2 = 1, b2 = true, g2 = 10n;
export enum Color { Red, Green }
export const e1 = Color.Red;
export let e2 = Color.Red;
```

| 초기값 | `const` 추론 | `let` 추론 |
| --- | --- | --- |
| `1` | `1` | `number` |
| `true` | `true` | `boolean` |
| `10n` | `10n` | `bigint` |
| `Color.Red` | `Color.Red` | `Color` |

enum 멤버는 그 enum 전체로 넓어진다.

삼항식처럼 리터럴 유니온이 나오는 경우는 `Equal` 단언으로 확인했다.

```typescript
type Equal<A, B> = (<T>() => T extends A ? 1 : 2) extends (<T>() => T extends B ? 1 : 2) ? true : false;
declare const cond: boolean;
const u1 = cond ? "a" : "b";
const q1: Equal<typeof u1, "a" | "b"> = true;
let u2 = u1;
const q2: Equal<typeof u2, string> = true;
```

두 단언 모두 통과했다. `const u1` 은 `"a" | "b"` 이고 이를 받은 `let u2` 는 `string` 이다. 유니온의 구성원이 모두 확장 리터럴 타입이면 유니온 전체가 넓어진다. 주의할 점이 하나 있다. `export const u1 = cond ? "a" : "b"` 를 선언 파일로 방출하면 `export declare const u1: string` 이 나왔다. 소스 안에서 `typeof u1` 은 `"a" | "b"` 인데, 주석 없는 `const` 의 선언 방출은 넓힌 타입을 적는다. 라이브러리의 공개 상수가 리터럴 유니온이어야 한다면 타입 주석이나 `as const` 를 붙여야 소비자에게 같은 타입이 전달된다.

## 3. 객체 리터럴과 배열 리터럴

`const` 로 선언해도 객체의 프로퍼티와 배열의 요소는 다시 대입할 수 있다. 그래서 `const` 는 바인딩만 고정할 뿐 내부 리터럴의 확장을 막지 못한다.

```typescript
export const o1 = { method: "GET", retry: 3, on: true };
export const a1 = ["a", "b"];
export const a2 = [1, "a"];
export const o3 = { method: c2, m2: c1 };
```

```typescript
export declare const o1: { method: string; retry: number; on: boolean; };
export declare const a1: string[];
export declare const a2: (string | number)[];
export declare const o3: { method: "GET"; m2: string; };
```

`o3` 은 1절의 구분이 프로퍼티에도 적용된다는 것을 보여 준다. 비확장 리터럴 타입인 `c2` 를 넣은 `method` 는 `"GET"` 으로 남고, 확장 리터럴 타입인 `c1` 을 넣은 `m2` 는 `string` 이 된다. 배열은 요소 타입을 넓힌 뒤 최적 공통 타입의 배열로 추론하므로 길이와 위치 정보가 사라진다. 실무에서 가장 자주 부딪히는 형태는 다음 두 가지다.

```typescript
type Method = "GET" | "POST";
declare function request(url: string, method: Method): void;
const req = { url: "/api", method: "GET" };
request(req.url, req.method);

const pair = [1, "a"];
declare function takePair(p: [number, string]): void;
takePair(pair);
takePair([1, "a"]);
```

```text
b.ts(11,18): error TS2345: Argument of type 'string' is not assignable to parameter of type 'Method'.
b.ts(31,10): error TS2345: Argument of type '(string | number)[]' is not assignable to parameter of type '[number, string]'.
  Target requires 2 element(s) but source may have fewer.
```

`req.method` 는 선언 시점에 이미 `string` 으로 굳었으므로 값이 `"GET"` 이어도 `Method` 에 넣을 수 없다. 반면 `takePair([1, "a"])` 는 통과했다. 인자 위치에 리터럴을 직접 쓰면 매개변수 타입 `[number, string]` 이 문맥 타입으로 작용해 튜플로 추론되기 때문이다. 확장 문제는 "리터럴을 변수에 한 번 담았다가 넘길 때" 생긴다.

## 4. 함수 반환 타입과 클래스 필드

반환 타입 주석이 없는 함수도 반환 표현식의 타입을 넓힌다. 다만 규칙이 변수와 완전히 같지는 않다.

```typescript
export function f1() { return "a"; }
export function f2() { return cond ? "a" : "b"; }
export function f3() { return c2; }
export function f5() { return { kind: "a" }; }
export function f6() { return "a" as const; }
```

```typescript
export declare function f1(): string;
export declare function f2(): "a" | "b";
export declare function f3(): "GET";
export declare function f5(): { kind: string; };
export declare function f6(): "a";
```

단일 리터럴을 반환하는 `f1` 은 `string` 으로 넓어지지만 리터럴 두 개의 유니온을 반환하는 `f2` 는 `"a" | "b"` 로 남았다. 변수 선언에서는 `let u2` 가 `string` 이 됐던 것과 다르다. 그래서 `function kind() { return cond ? "ok" : "fail"; }` 같은 함수는 주석 없이도 판별 유니온의 태그로 쓸 수 있지만, 분기 하나가 사라져 반환값이 하나가 되면 반환 타입이 조용히 `string` 으로 바뀐다. 공개 함수의 반환 타입을 주석으로 고정해야 하는 이유 중 하나다.

클래스 필드는 `readonly` 여부가 `const`·`let` 역할을 한다. `class K { readonly r = "a"; m = "a"; }` 의 방출 결과는 `readonly r = "a"`, `m: string` 이었다.

## 5. null·undefined·빈 배열의 확장

`null`, `undefined`, `[]` 로 초기화한 변수는 컴파일러 옵션 조합에 따라 결과가 크게 달라진다. 같은 파일을 세 가지 설정으로 컴파일했다.

```typescript
let x = null;
let y = undefined;
let list = [];
x = 1;
const xn: number = x;
list.push(1); list.push("a");
const lt: (string | number)[] = list;
function g() { return x; }
export const o = { a: null, b: undefined, c: [] };
export function h() { return null; }
```

| 설정 | `let y = undefined` | `o` 의 프로퍼티 | `h()` 반환 | `x = 1`, `list.push` |
| --- | --- | --- | --- | --- |
| `--strict` | `any`(진화) | `null`, `undefined`, `never[]` | `null` | 통과 |
| `--strict --strictNullChecks false` | `any` | `any`, `any`, `any[]` + TS7018 | `any` + TS7010 | 통과 |
| `--strict --noImplicitAny false` | `undefined` | `null`, `undefined`, `never[]` | `null` | TS2322, TS2345 |

`strictNullChecks` 가 꺼져 있으면 `null` 과 `undefined` 는 `any` 로 넓어진다. `noImplicitAny` 가 켜져 있으면 그 자리마다 TS7018, TS7010 이 보고됐다. `strictNullChecks` 가 켜져 있으면 넓어지지 않고 `null`, `undefined`, `never[]` 그대로 남는다.

`--strict` 에서 `let x = null` 뒤의 `x = 1` 과 `const xn: number = x` 가 통과한 것은 확장이 아니라 TypeScript 2.1 의 "진화하는 any" 덕분이다. `noImplicitAny` 가 켜진 상태에서 주석 없이 `null`·`undefined`·`[]` 로 초기화하거나 초기값 없이 선언한 `let`·`var` 는 선언 타입이 `any` 이고, 대입할 때마다 제어 흐름 분석으로 그 지점의 타입이 정해진다. `list` 는 `push(1)`, `push("a")` 를 거쳐 `(string | number)[]` 로 대입됐다. 한계도 같은 실행에서 확인됐다. 중첩 함수 `g` 에서 `x` 를 읽자 다음 에러가 났다.

```text
c.ts(1,5): error TS7034: Variable 'x' implicitly has type 'any' in some locations where its type cannot be determined.
c.ts(9,23): error TS7005: Variable 'x' implicitly has an 'any' type.
```

다른 함수 안에서는 대입 순서를 추적할 수 없기 때문이다. `noImplicitAny` 만 끈 세 번째 설정에서는 진화가 일어나지 않아 `x` 가 `null`, `list` 가 `never[]` 로 고정됐고 `x = 1` 은 `Type '1' is not assignable to type 'null'`, `list.push(1)` 은 `parameter of type 'never'` 에러가 됐다. 초기값이 `null` 인 변수는 `let x: number | null = null` 처럼 주석을 다는 편이 설정과 무관하게 같은 결과를 낸다.

## 6. 제네릭 추론에서의 확장

타입 인자를 추론할 때도 리터럴 후보를 넓힐지 결정한다. 타입 매개변수의 제약과 반환 타입에서의 위치가 결과를 바꾼다.

```typescript
declare function id<T>(x: T): T;
declare function box<T>(x: T): { v: T };
declare function boxS<T extends string>(x: T): { v: T };
declare function boxC<const T>(x: T): { v: T };
```

| 호출 | 추론 결과 |
| --- | --- |
| `const i1 = id("a")` / `let i2 = id("a")` | `"a"` / `string` |
| `box("a")` | `{ v: string }` |
| `boxS("a")` | `{ v: "a" }` |
| `boxC("a")` | `{ v: "a" }` |
| `box({ k: "a", list: [1, 2] })` | `{ v: { k: string; list: number[] } }` |
| `boxC({ k: "a", list: [1, 2] })` | `{ v: { readonly k: "a"; readonly list: readonly [1, 2] } }` |

`T` 가 반환 타입의 최상위에 그대로 나오는 `id` 는 리터럴을 보존한 채 돌려주고, 받는 쪽 선언이 `const` 인지 `let` 인지에 따라 다시 결정된다. `T` 가 `{ v: T }` 처럼 안쪽에 들어가면 가변 위치로 간주되어 `string` 으로 넓어진다. 제약에 원시 타입이 들어간 `T extends string` 은 "리터럴을 원한다" 는 신호로 취급되어 `"a"` 가 유지된다. 이 제약 기법은 원시 값에만 통하고 객체 내부까지는 닿지 않는다. TypeScript 5.0 의 `const` 타입 매개변수는 인자 리터럴을 `as const` 를 붙인 것처럼 추론하므로 객체와 배열 내부까지 리터럴과 `readonly` 가 유지된다.

`const` 타입 매개변수는 호출 지점에 리터럴을 직접 쓸 때만 효과가 있다. `function tag<const T extends readonly string[]>(xs: T): T` 에 `tag(["a", "b"])` 를 넘기면 `readonly ["a", "b"]` 가 나왔지만, `const dyn = ["a", "b"]` 를 거쳐 `tag(dyn)` 으로 넘기면 `string[]` 이었다. `dyn` 은 선언 시점에 이미 넓어졌고 한 번 넓어진 타입은 되돌릴 수 없다.

## 7. 확장을 막는 수단 비교

3절의 `request(req.url, req.method)` 에러를 네 가지 방법으로 고쳐 모두 컴파일했다.

```typescript
const req2 = { url: "/api", method: "GET" } as const;
const req3 = { url: "/api", method: "GET" as const };
const req4: { url: string; method: Method } = { url: "/api", method: "GET" };
const req5 = { url: "/api", method: "GET" } satisfies { url: string; method: Method };
const q5: Equal<typeof req5, { url: string; method: "GET" }> = true;
req5.method = "POST";
req4.method = "POST";
```

네 변수 모두 `request` 호출을 통과했다. 차이는 남는 타입에 있다. `req4` 는 주석 타입 그대로여서 `method` 가 `Method` 이고 `"POST"` 대입이 허용된다. `req5` 는 `satisfies` 가 검사만 하고 추론 타입을 유지하는데, 이때 `Method` 가 문맥 타입으로 작용해 `method` 가 `"GET"` 으로 좁게 남는다. `q5` 단언이 통과했고 `req5.method = "POST"` 는 `TS2322: Type '"POST"' is not assignable to type '"GET"'` 에러가 됐다.

| 수단 | 남는 타입 | 변경 가능 여부 | 형태 검사 |
| --- | --- | --- | --- |
| 타입 주석 | 주석에 적은 타입 | 주석 범위 안에서 가능 | 한다 |
| `as const` | 전체가 리터럴·`readonly`·튜플 | 불가(TS2540) | 하지 않는다 |
| 프로퍼티 단위 `as const` | 해당 프로퍼티만 리터럴 | 그 프로퍼티는 같은 값만 | 하지 않는다 |
| `satisfies T` | 문맥 타입이 리터럴을 허용하는 자리만 리터럴 | 추론된 타입 범위 안에서 가능 | 한다 |
| `const` 타입 매개변수 | 호출 인자 전체가 `as const` 처럼 추론 | 불가 | 제약으로 한다 |

`as const` 의 대가는 가변성 상실이다. `const o2 = { method: "GET", list: [1] } as const` 에서 `o2.method = "POST"` 는 `TS2540: Cannot assign to 'method' because it is a read-only property`, `o2.list.push(2)` 는 `TS2339: Property 'push' does not exist on type 'readonly [1]'` 이 됐다.

## 8. 적용 기준과 함정

값에서 타입을 뽑아 쓰는 패턴은 확장 여부에 전적으로 좌우된다.

```typescript
export const keys = ["id", "name"] as const;
export type Key = (typeof keys)[number];
export const routes = { home: "/", user: "/user" } satisfies Record<string, `/${string}`>;
export type RouteName = keyof typeof routes;
```

`keys` 는 `readonly ["id", "name"]` 로 방출되어 `Key` 가 `"id" | "name"` 이 된다. `as const` 가 없으면 `string[]` 이어서 `Key` 는 `string` 이다. `routes` 는 `{ home: "/"; user: "/user" }` 로 방출되어 키 이름이 보존되고 값 형식도 검사된다. 같은 객체를 `Record<string, ...>` 주석으로 선언하면 방출 타입이 주석 그대로여서 `keyof` 가 `string` 으로 뭉개진다. 설정 객체처럼 "형식은 검사하되 구체적인 키와 값은 남기고 싶은" 경우에는 `satisfies` 가, 값 자체를 불변 상수 집합으로 쓸 때는 `as const` 가 맞다.

`as const` 는 리터럴 표현식에만 붙일 수 있다. 이미 넓어진 변수에 `const bad = s as const` 를 쓰자 `TS1355: A 'const' assertion can only be applied to references to enum members, or string, number, boolean, array, or object literals` 가 났다. 확장은 선언 지점에서 한 번 일어나고 이후에는 복구할 수단이 없으므로 수정 위치는 항상 값이 처음 만들어지는 곳이다.

## 참고

- TypeScript 2.1 릴리스 노트 (Better inference for literal types, Improved any Inference): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html
- TypeScript PR #10676, Always use literal types: https://github.com/microsoft/TypeScript/pull/10676
- TypeScript PR #11126, Widening and non-widening literal types: https://github.com/microsoft/TypeScript/pull/11126
- TypeScript 3.4 릴리스 노트 (const assertions): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html
- TypeScript 4.9 릴리스 노트 (The satisfies Operator): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html
- TypeScript 5.0 릴리스 노트 (const Type Parameters): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html
- TypeScript Handbook, Everyday Types (Literal Inference): https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#literal-inference
