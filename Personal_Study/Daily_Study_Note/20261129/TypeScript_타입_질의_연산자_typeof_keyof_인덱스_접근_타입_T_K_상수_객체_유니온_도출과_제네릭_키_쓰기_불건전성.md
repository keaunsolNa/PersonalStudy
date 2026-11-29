Notion 원본: https://www.notion.so/4275a06fd6d381f2af2ef67d48dcc12f

# TypeScript 타입 질의 연산자: typeof 가 받는 식의 범위, keyof 의 유니온·인터섹션·인덱스 시그니처 규칙, 인덱스 접근 타입 T[K] 의 에러 분류, 상수 객체 기반 유니온 도출과 제네릭 키 쓰기의 구멍

> 2026-11-29 신규 주제 · 확장 대상: TypeScript(타입 연산자), Javascript(객체·프로퍼티 접근)

## 학습 목표

- `typeof` 타입 질의가 받는 식의 범위와 `let`·`const`·`as const` 에 따른 결과 차이를 컴파일러 출력으로 구분한다
- `keyof` 가 유니온·인터섹션·인덱스 시그니처·배열·클래스에서 내는 키 집합을 판정한다
- 인덱스 접근 타입의 에러 코드(TS2339·TS2537·TS2749·TS2493)를 원인별로 분류한다
- 제네릭 키 쓰기가 통과시키는 잘못된 대입을 재현하고 호출부 제약으로 차단한다

## 1. 세 연산자의 역할

TypeScript 에는 값 공간과 타입 공간이 따로 있다. `typeof`, `keyof`, 인덱스 접근 타입 `T[K]` 는 이미 있는 선언에서 타입을 계산해 내는 연산자다. 타입을 손으로 다시 적지 않으므로 원본이 바뀌면 파생 타입도 함께 바뀐다.

| 연산자 | 입력 | 출력 |
| --- | --- | --- |
| `typeof x` | 값 공간의 식별자 또는 프로퍼티 접근 | 그 식의 타입 |
| `keyof T` | 타입 | 프로퍼티 키의 유니온 |
| `T[K]` | 타입과 키 타입 | 해당 프로퍼티 타입의 유니온 |

아래 결과는 모두 TypeScript 7.0.2, `--strict` 에서 확인했다. 타입은 `declare function show<T>(): T` 의 반환값을 `never` 변수에 대입했을 때 나오는 TS2322 메시지에서 읽었다. 7.0 은 유니온 구성원을 정렬해 출력하므로 선언 순서와 표시 순서가 다를 수 있다.

## 2. typeof: 선언된 타입을 그대로 가져온다

```typescript
const config = { host: "localhost", port: 5432, tags: ["a", "b"] };
let mode = "dev";
const MODE = "dev";
const ROLE = { ADMIN: "admin", USER: "user", GUEST: "guest" } as const;
function f(a: number, b: string) { return { a, b }; }
```

| 타입 식 | 결과 |
| --- | --- |
| `typeof config` | `{ host: string; port: number; tags: string[]; }` |
| `typeof mode` | `string` |
| `typeof MODE` | `"dev"` |
| `typeof ROLE` | `{ readonly ADMIN: "admin"; readonly USER: "user"; readonly GUEST: "guest"; }` |
| `typeof f` | `(a: number, b: string) => { a: number; b: string; }` |
| `ReturnType<typeof f>` | `{ a: number; b: string; }` |
| `typeof config.tags` | `string[]` |

`typeof` 는 새로 추론하지 않고 선언 시점에 정해진 타입을 돌려준다. 객체 리터럴의 프로퍼티는 가변이므로 `string`, `number` 로 넓어진 상태이고, `as const` 를 붙여야 리터럴 타입과 `readonly` 가 남는다.

받을 수 있는 식은 식별자와 프로퍼티 접근뿐이다. `type Bad = typeof f(1, "a")` 는 TS1005 (`';' expected.`), `typeof 1` 은 TS1003 (`Identifier expected.`) 이다. 호출 결과의 타입이 필요하면 `ReturnType<typeof f>` 를 쓴다. 모듈 전체의 타입은 `typeof import("./mod")` 로 얻는다.

