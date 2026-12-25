Notion 원본: https://www.notion.so/4415a06fd6d381d8850bd322191c4dfc

# TypeScript JSON 타이핑: JSON.parse 의 any 전파, stringify 가 버리는 값, JsonValue 재귀 타입과 interface 인덱스 시그니처, Jsonify 변환 타입, resolveJsonModule 리터럴 확장

> 2026-12-25 신규 주제 · 확장 대상: TypeScript(재귀 타입·mapped type), Ajax&Json(직렬화), Javascript(JSON 객체)

## 학습 목표

- `JSON.parse` 의 `any` 가 검사를 끄는 경로를 추적하고 `unknown` 경계로 차단한다.
- `JSON.stringify` 가 버리거나 바꾸는 값을 실행 결과로 분류하고 선언 타입과의 차이를 짚는다.
- `JsonValue` 재귀 타입을 정의하고 `interface` 가 여기에 대입되지 않는 이유를 재현한다.
- 직렬화 후의 모양을 계산하는 `Jsonify<T>` 를 작성하고 그 한계를 확인한다.

## 1. JSON.parse 의 any 는 호출부로 번진다

`JSON.parse` 의 반환 타입은 `any` 다. `any` 는 모든 타입에 대입되므로 변수에 타입을 적는 순간 검사 없이 그 타입으로 바뀐다.

```typescript
interface Emp { id: number; hiredAt: Date }

const e: Emp = JSON.parse('{"id":1,"hiredAt":"2026-12-25T00:00:00Z"}');
e.hiredAt.getTime();   // 검사 통과, 실행하면 TypeError (문자열에 getTime 이 없음)
```

위 코드에는 단언 `as` 가 보이지 않아 리뷰에서 걸러지지 않는다. 실제로는 `as Emp` 와 같은 강도의 거짓말이다. `Response.json()` 도 `Promise<any>` 로 선언되어 있어 HTTP 응답 전체가 같은 구멍을 가진다.

경계에 `unknown` 을 돌려주는 함수를 두면 검사가 다시 켜진다.

```typescript
function parseUnknown(text: string): unknown { return JSON.parse(text); }
const v = parseUnknown("{}");
v.id;
// error TS18046: 'v' is of type 'unknown'.

export function parseAs<T>(text: string, is: (x: unknown) => x is T): T {
  const x: unknown = JSON.parse(text);
  if (!is(x)) { throw new TypeError("unexpected JSON shape"); }
  return x;
}

interface Dto { id: number; name: string }
const isDto = (x: unknown): x is Dto =>
  typeof x === "object" && x !== null &&
  "id" in x && typeof x.id === "number" &&
  "name" in x && typeof x.name === "string";

export const dto = parseAs('{"id":1,"name":"kim"}', isDto);   // Dto
```

`in` 검사가 `x` 를 `object & Record<"id", unknown>` 형태로 좁혀 주므로 단언 없이 필드를 읽을 수 있다. 가드 본문이 실제로 모든 필드를 확인하는지는 컴파일러가 검증하지 않는다. `isDto` 에서 `name` 검사를 지워도 오류가 없다. 필드가 많으면 스키마 라이브러리로 타입과 검사를 한 곳에서 만드는 편이 낫고, 필드가 서너 개인 내부 메시지는 이 정도 가드로 충분하다.

`parseJson<T>(text): T` 처럼 타입 인자만 받는 함수는 피한다. `T` 가 인자 어디에도 나타나지 않아 호출자가 적은 대로 믿는 단언과 같다.

## 2. stringify 가 버리는 값

`JSON.stringify` 는 표현할 수 없는 값을 오류 없이 버리거나 바꾼다. Node 22 실행 결과다.

```javascript
JSON.stringify({
  a: undefined, f() {}, s: Symbol(), n: NaN, i: Infinity, z: -0,
  d: new Date(0), m: new Map([[1, 2]]), r: /a/, e: new Error("x"),
  x: [undefined, () => 1, NaN]
});
// {"n":null,"i":null,"z":0,"d":"1970-01-01T00:00:00.000Z","m":{},"r":{},"e":{},"x":[null,null,null]}
```

| 값 | 객체 프로퍼티 | 배열 원소 | 최상위 |
|---|---|---|---|
| `undefined`, 함수, `Symbol` | 키가 사라짐 | `null` | `undefined` 반환 |
| `NaN`, `Infinity` | `null` | `null` | `"null"` |
| `Date` | ISO 문자열 (`toJSON`) | 동일 | 동일 |
| `Map`, `Set`, `Error`, `RegExp` | `{}` | `{}` | `"{}"` |
| `bigint` | TypeError | TypeError | TypeError |
| 순환 참조 | TypeError | TypeError | TypeError |

