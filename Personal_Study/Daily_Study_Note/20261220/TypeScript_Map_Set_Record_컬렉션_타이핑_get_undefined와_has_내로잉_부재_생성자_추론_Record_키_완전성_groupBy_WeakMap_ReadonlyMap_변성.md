Notion 원본: https://www.notion.so/43c5a06fd6d381d385edd31c004a575d

# TypeScript Map·Set·Record 컬렉션 타이핑: get 의 undefined 와 has 내로잉 부재, 생성자 인자 추론, Record 키 완전성과 인덱스 접근, groupBy 반환 타입, WeakMap 키 제약, ReadonlyMap 과 값 타입 변성

> 2026-12-20 신규 주제 · 확장 대상: TypeScript(제네릭·인덱스 시그니처), Javascript(Map·Set·객체)

## 학습 목표

- `Map.get` 이 `V | undefined` 를 돌려주고 `has` 검사가 이를 좁히지 못하는 이유를 선언과 실행 결과로 짚는다.
- `new Map(...)`, `new Set(...)` 의 타입 인자가 생성자 인자에서 추론되는 방식과 TS2769 가 나는 경우를 재현한다.
- `Record<string, V>`, `Record<리터럴 유니온, V>`, `Partial<Record<...>>`, `Map<K, V>` 의 키 검사 차이를 표로 대조한다.
- `Object.groupBy`·`Map.groupBy`, `WeakMap`, `ReadonlyMap` 의 선언이 호출부 타입에 주는 영향을 코드로 작성한다.

## 1. Map.get 은 항상 undefined 를 포함한다

`Map<K, V>` 의 `get` 선언은 `get(key: K): V | undefined` 다. 키의 존재 여부는 타입에 기록되지 않으므로 조회 결과에는 언제나 `undefined` 가 붙는다. 아래 타입은 TypeScript 7.1.2, `--strict --target esnext` 의 `--declaration` 출력으로 확인했다.

```typescript
const m1 = new Map<string, number>();
export const v = m1.get("a");                 // number | undefined

export function f(m: Map<string, number>, k: string) {
  if (m.has(k)) { return m.get(k); }          // 여전히 number | undefined
  return 0;
}
export function g(m: Map<string, number>, k: string) {
  const x = m.get(k);
  if (x !== undefined) { return x; }          // number
  return 0;
}
```

```typescript
export declare function f(m: Map<string, number>, k: string): number | undefined;
export declare function g(m: Map<string, number>, k: string): number;
```

`has` 의 선언은 `has(key: K): boolean` 이고 타입 술어가 아니다. 설령 술어였더라도 `m.get(k)` 는 매번 새로 평가되는 메서드 호출이라 제어 흐름 분석이 이전 `has` 결과와 연결하지 못한다. 내로잉은 변수와 프로퍼티 접근 경로에만 작동하고 호출 결과에는 작동하지 않는다. `has` 후 `get` 대신 `get` 결과를 변수에 받아 `undefined` 를 검사하는 것이 타입과 실행 비용(조회 1회) 양쪽에서 맞다. 값 타입에 `undefined` 가 들어갈 수 있는 `Map<string, number | undefined>` 에서만 `has` 가 꼭 필요하다.

값이 배열이나 누적 숫자인 맵에서 자주 쓰는 형태는 다음 두 가지다.

```typescript
const m = new Map<string, number[]>();
m.get("k").push(1);
// error TS2532: Object is possibly 'undefined'.

function add(k: string, v: number) {
  let list = m.get(k);
  if (!list) { list = []; m.set(k, list); }
  list.push(v);                               // 통과
}
const counts = new Map<string, number>();
counts.set("a", (counts.get("a") ?? 0) + 1);  // 통과
```

`m.get(k)!` 는 "방금 넣었다"는 가정을 코드에 숨긴다. TC39 upsert 제안의 `Map.prototype.getOrInsert(key, default)` 는 이 관용구를 메서드 하나로 줄이고 반환 타입도 `V` 다. 7.1.2 의 `lib.esnext` 에는 선언이 들어 있어 `m1.getOrInsert("a", 0)` 이 `number` 로 검사를 통과하지만, 이 문서를 작성한 Node 22.23.5 런타임에는 구현이 없다(`typeof Map.prototype.getOrInsert` 가 `"undefined"`). `lib` 설정이 런타임보다 앞서면 타입 검사를 통과한 코드가 실행 중 TypeError 를 낸다.

