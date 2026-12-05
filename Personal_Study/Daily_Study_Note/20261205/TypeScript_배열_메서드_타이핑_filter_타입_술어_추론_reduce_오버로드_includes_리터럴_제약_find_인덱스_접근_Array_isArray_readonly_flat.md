Notion 원본: https://www.notion.so/42d5a06fd6d381fabbdcea07f2bfe262

# TypeScript 배열 메서드 타이핑: filter 와 타입 술어 추론, reduce 오버로드 선택, includes 의 리터럴 인자 제약, find·인덱스 접근의 undefined, map 의 튜플 추론, Array.isArray 와 readonly 배열, flat 깊이 타입

> 2026-12-05 신규 주제 · 확장 대상: TypeScript(제네릭·내로잉), Javascript(Array 메서드)

## 학습 목표

- `filter` 콜백이 타입 술어로 추론되는 조건을 `x != null`, `!!x`, `Boolean` 세 형태로 비교한다.
- `reduce` 의 세 오버로드 중 어느 것이 선택되는지 초깃값 형태별로 짚고 TS2769 를 해소한다.
- `as const` 배열의 `includes` 가 `string` 인자를 거부하는 이유와 타입 가드 대안을 코드로 작성한다.
- `find`·`at`·인덱스 접근·`Array.isArray`·`flat` 의 반환 타입을 선언 파일 출력으로 대조한다.

## 1. filter 는 술어가 있어야 원소 타입을 좁힌다

`Array<T>.filter` 에는 오버로드가 둘 있다. 콜백이 타입 술어 `(value: T) => value is S` 이면 `S[]` 를, 그냥 `boolean` 을 돌려주면 `T[]` 를 반환한다. 원소 타입이 좁아지느냐는 전적으로 콜백이 술어로 인식되느냐에 달렸다. TypeScript 5.5 부터 검사기는 본문이 단순한 화살표 함수에서 술어를 추론한다. 아래 타입은 TypeScript 7.0.2, `--strict` 에서 `--declaration` 출력으로 확인했다.

```typescript
const raw = [1, null, 2, undefined, 3];

const f1 = raw.filter(Boolean);          // (number | null | undefined)[]
const f2 = raw.filter(x => x != null);   // number[]
const f3 = raw.filter(x => !!x);         // (number | null | undefined)[]
```

`f2` 만 좁아진다. 추론 규칙은 양방향이다. 콜백이 `true` 를 돌려주면 `x` 가 `S` 이고, `false` 를 돌려주면 `x` 가 `S` 가 아니어야 한다. `x != null` 은 이 조건을 만족한다. `!!x` 는 `0` 에서 `false` 를 돌려주는데 `0` 은 `number` 이므로 "false 면 number 가 아니다"가 깨진다. 검사기는 이 경우 술어를 만들지 않는다. 원소가 객체면 falsy 인 객체가 없으므로 같은 `!!` 가 술어로 추론된다.

```typescript
interface User { name: string }
declare const users: (User | null)[];
declare const scores: (number | null)[];

const u1 = users.filter(u => !!u);       // User[]
const u2 = users.filter(Boolean);        // (User | null)[]
const n3 = scores.filter(x => x !== null && x > 0);  // (number | null)[]
```

`Boolean` 은 선언이 `<T>(value?: T) => boolean` 이라 술어가 아니다. 널리 쓰이는 `filter(Boolean)` 관용구는 런타임에서는 `null` 을 걸러 내지만 타입은 그대로 둔다. `n3` 도 좁아지지 않는다. `x > 0` 조건 때문에 `false` 인 쪽에 음수 `number` 가 남기 때문이다. 조건이 섞이면 술어를 직접 적는다.

```typescript
const positives = scores.filter((x): x is number => x !== null && x > 0);  // number[]
const present = users.flatMap(u => (u ? [u] : []));  // User[]
```

직접 적은 술어는 검사기가 본문과 대조하지 않는다. `(x): x is number => true` 도 통과하므로 본문과 술어가 어긋나면 타입이 거짓말을 한다. `flatMap` 으로 빈 배열을 돌려주는 방식은 술어 없이 타입이 맞아떨어지고, 변환과 제거를 한 번에 처리할 수 있다.

