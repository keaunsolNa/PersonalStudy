Notion 원본: https://www.notion.so/4275a06fd6d38197b353c4d0aaa19d60

# TypeScript 유니온 타입 의미론: 리터럴 축소와 서브타입 축소, 공통 멤버 접근, 함수·배열 유니온의 호출 해소, 초과 프로퍼티 검사와 in 내로잉의 구멍, 유니온 크기 한계(TS2590)

> 2026-11-29 신규 주제 · 확장 대상: TypeScript(유니온·내로잉), Javascript(동적 타입 값)

## 학습 목표

- 선언된 유니온과 추론된 유니온에 적용되는 축소 규칙을 출력 타입으로 구분한다
- 유니온 값에서 읽기·쓰기·호출이 허용되는 조건을 에러 코드로 판정한다
- 배열 유니온 `string[] | number[]` 과 유니온 배열 `(string | number)[]` 의 메서드 호출 범위를 비교한다
- `in` 내로잉과 배열 공변성이 통과시키는 런타임 오류를 재현하고 판별 프로퍼티·`readonly` 로 교체한다

## 1. 유니온은 값의 집합이다

타입을 값의 집합으로 보면 `A | B` 는 합집합이다. 대입 가능성은 부분집합 관계이므로 `A` 는 `A | B` 에 대입되고 반대는 내로잉이 필요하다. 집합 연산의 항등원과 흡수원이 그대로 나타난다. 결과는 TypeScript 7.0.2, `--strict` 에서 `never` 변수에 대입해 나온 TS2322 메시지로 확인했다.

| 타입 식 | 결과 | 의미 |
| --- | --- | --- |
| `number \| never` | `number` | `never` 는 공집합 |
| `unknown \| string` | `unknown` | `unknown` 은 전체 집합 |
| `any \| string` | `any` | `any` 가 흡수 |
| `true \| false` | `boolean` | `boolean` 자체가 유니온 |
| `string \| number \| string` | `string \| number` | 중복 제거 |
| `null \| undefined \| string` | `string \| null \| undefined` | `NonNullable` 을 적용하면 `string` |

유니온에는 순서가 없다. 7.0 은 구성원을 정렬해 출력하므로 `"z" | "a" | 10 | 2` 는 `"a" | "z" | 2 | 10` 으로 표시됐다. 에러 메시지의 구성원 순서에 의존하는 스냅샷 테스트는 버전에 따라 깨진다.

## 2. 리터럴 축소와 서브타입 축소

축소에는 두 단계가 있다. 타입 표기로 직접 적은 유니온에는 리터럴 축소만 적용된다.

| 타입 식 | 결과 |
| --- | --- |
| `string \| "a"` | `string` |
| `1 \| number \| "a"` | `number \| "a"` |
| `(string & {}) \| "a" \| "b"` | `"a" \| "b" \| (string & {})` |
| `{ a: number } \| { a: number; b: string }` | 그대로 유지 |
| `object \| { a: 1 }` | 그대로 유지 |
| `{} \| string` | `string \| {}` |

리터럴 타입은 같은 원시 타입이 유니온에 있으면 흡수된다. 객체 타입은 한쪽이 다른 쪽의 서브타입이어도 선언된 유니온에서는 남는다. `string | "a"` 가 `string` 으로 줄어들면 리터럴 후보 정보가 사라진다. 임의 문자열도 받으면서 후보를 남기려면 `string & {}` 를 쓴다. `type Size = "sm" | "md" | (string & {})` 에 `"xl"` 과 `"sm"` 이 모두 대입됐고 타입은 축소되지 않았다. 에디터의 자동완성 제안은 이 보존된 리터럴 구성원에서 나온다.

식에서 추론된 유니온에는 서브타입 축소가 추가로 적용된다.

```typescript
class Animal { name = ""; }
class Dog extends Animal { bark() {} }
class Cat extends Animal { meow() {} }

const zoo = [new Dog(), new Cat()];     // (Cat | Dog)[]
const zoo2 = [new Animal(), new Dog()]; // Animal[]
const cond = Math.random() > 0.5 ? new Dog() : new Animal(); // Animal

const cond2 = Math.random() > 0.5 ? { a: 1 } : { a: 1, b: "x" };
// { a: number; b?: undefined; } | { a: number; b: string; }
const mixed = [{ a: 1 }, { b: "x" }];
// ({ b?: undefined; a: number; } | { a?: undefined; b: string; })[]
```