## 2. 생성자 인자가 타입 인자를 정한다

타입 인자를 생략한 `new Map(...)` 은 인자에서 `K`, `V` 를 추론한다.

```typescript
export const m0 = new Map();                                // Map<any, any>
export const m2 = new Map([["a", 1], ["b", 2]]);            // Map<string, number>
export const s0 = new Set();                                // Set<unknown>
export const s1 = new Set([1, "a"]);                        // Set<string | number>
export const fm = new Map(Object.entries({ a: 1, b: 2 }));  // Map<string, number>

const bad = new Map([["a", 1], ["b", "x"]]);
// error TS2769: No overload matches this call.
//   Type 'number' is not assignable to type 'string'.
```

인자 없는 `new Map()` 은 `Map<any, any>` 가 된다. 이후의 `set`·`get` 이 전혀 검사되지 않으므로 빈 맵은 반드시 타입 인자를 적는다. 인자 없는 `new Set()` 은 `Set<unknown>` 이라 비대칭이다. `Map` 생성자에는 `new (): Map<any, any>` 오버로드가 따로 선언되어 있기 때문이다.

`bad` 가 실패하는 이유는 추론 방식에 있다. 생성자 매개변수는 `Iterable<readonly [K, V]>` 이고, 검사기는 첫 원소에서 `V = number` 후보를 얻은 뒤 두 번째 원소 `"x"` 를 여기에 맞추려다 실패한다. 원소 타입이 섞인 배열 리터럴처럼 유니온으로 합쳐 주지 않는다. 값 타입이 여러 가지면 `new Map<string, number | string>([...])` 로 타입 인자를 직접 적는다. `Set` 은 매개변수가 `Iterable<T>` 하나라서 `[1, "a"]` 가 먼저 `(string | number)[]` 로 추론되고 `T` 가 유니온이 된다.

리터럴 키를 유지하려면 타입 인자를 명시한다. `new Map([["a", 1]])` 의 키는 `string` 으로 넓혀지고, `new Map<"a" | "b", number>()` 로 선언하면 `lm.get("c")` 가 TS2345 로 거부된다.

## 3. Record 는 키 타입에 따라 전혀 다른 타입이다

`Record<K, V>` 는 `{ [P in K]: V }` 의 별칭이다. `K` 가 `string` 이면 인덱스 시그니처가 되고, 리터럴 유니온이면 프로퍼티 목록이 된다. 이름은 같지만 검사 내용이 다르다.

```typescript
const rec: Record<string, number> = {};
const n: number = rec.missing;      // 통과 (런타임 값은 undefined)
n.toFixed();                        // 런타임 TypeError

const r: Record<"a" | "b", number> = { a: 1 };
// error TS2741: Property 'b' is missing in type '{ a: number; }' but required in type 'Record<"a" | "b", number>'.

const p: Partial<Record<"a" | "b", number>> = {};
p.a.toFixed();
// error TS18048: 'p.a' is possibly 'undefined'.
```

`Record<string, V>` 는 "모든 문자열 키에 값이 있다"고 선언하는 타입이라 없는 키를 읽어도 `V` 다. `Map.get` 과 달리 `undefined` 가 붙지 않는다. `noUncheckedIndexedAccess` 를 켜면 인덱스 시그니처를 통한 읽기에 `undefined` 가 추가된다. 같은 옵션에서 리터럴 유니온 키의 `Record` 는 영향받지 않는다.

```typescript
// --noUncheckedIndexedAccess 의 .d.ts 출력
export declare const rv: number | undefined;   // Record<string, number> 의 rec.x
export declare const a0: number | undefined;   // number[] 의 arr[0]
export declare const la: number;               // Record<"a" | "b", number> 의 lit.a
```

리터럴 유니온 키의 `Record` 는 모든 키를 요구하므로 열거형별 라벨·핸들러 표에 맞다. 유니온에 멤버를 추가하면 표를 채우지 않은 곳에서 TS2741 이 난다. 일부 키만 있을 수 있으면 `Partial<Record<K, V>>` 를 쓴다. 표를 선언할 때 `: Record<Role, string>` 표기는 값 타입을 `string` 으로 넓히고, `satisfies Record<Role, string>` 은 키 완전성과 초과 키(TS2353)를 검사하면서 각 값의 리터럴 타입을 유지한다.

