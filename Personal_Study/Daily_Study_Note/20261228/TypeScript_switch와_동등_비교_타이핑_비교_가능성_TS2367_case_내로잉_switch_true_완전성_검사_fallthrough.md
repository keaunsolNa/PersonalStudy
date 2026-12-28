Notion 원본: https://www.notion.so/4445a06fd6d38165a7f6c4a01ffb1b24

# TypeScript switch 와 동등 비교 타이핑: 비교 가능성 규칙과 TS2367, case 절 내로잉, switch(true), 완전성 검사, fallthrough 와 case 스코프

> 2026-12-28 신규 주제 · 확장 대상: TypeScript(판별 유니온·내로잉), Javascript(제어문·비교 연산자)

## 학습 목표

- `===` 양쪽 타입이 비교 가능한지 판정하고 TS2367, TS2839, TS2845 를 구분한다.
- 함수 호출 뒤에도 남는 내로잉 때문에 생기는 TS2367 오탐을 재현하고 해결한다.
- `switch` 의 case 절과 `default` 에서 남는 타입을 계산한다.
- 완전성 검사가 `switch (true)` 에서 작동하지 않는 이유를 실행 결과로 확인한다.

## 1. 비교 가능성은 할당 가능성보다 느슨하다

TypeScript 는 `===` 의 양쪽 타입이 겹칠 수 없으면 오류를 낸다. 기준은 할당 가능성이 아니라 비교 가능성이다. 한쪽을 다른 쪽에 대입할 수 없어도 두 타입이 같은 값을 가질 여지가 있으면 허용한다. 아래 결과는 TypeScript 7.1.2 `--strict` 에서 확인했다.

```typescript
type S = "a" | "b" | "c";
declare const s: S; declare const str: string; declare const n: number;

if (s === "d") {}               // TS2367: ... types 'S' and '"d"' have no overlap.
if (str === n) {}               // TS2367
if (s === "a" && s === "b") {}  // TS2367: types '"a"' and '"b"' have no overlap.
```

세 번째 줄은 `&&` 왼쪽의 내로잉이 오른쪽에 반영된 결과다. `||` 를 써야 할 자리에 `&&` 를 쓴 실수를 잡아 준다.

유니온끼리는 한 멤버라도 겹치면 통과하고, 참 분기에서 교집합으로 좁혀진다.

```typescript
declare const w1: "a" | "b"; declare const w2: "b" | "c";
if (w1 === w2) { const t: "b" = w1; }          // 통과

declare const x: string | number; declare const y: string | boolean;
if (x === y) { const t: string = x; }          // 통과
```

두 변수를 비교하는 것만으로 양쪽이 모두 좁혀지므로, 이미 검증된 값과 비교할 때는 별도 타입 가드가 필요 없다.

## 2. 허용되는 비교와 거부되는 비교

`null` 과 `undefined` 비교는 예외다. 타입에 없어도 언제나 허용한다. 외부 데이터가 선언과 다를 수 있으므로 방어 코드를 막지 않으려는 설계다.

| 비교 | 결과 |
|---|---|
| `string` 과 `null` | 허용 |
| `string \| null` 과 `0` | TS2367 |
| 객체 `{ a: number }` 와 `{ b: string }` | TS2367 |
| `{ a?: number }` 와 `{ b?: string }` | 허용 (둘 다 빈 객체일 수 있음) |
| 서로 다른 숫자 enum `E1` 과 `E2` | TS2367 |
| 숫자 enum 과 멤버 값 `1` | 허용 |
| 숫자 enum 과 멤버에 없는 `5` | TS2367 |
| 문자열 enum 과 멤버 값 `"L"` | 허용, `Lv.Low` 로 좁혀짐 |
| 문자열 enum 과 멤버에 없는 `"X"` | TS2367 |
| 브랜드 타입 `UserId` 와 `OrderId` | TS2367 |
| 브랜드 타입과 문자열 리터럴 | 허용 |
| 타입 매개변수 `T` 와 `U` | TS2367 |
| 타입 매개변수 `T` 와 `1` | 허용 |

브랜드 타입 행이 실무에서 유용하다. `string & { __b: "u" }` 와 `string & { __b: "o" }` 는 브랜드 프로퍼티가 충돌해 겹치지 않는다. 사용자 ID 와 주문 ID 를 비교하는 실수가 컴파일 단계에서 드러난다.