`Dog` 는 `Animal` 의 서브타입이라 `zoo2` 와 `cond` 에서 `Animal` 하나로 합쳐졌다. `Dog` 와 `Cat` 은 서로 서브타입이 아니므로 유니온으로 남는다. 객체 리터럴끼리는 다른 규칙이 적용된다. 한쪽에만 있는 프로퍼티가 `?: undefined` 로 채워져 정규화되고, 그 덕분에 `cond2.b` 를 내로잉 없이 읽을 수 있다(타입은 `string | undefined`).

## 3. 읽기는 공통 멤버만, 쓰기는 느슨하다

```typescript
type A = { kind: "a"; x: number; common: string };
type B = { kind: "b"; y: string; common: number };
declare const ab: A | B;
```

| 식 | 결과 |
| --- | --- |
| `ab.common` | `string \| number` |
| `ab.kind` | `"a" \| "b"` |
| `ab.x` | TS2339 `Property 'x' does not exist on type 'A \| B'.` |
| `keyof (A \| B)` | `"common" \| "kind"` |
| `ab.common = "x"` | 통과 |

읽기는 모든 구성원에 있는 프로퍼티만 허용되고 타입은 각 구성원 프로퍼티 타입의 유니온이다. 마지막 줄이 구멍이다. `ab` 가 실제로 `B` 라면 `common` 은 `number` 여야 하는데 문자열 대입이 통과한다. 유니온 키로 인덱스 쓰기를 하는 `obj[k] = v` 는 프로퍼티 타입의 인터섹션을 요구하지만, 유니온 객체의 프로퍼티 쓰기에는 읽기 타입이 그대로 쓰인다. 구성원마다 타입이 다른 공통 프로퍼티는 내로잉한 뒤에 쓰거나 `readonly` 로 선언한다.

## 4. 내로잉 수단과 판별 프로퍼티

`typeof`, `Array.isArray`, 동등 비교, `in`, 판별 프로퍼티가 유니온을 좁힌다.

```typescript
function pad(v: string | number | string[]) {
  if (typeof v === "string") return v; // string
  if (Array.isArray(v)) return v;      // string[]
  return v;                            // number
}
function eq(x: string | number, y: string | boolean) {
  if (x === y) { x; }                  // string
}
```

`x === y` 는 양쪽이 공통으로 가질 수 있는 타입인 `string` 으로 둘 다 좁힌다.

판별 프로퍼티는 리터럴 타입이어야 한다.

```typescript
type R1 = { ok: boolean; data: string } | { ok: boolean; err: Error };
type R2 = { ok: true; data: string } | { ok: false; err: Error };
declare const r1: R1;
declare const r2: R2;
if (r1.ok) { r1.data; }                    // TS2339: Property 'data' does not exist on type 'R1'.
if (r2.ok) { r2.data; } else { r2.err; }   // 통과
```

`R1` 은 두 구성원의 `ok` 가 모두 `boolean` 이라 `ok` 값으로 구성원을 가를 수 없다. 구조 분해한 판별 값도 원본을 좁힌다(4.6 부터). `const { kind } = s; if (kind === "c") { s.r }` 형태가 통과했다.

구성원을 타입 수준에서 고를 때는 `Extract` 와 `Exclude` 를 쓴다. `Extract<A | B, { kind: "a" }>["x"]` 는 `number`, `Exclude<"a" | "b" | 1, string>` 은 `1` 이다. 둘 다 유니온에 분배되는 조건부 타입이다.

## 5. 초과 프로퍼티 검사와 in 내로잉의 구멍

판별 프로퍼티가 없는 유니온은 객체 리터럴 검사가 느슨하다.

```typescript
type C1 = { a: number } | { b: string };
const e1: C1 = { a: 1, b: "x" };   // 통과
const e2: C1 = { a: 1, c: true };  // TS2353: 'c' does not exist in type 'C1'.
const e3: A | B = { kind: "a", x: 1, common: "s", y: "extra" };
// TS2353: 'y' does not exist in type 'A'.
```