클래스 인스턴스는 열거 가능한 자기 프로퍼티만 나간다. `#x` 필드, 프로토타입에 있는 getter, 상속 프로퍼티는 모두 빠진다. `class P { #x = 1; y = 2; get z() { return 3 } }` 는 `{"y":2}` 가 된다. 로그에 `JSON.stringify(error)` 를 넣으면 `{}` 만 남는 이유도 `message` 와 `stack` 이 열거 불가능한 프로퍼티라서다.

선언 타입은 이 중 하나를 숨긴다. `JSON.stringify(undefined)` 의 타입은 `string` 이지만 실행하면 `undefined` 다. 인자가 `unknown` 이나 `T | undefined` 여도 `string` 으로 나온다.

```typescript
declare const au: { a: 1 } | undefined;
export const s5 = JSON.stringify(au);   // 선언: string, 실제: string | undefined
```

저장소에 그대로 넣으면 문자열 `"undefined"` 가 저장되고, 다시 읽어 `JSON.parse("undefined")` 를 부르면 SyntaxError 가 난다. 인자에 `undefined` 가 섞일 수 있으면 `JSON.stringify(au ?? null)` 로 막는다.

## 3. JsonValue 재귀 타입

JSON 으로 표현 가능한 값은 재귀 타입으로 적을 수 있다.

```typescript
type Json = string | number | boolean | null | Json[] | { [k: string]: Json };

const j6: Json = [1, "a", { b: [null] }];   // 통과
const j4: Json = { d: new Date() };         // TS2322
const j5: Json = { u: undefined };          // TS2322
const j7: Json = { f() {} };                // TS2322
const j8: Json = { b: 1n };                 // TS2322
const j9: Json = new Map();                 // TS2322
```

2절에서 조용히 사라지던 값이 모두 컴파일 오류가 된다. 함수 매개변수를 `any` 나 `object` 대신 `Json` 으로 받으면 `Map` 을 응답에 넣는 실수를 호출부에서 막는다. `object` 는 `Date` 도 배열도 받아들이므로 방어가 되지 않는다.

읽는 쪽에서는 내로잉이 필요하다. `typeof j === "object" && j !== null && !Array.isArray(j)` 를 통과하면 `{ [k: string]: Json }`, `Array.isArray(j)` 이면 `Json[]`, 나머지는 `string | number | boolean | null` 로 갈라진다. 구조를 모르는 JSON 을 순회하는 코드는 이 세 갈래로 끝난다.

옵셔널 필드와 `as const` 데이터까지 받으려면 조금 넓힌다.

```typescript
type JsonIn =
  | string | number | boolean | null
  | readonly JsonIn[]
  | { readonly [k: string]: JsonIn | undefined };

const k2: JsonIn = [1, 2] as const;      // 통과
const k3: JsonIn = { u: undefined };     // 통과: 직렬화하면 키가 사라짐
```

입력용 타입은 `readonly` 와 `undefined` 를 허용하고, 출력용 `Json` 은 엄격하게 두는 식으로 나누면 양쪽 모두 자연스럽다.

## 4. interface 는 JsonValue 에 대입되지 않는다

모양이 같아도 `type` 별칭은 통과하고 `interface` 는 실패한다.

```typescript
interface IU { id: number; name: string }
type TU = { id: number; name: string };
declare const iu: IU; declare const tu: TU;

const j1: Json = tu;            // 통과
const j2: Json = iu;
// error TS2322: Type 'IU' is not assignable to type 'Json'.
//   Index signature for type 'string' is missing in type 'IU'.
const j10: Json = { ...iu };    // 통과
```

객체 리터럴 타입의 별칭에는 암시적 인덱스 시그니처가 적용된다. 알려진 프로퍼티가 모두 `Json` 이면 `{ [k: string]: Json }` 에 대입할 수 있다. `interface` 는 선언 병합으로 나중에 프로퍼티가 추가될 수 있어 "모든 프로퍼티가 `Json` 이다"를 확정하지 못한다. 클래스 인스턴스도 같은 이유로 거부된다.

`T extends Json` 제약도 똑같이 막힌다. 라이브러리를 만드는 쪽에서 `interface` 를 받아야 한다면 프로퍼티별로 검사하는 자기 참조 타입으로 바꾼다.

```typescript
type Prim = string | number | boolean | null;
type Jsonable<T> = {
  [K in keyof T]:
    T[K] extends Prim | undefined ? T[K]
    : T[K] extends (...a: any) => any ? never
    : T[K] extends object ? Jsonable<T[K]>
    : never
};
function send<T>(body: T & Jsonable<T>) { /* ... */ }

send(iu);               // 통과
send({ f() {} });       // TS2322: Type '() => void' is not assignable to type 'never'.
send({ b: 1n });        // TS2322: Type 'bigint' is not assignable to type 'never'.
```