| 타입 | 없는 키 읽기 | 키 누락 | 임의 키 쓰기 |
|---|---|---|---|
| `Record<string, V>` | `V` (옵션 켜면 `V \| undefined`) | 검사 없음 | 허용 |
| `Record<"a" \| "b", V>` | TS2339 | TS2741 | TS2339 |
| `Partial<Record<"a" \| "b", V>>` | `V \| undefined` | 허용 | TS2339 |
| `Map<string, V>` | `V \| undefined` | 검사 없음 | 허용 |
| `Map<"a" \| "b", V>` | TS2345 (인자 오류) | 검사 없음 | TS2345 |

## 4. 객체 키는 문자열이 되고 Map 키는 값 그대로다

런타임 차이가 타입 선택의 근거가 된다. Node 22.23.5 실행 결과다.

```javascript
const nm = new Map([[1, "num"], ["1", "str"]]);
console.log(nm.size, nm.get(1), nm.get("1"));        // 2 num str
const o = {}; o[1] = "num"; o["1"] = "str";
console.log(Object.keys(o), typeof Object.keys(o)[0]); // [ '1' ] string

const k1 = { id: 1 }, k2 = { id: 1 };
const om = new Map([[k1, "x"]]);
console.log(om.get(k1), om.get(k2));                 // x undefined

const rec = {};
console.log("toString" in rec, new Map().has("toString"));   // true false
console.log(Object.keys({ b: 1, 2: "x", a: 2, 1: "y" }));    // [ '1', '2', 'b', 'a' ]
console.log(new Set([NaN, NaN, 0, -0]).size);        // 2
```

객체는 숫자 키를 문자열로 바꿔 저장하므로 `1` 과 `"1"` 이 충돌한다. 타입 쪽은 이를 반만 반영한다. `keyof Record<number, string>` 은 `number` 이지만 `Object.keys` 는 `string[]` 을 돌려준다. `Map` 은 SameValueZero 로 키를 비교해 숫자와 문자열을 구분하고, 객체 키는 참조로 비교한다. 내용이 같은 다른 객체로는 조회되지 않으므로 복합 키는 `` `${a}:${b}` `` 같은 문자열로 직렬화해서 쓴다.

빈 객체는 프로토타입에서 `toString`, `constructor` 를 물려받아 `in` 검사와 `rec[key] !== undefined` 검사를 속인다. 사용자 입력을 키로 쓰는 조회 표를 객체로 만들면 `"constructor"` 가 들어왔을 때 함수가 반환된다. `p["__proto__"] = { x: 1 }` 은 키를 추가하지 않고 프로토타입을 바꿔 `Object.keys(p)` 가 `[]` 인데 `p.x` 가 `1` 이 된다. `Map` 은 이런 간섭이 없고 삽입 순서를 유지한다. 객체는 정수형 키를 오름차순으로 먼저 나열한 뒤 나머지를 삽입 순서로 둔다.

키가 고정된 설정·표는 `Record<리터럴 유니온, V>`, 키가 실행 중에 정해지는 조회 표는 `Map` 이 타입과 런타임 양쪽에서 맞다. 문자열 키 100만 건으로 삽입·조회·절반 삭제를 재 보면 삽입과 조회는 `Map` 590ms, 객체 585ms 로 차이가 없었고 삭제는 `Map` 60ms, 객체 94ms 였다. 단일 실행 측정이라 속도를 선택 근거로 삼기에는 약하고, 근거는 키 의미론과 타입이다.

직렬화에도 차이가 있다. `JSON.stringify(new Map([["a", 1]]))` 는 `"{}"` 다. 응답 DTO 에 `Map` 을 넣으면 오류 없이 빈 객체가 나간다. `Object.fromEntries(m)` 이나 `[...m]` 으로 바꿔 내보내며, 이때 `Object.fromEntries` 의 결과 타입은 키가 리터럴 유니온이어도 `{ [k: string]: V }` 로 넓혀진다.

## 5. Set.has 와 Map.get 의 인자는 원소 타입으로 제한된다

리터럴 타입의 `Set` 은 `as const` 배열의 `includes` 와 같은 문제를 가진다.

```typescript
const colors = new Set(["red", "blue"] as const);
declare const input: string;
colors.has(input);
// error TS2345: Argument of type 'string' is not assignable to parameter of type '"blue" | "red"'.
```

