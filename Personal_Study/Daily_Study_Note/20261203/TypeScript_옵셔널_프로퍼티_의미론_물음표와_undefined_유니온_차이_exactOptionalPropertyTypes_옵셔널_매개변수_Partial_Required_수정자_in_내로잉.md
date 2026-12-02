Notion 원본: https://www.notion.so/42a5a06fd6d38180a9f5ddcb9e52bbe5

# TypeScript 옵셔널 프로퍼티 의미론: ? 와 | undefined 의 차이, exactOptionalPropertyTypes, 옵셔널 매개변수와 기본값, Partial·Required 의 수정자 조작, in·undefined 비교 내로잉과 옵셔널 체이닝

> 2026-12-03 신규 주제 · 확장 대상: TypeScript(옵셔널·내로잉), Javascript(undefined 와 프로퍼티 부재)

## 학습 목표

- 프로퍼티 부재와 `undefined` 값 보유가 `in`, `Object.keys`, `JSON.stringify`, 스프레드에서 갈리는 지점을 실행 결과로 구분한다.
- `a?: T` 와 `a: T | undefined` 의 할당 규칙을 비교하고, `exactOptionalPropertyTypes` 가 바꾸는 범위를 오류 코드 단위로 짚는다.
- 옵셔널 매개변수, `| undefined` 매개변수, 기본값 매개변수의 호출 규칙과 d.ts 출력을 대조한다.
- `-?`·`+?` 수정자와 옵셔널 체이닝·`??` 가 `undefined` 를 붙이고 떼는 규칙을 코드에 적용한다.

## 1. 런타임에서 부재와 undefined 값은 다른 상태다

JavaScript 객체에서 "키가 없다"와 "키가 있고 값이 `undefined` 다"는 서로 다른 상태다. 값을 읽으면 둘 다 `undefined` 가 나오므로 읽기만으로는 구분되지 않고, 키 존재를 묻는 연산에서만 차이가 드러난다. 아래 코드와 이후 모든 결과는 TypeScript 7.0.2, `--strict`, Node 22 에서 확인했다.

```typescript
const missing: { a?: number } = {};
const present: { a?: number } = { a: undefined };

console.log(missing.a === present.a);  // true
console.log("a" in missing, "a" in present);  // false true
console.log(Object.keys(missing), Object.keys(present));  // [] [ 'a' ]
console.log(JSON.stringify(missing), JSON.stringify(present));  // {} {}
console.log(JSON.stringify({ a: null }));  // {"a":null}
```

`JSON.stringify` 는 값이 `undefined` 인 프로퍼티를 버리므로 직렬화 경계를 넘으면 두 상태가 합쳐진다. "이 필드를 비워라"를 서버에 전달하려면 `null` 을 쓴다. 문제는 경계를 넘지 않는 프로세스 내부의 병합에서 생긴다.

```typescript
const defaults = { timeout: 3000, retry: 2 };
const override: { timeout?: number; retry?: number } = { timeout: undefined };

console.log({ ...defaults, ...override });  // { timeout: undefined, retry: 2 }
const { timeout = 1000 } = override;
console.log(timeout);  // 1000
```

스프레드는 자기 소유 열거 가능 키를 값과 무관하게 복사하므로 `undefined` 가 기본값을 덮어쓴다. 구조 분해 기본값은 값이 `undefined` 인지만 보므로 두 상태를 같게 취급한다.

## 2. a?: T 와 a: T | undefined 의 할당 규칙

`?` 는 타입이 아니라 프로퍼티 수정자다. 기본 설정에서 `a?: number` 는 "키가 없어도 된다"와 "읽은 값의 타입에 `undefined` 를 더한다" 두 가지를 동시에 뜻한다. `a: number | undefined` 는 뒤쪽만 뜻하고 키는 반드시 있어야 한다.

```typescript
interface Opt { a?: number }
interface Uni { a: number | undefined }

const o1: Opt = {};  // 통과
const o2: Opt = { a: undefined };  // 통과 (기본 설정)
const u1: Uni = {};  // TS2741
const u2: Uni = { a: undefined };  // 통과

declare const opt: Opt;
declare const uni: Uni;
const x1: Uni = opt;  // TS2322
const x2: Opt = uni;  // 통과
```

```text
error TS2322: Type 'Opt' is not assignable to type 'Uni'.
  Property 'a' is optional in type 'Opt' but required in type 'Uni'.
```

| 비교 항목 | `a?: number` | `a: number \| undefined` |
|---|---|---|
| `{}` 할당 | 통과 | TS2741 |
| `{ a: undefined }` 할당 | 통과 (exact 옵션에서는 TS2375) | 통과 |
| 읽기 타입 `T["a"]` | `number \| undefined` | `number \| undefined` |

