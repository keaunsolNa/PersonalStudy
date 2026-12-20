Notion 원본: https://www.notion.so/43c5a06fd6d381c0a14ff5b9c54ccc09

# TypeScript 반환 타입 추론: return 식 유니온과 리터럴 확장 규칙, void·undefined·never 가 추론되는 조건, 재귀 함수의 TS7023, async·제너레이터 반환, 반환 타입 표기가 바꾸는 오류 위치, isolatedDeclarations

> 2026-12-20 신규 주제 · 확장 대상: TypeScript(타입 추론·내로잉), Javascript(함수·async)

## 학습 목표

- 반환 타입을 생략한 함수의 추론 결과를 `--declaration` 출력으로 확인하고, 리터럴이 넓혀지는 경우와 유지되는 경우를 구분한다.
- `void`, `undefined`, `never` 가 각각 추론되는 조건을 함수 선언과 화살표 함수로 나누어 비교한다.
- 재귀 함수의 TS7023, 누락된 return 의 TS7030·TS2366 을 재현하고 반환 타입 표기로 해소한다.
- 반환 타입 표기가 오류 보고 위치, 판별 유니온 유지, `isolatedDeclarations` 통과 여부에 주는 영향을 코드로 대조한다.

## 1. 반환 타입은 return 식들의 유니온에서 출발한다

반환 타입 표기가 없는 함수는 본문의 모든 `return` 식 타입을 모아 유니온으로 만든다. 아래 결과는 TypeScript 7.1.2, `--strict --declaration` 의 `.d.ts` 출력을 그대로 옮긴 것이다.

```typescript
export function pick(flag: boolean) { if (flag) return 1; return "a"; }
export function mixed(flag: boolean) {
  if (flag) return { ok: true, value: 1 };
  return { ok: false, error: "e" };
}
```

```typescript
export declare function pick(flag: boolean): "a" | 1;
export declare function mixed(flag: boolean): {
    ok: boolean;
    value: number;
    error?: undefined;
} | {
    value?: undefined;
    ok: boolean;
    error: string;
};
```

`mixed` 의 출력에서 두 가지를 읽을 수 있다. 첫째, 객체 리터럴 여러 개가 유니온이 되면 검사기는 한쪽에만 있는 프로퍼티를 다른 쪽에 `?: undefined` 로 채워 넣는다. 덕분에 호출부에서 `r.error` 접근이 TS2339 없이 통과한다. 둘째, `ok` 가 `true`·`false` 가 아니라 `boolean` 으로 넓혀졌다. 객체 리터럴의 프로퍼티는 변경 가능하다고 보고 리터럴 타입을 넓히기 때문이다. 그 결과 `ok` 는 판별자 역할을 하지 못한다. `if (r.ok)` 로 분기해도 `r.value` 는 `number | undefined` 로 남는다. 판별 유니온을 의도했다면 반환 타입을 직접 적거나 각 리터럴에 `as const` 를 붙여야 한다.

```typescript
type Result = { ok: true; value: number } | { ok: false; error: string };
export function mixedTyped(flag: boolean): Result {
  if (flag) return { ok: true, value: 1 };
  return { ok: false, error: "e" };
}
```

배열도 같은 방식으로 넓혀진다. `return [1, "a"]` 는 `(string | number)[]` 로, `return [1, "a"] as const` 는 `readonly [1, "a"]` 로 추론된다. 튜플을 돌려주려는 함수가 배열로 추론되어 호출부의 구조 분해 타입이 전부 유니온이 되는 문제는 대부분 여기서 나온다.

## 2. 리터럴 하나는 넓히고 리터럴 유니온은 유지한다

반환식이 리터럴일 때의 규칙은 직관과 다르다. 같은 버전에서 확인한 출력이다.

| 본문 | 추론된 반환 타입 |
|---|---|
| `return "a";` | `string` |
| `return true;` | `boolean` |
| `return 0;` | `number` |
| `return "a" as const;` | `"a"` |
| `return flag ? 1 : 2;` | `1 \| 2` |
| `if (flag) return 1; return "a";` | `"a" \| 1` |
| `const x = "a"; return x;` | `string` |
| `const r = n > 5 ? "high" : "low"; return r;` | `"high" \| "low"` |
| `let r = n > 5 ? "high" : "low"; return r;` | `string` |