인덱스 시그니처를 요구하지 않고 실제 있는 키만 순회하므로 `interface` 도 받는다. 오류 메시지가 `never` 로 나와 친절하지 않은 것이 단점이다. 애플리케이션 코드라면 DTO 를 `type` 으로 선언하는 쪽이 간단하다.

## 5. Jsonify: 직렬화 후의 타입 계산

서버가 `Emp` 를 직렬화해 보내면 클라이언트가 받는 것은 `Emp` 가 아니다. `Date` 는 문자열이 되고 메서드는 사라진다. 이 변환을 타입으로 적으면 다음과 같다.

```typescript
export type Jsonify<T> =
  T extends { toJSON(): infer R } ? Jsonify<R>
  : T extends string | number | boolean | null ? T
  : T extends bigint ? never
  : T extends undefined | symbol | ((...a: never[]) => unknown) ? undefined
  : T extends readonly unknown[]
    ? { [K in keyof T]: undefined extends Jsonify<T[K]>
          ? Exclude<Jsonify<T[K]>, undefined> | null : Jsonify<T[K]> }
  : T extends object
    ? { [K in keyof T as K extends string | number
          ? (Jsonify<T[K]> extends undefined ? never : K) : never]: Jsonify<T[K]> }
  : unknown;

interface Emp {
  id: number; hiredAt: Date; memo?: string;
  tags: (string | undefined)[];
  calc(): number;
  dept: { openedAt: Date | null };
}
```

`Jsonify<Emp>` 는 검사기가 다음 모양으로 표시했다.

```typescript
{ id: number; hiredAt: string; memo?: string | undefined;
  tags: (string | null)[]; dept: { openedAt: string | null } }
```

첫 분기의 `toJSON` 검사가 `Date` 를 처리한다. `Date` 전용 분기를 두지 않아도 `toJSON(): string` 선언을 따라가 `string` 이 된다. 배열은 동형 매핑으로 원소만 바꾸고, `undefined` 원소를 2절의 표대로 `null` 로 바꾼다. 객체는 `as` 절에서 결과가 `undefined` 뿐인 키를 제거해 `calc` 가 사라진다. 그래서 `w.calc` 접근은 TS2339 다.

분기 순서가 결과를 좌우한다. `T extends object` 를 앞에 두면 함수와 배열이 모두 여기에 걸린다.

이 타입은 근사치다. `Jsonify<Map<string, number>>` 는 `{ readonly size: number }` 로 계산되지만 실제 출력은 `{}` 다. `size` 가 프로토타입 getter 라는 사실이 타입에 기록되어 있지 않기 때문이다. 클래스의 getter 도 같은 오차가 난다. `new Date(NaN)` 은 `null` 로 직렬화되지만 타입은 `string` 이다. 직접 만든 타입으로 시작하되 이 경계가 문제가 되면 DTO 를 평범한 객체 타입으로 분리해 입력 자체를 제한하는 편이 확실하다.

## 6. reviver 와 replacer

두 콜백의 시그니처는 모두 `any` 투성이다. 반환 타입을 좁혀 주지 않으므로 `JSON.parse(text, reviver)` 의 결과도 `any` 다. 동작에서 자주 틀리는 부분은 호출 순서다.

```javascript
JSON.stringify({ d: new Date(0) }, (k, v) => k === "d" ? typeof v : v);
// {"d":"string"}      replacer 가 받는 v 는 toJSON 이 이미 적용된 값
JSON.stringify({ d: new Date(0) }, function (k, v) { return this[k] instanceof Date ? "DATE" : v; });
// {"d":"DATE"}        원본은 this[k] 로 읽는다
```

`Date` 를 다른 형식으로 내보내려고 `v instanceof Date` 를 쓰면 영원히 거짓이다. 화살표 함수가 아닌 일반 함수로 선언하고 `this[k]` 를 봐야 한다.

replacer 에 배열을 주면 허용 키 목록이 되는데, 모든 깊이에 적용된다. `JSON.stringify({ b: 1, a: { b: 2, c: 3 }, c: 4 }, ["a", "b"])` 는 `{"a":{"b":2},"b":1}` 이다. 순서도 배열을 따른다. 배열 원소는 `(string | number)[]` 타입이라 객체의 키인지 검사하지 않으므로 오타를 내면 필드가 조용히 빠진다.

## 7. 큰 정수와 원문 접근

JSON 문법에는 숫자 크기 제한이 없지만 `JSON.parse` 는 모든 숫자를 배정밀도로 읽는다. `JSON.parse("9007199254740993")` 은 `9007199254740992` 다. Java 의 `long` 식별자를 숫자로 내려보내면 끝자리가 바뀐다. 타입은 `number` 로 맞아떨어져 아무 경고가 없다.