문자열 enum 은 대입 규칙과 비교 규칙이 다르다. `const v: Lv = "L"` 은 거부되지만 `lv === "L"` 은 통과한다. enum 멤버의 값을 바꾸면 이런 비교는 TS2367 로 바뀌므로 리터럴과 비교하는 코드도 완전히 무방비는 아니다.

`==` 에도 같은 검사가 적용된다. `"1" == 1` 은 JavaScript 에서 참이지만 `string == number` 는 TS2367 이다. 대소 비교 `n > str` 은 다른 오류인 TS2365 로 거부된다.

## 3. 항상 거짓인 비교는 다른 번호로 나온다

타입이 겹쳐도 값의 의미상 결과가 정해진 비교는 별도로 잡는다.

```typescript
declare const u: unknown;
if ({} === {}) {}                 // TS2839: ... JavaScript compares objects by reference, not value.
if (["a"] === ["a"]) {}           // TS2839
if (n === NaN) {}                 // TS2845: This condition will always return 'false'.
if (typeof u === "undefned") {}   // TS2367: types '"bigint" | "boolean" | ...' and '"undefned"'
```

TS2839 는 비교 대상에 객체·배열 리터럴이 직접 쓰였을 때만 나온다. `Date` 변수 두 개를 `===` 로 비교하는 코드는 참조 비교라 거의 항상 거짓이지만 오류가 없다. 같은 객체를 가리키는지 확인하려는 의도일 수 있기 때문이다. 날짜 값 비교는 `getTime()` 으로 해야 한다.

`typeof` 식의 타입은 `string` 이 아니라 여덟 개 문자열의 유니온이다. 그래서 오타가 잡힌다. 결과를 `const t: string = typeof u` 로 넓혀 받으면 이 보호가 사라진다.

## 4. 함수 호출 뒤의 TS2367 은 오탐일 수 있다

내로잉은 함수 호출로 무효화되지 않는다. 호출된 함수가 변수를 바꿔도 컴파일러는 이전 타입을 유지한다.

```typescript
let phase: "idle" | "run" = "idle";
function start() { phase = "run"; }
start();
if (phase === "run") {}
// TS2367: types '"idle"' and '"run"' have no overlap.

declare const o: { st: "idle" | "run"; go(): void };
if (o.st === "idle") {
  o.go();
  if (o.st === "run") {}   // TS2367
}
```

런타임에는 참이 될 수 있는 비교다. 컴파일러가 모든 호출마다 내로잉을 버리면 일상적인 코드가 거의 다 깨지므로, 정확성보다 편의를 택한 결과다. 상태 머신, 테스트 코드, 재시도 루프에서 자주 만난다.

해결책은 값을 다시 읽는 함수를 두는 것이다. `const getPhase = (): "idle" | "run" => phase` 를 만들어 `getPhase() === "run"` 으로 비교하면 반환 타입이 전체 유니온이라 통과한다. 객체라면 프로퍼티 대신 메서드 `o.status()` 를 노출하면 같은 효과를 얻는다. `as` 단언으로 넓히는 방법도 있지만 나중에 유니온이 바뀌었을 때 틀린 단언이 남는다.

## 5. case 절은 === 로 좁힌다

`switch (v)` 의 각 case 는 `v === 식` 과 같은 규칙으로 좁힌다. 비교할 수 없는 case 는 TS2367 대신 TS2678 로 나온다.

```typescript
switch (s) { case "a": break; case "z": break; }
// TS2678: Type '"z"' is not comparable to type 'S'.

function a1(v: string | number) {
  switch (v) {
    case "a": break;   // v: "a"
    case 1: break;     // v: 1
    default: break;    // v: string | number
  }
}
```

`default` 에서 `string` 이 남는 것은 `"a"` 를 뺀 문자열이라는 타입을 표현할 수 없기 때문이다. 리터럴 유니온이면 정확히 줄어든다. `"a" | "b" | "c"` 에서 `case "a": case "b":` 묶음은 `"a" | "b"`, `default` 는 `"c"` 가 된다. `unknown` 도 `case "a"` 안에서 `"a"` 로 좁혀지지만 `default` 에서는 `unknown` 그대로다.