읽기 타입이 같아 소비하는 쪽은 차이가 없고, 만드는 쪽에서 갈린다. `| undefined` 형태는 호출자가 키를 반드시 적도록 강제하므로 "값을 정하지 않았다"를 의식적으로 표기하게 만들 때 쓴다.

## 3. exactOptionalPropertyTypes 가 바꾸는 것

기본 설정의 `a?: T` 는 1절의 두 런타임 상태를 구분하지 않는다. `exactOptionalPropertyTypes` 를 켜면 `?` 가 "키가 없거나, 있으면 `T`"로 좁아져 `undefined` 를 직접 쓰는 것이 막힌다. 이 옵션은 `--strict` 에 포함되지 않으므로 따로 켜야 한다.

```typescript
interface Patch { name?: string; nick?: string | undefined }

const p1: Patch = { name: undefined };  // TS2375
const p2: Patch = { nick: undefined };  // 통과
const p3: Patch = {};  // 통과
declare const p: Patch;
p.name = undefined;  // TS2412
p.nick = undefined;  // 통과
declare const maybe: string | undefined;
const p4: Patch = { name: maybe };  // TS2375
```

```text
error TS2375: Type '{ name: undefined; }' is not assignable to type 'Patch' with 'exactOptionalPropertyTypes: true'. Consider adding 'undefined' to the types of the target's properties.
error TS2412: Type 'undefined' is not assignable to type 'string' with 'exactOptionalPropertyTypes: true'. Consider adding 'undefined' to the type of the target.
```

객체 전체를 할당할 때는 TS2375, 프로퍼티 하나에 대입할 때는 TS2412 가 나온다. `--strict` 만으로는 두 오류 모두 발생하지 않는다. 옵션을 켜도 읽기 타입 `Patch["name"]` 은 여전히 `string | undefined` 다. 바뀌는 것은 쓰기 쪽 검사뿐이다.

옵션이 막아 주는 실제 결함은 스프레드 결과 타입이다. 아래 코드는 `--strict` 에서 오류 없이 컴파일되고 실행 시점에 죽는다.

```typescript
interface Patch { name?: string }
const base = { name: "a" };
const q: Patch = { name: undefined };
const merged = { ...base, ...q };  // 타입은 { name: string }
const len: number = merged.name.length;  // TypeError: Cannot read properties of undefined (reading 'length')
```

컴파일러는 옵셔널 프로퍼티를 스프레드할 때 "없으면 앞의 값이 남는다"고 가정해 `name: string` 으로 계산한다. exact 옵션에서는 3행이 TS2375 로 막혀 이 가정이 성립한다.

## 4. exact 옵션에서 명시적 undefined 를 허용하는 방법

옵션을 켠 뒤 `undefined` 대입이 필요한 프로퍼티는 `nick?: string | undefined` 처럼 유니온을 직접 적는다. 값이 있을 때만 키를 넣으려면 조건부 스프레드를 쓴다.

```typescript
declare const maybe: string | undefined;
const p5: Patch = { ...(maybe !== undefined ? { name: maybe } : {}) };  // 통과
```

옵션 도입 비용은 주로 타입 간 경계에서 발생한다.

```typescript
interface Cfg { timeout?: number }
declare const partial: Partial<{ timeout: number }>;
const c: Cfg = partial;  // 통과
declare const loose: { timeout?: number | undefined };
const c2: Cfg = loose;  // TS2375 (exact 에서만)
```

`Partial<T>` 는 `?` 만 붙이므로 exact 타입과 호환된다. 반면 `?: T | undefined` 로 선언된 타입에서 `?: T` 로는 넘어가지 못한다. 받는 쪽 타입에 `| undefined` 를 더하거나 넘기는 쪽에서 키를 제거해 푼다. 1절의 병합 문제를 막으려면 뒤쪽이 맞다. `Object.entries` 로 `undefined` 값을 걸러 `Object.fromEntries` 로 다시 만든 뒤 병합하면 1절 예제가 `{ timeout: 3000, retry: 2 }` 를 낸다.

## 5. 옵셔널 매개변수, | undefined 매개변수, 기본값

매개변수에서도 `?` 는 "인자를 생략할 수 있다"는 수정자다. `x: number | undefined` 는 인자 자리를 반드시 채워야 한다. 기본값 매개변수는 호출자에게는 옵셔널로 보이고, 함수 본문 안에서는 `undefined` 가 제거된 타입이 된다.