반환식 전체의 타입이 리터럴 하나뿐이면 검사기는 그것을 기본 타입으로 넓힌다. `function lit() { return "a"; }` 를 `"a"` 로 두면 이 함수를 받아 `let` 변수에 담고 다른 문자열을 대입하는 평범한 코드가 깨지기 때문이다. 리터럴이 둘 이상 모여 유니온이 되면 넓히지 않는다. 작성자가 값의 집합을 의도했다고 보는 것이다. `const x = "a"; return x;` 가 `string` 인 이유도 같다. `const` 변수의 타입은 `"a"` 이지만 "넓혀질 수 있는 리터럴 타입"으로 표시되어 있고, 반환 위치에서 단독으로 쓰이면 넓혀진다. `let r` 은 선언 시점에 이미 `string` 이 되므로 반환 타입도 `string` 이다.

이 규칙 때문에 분기를 하나 지우는 리팩터링이 반환 타입을 바꾼다. `"high" | "low"` 를 돌려주던 함수에서 한쪽 분기를 없애면 반환 타입이 `"high"` 가 아니라 `string` 이 되고, `Level` 타입 변수에 대입하던 호출부에서 TS2322 가 난다.

```typescript
type Level = "low" | "high";
function lv3(n: number) { let r = n > 5 ? "high" : "low"; return r; }
const c: Level = lv3(1);
// error TS2322: Type 'string' is not assignable to type 'Level'.
```

반환 타입을 `Level` 로 적으면 문맥 타입이 반환식으로 전달되어 리터럴이 유지된다. `return "a"` 하나만 있어도 `"a"` 는 `Level` 이 아니므로 그 자리에서 오류가 난다.

## 3. void 와 undefined 는 return 의 형태로 갈린다

값을 돌려주지 않는 함수의 반환 타입은 return 문을 어떻게 썼는지에 따라 달라진다.

```typescript
export function noRet() {}                                   // void
export function retUndef() { return undefined; }             // undefined
export function bare(flag: boolean) { if (flag) return 1; return; }   // 1 | undefined
export function implicitEnd(flag: boolean) { if (flag) return 1; }    // 1 | undefined
export function explicitUndef(): undefined {}                // 통과 (5.1 이후)
```

`return` 문이 하나도 없거나 값 없는 `return;` 만 있으면 `void` 다. 값을 돌려주는 경로가 하나라도 있으면 값 없이 끝나는 경로는 `undefined` 로 계산되어 유니온에 들어간다. `implicitEnd` 처럼 끝에 도달하는 경로를 깜빡한 경우에도 오류 없이 `1 | undefined` 가 되므로, 누락을 잡으려면 `noImplicitReturns` 를 켠다.

```typescript
export function implicitEnd(flag: boolean) { if (flag) return 1; }
// error TS7030: Not all code paths return a value.
export function undefUnion(flag: boolean): number | undefined { if (flag) return 1; }
// error TS7030 (반환 타입에 undefined 가 있어도 보고된다)
export function undefUnion2(flag: boolean): number | undefined { if (flag) return 1; return; }
// 통과: 값 없는 return 을 명시
```

반환 타입을 적은 함수는 옵션 없이도 검사된다. `function v4(): number { }` 는 TS2355(A function whose declared type is neither 'undefined', 'void', nor 'any' must return a value), `function v5(flag: boolean): number { if (flag) return 1; }` 는 TS2366(Function lacks ending return statement and return type does not include 'undefined')이다.

`void` 는 `undefined` 와 다른 타입이다. `void` 를 반환하는 함수의 결과는 쓸 수 없는 값으로 취급된다.

```typescript
function noop() {}
const r = noop();
if (r) {}                 // error TS1345: An expression of type 'void' cannot be tested for truthiness.
noop().toString();        // error TS2339: Property 'toString' does not exist on type 'void'.
function v2(): void { return 1; }   // error TS2322: Type 'number' is not assignable to type 'void'.
```

함수 선언에 `: void` 를 적으면 값을 반환할 수 없다. 반면 `() => void` 타입의 자리에는 값을 반환하는 함수를 넣을 수 있다. `const cb: () => void = () => 1;` 과 `[1, 2].forEach(n => n * 2)` 는 오류가 없다. 콜백 타입의 `void` 는 "반환값을 쓰지 않겠다"는 호출자 쪽 약속이기 때문이다. 이 차이는 함수 타입 할당 규칙의 일부이고, 선언에 붙인 `: void` 와 섞어 이해하면 안 된다.