Node 22 는 원문 접근을 지원하고, 7.1.2 의 `lib.esnext` 에도 선언이 있다.

```javascript
JSON.parse('{"id":9007199254740993}', (k, v, ctx) => k === "id" ? BigInt(ctx.source) : v).id;
// 9007199254740993n
JSON.stringify({ id: JSON.rawJSON("9007199254740993") });
// {"id":9007199254740993}
```

reviver 의 세 번째 인자 `ctx.source` 가 파싱 전 문자열이다. 지원하지 않는 런타임까지 고려하면 서버에서 식별자를 문자열로 내보내는 것이 가장 안전하고, DTO 타입도 `id: string` 으로 적는다.

입력 데이터의 키도 신뢰할 수 없다. `JSON.parse('{"__proto__":{"x":1}}')` 는 `__proto__` 라는 이름의 평범한 자기 프로퍼티를 만든다. 이 상태로는 무해하지만 `Object.assign({}, parsed)` 를 거치면 setter 가 작동해 프로토타입이 바뀌고 `.x` 가 `1` 이 된다. 스프레드 `{ ...parsed }` 에서는 바뀌지 않았다. 사용자 입력을 병합하는 코드에서는 `Object.assign` 과 재귀 병합 함수를 조심한다.

## 8. resolveJsonModule 과 리터럴 확장

`.json` 파일을 가져오면 내용에서 타입이 추론된다.

```typescript
// d.json: {"id":1,"role":"admin","tags":["a",1],"n":null,"list":[{"a":1},{"b":2}],"t":[]}
import data from "./d.json" with { type: "json" };
// { id: number; role: string; tags: (string | number)[]; n: null;
//   list: ({ a: number; b?: undefined } | { a?: undefined; b: number })[]; t: never[] }

const bad: { role: "admin" | "user" } = data;
// error TS2322: Type 'string' is not assignable to type '"admin" | "user"'.
```

문자열은 리터럴이 아니라 `string` 으로 넓혀진다. JSON 파일에는 `as const` 를 붙일 자리가 없다. 빈 배열은 `never[]`, `null` 은 `null` 타입 그대로라 나중에 값이 채워질 필드는 직접 타입을 지정해야 한다. 설정 파일의 문자열을 유니온으로 쓰려면 1절의 가드로 검증하거나, 정적 데이터라면 `.ts` 파일로 옮겨 `as const satisfies Config` 를 쓴다. 후자는 검사와 리터럴 유지가 동시에 되고 런타임 비용이 없다.

## 9. 진단 요약

| 증상 | 원인 | 해결 |
|---|---|---|
| `getTime is not a function` | `JSON.parse` 의 `any` 를 `Date` 필드 타입에 대입 | `unknown` 경계, DTO 의 날짜는 `string` |
| 응답 필드가 사라짐 | `undefined`·함수·getter 는 직렬화 제외 | 값을 `null` 로 변환, 평범한 객체로 매핑 |
| 응답이 `{}` | `Map`·`Set`·`Error` | `Object.fromEntries`, `{ message: e.message }` |
| TS2322 Index signature is missing | `interface` 를 `Json` 에 대입 | `type` 별칭, 스프레드, `Jsonable<T>` |
| `JSON.parse("undefined")` SyntaxError | `stringify(undefined)` 결과를 저장 | `?? null` |
| 식별자 끝자리가 다름 | 2의 53제곱 초과 정수 | 문자열로 전송, `ctx.source` |
| replacer 의 `instanceof Date` 가 거짓 | `toJSON` 이 먼저 적용됨 | 일반 함수에서 `this[k]` 검사 |
| JSON import 가 유니온에 안 맞음 | 리터럴이 `string` 으로 확장 | 가드 또는 `.ts` + `as const satisfies` |

## 참고

- TypeScript lib.es5.d.ts (JSON 인터페이스 선언): https://github.com/microsoft/TypeScript/blob/main/src/lib/es5.d.ts
- TypeScript 3.7 Release Notes (재귀 타입 별칭): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html
- TSConfig Reference, resolveJsonModule: https://www.typescriptlang.org/tsconfig/#resolveJsonModule
- ECMAScript Language Specification, The JSON Object: https://tc39.es/ecma262/#sec-json-object
- TC39 proposal-json-parse-with-source: https://github.com/tc39/proposal-json-parse-with-source
- MDN, JSON.stringify(): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify
- RFC 8259, The JavaScript Object Notation (JSON) Data Interchange Format: https://www.rfc-editor.org/rfc/rfc8259