```typescript
export function opt(x?: number) { return x; }
export function uni(x: number | undefined) { return x; }
export function def(x = 10) { return x; }
export function defMid(x = 10, y: string) { return `${x}${y}`; }

opt(); opt(undefined);  // 둘 다 통과
uni(undefined);  // 통과
uni();  // TS2554: Expected 1 arguments, but got 0.
defMid(undefined, "a");  // 통과, 실행 결과 "10a"
defMid("a");  // TS2554: Expected 2 arguments, but got 1.
function bad(a?: number, b: string) {}  // TS1016: A required parameter cannot follow an optional parameter.
```

`--declaration` 으로 내보낸 d.ts 는 다음과 같다.

```typescript
export declare function opt(x?: number): number | undefined;
export declare function uni(x: number | undefined): number | undefined;
export declare function def(x?: number): number;
export declare function defMid(x: number | undefined, y: string): string;
```

기본값은 구현 세부라 선언에서 사라지고 `x?: number` 만 남는다. 필수 매개변수 앞에 놓인 기본값 매개변수는 생략할 수 없으므로 `x: number | undefined` 로 출력된다.

기본값은 `undefined` 에만 적용된다. `def(undefined)` 는 `10` 이지만 `(x: number | null = 10)` 에 `null` 을 넘기면 `null` 이 그대로 반환된다. 백엔드 응답의 `null` 에는 기본값이 동작하지 않는다.

`exactOptionalPropertyTypes` 는 매개변수에 영향을 주지 않는다. 옵션을 켠 상태에서도 `function g(x?: number)` 에 `g(undefined)` 는 통과한다. 함수 타입끼리는 `(x?: number) => void` 와 `(x: number | undefined) => void` 가 양방향으로 할당된다. 다만 `opts?` 로 선언된 콜백 자리에 `opts` 를 필수로 받는 구현을 넣으면 TS2322 다.

## 6. 매핑 타입의 -? 와 +?: Required 와 Partial

`Partial<T>` 는 `{ [K in keyof T]?: T[K] }`, `Required<T>` 는 `{ [K in keyof T]-?: T[K] }` 다. `+?` 는 `?` 와 같고 `-?` 는 옵셔널 수정자를 제거한다. 결과 타입이 설정에 따라 달라지는 지점은 `-?` 가 `undefined` 를 어디까지 떼어 내는가이다.

```typescript
interface User { id: number; name?: string; nick: string | undefined; age?: number | undefined }
```

| 타입 식 | `--strict` | `--strict --exactOptionalPropertyTypes` |
|---|---|---|
| `Required<User>` | `{ id: number; name: string; nick: string \| undefined; age: number }` | `{ id: number; name: string; nick: string \| undefined; age: number \| undefined }` |
| `{ [K in "id" \| "name"]: User[K] }` | `{ id: number; name: string \| undefined }` | 동일 |

확인된 규칙은 세 가지다. 첫째, `-?` 는 옵셔널이던 프로퍼티에서만 `undefined` 를 뗀다. 필수인 `nick` 의 유니온은 남는다. 둘째, 기본 설정에서는 `age?: number | undefined` 처럼 직접 적은 `undefined` 도 같이 떨어져 `age: number` 가 된다. exact 옵션에서는 `number | undefined` 로 남는다. 셋째, `keyof T` 를 순회하는 동형(homomorphic) 매핑만 원본의 `?` 와 `readonly` 를 물려받는다. 키를 리터럴 유니온으로 직접 나열하면 수정자가 사라지고 `name` 은 필수이면서 값 타입만 `string | undefined` 인 프로퍼티가 된다. `Pick<User, "name" | "nick">` 은 동형으로 처리되어 `?` 를 유지한다.

튜플에도 같은 수정자가 적용된다. `Required<[number, string?]>` 은 `[number, string]` 이고 `[number, string?]["length"]` 는 `1 | 2` 다. 옵셔널 원소 뒤에 필수 원소를 두면 TS1257 이고, exact 옵션에서는 `[1, undefined]` 를 `[number, string?]` 에 넣는 것도 TS2322 로 막힌다.

## 7. in 과 undefined 비교의 내로잉

옵셔널 프로퍼티에서 `undefined` 를 제거하는 기본 수단은 값 비교다. `in` 은 키의 존재만 확인하므로 기본 설정에서는 값 타입을 좁히지 못한다.

```typescript
function byIn(v: { name?: string }) {
  if ("name" in v) { const s: string = v.name; }  // --strict: TS2322, exact: 통과
  if (v.name !== undefined) { const s: string = v.name; }  // 두 설정 모두 통과
}
```

기본 설정에서는 `{ name: undefined }` 가 유효한 값이라 `in` 이 참이어도 값이 `undefined` 일 수 있다. exact 옵션에서는 키가 있으면 값이 `string` 이라는 것이 보장되므로 같은 코드가 통과한다. 유니온 멤버 판별은 별개다. `{ kind?: "a"; x: number } | { y: string }` 에서 `"x" in v` 는 `--strict` 만으로도 `v.x` 와 `else` 의 `v.y` 접근을 통과시킨다. 판별 키는 한쪽 멤버에서 필수인 것을 고른다.

