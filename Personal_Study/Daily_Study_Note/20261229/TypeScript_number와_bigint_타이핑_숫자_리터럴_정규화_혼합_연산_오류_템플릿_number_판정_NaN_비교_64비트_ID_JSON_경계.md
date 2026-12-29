Notion 원본: https://www.notion.so/4455a06fd6d381b58b8ce2df810578d6

# TypeScript number 와 bigint 타이핑: 숫자 리터럴 정규화와 정밀도 손실, 혼합 연산 오류, `${number}` 판정, NaN 비교, 64비트 ID 와 JSON 경계

> 2026-12-29 신규 주제 · 확장 대상: Javascript(숫자 타입·형 변환)

## 학습 목표

- 숫자 리터럴 타입이 배정밀도 값으로 정규화되는 과정을 선언 파일로 확인한다.
- `number` 와 `bigint` 혼합에서 컴파일 오류와 런타임 예외가 갈리는 연산자를 분류한다.
- `${number}` 템플릿 타입이 받아들이는 문자열을 검증하고 입력 검사에 쓰지 않을 이유를 찾는다.
- 64비트 ID 와 금액이 JSON 경계를 넘을 때 값을 보존하는 변환을 작성한다.

## 1. number 타입 하나가 덮는 범위

Java 에서는 `int`, `long`, `double`, `BigDecimal` 을 구분하지만 TypeScript 의 `number` 는 IEEE 754 배정밀도 하나다. 정수 여부, 범위, `NaN` 여부는 타입에 나타나지 않는다. 백엔드의 `Long` 필드를 프런트에서 `number` 로 적는 순간 정보가 줄어들고, 그 손실은 컴파일러가 알려 주지 않는다.

정수로 안전한 범위는 `Number.MAX_SAFE_INTEGER`, 즉 9007199254740991 까지다. 이 값을 넘으면 이웃한 정수가 같은 값으로 뭉친다.

```ts
2 ** 53;                              // 9007199254740992
2 ** 53 + 1;                          // 9007199254740992 (1 이 사라진다)
JSON.parse('{"id":9007199254740993}').id; // 9007199254740992
```

`bigint` 는 크기 제한이 없는 정수 타입이고 `number` 와 별개다. 두 타입은 어느 방향으로도 대입되지 않는다. 이 문서의 컴파일 결과는 TypeScript 7.1.2, 실행 결과는 Node 22.24.0 에서 얻었다.

## 2. 리터럴 타입은 값으로 정규화된다

숫자 리터럴 타입은 소스 표기가 아니라 배정밀도 값으로 구분된다. `255` 와 `0xff`, `1` 과 `1.0` 은 같은 타입이다. 안전 범위를 넘는 리터럴에서는 서로 다른 표기가 같은 타입이 된다.

```ts
const a: 255 = 0xff;                         // 통과
const b: 9007199254740993 = 9007199254740992; // 통과. 두 표기가 같은 값이다
export const c = 9007199254740993;           // d.ts: 9007199254740992
type T = `${9007199254740993}`;              // "9007199254740992"
type U = `${1e21}`;                          // "1e+21"
```

선언 파일에 다른 숫자가 찍히는 것을 보고 컴파일러 버그로 의심하기 쉽지만, 런타임 값이 그렇기 때문에 옳은 결과다. 상수 ID 를 코드에 적어야 하고 범위를 넘는다면 `9007199254740993n` 이나 문자열을 써야 한다.

산술 결과는 리터럴 타입으로 계산되지 않는다. `80 | 443` 을 받는 자리에 `40 + 40` 을 넣으면 TS2322 가 난다. 타입 시스템은 덧셈을 하지 않으므로 결과는 `number` 다. enum 도 다르지 않다.

```ts
enum E { A, B }
const x: E = 5;           // TS2322: Type '5' is not assignable to type 'E'
declare const v: number;
const y: E = v;           // 통과. 임의의 number 가 숫자 enum 에 들어간다
```

리터럴은 막히지만 `number` 변수는 통과한다. API 응답의 숫자 코드를 숫자 enum 으로 받으면 정의되지 않은 값도 아무 경고 없이 들어온다. 유니온 리터럴 타입은 이 경우를 TS2322 로 막는다.

## 3. 섞어 쓰면 어디서 멈추는가