## 4. never 는 화살표 함수에서만 추론된다

항상 예외를 던지는 함수의 추론 결과는 선언 형태에 따라 다르다.

```typescript
export function fail(msg: string) { throw new Error(msg); }
export const failArrow = (msg: string) => { throw new Error(msg); };
export function loop() { while (true) {} }
```

```typescript
export declare function fail(msg: string): void;
export declare const failArrow: (msg: string) => never;
export declare function loop(): void;
```

함수 선언은 끝에 도달하지 못해도 `void` 로 추론되고, 함수 표현식과 화살표 함수는 `never` 로 추론된다. 선언문은 추상 메서드의 기본 구현처럼 "지금은 던지지만 재정의될" 용도로 자주 쓰여 `never` 로 고정하면 하위 호환이 깨진다는 것이 이 구분의 배경이다. 일부 경로만 던지는 함수는 던지는 경로가 유니온에 기여하지 않는다. `if (flag) throw ...; return 1;` 은 `number` 다.

`never` 로 추론되었다고 해서 호출부의 제어 흐름 분석에 반영되는 것은 아니다. 호출 뒤의 코드를 도달 불가로 처리하려면 호출 대상에 `never` 가 명시적으로 적혀 있어야 한다.

```typescript
function failDecl(msg: string): never { throw new Error(msg); }
const failArrow = (msg: string) => { throw new Error(msg); };
const failTyped: (msg: string) => never = (msg) => { throw new Error(msg); };

function n1(x: string | undefined) { if (x === undefined) failDecl("no"); return x.length; }   // 통과
function n2(x: string | undefined) { if (x === undefined) failArrow("no"); return x.length; }
// error TS18048: 'x' is possibly 'undefined'.
function n3(x: string | undefined) { if (x === undefined) failTyped("no"); return x.length; }  // 통과
```

`failArrow` 의 타입은 `(msg: string) => never` 로 출력되지만 `n2` 는 좁혀지지 않는다. 제어 흐름 분석은 타입 추론보다 먼저 그래프를 만들기 때문에, 추론을 거쳐야 알 수 있는 `never` 는 쓰지 못하고 선언에 적힌 표기만 본다. 단언 함수(`asserts x is T`)도 같은 제약을 받는다. 공용 `fail`·`assertNever` 헬퍼는 함수 선언에 `: never` 를 적는 형태로 만든다.

## 5. 재귀 함수는 반환 타입을 적어야 한다

자기 자신을 호출한 결과가 반환식에 들어가면 추론이 순환한다.

```typescript
export function depth(n: number) { return n === 0 ? 0 : 1 + depth(n - 1); }
// error TS7023: 'depth' implicitly has return type 'any' because it does not have
// a return type annotation and is referenced directly or indirectly in one of its return expressions.
export const walk = (n: number) => (n === 0 ? [] : [n, ...walk(n - 1)]);
// error TS7023 (같은 메시지)
```

`depth` 의 반환 타입을 알려면 `1 + depth(n - 1)` 의 타입이 필요하고, 그러려면 `depth` 의 반환 타입이 필요하다. 검사기는 이 순환을 만나면 `any` 로 끊고 `noImplicitAny` 아래에서 TS7023 을 낸다. 7.1.2 에서는 `if (n <= 1) return 1; return n * fact(n - 1);` 처럼 산술 결과가 항상 `number` 인 형태도 같은 오류가 났고, 오류를 무시하고 선언을 출력하면 `fact(n: number): any` 가 된다. `any` 가 선언 파일로 새어 나가면 호출부의 검사가 전부 꺼진다. 직접 재귀뿐 아니라 `a` 가 `b` 를, `b` 가 `a` 를 부르는 상호 재귀도 "directly or indirectly" 에 해당한다. 해결은 순환 고리 중 한 곳에 반환 타입을 적는 것이다. `function depth(n: number): number` 로 바꾸면 출력도 `number` 가 된다.

## 6. async 와 제너레이터는 감싼 타입을 추론한다

`async` 함수는 return 식 유니온을 `Promise<...>` 로 감싸고, 반환식이 Promise 이면 한 겹 벗긴다.