## 2. reduce 는 초깃값이 누적 타입을 결정한다

`reduce` 의 오버로드는 셋이다. 초깃값이 없는 형태, 초깃값이 `T` 인 형태, 누적 타입 `U` 를 따로 받는 제네릭 형태다.

```typescript
const nums = [1, 2, 3];

const s1 = nums.reduce((a, b) => a + b);  // number
const s2 = nums.reduce((acc, n) => { acc[n] = true; return acc; }, {});  // TS7053
const s4 = nums.reduce((acc, n) => [...acc, String(n)], []);            // TS2769
```

```text
error TS7053: Element implicitly has an 'any' type because expression of type 'number' can't be used to index type '{}'.
error TS2769: No overload matches this call.
  The last overload gave the following error.
    Type 'string' is not assignable to type 'never'.
```

`U` 는 초깃값에서 추론된다. `{}` 는 `{}` 타입, `[]` 는 이 위치에서 `never[]` 로 추론되고, 콜백이 무엇을 반환하든 `U` 가 넓어지지 않는다. 해결은 `U` 를 명시하는 것이다.

```typescript
const s3 = nums.reduce<Record<number, boolean>>((acc, n) => { acc[n] = true; return acc; }, {});
const s5 = nums.reduce<string[]>((acc, n) => [...acc, String(n)], []);
const grouped = nums.reduce<Record<string, number[]>>((acc, n) => {
  (acc[n % 2 ? "odd" : "even"] ??= []).push(n);
  return acc;
}, {});
```

초깃값에 `[] as string[]` 단언을 붙여도 통과하지만, 타입 인자 쪽이 초깃값과 콜백 반환을 모두 `U` 와 대조하므로 더 엄격하다. 초깃값 없는 `s1` 형태는 타입상 `number` 를 반환하지만 빈 배열에서는 런타임에 `TypeError: Reduce of empty array with no initial value` 를 던진다. 타입 시스템이 배열 길이를 모르기 때문이며, 빈 입력이 가능한 곳에서는 초깃값을 항상 준다.

## 3. includes 는 원소 타입만 인자로 받는다

`as const` 로 만든 허용 값 목록에 임의 문자열이 들어 있는지 묻는 코드는 가장 흔한 사용 예인데 그대로는 컴파일되지 않는다.

```typescript
const ROLES = ["admin", "user"] as const;
type Role = (typeof ROLES)[number];
declare const input: string;

ROLES.includes(input);  // TS2345
```

```text
error TS2345: Argument of type 'string' is not assignable to parameter of type '"admin" | "user"'.
```

`ReadonlyArray<T>.includes` 의 매개변수는 `searchElement: T` 다. "이 값이 `T` 인지 알아보려는" 호출인데 인자가 이미 `T` 여야 한다는 선언이라 목적과 어긋난다. `indexOf` 도 같은 오류를 낸다. 배열을 `readonly string[]` 로 넓히면 호출은 통과하지만 결과가 `input` 을 좁혀 주지 않는다.

```typescript
if ((ROLES as readonly string[]).includes(input)) {
  const r: Role = input;  // TS2322
}
```

`includes` 의 반환은 `boolean` 이지 술어가 아니다. `Set<string>` 의 `has` 도 마찬가지다. 넓히는 단언과 술어를 한 함수에 가두는 방식이 표준 해법이다.

```typescript
function isRole(v: string): v is Role {
  return (ROLES as readonly string[]).includes(v);
}
if (isRole(input)) {
  const r: Role = input;  // 통과
}
```

단언은 `Role` 을 `string` 으로 넓히는 방향이라 안전하고, 술어의 참·거짓은 `ROLES` 내용과 정확히 일치한다. 허용 값을 추가할 때 고칠 곳이 `ROLES` 한 군데다.

## 4. find·at 은 undefined 를 붙이고 인덱스 접근은 붙이지 않는다

```typescript
const found = nums.find(n => n > 5);  // number | undefined
const at = nums.at(0);                // number | undefined
const last = nums.findLast(n => n > 1);  // number | undefined
const fi = nums.findIndex(n => n > 5);   // number
const first = nums[0];                // number
const idx = nums[10];                 // number

found.toFixed();  // TS18048
first.toFixed();  // 통과
```