`has(value: T)` 의 매개변수가 원소 타입이라 더 넓은 타입의 값으로는 물어볼 수 없다. "이 문자열이 허용 목록에 있는가"라는 가장 흔한 용도가 막힌다. 읽기 전용 뷰로 넓힌 뒤 타입 가드로 감싸면 단언 없이 해결된다.

```typescript
type Role = "admin" | "user";
const roles = new Set<Role>(["admin", "user"]);
function isRole(x: string): x is Role {
  return (roles as ReadonlySet<string>).has(x);
}
```

`ReadonlySet<Role>` 은 `ReadonlySet<string>` 에 대입할 수 있다. 읽기 전용 인터페이스에는 `add` 가 없어 원소 타입을 넓혀도 잘못된 값이 들어갈 길이 없기 때문이다. `Map<number, string>` 에 `mk.get("1")` 을 호출하는 실수도 같은 검사로 TS2345 가 된다. 객체였다면 `obj["1"]` 과 `obj[1]` 이 구분 없이 통과했을 코드다.

ES2025 의 집합 연산 메서드는 결과 타입을 인자에서 계산한다. `new Set([1, 2]).union(new Set(["a"]))` 는 `Set<string | number>`, `new Set([1, 2]).intersection(new Set([2, 3]))` 는 `Set<number>` 로 출력되었다. Node 22 에서는 `Set.prototype.union` 이 구현되어 있다.

## 6. 순회와 groupBy 의 타입

`Map` 은 `[K, V]` 튜플의 이터러블이다. `for (const [k, v] of m)` 에서 `k`, `v` 가 각각 `K`, `V` 로 추론되고, `[...m]` 은 `[K, V][]`, `m.entries()` 는 `MapIterator<[K, V]>` 다. `forEach` 는 콜백 인자 순서가 `(value, key)` 라서 구조 분해 순서와 반대다. 객체 쪽 `Object.entries(rec2)` 는 `rec2` 가 `Record<"a" | "b", number>` 여도 `[string, number][]`, `Object.keys` 는 `string[]` 이다. 구조적 타이핑에서 객체는 선언보다 많은 키를 가질 수 있어 키를 리터럴 유니온으로 보장할 수 없기 때문이다. `Map<"a" | "b", number>` 를 순회하면 `k` 가 `"a" | "b"` 로 유지된다. `Map` 은 `set` 을 통해서만 키가 들어가므로 타입 인자가 키 집합을 보장한다.

ES2024 의 그룹화 함수는 두 형태의 반환 타입이 다르다.

```typescript
export const grouped = Object.groupBy([1, 2, 3], n => (n % 2 ? "odd" : "even"));
export const groupedM = Map.groupBy([1, 2, 3], n => (n % 2 ? "odd" : "even"));
```

```typescript
export declare const grouped: Partial<Record<"even" | "odd", number[]>>;
export declare const groupedM: Map<"even" | "odd", number[]>;
```

`Object.groupBy` 는 `Partial` 로 감싼 타입을 돌려준다. 콜백이 `"odd"` 를 한 번도 반환하지 않으면 그 키가 아예 없기 때문이다. 그래서 `grouped.odd.length` 는 TS18048 이고 `grouped.odd?.length ?? 0` 으로 써야 한다. `Map.groupBy` 는 `get` 이 어차피 `undefined` 를 포함하므로 `Partial` 이 필요 없다. 콜백의 반환 타입이 리터럴 유니온이면 키 타입도 그대로 유지된다는 점이 `reduce` 로 직접 만든 그룹화보다 낫다.

## 7. WeakMap 키와 ReadonlyMap

`WeakMap<K, V>` 의 `K` 는 `WeakKey` 로 제약된다.

```typescript
const wm = new WeakMap<string, number>();
// error TS2344: Type 'string' does not satisfy the constraint 'WeakKey'.
```

약한 참조는 가비지 컬렉션 대상이 될 수 있는 값에만 의미가 있어 원시값을 키로 쓸 수 없다. `WeakMap` 에는 `size`, 순회 메서드가 선언되어 있지 않다. 수집 시점에 따라 결과가 달라지는 연산을 타입에서 제외한 것이다. DOM 노드나 요청 객체에 부가 정보를 붙이는 캐시에 쓰고, 키 객체가 수거되면 항목도 사라진다.

`ReadonlyMap<K, V>` 는 `set`·`delete`·`clear` 가 없는 인터페이스다. `Map` 은 구조적으로 `ReadonlyMap` 에 대입된다.