```typescript
export async function a1() { return 1; }
export async function a2(flag: boolean) { if (flag) return 1; return Promise.resolve("a"); }
export async function a3() {}
export async function a4() { return await Promise.resolve(Promise.resolve(1)); }
export function p6() { return Promise.all([Promise.resolve(1), "a"]); }
export function* g1() { yield 1; yield "a"; return true; }
```

```typescript
export declare function a1(): Promise<number>;
export declare function a2(flag: boolean): Promise<string | 1>;
export declare function a3(): Promise<void>;
export declare function a4(): Promise<number>;
export declare function p6(): Promise<[number, string]>;
export declare function g1(): Generator<"a" | 1, boolean, unknown>;
```

`a1` 은 리터럴 하나라서 `number` 로 넓혀졌고, `a2` 는 `1` 과 `string` 의 유니온이라 `1` 이 남았다. 2장의 규칙이 `Promise` 안쪽에도 그대로 적용된다. `Promise.resolve("a")` 는 `Promise<string>` 이므로 벗겨서 `string` 이 합쳐졌고 `Promise<Promise<...>>` 는 생기지 않는다. 반환 타입을 적을 때 `async` 함수는 반드시 `Promise<T>` 형태여야 한다. `async function f(): number` 는 TS1064 로 거부된다.

제너레이터의 추론 결과 `Generator<T, TReturn, TNext>` 에서 `T` 는 `yield` 식의 유니온, `TReturn` 은 `return` 식의 유니온이다. `yield` 한 `1` 과 `"a"` 가 유니온이라 유지되었고 `return true` 는 단독이라 `boolean` 으로 넓혀졌다.

## 7. 반환 타입 표기는 오류가 보고되는 위치를 바꾼다

표기를 생략해도 타입 안전성은 유지되지만 오류가 나는 곳이 달라진다.

```typescript
interface User { id: number; name: string }
export function make1() { return { id: 1, nmae: "kim" }; }
export function make2(): User { return { id: 1, nmae: "kim" }; }
// error TS2353: Object literal may only specify known properties, and 'nmae' does not exist in type 'User'.
const u: User = make1();
// error TS2741: Property 'name' is missing in type '{ id: number; nmae: string; }' but required in type 'User'.
```

`make1` 의 오타는 함수 자체에서는 오류가 아니다. 그 결과를 `User` 로 쓰는 모든 호출부에서 TS2741 이 각각 보고된다. 호출부가 `any` 를 받는 자리(예: `JSON.stringify(make1())`, 로깅)뿐이면 오류는 아예 나오지 않는다. `make2` 는 원인 위치에서 TS2353 한 건으로 끝난다. 초과 프로퍼티 검사는 객체 리터럴이 문맥 타입을 만나는 순간에만 작동하므로, 리터럴을 직접 반환하는 함수에서 반환 타입 표기는 검사 범위를 넓히는 효과가 있다.

표기와 추론 중 무엇을 기본으로 둘지는 경계에 따라 정한다. 모듈 밖으로 내보내는 함수, 판별 유니온이나 튜플을 돌려주는 함수, 재귀 함수는 표기한다. 표기가 곧 계약이라 구현을 바꿔도 공개 타입이 조용히 변하지 않는다. 한 파일 안의 작은 헬퍼나 콜백은 추론에 맡기는 편이 중복이 적다. typescript-eslint 의 `explicit-module-boundary-types` 규칙이 이 구분을 자동으로 강제한다.

## 8. ReturnType 은 추론 결과를 그대로 가져온다

`ReturnType<typeof f>` 는 구현이 바뀌면 함께 바뀐다. 반환 타입을 추론에 맡긴 함수에 쓰면 2장의 확장 규칙까지 그대로 따라온다. 오버로드와 제네릭에서는 결과가 기대와 다르다.

```typescript
export function over(x: string): string;
export function over(x: number): number;
export function over(x: string | number) { return x; }
export function gen<T>(x: T) { return [x]; }

const ro: ReturnType<typeof over> = "s";
// error TS2322: Type 'string' is not assignable to type 'number'.
const rg: ReturnType<typeof gen> = 1;
// error TS2322: Type 'number' is not assignable to type 'unknown[]'.
```