클래스 이름은 두 공간에 모두 존재한다. 타입 위치의 `User` 는 인스턴스 타입이고 `typeof User` 는 생성자 쪽이다.

```typescript
class User {
  static count = 0;
  name = "";
  private secret = 1;
  constructor(public id: number) {}
  greet() {}
}
```

`keyof User` 는 `"name" | "id" | "greet"` 와 같았고(private 멤버는 제외), `keyof typeof User` 는 `"count" | "prototype"` 였다. `InstanceType<typeof User>` 는 다시 `User` 다. enum 도 같은 구조라서 `enum Color { Red, Green }` 에 대해 `keyof typeof Color` 가 `"Green" | "Red"` 이고 `keyof Color` 는 숫자 값의 멤버(`toFixed` 등)가 된다.

`typeof` 는 그 위치에서 내로잉된 타입을 본다. `let v: string | number = "a"` 바로 뒤의 `typeof v` 는 `string` 이었다. 함수 안에서 `typeof x === "string"` 분기 안의 `typeof x` 도 `string` 이고 분기 밖에서는 `string | number` 다. 자기 자신을 참조하는 `const circ: typeof circ = null!` 은 TS2502 다.

## 3. keyof 규칙

```typescript
type A = { a: string; common: number };
type B = { b: boolean; common: string };
```

| 타입 식 | 결과 |
| --- | --- |
| `keyof (A \| B)` | `"common"` |
| `keyof (A & B)` | `"a" \| "b" \| "common"` |
| `keyof { [k: string]: number }` | `string \| number` |
| `keyof { [k: number]: number }` | `number` |
| `keyof Record<"x" \| "y", 1>` | `"x" \| "y"` |
| `keyof { 1: "a"; b: 2; [Symbol.iterator]: 3 }` | `"b" \| 1 \| unique symbol` |
| `keyof any`, `keyof never` | `string \| number \| symbol` |
| `keyof unknown`, `keyof {}`, `keyof object` | `never` |
| `keyof (string \| number)` | `"toString" \| "valueOf"` |

유니온의 키는 모든 구성원에 공통으로 있는 키만 남고, 인터섹션의 키는 합쳐진다. 유니온 값에서 안전하게 읽을 수 있는 프로퍼티가 공통 프로퍼티뿐이라는 규칙과 같은 내용이다.

문자열 인덱스 시그니처의 키가 `string | number` 인 이유는 JavaScript 가 숫자 키를 문자열로 바꿔 접근하기 때문이다. `obj[1]` 과 `obj["1"]` 은 같은 프로퍼티다. 그래서 `keyof T` 를 문자열로만 다루는 코드는 `Extract<keyof T, string>` 으로 걸러야 한다. `Extract<keyof { a: 1; 2: 3 }, string>` 은 `"a"` 다.

배열과 튜플의 `keyof` 는 `length`, `map` 같은 메서드 이름까지 포함한다. 요소 위치만 필요하면 아래 `K2` 처럼 숫자 형태 문자열만 추출한다. 템플릿 리터럴 패턴 인덱스 시그니처는 패턴 그대로 키에 나타난다.

```typescript
type DataAttrs = { [k: `data-${string}`]: string; id: number };
type K1 = keyof DataAttrs;                              // "id" | `data-${string}`
type K2 = Extract<keyof [number, string], `${number}`>; // "0" | "1"
```

## 4. 인덱스 접근 타입과 에러 분류

```typescript
interface Person {
  name: string;
  age: number;
  nick?: string;
  readonly tags: string[];
  addr: { city: string; zip?: number };
}
const key = "age";
let key2 = "age";
```