판별 불가 유니온에서는 프로퍼티가 구성원 중 어느 하나에라도 있으면 초과로 보지 않는다. 판별 프로퍼티가 있으면 `kind: "a"` 로 구성원을 먼저 고른 뒤 그 구성원 기준으로 검사한다.

`in` 내로잉은 이 느슨함과 구조적 타이핑 때문에 불건전하다.

```typescript
function read(c: C1) {
  if ("a" in c) { return c.a.toFixed(1); } // c: { a: number }
  return c.b.toUpperCase();
}
const tricky = { b: "x", a: "not-number" };
const asB: { b: string } = tricky; // 통과: 프로퍼티가 더 많은 쪽이 서브타입
read(asB);                         // 통과
```

Node.js 22 에서 실행하면 `TypeError: c.a.toFixed is not a function` 이다. `{ b: string }` 타입의 값은 `a` 프로퍼티를 갖지 않는다는 보장이 없는데, `in` 검사는 `a` 가 있으면 `{ a: number }` 구성원이라고 단정한다. 외부에서 들어오는 객체를 `in` 으로 가르는 코드는 판별 프로퍼티로 바꾸거나 값의 타입까지 검사해야 한다.

둘 중 하나만 허용하려면 반대쪽 프로퍼티를 `?: never` 로 막는다.

```typescript
type X1 = { a: number; b?: never } | { b: string; a?: never };
const e4: X1 = { a: 1, b: "x" }; // TS2322: not assignable to type 'X1'.
```

대입 방향에서는 유니온 타입 프로퍼티가 구성원으로 분해된다. `{ done: boolean; value: number }` 타입의 값은 `{ done: false; value: number } | { done: true; value: number }` 에 대입됐다. 컴파일러가 `boolean` 을 `true | false` 로 나눠 각 조합을 확인한다(3.5 부터). 판별 값에 따라 다른 프로퍼티 타입이 맞지 않으면 TS2322 로 거부된다.

## 6. 함수 유니온의 호출

유니온 타입의 값을 호출하면 모든 구성원이 받아들일 수 있는 인자만 허용된다. 매개변수는 인터섹션, 반환은 유니온이다.

```typescript
declare const fn: ((x: string) => string) | ((x: number) => number);
declare const fn2: ((x: { a: 1 }) => void) | ((x: { b: 2 }) => void);
declare const fn3: (() => string) | (() => number);
```

| 호출 | 결과 |
| --- | --- |
| `fn("a")` | TS2345 `'"a"' is not assignable to parameter of type 'never'` |
| `Parameters<typeof fn>[0]` | `string \| number` |
| `fn2({ a: 1 })` | TS2345 `not assignable to parameter of type '{ a: 1; } & { b: 2; }'` |
| `fn2({ a: 1, b: 2 })` | 통과 |
| `fn3()` | `string \| number` |

`fn` 의 매개변수는 `string & number` 이므로 `never` 이고 어떤 인자로도 호출할 수 없다. `Parameters` 는 분배되어 유니온을 돌려주므로 호출 가능 여부와 다른 답을 낸다. 핸들러 맵에서 꺼낸 함수를 바로 호출하지 못하는 이유가 이 규칙이다.

오버로드는 반대 상황이다.

```typescript
declare function ov(x: string): string;
declare function ov(x: number): number;
declare function un(x: string | number): string | number;
declare const sn: string | number;
ov(sn); // TS2769: No overload matches this call.
un(sn); // 통과
```

오버로드 해석은 시그니처를 하나씩 대조하고 인자 유니온을 나눠 보지 않는다. 유니온 인자를 받아야 하면 유니온 매개변수 시그니처를 마지막 오버로드로 추가한다.

## 7. 배열 유니온과 유니온 배열

`string[] | number[]` 는 전부 문자열이거나 전부 숫자인 배열이고, `(string | number)[]` 는 섞인 배열이다.

```typescript
declare const arr: string[] | number[];
```

| 식 | 결과 |
| --- | --- |
| `arr.map((x) => x)` | `(string \| number)[]` |
| `arr.filter((x) => !!x)` | `(string \| number)[]` |
| `arr.find((x) => !!x)` | `string \| number \| undefined` |
| `arr.forEach((x) => {})` 의 `x` | `string \| number` |
| `arr.reduce((acc, x) => acc + String(x), "")`, `arr.every(...)`, `arr.sort(...)` | 통과 |
| `arr[0]` | `string \| number` |
| `arr.push(1)` | TS2345 `'1' is not assignable to parameter of type 'never'` |
| `arr.includes("a")`, `arr.indexOf(1)` | TS2345 (매개변수 `never`) |