메서드는 "없을 수 있음"을 반환 타입에 담지만 인덱스 접근은 기본 설정에서 원소 타입을 그대로 돌려준다. `nums[10]` 은 런타임에 `undefined` 인데 타입은 `number` 다. `noUncheckedIndexedAccess` 를 켜면 인덱스 접근에도 `undefined` 가 붙어 `first.toFixed()` 가 TS18048 이 된다. 이 옵션은 `strict` 에 포함되지 않으므로 따로 켠다. `findIndex` 는 실패를 `-1` 로 알리므로 타입에 흔적이 없고, `nums[fi]` 는 옵션 없이는 검사되지 않는다. 튜플은 길이가 타입에 있으므로 옵션과 무관하게 범위 안 인덱스가 정확히 타이핑된다.

## 5. map 은 튜플을 만들지 않는다

배열 리터럴은 문맥이 없으면 배열로 추론되므로, `map` 콜백에서 쌍을 반환하면 유니온 원소의 배열이 된다.

```typescript
const pairs = nums.map(n => [n, String(n)]);            // (string | number)[][]
const pairs2 = nums.map(n => [n, String(n)] as const);  // (readonly [number, string])[]
const pairs3 = nums.map((n): [number, string] => [n, String(n)]);

new Map(pairs);   // TS2769
const m = new Map(pairs2);  // Map<number, string>
const obj = Object.fromEntries(nums.map(n => [`k${n}`, n] as const));  // { [k: string]: number }
```

`Map` 생성자와 `Object.fromEntries` 는 `[K, V]` 쌍을 요구하므로 `pairs` 는 거부된다. `as const` 나 반환 타입 표기로 튜플임을 알린다. `Object.fromEntries` 는 키가 템플릿 리터럴이어도 `{ [k: string]: V }` 를 반환하며 키 유니온을 보존하지 않는다. 튜플에 `map` 을 호출해도 결과는 배열이다. `[1, "a"] as const` 에 `map(x => x)` 를 하면 `("a" | 1)[]` 이 되고 위치별 타입과 길이가 사라진다.

## 6. Array.isArray 는 readonly 배열을 좁히지 못한다

`Array.isArray` 의 선언은 `(arg: any): arg is any[]` 다. 술어 대상이 가변 `any[]` 라서 `readonly` 배열이 섞인 유니온에서 내로잉이 양쪽 다 어긋난다.

```typescript
function a1(v: string | readonly string[]) {
  if (Array.isArray(v)) { return v; }  // any[]
  return null;
}
function a2(v: string | readonly string[]) {
  if (Array.isArray(v)) { return null; }
  return v;  // string | readonly string[]
}
function a3(v: string | string[]) {
  if (Array.isArray(v)) { return null; }
  return v;  // string
}
```

`readonly string[]` 는 `any[]` 에 대입할 수 없으므로 검사기가 유니온에서 후보를 고르지 못한다. 참 분기는 `any[]` 로 떨어져 원소 타입과 `readonly` 가 모두 사라지고, 거짓 분기는 배열 후보를 제거하지 못한다. 가변 배열인 `a3` 는 기대대로 `string` 으로 좁아진다. `readonly` 매개변수를 받는 함수에서는 전용 가드를 둔다.

```typescript
function isReadonlyArray<T>(v: T | readonly T[]): v is readonly T[] {
  return Array.isArray(v);
}
```

`unknown` 을 검사하면 결과가 `any[]` 가 되어 이후 원소 접근이 전부 검사 밖으로 나간다는 점도 같은 선언에서 나온다. 외부 입력은 `Array.isArray` 뒤에 원소 검증을 이어 붙이거나 스키마 검증기를 쓴다.

## 7. flat 의 깊이 타입과 정렬 메서드

`flat` 은 깊이 인자를 숫자 리터럴 타입으로 받아 재귀 조건부 타입 `FlatArray` 로 결과를 계산한다.

```typescript
const nested = [1, [2, [3, [4]]]];

const fl1 = nested.flat();          // (number | (number | number[])[])[]
const fl2 = nested.flat(2);         // (number | number[])[]
const fl3 = nested.flat(Infinity);  // FlatArray<..., -1 | 0 | 1 | ... | 20>[]
```