연산자마다 컴파일러와 런타임의 판단이 다르다.

| 식 | 컴파일 | 런타임 |
|---|---|---|
| `1 + 1n` | TS2365 | TypeError: Cannot mix BigInt and other types |
| `1n < 2` | 통과 | `true` |
| `1n == 1` | TS2367 | `true` |
| `1n === 1` | TS2367 | `false` |
| `+1n` | TS2736 | TypeError |
| `5n >>> 1n` | TS2365 | TypeError |
| `Math.max(1n, 2n)` | TS2345 | TypeError |
| `JSON.stringify({ a: 1n })` | 통과 | TypeError: Do not know how to serialize a BigInt |

런타임에 예외가 나는 식 가운데 컴파일러가 놓치는 것은 마지막 줄이다. `JSON.stringify` 의 매개변수는 `any` 라서 `bigint` 가 어디에 들어 있든 통과하고, 로그를 남기거나 응답을 보내는 순간 예외가 난다. `bigint` 를 도입하면 가장 먼저 점검할 곳이 직렬화 지점이다.

나눗셈도 의미가 달라진다. `7n / 2n` 은 `3n`, `-7n / 2n` 은 `-3n` 으로 0 방향으로 자른다. `number` 코드를 `bigint` 로 기계적으로 바꾸면 비율 계산이 조용히 0 이 된다. Java 의 `long` 나눗셈과 같은 규칙이라고 기억하면 된다.

정렬 비교자 `(a, b) => a - b` 는 `bigint` 배열에서 쓸 수 없다. 반환값이 `number` 여야 하므로 `Cannot convert a BigInt value to a number` 가 난다. 비교자를 생략하면 문자열로 비교해 `[10n, 9n, 1n].sort()` 가 `[1n, 10n, 9n]` 이 된다.

```ts
const sorted = ids.toSorted((a, b) => (a < b ? -1 : a > b ? 1 : 0));
```

## 4. 제네릭으로 둘 다 받으려 할 때

`number` 와 `bigint` 를 모두 받는 합계 함수를 만들고 싶을 때가 있다. 직관적인 시그니처는 전부 실패한다.

```ts
function add<T extends number | bigint>(a: T, b: T) {
  return a + b; // TS2365: Operator '+' cannot be applied to types 'T' and 'T'
}

function addNumber<T extends number>(a: T, b: T): T {
  return a + b; // TS2322: Type 'number' is not assignable to type 'T'
}
```

첫 번째는 `T` 가 `number | bigint` 유니온 자체일 수 있어서 막힌다. 그러면 `a` 는 `number`, `b` 는 `bigint` 인 호출이 가능하다. 두 번째는 `T` 가 리터럴 `1` 일 때 `1 + 1` 이 `1` 이 아니므로 막는 것이 옳다.

오버로드로 우회할 때도 리터럴 추론을 조심한다. 반환 타입을 `T` 로 둔 `add(1n, 2n)` 의 추론 결과는 `1n | 2n` 이다. 실제 값은 `3n` 이라 타입이 거짓말을 한다. 타입별로 시그니처를 나누는 것이 정확하다.

```ts
function add(a: number, b: number): number;
function add(a: bigint, b: bigint): bigint;
function add(a: any, b: any) { return a + b; }
```

구현부의 `any` 는 바깥에 노출되지 않는다. 다만 이런 함수가 정말 필요한지 먼저 묻는다. 한 도메인의 수량은 `number` 나 `bigint` 중 하나로 정해져 있는 경우가 대부분이다.

유니온을 받은 함수 안에서는 `typeof x === "bigint"` 로 좁힌다. 좁힌 뒤에는 `x * 2n` 과 `x * 2` 가 각 분기에서 통과한다.

## 5. `${number}` 는 검증기가 아니다

템플릿 리터럴 타입 `${number}` 는 "숫자로 변환되는 문자열"에 가깝다. 통과하는 리터럴을 실제로 넣어 보면 예상과 다른 것이 섞인다.

| 문자열 | `${number}` 대입 |
|---|---|
| `"1e3"`, `"0x1f"`, `"01"` | 통과 |
| `" 1"` (앞 공백) | 통과 |
| `"NaN"`, `"Infinity"` | TS2322 |
| `""`, `"1_000"` | TS2322 |