| 타입 식 | 결과 |
| --- | --- |
| `Person["age"]` | `number` |
| `Person["age" \| "name"]` | `string \| number` |
| `Person["nick"]` | `string \| undefined` |
| `Person["tags"][number]` | `string` |
| `Person["addr"]["zip"]` | `number \| undefined` |
| `Person[typeof key]` | `number` |
| `Person["nope"]` | TS2339 `Property 'nope' does not exist on type 'Person'.` |
| `Person[key]` | TS2749 `'key' refers to a value, but is being used as a type here. Did you mean 'typeof key'?` |
| `Person[typeof key2]` | TS2537 `Type 'Person' has no matching index signature for type 'string'.` |
| `Person["addr"]["zip"]["toFixed"]` | TS2339 `Property 'toFixed' does not exist on type 'number \| undefined'.` |
| `[number, string][2]` | TS2493 `Tuple type '[number, string]' of length '2' has no element at index '2'.` |

대괄호 안은 값이 아니라 타입이다. 변수 `key` 를 그대로 쓰면 TS2749 이고, `typeof key` 로 바꿔도 변수가 `let` 이면 타입이 `string` 이라 TS2537 로 바뀐다. `const` 선언이나 `as const` 로 리터럴 타입을 유지해야 한다.

옵셔널 프로퍼티는 `undefined` 가 포함된 채로 나온다. 중첩 접근 중간에 옵셔널이 있으면 `NonNullable<Person["addr"]["zip"]>["toFixed"]` 처럼 벗긴 뒤 들어간다. `Required<{ a?: number }>["a"]` 는 `number` 다.

유니온에 대한 접근은 `keyof` 규칙을 따른다. `(A | B)["common"]` 은 `string | number`, `(A | B)["a"]` 는 TS2339, `(A & B)["common"]` 은 `string & number` 가 되어 `never` 다.

배열은 `number` 로 요소 타입을 꺼낸다. `string[][number]` 는 `string`, `[number, string][1]` 은 `string`, `[number, string][number]` 는 `string | number` 다. 이 타입 수준 접근은 `noUncheckedIndexedAccess` 의 영향을 받지 않는다. 옵션을 켠 상태에서 `string[][number]` 는 여전히 `string` 이었고, 값 수준의 `arr[0]` 만 `string | undefined` 로 바뀌었다.

private 멤버는 예외적으로 열려 있다. `class C { private p = 1 }` 에 대해 `C["p"]` 는 `number` 로 통과했고, 값 수준에서도 `c["p"]` 는 통과, `c.p` 만 TS2341 이다. 대괄호 표기는 테스트용 탈출구로 의도된 동작이다. 런타임까지 숨기려면 ES `#private` 필드를 쓴다.

## 5. 상수 객체에서 유니온을 도출한다

코드 값 목록을 한 번만 적고 타입을 파생시키는 패턴이다.

```typescript
const STATUS = { Active: "A", Blocked: "B", Left: "L" } as const;
type ValueOf<T> = T[keyof T];
type Status = ValueOf<typeof STATUS>;            // "A" | "B" | "L"
type StatusName = keyof typeof STATUS;           // "Active" | "Blocked" | "Left"

const LEVELS = ["debug", "info", "warn"] as const;
type Level = (typeof LEVELS)[number];            // "debug" | "info" | "warn"

const COLUMNS = [{ key: "id", width: 80 }, { key: "name", width: 200 }] as const;
type ColumnKey = (typeof COLUMNS)[number]["key"]; // "id" | "name"
```

`as const` 가 빠지면 전부 `string` 으로 무너진다. `const LEVELS2 = ["debug", "info", "warn"]` 의 `(typeof LEVELS2)[number]` 는 `string` 이었다. `(typeof LEVELS)["length"]` 는 `3`, `(typeof LEVELS)[0]` 은 `"debug"` 다.

파생 유니온을 키로 쓰는 매핑은 누락과 초과를 모두 잡는다.

```typescript
const LABEL: Record<Status, string> = { A: "재직", B: "정지" };
const LABEL2 = { A: "재직", B: "정지", L: "퇴직", X: "?" } satisfies Record<Status, string>;
```