오버로드된 함수에서 조건부 타입의 `infer` 는 마지막 시그니처만 본다. 그래서 `ReturnType<typeof over>` 는 `string | number` 가 아니라 `number` 다. 제네릭 함수는 타입 매개변수가 제약(여기서는 `unknown`)으로 치환되어 `unknown[]` 이 된다. 메서드 체이닝용 `return this` 는 클래스 이름이 아니라 다형적 `this` 타입으로 추론되어(`add(): this`) 하위 클래스에서 호출해도 하위 클래스 타입이 유지된다.

## 9. isolatedDeclarations 는 추론이 필요한 내보내기를 거부한다

`isolatedDeclarations` 는 파일 하나만 보고 `.d.ts` 를 만들 수 있어야 한다는 제약이다. 타입 검사기 없이 선언을 생성하려면 내보내는 값의 타입이 구문만으로 결정되어야 한다.

```typescript
export function sum(a: number, b: number) { return a + b; }
// error TS9013: Expression type can't be inferred with --isolatedDeclarations.
export const fn = (a: number) => a * 2;
// error TS9013
export const one = 1;                                   // 통과: 리터럴
export const obj = { a: 1, f() { return 1; } };         // 통과: 리터럴만 반환
export function ok(a: number): number { return a; }     // 통과: 표기 있음
function local() { return 1; }                          // 통과: 내보내지 않음
```

7.1.2 에서 오류는 함수 이름이 아니라 추론이 필요한 반환식(`a + b`) 위치에 TS9013 으로 보고되었다. 숫자·문자열 리터럴처럼 구문에서 바로 타입이 나오는 식은 허용된다. 이 옵션을 켜는 프로젝트에서는 7장의 "모듈 경계에는 표기" 원칙이 선택이 아니라 필수가 된다. 얻는 것은 빌드 병렬화다. 번들러나 다른 도구가 파일 단위로 선언을 생성할 수 있어 프로젝트 참조 그래프에서 의존 패키지의 타입 검사 완료를 기다리지 않아도 된다.

## 10. 진단 요약

| 증상 | 원인 | 해결 |
|---|---|---|
| 반환값의 판별자가 `boolean`·`string` 으로 넓혀짐 | 객체 리터럴 프로퍼티 확장 | 반환 타입 표기 또는 `as const` |
| 분기 삭제 후 TS2322 (`string` 대입 불가) | 리터럴 하나는 넓혀짐 | 반환 타입을 리터럴 유니온으로 표기 |
| 튜플 대신 `(A \| B)[]` | 배열 리터럴 확장 | `as const` 또는 튜플 반환 타입 |
| TS7030 | 값 없이 끝나는 경로 | 모든 경로에 `return`, 값 없으면 `return;` 명시 |
| TS2355, TS2366 | 표기한 타입에 `undefined` 없음 | 반환 추가 또는 타입에 `undefined` 포함 |
| TS1345 | `void` 결과를 조건식에 사용 | 반환 타입을 `boolean` 등으로 변경 |
| `fail()` 뒤에도 TS18048 | `never` 가 추론일 뿐 표기가 아님 | 함수 선언에 `: never` 표기 |
| TS7023 | 재귀로 추론 순환 | 반환 타입 표기 |
| `ReturnType` 이 마지막 오버로드만 반영 | `infer` 의 오버로드 처리 | 반환 타입을 별도 타입 별칭으로 선언 |
| TS9013 | `isolatedDeclarations` 에서 추론 필요 | 내보내는 함수에 반환 타입 표기 |

## 참고

- TypeScript Handbook, More on Functions (void, never, Return type void): https://www.typescriptlang.org/docs/handbook/2/functions.html
- TypeScript Handbook, Type Inference (Best common type): https://www.typescriptlang.org/docs/handbook/type-inference.html
- TypeScript 3.7 Release Notes (Assertion Functions, never-returning call 의 제어 흐름): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html
- TypeScript 5.1 Release Notes (Easier Implicit Returns for undefined-Returning Functions): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-1.html
- TypeScript 5.5 Release Notes (Isolated Declarations): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-5.html
- TypeScript TSConfig Reference, noImplicitReturns: https://www.typescriptlang.org/tsconfig/#noImplicitReturns
- typescript-eslint, explicit-module-boundary-types: https://typescript-eslint.io/rules/explicit-module-boundary-types/