URL 파라미터를 `${number}` 로 받으면 `"0x1f"` 와 `" 1"` 이 타입상 정상이다. 더 중요한 것은 이 타입이 리터럴에만 의미가 있다는 점이다. 런타임에 들어온 `string` 은 어차피 대입되지 않으므로 검증 함수가 따로 필요하다.

타입 수준에서 문자열을 숫자로 바꾸는 `infer N extends number` 는 왕복이 되는 표기에만 구체적인 결과를 준다.

```ts
type ToNumber<S extends string> = S extends `${infer N extends number}` ? N : never;
type A = ToNumber<"42">;   // 42
type B = ToNumber<"042">;  // number
type C = ToNumber<"1.0">;  // number
type D = ToNumber<"1e3">;  // number
```

`"042"` 를 숫자로 바꿨다가 다시 문자열로 만들면 `"42"` 라 원본과 다르다. 이런 경우 컴파일러는 리터럴을 포기하고 `number` 로 넓힌다. 튜플 인덱스나 라우트 상수처럼 표기를 통제할 수 있는 곳에서만 쓴다.

## 6. NaN 과 -0, 그리고 인덱스

`NaN === NaN` 은 항상 거짓이고 컴파일러도 이를 안다. `v === NaN` 은 TS2845 로 잡힌다. 그런데 `v == Number.NaN` 은 통과한다. 검사가 전역 식별자 `NaN` 만 보기 때문이다. `Number.isNaN(v)` 만 쓰도록 통일하는 것이 안전하다.

`isNaN` 과 `Number.isNaN` 은 시그니처도 다르다. 전역 `isNaN("5")` 는 매개변수가 `number` 라 TS2345 이고, `Number.isInteger("5")` 는 매개변수가 `unknown` 이라 통과하며 `false` 를 준다. 후자는 검증되지 않은 값을 바로 넣어도 되도록 설계된 것이다.

`-0` 리터럴 타입은 `0` 과 구분되지 않는다. `const z: -0 = 0` 이 통과한다. 런타임에서는 `Object.is(-0, 0)` 이 `false` 이고 `1 / -0` 은 `-Infinity` 지만, `JSON.stringify(-0)` 과 `String(-0)` 은 `"0"` 이라 전송 과정에서 부호가 사라진다.

배열 인덱스는 `number` 면 무엇이든 받는다. `arr[0.5]` 는 오류 없이 원소 타입으로 추론되고 실제로는 `undefined` 다. 이분 탐색에서 `(lo + hi) / 2` 를 `Math.floor` 없이 쓰는 실수가 여기에 해당한다. `bigint` 는 인덱스로 쓸 수 없어 TS2538 이 난다.

## 7. 문자열에서 숫자로 바꾸는 경계

변환 함수 세 가지는 실패를 다루는 방식이 다르다.

| 입력 | `Number` | `parseInt` | `BigInt` |
|---|---|---|---|
| `""` | `0` | `NaN` | `0n` |
| `"12px"` | `NaN` | `12` | SyntaxError |
| `"1e3"` | `1000` | `1` | SyntaxError |
| `"0x1f"` | `31` | `31` | `31n` |
| `"1.5"` | `1.5` | `1` | SyntaxError |

빈 문자열이 `0` 이 되는 것이 가장 흔한 사고다. 비어 있는 금액 입력란이 0원으로 저장된다. `parseInt(0.0000005)` 가 `5` 가 되는 사례도 유명한데, TypeScript 는 `parseInt` 의 인자를 `string` 으로 제한해 이 실수를 TS2345 로 막는다.

형식 검사를 앞에 두고 안전 범위를 확인하면 두 문제가 함께 사라진다. 통과한 값에는 브랜드를 붙여 검증되지 않은 `number` 와 구분한다.

```ts
type SafeInt = number & { readonly __brand: "SafeInt" };

function toSafeInt(input: string): SafeInt {
  if (!/^-?\d+$/.test(input)) {
    throw new TypeError(`정수가 아님: ${input}`);
  }
  const value = Number(input);
  if (!Number.isSafeInteger(value)) {
    throw new RangeError(`안전 범위 초과: ${input}`);
  }
  return value as SafeInt;
}

toSafeInt("12");               // 12
toSafeInt("");                 // TypeError
toSafeInt("9007199254740993"); // RangeError
```

## 8. 64비트 ID 와 금액