첫 줄은 TS2741 (`Property 'L' is missing`), 둘째 줄은 TS2353 (`'X' does not exist in type 'Record<Status, string>'`) 이다. `STATUS` 에 코드를 추가하면 `LABEL` 이 컴파일 에러가 되어 화면 라벨 누락을 빌드에서 발견한다.

외부 입력을 유니온으로 좁히는 가드도 같은 원본에서 만든다.

```typescript
function isStatus(v: string): v is Status {
  return (Object.values(STATUS) as string[]).includes(v);
}
```

`enum` 과 비교하면 상수 객체는 런타임 산출물이 평범한 객체 하나이고, 값이 문자열 리터럴 유니온이라 API 응답의 문자열을 그대로 대입할 수 있다. 타입 스트리핑만 하는 실행 환경(`erasableSyntaxOnly`)에서도 제약이 없다.

## 6. 제네릭과 T[K]

키를 타입 매개변수로 받아야 반환 타입이 키에 따라 달라진다.

```typescript
function getProp<T, K extends keyof T>(o: T, k: K): T[K] { return o[k]; }
function getLoose<T>(o: T, k: keyof T) { return o[k]; }
const user = { id: 1, name: "kim", tags: ["a"] };
```

| 호출 | 반환 타입 |
| --- | --- |
| `getProp(user, "name")` | `string` |
| `getProp(user, cond ? "id" : "name")` | `string \| number` |
| `getLoose(user, "name")` | `string \| number \| string[]` |
| `getProp(user, "nope")` | TS2345 `'"nope"' is not assignable to parameter of type '"id" \| "name" \| "tags"'` |

`getLoose` 는 키가 `keyof T` 전체로 고정되어 어떤 키를 넘기든 모든 값 타입의 유니온이 나온다. `K extends keyof T` 로 받으면 호출마다 `K` 가 리터럴로 추론된다.

제네릭 함수 본문 안에서 `T[K]` 는 계산되지 않은 채로 남는다.

```typescript
function g<T extends { id: number }, K extends keyof T>(o: T, k: K) {
  const v = o[k];
  const bad: number = v;     // TS2322: Type 'T[K]' is not assignable to type 'number'.
  const n: number = o["id"]; // 통과
}
```

`K` 가 아직 정해지지 않았으므로 `T[K]` 를 구체 타입으로 취급할 수 없다. 리터럴 키로 접근한 `o["id"]` 만 제약의 프로퍼티 타입 `number` 로 읽힌다.

같은 원리로 문자열 키와 요청·응답 타입을 묶는다.

```typescript
interface Api {
  "user.get": { req: { id: number }; res: { name: string } };
  "user.list": { req: { page: number }; res: { items: string[] } };
}
declare function call<K extends keyof Api>(k: K, req: Api[K]["req"]): Promise<Api[K]["res"]>;
```

`call("user.list", { page: 1 })` 의 타입은 `Promise<{ items: string[]; }>` 이고, `call("user.get", { page: 1 })` 은 TS2353 (`'page' does not exist in type '{ id: number; }'`) 이다. 값 타입으로 키를 고르는 `{ [K in keyof T]-?: T[K] extends V ? K : never }[keyof T]` 도 매핑 결과를 `[keyof T]` 로 다시 인덱싱하는 조합이다. `Person` 에 `string` 을 넣으면 `"name"` 이 나왔다.

## 7. 쓰기 방향의 구멍

읽기에서는 키가 유니온이면 값 타입도 유니온이 되어 안전하다. 쓰기는 반대로 모든 후보 프로퍼티에 들어갈 수 있는 값만 허용해야 한다. 비제네릭 코드에서는 3.5 부터 이 규칙이 적용된다.

```typescript
const user = { id: 1, name: "kim" };
declare const k: "id" | "name";
user[k] = "str"; // TS2322: Type '"str"' is not assignable to type 'never'.
```

쓰기 대상 타입이 `number & string` 이라 `never` 가 됐다. 제네릭 함수를 거치면 이 검사가 사라진다.

```typescript
function setProp<T, K extends keyof T>(o: T, k: K, v: T[K]) { o[k] = v; }
setProp(user, "id", "x"); // TS2345
setProp(user, k, "str");  // 통과
```