콜백을 받는 메서드는 요소를 유니온으로 보고 호출되며, 결과 배열은 유니온 배열로 넓어진다. 값을 인자로 받는 `push`, `includes`, `indexOf` 는 매개변수가 `string & number` 라 호출할 수 없다. `includes` 가 필요하면 `Array.isArray` 뒤에 요소 타입을 확인하거나 `(arr as readonly (string | number)[]).includes(v)` 로 넓힌다.

대입 방향은 한쪽만 허용된다. `const mixedArr: (string | number)[] = arr` 는 통과하고, `const back: string[] | number[] = [1, "a"]` 는 TS2322 다. 통과하는 방향이 불건전하다.

```typescript
const strs: string[] = ["a"];
const wide: (string | number)[] = strs; // 통과
wide.push(1);
strs.map((s) => s.toUpperCase());       // 타입 검사 통과
```

Node.js 22 실행 결과는 `TypeError: s.toUpperCase is not a function` 이다. 가변 배열을 공변으로 취급하기 때문에 생기는 문제이고, 넓혀서 받는 쪽을 `readonly (string | number)[]` 로 선언하면 `push` 가 타입에서 사라져 차단된다.

## 8. 크기 한계와 점검표

유니온 구성원 수에는 상한이 있다.

```typescript
type D = 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9;
type Four = `${D}${D}${D}${D}`;       // 10,000 개: 통과
type Five = `${D}${D}${D}${D}${D}`;   // 100,000 개: TS2590
```

`Five` 는 TS2590 `Expression produces a union type that is too complex to represent.` 다. 템플릿 리터럴 타입과 유니온의 곱은 구성원 수가 곱으로 늘어난다. 날짜·시간 문자열이나 색상 코드를 자리별 유니온으로 모델링하면 이 한계에 닿는다. 그런 형식은 브랜드 타입과 런타임 검증으로 표현한다.

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| 리터럴 후보가 사라짐 | `string \| "a"` 가 `string` 으로 축소 | `(string & {})` 로 넓은 쪽을 감싼다 |
| TS2339 유니온에 프로퍼티 없음 | 공통 멤버가 아님 | 판별 프로퍼티로 내로잉 후 접근 |
| `if (r.ok)` 가 좁히지 못함 | 판별 프로퍼티가 `boolean` | 구성원마다 `true`·`false` 리터럴로 선언 |
| 두 구성원의 프로퍼티가 섞인 리터럴이 통과 | 판별 불가 유니온의 초과 검사 | 판별 프로퍼티 추가 또는 `?: never` |
| `in` 분기 안에서 런타임 TypeError | 구조적 타이핑으로 여분 프로퍼티 유입 | 판별 프로퍼티, 값 타입까지 검사 |
| 함수 유니온 호출 시 인자가 `never` | 매개변수가 인터섹션 | 호출 전에 구성원을 좁힌다 |
| TS2769 오버로드 불일치 | 인자가 유니온 | 유니온 시그니처 오버로드 추가 |
| `includes`·`push` 가 `never` 요구 | 배열 유니온의 값 인자 메서드 | 유니온 배열로 읽기 전용 단언 |
| `string[]` 에 숫자가 들어감 | 가변 배열 공변성 | 넓혀 받는 쪽을 `readonly` 로 선언 |
| TS2590 | 구성원 100,000 개 이상 | 브랜드 타입 + 런타임 검증 |

## 참고

- TypeScript Handbook, Everyday Types (Union Types): https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
- TypeScript Handbook, Narrowing: https://www.typescriptlang.org/docs/handbook/2/narrowing.html
- TypeScript 2.0 릴리스 노트 (Tagged union types): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-0.html
- TypeScript 3.3 릴리스 노트 (Improved behavior for calling union types): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-3.html
- TypeScript 3.5 릴리스 노트 (Smarter union type checking): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-5.html
- TypeScript 4.6 릴리스 노트 (Control-Flow Analysis for Destructured Discriminated Unions): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-6.html
- TypeScript 5.2 릴리스 노트 (Easier Method Usage for Unions of Arrays): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-2.html