깊이가 리터럴이면 그만큼 벗겨진 타입이 나온다. `Infinity` 의 타입은 `number` 라서 깊이를 특정하지 못하고, 결과는 풀리지 않은 `FlatArray` 로 남아 원소를 쓰려면 단언이 필요해진다. 깊이를 아는 경우 리터럴로 적는다.

제자리 변경 메서드는 `ReadonlyArray` 에 없다. `readonly number[]` 에 `sort()` 를 호출하면 TS2339 다. ES2023 의 `toSorted`·`toReversed`·`with` 는 복사본을 반환하므로 `readonly` 배열에서도 호출되며 `lib` 에 `es2023` 이 있어야 선언이 보인다. 타입과 무관하게 `sort` 의 기본 비교는 문자열 순서라는 점도 그대로다.

```typescript
console.log([10, 9, 1].sort());                        // [ 1, 10, 9 ]
console.log([10, 9, 1].toSorted((a, b) => a - b));     // [ 1, 9, 10 ]
```

비교 함수 매개변수는 선택 사항으로 선언되어 있어 숫자 배열에 인자 없이 호출해도 오류가 없다. 이 실수는 타입 검사로 잡히지 않고 린트 규칙(`@typescript-eslint/require-array-sort-compare`)의 영역이다.

`every` 는 술어 오버로드가 있어 배열 전체를 좁힌다. `(string | number)[]` 에 `every(x => typeof x === "string")` 를 조건으로 쓰면 참 분기에서 `string[]` 이 된다. `some` 에는 술어 오버로드가 없다. 일부가 조건을 만족한다는 사실로는 배열 타입에 대해 말할 수 있는 것이 없기 때문이다.

## 8. 진단 요약

| 증상 | 원인 | 조치 |
|---|---|---|
| `filter(Boolean)` 뒤에도 `T \| null` | `Boolean` 은 술어가 아님 | `x => x != null` 또는 `flatMap` |
| `filter(x => !!x)` 가 `number` 에서만 안 좁혀짐 | `0` 때문에 거짓 분기 조건 불성립 | `x != null` 로 의도를 분리 |
| TS2769 `not assignable to type 'never'` (reduce) | 초깃값 `[]` 가 `never[]` | `reduce<U>` 타입 인자 명시 |
| TS7053 (reduce 누적 객체) | 초깃값 `{}` 가 `{}` 타입 | `reduce<Record<K, V>>` |
| TS2345 (`includes` 에 `string`) | 매개변수가 원소 타입 `T` | 넓히는 단언을 타입 가드 함수 안에 두기 |
| `arr[i]` 가 `undefined` 인데 타입은 `T` | 인덱스 접근 기본 규칙 | `noUncheckedIndexedAccess`, 또는 `at`·`find` |
| TS2769 (`new Map(pairs)`) | `map` 결과가 튜플이 아님 | `as const` 또는 반환 타입 표기 |
| `Array.isArray` 뒤 `any[]` | 술어 대상이 `any[]` | `readonly T[]` 전용 가드 |
| `flat(Infinity)` 결과가 `FlatArray<...>` | 깊이가 리터럴이 아님 | 깊이를 숫자 리터럴로 지정 |
| TS2339 (`sort` on readonly) | 제자리 변경 메서드 | `toSorted` (`lib: es2023`) |

## 참고

- TypeScript 5.5 Release Notes (Inferred Type Predicates): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-5.html
- TypeScript Handbook, Narrowing (Using type predicates): https://www.typescriptlang.org/docs/handbook/2/narrowing.html#using-type-predicates
- TypeScript TSConfig Reference, noUncheckedIndexedAccess: https://www.typescriptlang.org/tsconfig/#noUncheckedIndexedAccess
- TypeScript lib.es5.d.ts (Array, ReadonlyArray 선언): https://github.com/microsoft/TypeScript/blob/main/src/lib/es5.d.ts
- TypeScript lib.es2019.array.d.ts (FlatArray): https://github.com/microsoft/TypeScript/blob/main/src/lib/es2019.array.d.ts
- ECMAScript 2023, Change Array by copy: https://github.com/tc39/proposal-change-array-by-copy
- typescript-eslint, require-array-sort-compare: https://typescript-eslint.io/rules/require-array-sort-compare/