`K` 가 `"id" | "name"` 으로 추론되면 `T[K]` 는 `string | number` 이고 `"str"` 이 대입된다. 실행 시 `k` 가 `"id"` 면 `id` 에 문자열이 들어간다. 제약의 프로퍼티에 쓰는 경우에도 구멍이 있다. `function g<T extends { id: number }>(o: T) { const back: T["id"] = 1; o.id = 1; }` 는 통과했고, `g({ id: 5 as const })` 호출도 통과했다. 호출 후 타입은 `5` 인데 값은 `1` 이다.

유니온 키를 호출부에서 거부하도록 만들 수 있다.

```typescript
type NoUnion<K, U = K> = K extends U ? ([U] extends [K] ? K : never) : never;
function setStrict<T, K extends keyof T>(o: T, k: NoUnion<K>, v: T[K]) { (o as any)[k] = v; }

setStrict(user, k, "str");          // TS2345: '"id" | "name"' is not assignable to parameter of type 'never'
setStrict(user, "name", "str");     // 통과
if (k === "id") setStrict(user, k, 2); // 통과
```

`NoUnion` 은 분배 조건부 타입으로 구성원을 하나씩 꺼낸 뒤 원래 유니온 전체가 그 구성원에 대입되는지 본다. 구성원이 둘 이상이면 `never` 가 된다. 비용은 호출부가 키를 먼저 좁혀야 한다는 점이다.

문자열로 객체를 조회하는 코드는 반대 방향의 에러를 낸다. `const dict = { ko: "안녕", en: "hello" }` 에 `dict[lang]` (`lang: string`) 은 TS7053 이다. 매개변수를 `keyof typeof dict` 로 선언하거나, `function has(k: string): k is keyof typeof dict { return k in dict; }` 가드를 거친다.

## 8. 점검표

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| 파생 유니온이 `string` 이 됨 | 원본에 `as const` 없음 | `as const` 또는 `const` 타입 매개변수 |
| TS2749 값이 타입으로 쓰임 | 대괄호 안에 변수 이름 | `typeof key`, 변수는 `const` |
| TS2537 인덱스 시그니처 없음 | 키 타입이 `string` 으로 넓어짐 | 리터럴 타입 유지, `keyof T` 로 선언 |
| TS7053 암묵적 any | `string` 키로 객체 조회 | `keyof typeof obj` 매개변수 또는 `in` 가드 |
| 반환 타입이 전체 값 유니온 | 키를 `keyof T` 로 직접 받음 | `K extends keyof T` 로 받는다 |
| 본문에서 `T[K]` 를 못 씀 | 제네릭 안에서는 미계산 | 리터럴 키 접근, 또는 반환 타입으로만 사용 |
| setter 에 다른 프로퍼티 타입의 값이 들어감 | `K` 가 유니온으로 추론됨 | `NoUnion<K>` 제약, 분기 후 호출 |
| `keyof T` 에 `number` 가 섞임 | 문자열 인덱스 시그니처 | `Extract<keyof T, string>` |

## 참고

- TypeScript Handbook, Keyof Type Operator: https://www.typescriptlang.org/docs/handbook/2/keyof-types.html
- TypeScript Handbook, Typeof Type Operator: https://www.typescriptlang.org/docs/handbook/2/typeof-types.html
- TypeScript Handbook, Indexed Access Types: https://www.typescriptlang.org/docs/handbook/2/indexed-access-types.html
- TypeScript 2.1 릴리스 노트 (keyof and Lookup Types): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html
- TypeScript 2.9 릴리스 노트 (Support number and symbol named properties with keyof): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-9.html
- TypeScript 3.5 릴리스 노트 (Fixes to unsound writes to indexed access types): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-5.html
- TypeScript 4.9 릴리스 노트 (The satisfies Operator): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html
- TSConfig Reference, noUncheckedIndexedAccess: https://www.typescriptlang.org/tsconfig/#noUncheckedIndexedAccess