```typescript
const ro: ReadonlyMap<string, number> = new Map();
ro.set("a", 1);
// error TS2339: Property 'set' does not exist on type 'ReadonlyMap<string, number>'.
```

`readonly` 배열과 마찬가지로 타입 수준의 제약이고 런타임 객체는 그대로 `Map` 이다. 함수 매개변수를 `ReadonlyMap` 으로 받으면 호출자가 넘긴 맵을 함수가 변경하지 않는다는 계약이 되고, 다음 장의 변성 문제도 피한다.

## 8. Map 의 값 타입은 불건전하게 공변이다

값 타입이 좁은 맵을 넓은 맵 타입에 대입하는 코드는 한 방향만 거부된다.

```typescript
const mm: Map<string, number> = new Map<string, number | string>();
// error TS2322: Type 'Map<string, string | number>' is not assignable to type 'Map<string, number>'.

const mw: Map<string, number | string> = new Map<string, number>();   // 통과
mw.set("a", "oops");                                                   // 통과
```

두 번째 대입은 오류가 없다(7.1.2 `--strict`, 종료 코드 0). `mw` 를 통해 문자열을 넣으면 원래의 `Map<string, number>` 에 문자열이 들어간다. `set(key: K, value: V)` 가 메서드 구문으로 선언되어 있고, 메서드 매개변수는 `strictFunctionTypes` 아래에서도 양변(bivariant)으로 비교되기 때문이다. 배열의 `push` 와 같은 구멍이다. 좁은 맵을 넓은 타입으로 넘겨야 하면 받는 쪽을 `ReadonlyMap<string, number | string>` 으로 선언한다. 쓰기 메서드가 없어 넓혀도 안전하고, 호출자는 `Map<string, number>` 를 그대로 넘길 수 있다.

## 9. 진단 요약

| 증상 | 원인 | 해결 |
|---|---|---|
| `has` 후 `get` 이 여전히 `V \| undefined` | 호출 결과는 내로잉 대상이 아님 | `get` 결과를 변수에 받아 `undefined` 검사 |
| TS2532 (`m.get(k).push`) | `get` 반환에 `undefined` 포함 | 조회 후 없으면 생성, 또는 `getOrInsert`(런타임 지원 확인) |
| `set`·`get` 이 검사되지 않음 | `new Map()` 이 `Map<any, any>` | 타입 인자 명시 |
| TS2769 (`new Map([...])`) | 첫 원소로 `V` 가 고정됨 | 타입 인자 명시 |
| 없는 키를 읽어도 오류 없음 | `Record<string, V>` 인덱스 시그니처 | `noUncheckedIndexedAccess` 또는 `Map` |
| TS2741 | 리터럴 유니온 키 누락 | 키 추가 또는 `Partial<Record<...>>` |
| TS2345 (`set.has(input)`) | 인자가 원소 타입으로 제한 | `ReadonlySet<string>` 으로 넓힌 타입 가드 |
| TS18048 (`grouped.odd`) | `Object.groupBy` 가 `Partial` 반환 | `?.` 와 기본값, 또는 `Map.groupBy` |
| 응답 JSON 에 `{}` | `Map` 은 JSON 직렬화되지 않음 | `Object.fromEntries` 또는 `[...m]` |
| 좁은 맵에 다른 타입 값이 들어감 | 메서드 매개변수 양변성 | 매개변수를 `ReadonlyMap` 으로 선언 |

## 참고

- TypeScript lib.es2015.collection.d.ts (Map, Set, WeakMap, ReadonlyMap 선언): https://github.com/microsoft/TypeScript/blob/main/src/lib/es2015.collection.d.ts
- TypeScript Handbook, Utility Types (Record, Partial): https://www.typescriptlang.org/docs/handbook/utility-types.html
- TypeScript TSConfig Reference, noUncheckedIndexedAccess: https://www.typescriptlang.org/tsconfig/#noUncheckedIndexedAccess
- TypeScript 5.4 Release Notes (Object.groupBy, Map.groupBy 선언): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-4.html
- TypeScript 5.5 Release Notes (새 Set 메서드 선언): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-5.html
- ECMAScript Language Specification, Keyed Collections: https://tc39.es/ecma262/#sec-keyed-collections
- TC39 proposal-upsert (Map.prototype.getOrInsert): https://github.com/tc39/proposal-upsert
- MDN, Map (Objects vs. Maps): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map