`switch (typeof v)` 도 지원한다. `string | number | bigint | (() => void) | null | { a: 1 }` 를 넣으면 `case "string": case "number":` 는 `string | number`, `case "object":` 는 `{ a: 1 } | null`, `default` 는 `bigint | (() => void)` 다. `null` 이 `"object"` 절로 들어온다는 JavaScript 의 특성이 타입에도 그대로 반영된다.

`switch (c.constructor) { case Date: }` 는 좁혀지지 않는다. 같은 조건을 `if (c.constructor === Date)` 로 쓰면 `Date` 로 좁혀진다. 두 구문이 완전히 같지는 않다는 뜻이고, 클래스 분기에는 `instanceof` 가 더 분명하다.

런타임 비교는 엄격한 동등이라 `switch (NaN) { case NaN: }` 은 매칭되지 않고, `-0` 은 `case 0` 에 매칭된다. case 식은 위에서부터 매칭될 때까지만 평가된다.

## 6. 완전성은 반환 타입이 검사한다

모든 case 가 `return` 하고 유니온이 다 처리됐으면 컴파일러는 함수 끝에 도달할 수 없다고 판단한다. 하나라도 빠지면 반환 타입 유무에 따라 결과가 달라진다.

```typescript
type Ev = { t: "a"; x: number } | { t: "b"; y: string } | { t: "c" };

function h1(e: Ev): number { switch (e.t) { case "a": return 1; case "b": return 2; } }
// TS2366: Function lacks ending return statement and return type does not include 'undefined'.

function h2(e: Ev) { switch (e.t) { case "a": return 1; case "b": return 2; } }
// 오류 없음. 반환 타입 1 | 2 | undefined
// --noImplicitReturns 를 켜면 TS7030

function h9(e: Ev) {
  let r: number;
  switch (e.t) { case "a": r = 1; break; case "b": r = 2; break; }
  return r;   // TS2454: Variable 'r' is used before being assigned.
}
```

반환 타입을 적는 것만으로 완전성 검사가 켜진다. 값을 반환하지 않고 부수 효과만 일으키는 `switch` 는 이 방법이 통하지 않는다. 이때는 `default` 에서 `never` 를 확인한다.

```typescript
switch (e.t) {
  case "a": break;
  case "b": break;
  default: e satisfies never;
  // TS1360: Type '{ t: "c"; }' does not satisfy the expected type 'never'.
}
```

`satisfies never` 는 변수를 만들지 않고 빠진 멤버를 메시지에 보여 준다. 실행 코드에는 `e;` 만 남으므로 런타임 방어는 없다. 서버가 먼저 배포되어 새 값이 들어올 수 있는 경계라면 `throw` 하는 `assertNever(e)` 를 써야 한다. 두 방식 모두 `default` 를 요구하는데, 관성적으로 `default: return null` 을 적으면 완전성 검사가 통째로 꺼진다. 새 멤버가 추가돼도 조용히 `null` 이 반환된다.

typescript-eslint 의 `switch-exhaustiveness-check` 는 `default` 없이도 빠진 case 를 보고하므로 부수 효과용 `switch` 가 많은 코드에 맞는다.

## 7. switch (true) 는 좁히지만 완전성은 모른다

TypeScript 5.3 부터 `switch (true)` 의 case 조건이 타입 가드로 작동한다.

```typescript
function f2(v: string | number | Date | null) {
  switch (true) {
    case typeof v === "string": return { s: v };  // string
    case v instanceof Date: return { d: v };      // Date
    case v === null: return { n: v };             // null
    default: return { rest: v };                  // number
  }
}
```

앞 case 에서 걸러진 타입이 뒤로 누적되어 `default` 에 `number` 만 남는다. 조건에 `&&` 를 섞은 `case typeof v === "string" && v.length > 3` 은 참 쪽만 좁히고, 거짓 쪽에서는 짧은 문자열이 남으므로 `default` 가 `string | number` 다.

완전성은 인식하지 못한다. 판별 유니온의 세 멤버를 모두 적어도 함수 끝에 도달 가능하다고 본다.

```typescript
function h13(e: Ev): number {
  switch (true) {
    case e.t === "a": return 1;
    case e.t === "b": return 2;
    case e.t === "c": return 3;
  }
}
// TS2366: Function lacks ending return statement ...
```