## 8. 옵셔널 체이닝과 ?? 의 내로잉

`?.` 는 왼쪽이 `null` 또는 `undefined` 면 체인 전체의 평가를 멈추고 `undefined` 를 낸다. 결과 타입에는 항상 `undefined` 가 더해진다.

```typescript
interface Addr { city?: string; zip: string | undefined }
interface User { name: string; addr?: Addr }
declare const u: User;
declare const mu: User | undefined;

const c1 = u.addr?.city;  // string | undefined
const c2 = u.addr?.city.length;  // TS18048: 'u.addr.city' is possibly 'undefined'.
const c3 = u.addr?.city?.length;  // number | undefined
const c4 = u.addr?.city ?? "unknown"; // string
```

`?.` 하나는 바로 왼쪽 대상만 보호한다. `addr` 가 있어도 `city` 가 옵셔널이면 다음 접근에 다시 `?.` 가 필요하다.

체인을 조건식에 쓰면 체인 앞부분까지 함께 좁혀진다. 비교 대상이 `undefined` 가 아닌 값일 때만 그렇다.

```typescript
if (u.addr?.city !== undefined) { const s: string = u.addr.city; }  // 통과
if (mu?.name !== "kim") { mu.name; }  // TS18048: 'mu' is possibly 'undefined'.
if (u.addr?.city === undefined) { const a: undefined = u.addr; }  // TS2322
```

체인 결과가 `undefined` 가 아니면 중간 객체가 모두 존재했다는 뜻이므로 `u.addr` 에서 `undefined` 가 빠진다. 반대 방향은 성립하지 않는다. `undefined` 인 이유가 `addr` 부재인지 `city` 부재인지 알 수 없어 마지막 줄의 `u.addr` 는 `Addr | undefined` 로 남는다.

`??` 는 `null` 과 `undefined` 만 대체하고 `||` 는 falsy 값 전체를 대체한다.

```typescript
const zero: { n?: number } = { n: 0 };
console.log(zero.n ?? 5, zero.n || 5);  // 0 5
```

수량이나 페이지 번호처럼 0 이 유효한 필드의 기본값 처리에는 `??` 를 쓴다.

## 9. 점검표

| 증상 | 원인 | 조치 |
|---|---|---|
| 병합 후 기본값이 `undefined` 로 바뀐다 | 값이 `undefined` 인 키가 스프레드로 복사됨 | 병합 전 키 제거, 조건부 스프레드, exact 옵션 |
| `{ ...base, ...patch }` 타입은 `string` 인데 런타임 `TypeError` | 옵셔널 스프레드를 "없으면 유지"로 계산 | `exactOptionalPropertyTypes` 로 `undefined` 대입 차단 |
| TS2375 / TS2412 | exact 옵션에서 `?: T` 에 `undefined` 를 씀 | 키 생략 또는 대상 타입을 `?: T \| undefined` 로 선언 |
| `"a" in obj` 뒤에도 `T \| undefined` | 기본 설정의 `in` 은 값 타입을 좁히지 않음 | `obj.a !== undefined` 비교 |
| 매핑 타입에서 `?` 가 사라진다 | 키를 직접 나열한 비동형 매핑 | `keyof T` 또는 `Pick` 경유 |
| TS2554 `Expected 1 arguments, but got 0` | `x: T \| undefined` 매개변수는 생략 불가 | `x?: T` 로 선언하거나 `undefined` 전달 |
| TS18048 `possibly 'undefined'` (체인 중간) | `?.` 는 바로 왼쪽만 보호 | 옵셔널 단계마다 `?.`, 또는 `!== undefined` 로 선검사 |
| 0 이 기본값으로 바뀐다 | `\|\|` 가 falsy 전체를 대체 | `??` 사용 |

## 참고

- TypeScript TSConfig Reference, exactOptionalPropertyTypes: https://www.typescriptlang.org/tsconfig/#exactOptionalPropertyTypes
- TypeScript 4.4 Release Notes (Exact Optional Property Types): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-4.html
- TypeScript 2.8 Release Notes (mapped type modifiers `+`/`-`): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-8.html
- TypeScript Handbook, Mapped Types: https://www.typescriptlang.org/docs/handbook/2/mapped-types.html
- TypeScript 3.7 Release Notes (Optional Chaining, Nullish Coalescing): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html
- TC39 Optional Chaining proposal: https://github.com/tc39/proposal-optional-chaining