DB 의 `BIGINT`, Oracle `NUMBER(19)`, Java `Long` ID 는 `number` 로 받을 수 없는 값을 가질 수 있다. Snowflake 계열 ID 는 처음부터 안전 범위를 넘는다. 계산할 일이 없는 ID 는 문자열로 주고받는 것이 가장 단순하다. 서버가 Jackson 이면 해당 필드에 `ToStringSerializer` 를 지정하는 방법이 널리 쓰인다.

서버를 바꿀 수 없으면 파싱 단계에서 원문을 잡아야 한다. `JSON.parse` 가 끝난 뒤에는 이미 손실된 값이라 `BigInt(9007199254740993)` 로 감싸도 `9007199254740992n` 이다. 최신 엔진은 reviver 의 세 번째 인자로 원문을 준다. Node 22.24.0 에서 다음 코드가 `9007199254740993n` 을 돌려준다.

```js
JSON.parse(text, (key, value, context) =>
  key === "id" ? BigInt(context.source) : value);
```

TypeScript 7.1.2 의 `lib: es2023` 에는 이 세 번째 매개변수가 선언되어 있지 않아 그대로 쓰면 TS2345 가 난다. 보강 선언을 추가하거나 `.js` 파일에 격리한다. 지원하지 않는 런타임에서는 `context` 가 `undefined` 이므로 대상 브라우저를 확인한다.

내보낼 때는 replacer 로 문자열화한다. `BigInt.prototype.toJSON` 을 전역으로 덮어쓰는 방법도 있지만 다른 라이브러리의 직렬화 결과까지 바꾼다.

```ts
JSON.stringify({ id: 1n }, (_key, value: unknown) =>
  typeof value === "bigint" ? value.toString() : value); // {"id":"1"}
```

금액은 최소 단위 정수로 다룬다. `1.1 * 100` 은 `110.00000000000001` 이라 곱셈으로 변환하면 오차가 들어간다. 문자열에서 자릿수를 잘라 조립하면 오차가 없다.

```ts
function toCents(amount: string): bigint {
  const m = /^(-?)(\d+)(?:\.(\d{1,2}))?$/.exec(amount);
  if (m === null) { throw new TypeError(`금액 형식 오류: ${amount}`); }
  const [, sign, whole = "0", frac = ""] = m;
  const cents = BigInt(whole) * 100n + BigInt(frac.padEnd(2, "0"));
  return sign === "-" ? -cents : cents;
}

toCents("-0.5");                // -50n
toCents("1234567890123456.78"); // 123456789012345678n
```

부호를 따로 떼는 이유는 `"-0.5"` 때문이다. 정수부를 `BigInt("-0")` 으로 바꾸면 부호가 없어져 `50n` 이 된다.

## 9. 선택 기준과 컴파일러 설정

`bigint` 리터럴은 `target: ES2020` 이상에서만 쓸 수 있고 그 아래에서는 TS2737 이 난다. 소수 연산이 없고 `Math` 함수도 받지 않으며 직렬화 처리가 추가로 필요하므로, 기본값은 여전히 `number` 다.

| 값의 성격 | 타입 | 이유 |
|---|---|---|
| 개수, 페이지, 픽셀 | `number` | 안전 범위를 넘지 않는다 |
| 계산하지 않는 64비트 ID | `string` | 직렬화 문제가 없다 |
| 큰 정수의 계산, 최소 단위 금액 | `bigint` | 정확성과 범위 |
| 소수 자릿수가 있는 이율·환율 | 십진 라이브러리 | `bigint` 는 소수가 없다 |
| 정해진 코드 값 | 리터럴 유니온 | 숫자 enum 은 임의의 `number` 를 받는다 |

경계에서 한 번 검증하고 안쪽에서는 하나의 타입만 쓰는 것이 핵심이다. `number | bigint` 유니온이 도메인 코드에 퍼져 있다면 변환 지점이 정해지지 않았다는 신호다.

## 참고

- TypeScript 3.2 Release Notes, BigInt: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-2.html
- TypeScript 4.8 Release Notes, Improved Inference for infer Types in Template String Types: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-8.html
- MDN, BigInt: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt
- MDN, Number.MAX_SAFE_INTEGER: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER
- TC39, JSON.parse source text access: https://github.com/tc39/proposal-json-parse-with-source