같은 내용을 `switch (e.t)` 로 쓰면 통과한다. 판별자가 있으면 일반 `switch` 를 쓰고, `switch (true)` 는 `typeof`, `instanceof`, 범위 조건이 섞일 때만 쓰는 기준이 적당하다.

런타임 함정도 있다. case 값은 `true` 와 엄격하게 비교되므로 truthy 로는 부족하다. `switch (true) { case v: }` 에 `1` 이나 `"x"` 를 넣으면 `default` 로 간다. `case str.length` 같은 조건은 절대 매칭되지 않으니 `case str.length > 0` 으로 써야 한다.

## 8. fallthrough 와 case 스코프

`break` 를 빠뜨리면 다음 case 본문이 이어서 실행된다. `noFallthroughCasesInSwitch` 를 켜면 본문이 있는 case 에서 TS7029 가 난다. `case "a": case "b":` 처럼 본문 없이 묶는 것은 허용된다. `default` 가 맨 앞에 있어도 다른 case 를 모두 확인한 뒤 선택되고, `break` 가 없으면 바로 아래 case 로 흘러간다.

fallthrough 가 있으면 내로잉도 합쳐진다. `case "a":` 에서 흘러내린 `default` 안의 변수는 두 경로의 유니온이 되어 완전성 검사용 `never` 가 성립하지 않는다.

`switch` 전체는 하나의 블록이다. 그래서 case 마다 같은 이름의 `const` 를 선언하면 TS2451 이 나고, 다른 case 에서 선언한 변수를 읽으면 초기화되지 않은 상태로 접근한다.

```typescript
switch (k) {
  case 1: const y = 1; break;
  case 2: console.log(y);   // TS2454, 실행하면 ReferenceError
}
```

각 case 본문을 중괄호로 감싸면 둘 다 해결된다. ESLint 의 `no-case-declarations` 가 이를 강제한다.

값을 고르기만 하는 `switch` 라면 `Record` 객체가 더 짧다. `const label: Record<Ev["t"], string> = { a: "...", b: "...", c: "..." }` 는 키가 빠지면 TS2741 로 알려 주고 fallthrough 와 스코프 문제가 없다. 분기마다 다른 프로퍼티를 읽어야 할 때만 `switch` 의 내로잉이 필요하다.

## 9. 진단 요약

| 증상 | 원인 | 해결 |
|---|---|---|
| TS2367, 런타임에는 참일 수 있음 | 함수 호출 뒤 내로잉이 남음 | 값을 다시 읽는 함수 사용 |
| TS2367, `&&` 로 연결된 비교 | 앞 조건이 이미 좁힘 | `\|\|` 의도였는지 확인 |
| TS2845 | `NaN` 과 비교 | `Number.isNaN` |
| TS2839 | 객체·배열 리터럴과 비교 | 내용 비교 함수 |
| TS2678 | case 값 오타 또는 삭제된 멤버 | 유니온 정의와 대조 |
| 새 멤버 추가 후 오류가 없음 | `default` 가 삼킴 | `satisfies never` |
| TS2366, 모든 case 를 처리함 | `switch (true)` 는 완전성 미지원 | `switch (e.t)` 로 변경 |
| TS2451, TS2454 | case 들이 스코프 공유 | case 본문을 중괄호로 감싸기 |

## 참고

- TypeScript Handbook, Narrowing: https://www.typescriptlang.org/docs/handbook/2/narrowing.html
- TypeScript 5.3 Release Notes (switch (true) Narrowing): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-3.html
- TypeScript 4.8 Release Notes (Errors When Comparing Object and Array Literals): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-8.html
- TypeScript 이슈 #9998, Trade-offs in Control Flow Analysis: https://github.com/microsoft/TypeScript/issues/9998
- TSConfig Reference, noFallthroughCasesInSwitch: https://www.typescriptlang.org/tsconfig/noFallthroughCasesInSwitch.html
- typescript-eslint, switch-exhaustiveness-check: https://typescript-eslint.io/rules/switch-exhaustiveness-check/
- ECMAScript Language Specification, The switch Statement: https://tc39.es/ecma262/#sec-switch-statement
