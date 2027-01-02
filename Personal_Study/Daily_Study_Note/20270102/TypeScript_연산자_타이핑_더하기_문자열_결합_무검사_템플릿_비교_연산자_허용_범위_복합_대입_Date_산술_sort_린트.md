Notion 원본: https://www.notion.so/4495a06fd6d381679e87eca49e9df128

# TypeScript 연산자 타이핑: `+` 의 문자열 결합과 검사 공백, 템플릿 문자열, 비교 연산자의 허용 범위, 복합 대입, Date 산술, 린트로 메우기

> 2027-01-02 신규 주제 · 확장 대상: TypeScript, Javascript(형 변환)

## 학습 목표

- `+` 가 오류를 내는 조합과 조용히 통과시키는 조합을 구분한다.
- 화면에 `[object Object]` 나 `undefined` 가 찍히는 코드를 타입 단계에서 막는다.
- `<`, `>` 가 허용하는 피연산자와 실제 비교 결과의 차이를 예측한다.
- 타입 검사가 비워 둔 자리를 린트 규칙과 좁은 매개변수 타입으로 채운다.

## 1. 확인 환경

TypeScript 7.1.2 와 5.9.3 을 `strict` 로 실행했고 본문의 오류 번호와 타입은 두 버전이 같았다. 실행 결과는 Node 22.24.0, 린트는 ESLint 9 와 typescript-eslint 8 이다.

자바스크립트의 연산자는 거의 모든 값을 받아 형 변환을 한다. TypeScript 는 그중 숫자 계산은 엄격하게, 문자열 결합은 느슨하게 막는다. 문자열 쪽이 느슨한 것은 설계된 선택이지 누락이 아니다. 로그와 메시지를 만드는 코드가 너무 많기 때문이다. 그래서 어디까지 검사되는지를 모르면 "타입이 있으니 괜찮다"는 믿음이 문자열 근처에서 깨진다.

## 2. `+` 의 판정표

| 왼쪽 | 오른쪽 | 결과 |
|---|---|---|
| `number` | `number` | `number` |
| `string` | 심벌을 뺀 아무 타입 | `string` |
| `string` | `symbol` | TS2469 |
| `number` | `boolean` | TS2365 |
| `number` | `number 또는 undefined` | TS18048 |
| `number` | `bigint` | TS2365 |
| 객체, 배열, `Date` | 객체, 배열, `Date`, `number` | TS2365 |
| `string 또는 number` | `number` | TS2365 |
| `any` | `number` | `any` |
| `any` | `string` | `string` |
| 숫자 enum | 숫자 enum | `number` |

한쪽이 `string` 이면 나머지는 거의 보지 않는다. 객체, 함수, `Promise`, `unknown`, `undefined` 가 모두 통과했다.

```ts
declare const user: { name: string };
declare const load: () => Promise<string>;

'안녕하세요 ' + user;       // "안녕하세요 [object Object]"
'결과: ' + load();          // "결과: [object Promise]"
'결과: ' + load;            // 함수 소스가 그대로 붙는다
```

`await` 를 빠뜨린 호출이 문자열 안에 있으면 컴파일러는 알려 주지 않는다. 다른 자리였다면 `Promise<string>` 을 `string` 에 넣는다고 막혔을 실수다.

`any` 가 섞이면 결과가 오른쪽에 달린다. `any + number` 는 `any` 이고, 실제 값이 문자열이면 결합이 일어난다.

```ts
declare const res: any;            // { price: "1000" }
const total: number = res.price + 1;   // 통과, 실제 값은 "10001"
const safe: number = res.price * 1;    // 통과, 실제 값은 1000
```

응답의 금액이 문자열로 바뀌는 순간 합계가 이어 붙은 문자열이 된다. 곱셈과 뺄셈은 숫자로 바꾸지만 덧셈만 문자열 쪽으로 기운다. 금액 합산은 `any` 가 들어올 수 있는 자리에서 특히 위험하다.

## 3. 우선순위가 만드는 통과

`+` 는 왼쪽부터 묶인다. 문자열이 먼저 나오면 뒤의 숫자 덧셈은 결합이 된다.

```ts
'합계: ' + n + 1           // n 이 3 이면 "합계: 31"
'합계: ' + (n + 1)         // "합계: 4"
```

조건 연산자와 섞이면 더 나쁘다.

```ts
declare const flag: boolean | undefined;
const label = '상태: ' + flag ? 'A' : 'B';
// 타입 "A" | "B", 오류 없음. 언제나 "A"
```

`+` 가 먼저 묶여 조건이 `'상태: undefined'` 라는 비어 있지 않은 문자열이 된다. 접두어는 사라지고 결과는 항상 `A` 다. 타입이 `string` 이 아니라 `"A" | "B"` 로 나온다는 것이 유일한 단서다.

같은 모양이라도 `??` 는 잡힌다. `'x' + n ?? 'y'` 는 왼쪽이 null 일 수 없다며 TS2869 를 낸다. 조건 연산자에는 이런 검사가 걸리지 않았다.

이런 실수는 템플릿 문자열로 바꾸면 사라진다. `${}` 가 식의 경계를 정해 주므로 `` `상태: ${flag ? 'A' : 'B'}` `` 에는 잘못 묶일 여지가 없다.

## 4. 템플릿 문자열

묶임은 해결되지만 타입 검사는 `+` 보다 나아지지 않는다.

```ts
declare const o: { a: number }, u: unknown, s: symbol;
`${o}${u}${undefined}${null}`;   // 통과
`${s}`;                          // TS2731
```

막히는 것은 실행하면 반드시 예외가 나는 심벌뿐이다. 실제 변환 결과를 모아 보면 사용자에게 보여서는 안 되는 것들이 많다.

| 식 | 결과 |
|---|---|
| `${{}}` | `[object Object]` |
| `${[1, [2, 3]]}` | `1,2,3` |
| `${[null, undefined, 1]}` | `,,1` |
| `${new Map([[1, 2]])}` | `[object Map]` |
| `${new Date(0)}` | `Thu Jan 01 1970` 로 시작하는 긴 문자열 |
| `${Object.create(null)}` | TypeError |

`+` 와 템플릿은 객체를 바꾸는 순서도 다르다. `valueOf` 가 42, `toString` 이 `'str'` 을 돌려주는 객체로 확인하니 `m + ''` 는 `42`, `` `${m}` `` 는 `str` 이었다. `+` 는 `valueOf` 를 먼저 보고 템플릿은 `toString` 을 먼저 본다. 금액 객체에 `valueOf` 를 구현해 두면 같은 값이 쓰는 방식에 따라 다르게 찍힌다.

URL 이나 SQL 조각, 캐시 키처럼 기계가 읽는 문자열에서는 피해가 더 오래간다. 캐시 키에 객체가 들어가면 모든 항목이 `user:[object Object]` 하나를 공유해 남의 데이터가 나온다.

## 5. 산술 연산자와 단항 연산자

`-`, `*`, `/`, `%`, `**` 는 양쪽이 `any`, `number`, `bigint`, 숫자 enum 이어야 한다. `'5' - 2` 는 TS2362, `true * 1` 도 TS2362, `number` 와 `bigint` 를 섞으면 TS2365 다. 빈틈이 거의 없다.

단항 연산자는 반대로 무엇이든 숫자로 만든다.

```ts
declare const s: string, o: { a: number }, d: Date, u: unknown;
+s;    // number
+o;    // number, 실제로는 NaN
+d;    // number, 밀리초
-s;    // number
+u;    // TS18046
```

객체에 단항 `+` 를 붙여도 막히지 않는다. 결과 타입이 `number` 라서 `NaN` 이 계산 속으로 들어간다. 문자열 변환은 입력에 따라 결과가 크게 갈린다.

| 입력 | `+입력` |
|---|---|
| `''` | `0` |
| `' 12 '` | `12` |
| `'1,000'` | `NaN` |
| `null` | `0` |
| `undefined` | `NaN` |
| `'0x10'` | `16` |
| `[]` | `0` |
| `[5]` | `5` |

빈 입력란이 `0` 이 되는 것이 가장 흔한 사고다. 값을 비운 것과 0을 적은 것이 저장 뒤에는 구분되지 않는다. 입력값을 숫자로 바꾸는 함수를 하나 정하고 빈 문자열과 `NaN` 을 거기서 거른다.

```ts
function toNumber(raw: string): number | undefined {
	const text = raw.trim().replaceAll(',', '');
	if (text === '') return undefined;
	const value = Number(text);
	return Number.isFinite(value) ? value : undefined;
}
```

반환 타입에 `undefined` 가 있으니 받는 쪽에서 `+` 를 쓰면 TS18048 이나 TS2532 가 처리를 요구한다. 느슨한 변환을 엄격한 연산자 앞에 세워 두는 배치다.

## 6. 비교 연산자

`<`, `>`, `<=`, `>=` 는 숫자가 아닌 것도 허용한다. 규칙은 "양쪽이 서로 비교 가능한 타입이면 통과"에 가깝다.

| 비교 | 타입 검사 | 실제 동작 |
|---|---|---|
| `string < string` | 통과 | UTF-16 코드 단위 순서 |
| `number < string` | TS2365 | 문자열을 숫자로 변환 |
| `Date < Date` | 통과 | 밀리초 비교, 올바름 |
| `Date < number` | TS2365 | 밀리초 비교 |
| 객체 `<` 객체 | 통과 | `"[object Object]"` 끼리 비교 |
| `boolean > boolean` | 통과 | 0과 1로 비교 |
| 함수 `<` 함수 | 통과 | 소스 문자열 비교 |
| `number < undefined 가능` | TS18048 | `undefined` 면 항상 거짓 |
| `string 또는 number > number` | TS2365 | 값에 따라 다름 |

객체끼리의 비교가 통과한다. `{} < {}` 는 거짓이고 `{} <= {}` 는 참이다. 정렬 비교 함수에서 `.amount` 를 빠뜨려 객체 자체를 비교하면 오류 없이 순서가 그대로 남는다.

연쇄 비교는 잡힌다. `1 < n < 3` 은 `boolean` 과 `number` 의 비교라서 TS2365 다. 자바스크립트에서는 `1 < 5 < 3` 이 `true` 다.

문자열끼리의 비교는 타입이 도와줄 수 없다. `'10' < '9'` 는 참이고 `'2026-2-9' < '2026-10-01'` 은 2월이 먼저인데도 거짓이다. 자릿수를 맞춘 `yyyy-MM-dd` 는 문자열 비교와 날짜 비교가 일치하므로 안전하다. 사번이나 버전처럼 자릿수가 다른 코드는 숫자로 바꾸거나 `localeCompare(b, undefined, { numeric: true })` 를 쓴다.

날짜의 동등 비교도 통과한다. 같은 시각으로 만든 두 `Date` 에 `===` 를 쓰면 거짓인데 오류는 없다. `d1 <= d2 && d1 >= d2` 는 참이다. 시각이 같은지 보려면 `getTime()` 을 비교한다.

## 7. Date 산술

`due - now` 는 자바스크립트에서 잘 동작하지만 TS2362 와 TS2363 이 난다. `+due - +now` 는 통과하고 `due.getTime() - now.getTime()` 도 통과한다. 뒤쪽이 의도를 드러내므로 이쪽을 쓴다.

`due + 1` 은 TS2365 로 막히는데 실행하면 문자열이 된다. `'마감: ' + due` 는 통과한다. 하루를 더하려고 `due.getTime() + 86400000` 을 쓰면 타입은 맞지만 서머타임이 있는 지역에서 시각이 어긋난다. 연산자 타입이 맞는 것과 계산이 맞는 것은 별개다.

## 8. 복합 대입과 제네릭

`+=` 는 왼쪽 변수의 현재 좁혀진 타입으로 검사된다. 예상과 다른 오류가 여기서 난다.

```ts
let code: string | number = 0;
code += '-1';
// TS2322: Type 'string' is not assignable to type 'number'

let code2: string | number = 0;
code2 = code2 + '-1';      // 통과, 이후 타입은 string
```

선언은 유니온이지만 `0` 을 대입한 직후라 `number` 로 좁혀져 있고, `+=` 는 그 좁혀진 타입에 결과를 넣으려 한다. 풀어 쓴 대입은 선언 타입을 기준으로 한다. 뜻이 같은 두 문장의 검사 결과가 다르다. 매개변수처럼 좁혀지지 않은 상태라면 `+=` 도 통과했다.

제네릭에서는 숫자로 제한해도 결과가 `T` 로 남지 않는다.

```ts
function add<T extends number>(x: T, y: T) {
	return x + y;            // number
}
function join<T extends string | number>(x: T, y: T) {
	return x + y;            // TS2365
}
function less<T>(x: T, y: T) {
	return x < y;            // 통과
}
```

`1 + 2` 의 타입이 `3` 이 아니라 `number` 인 것과 같은 이유다. 연산 결과의 리터럴은 추적하지 않는다. `less` 가 제한 없는 `T` 에서 통과한다는 점은 주의한다. 범용 정렬 도우미를 이렇게 만들면 객체를 넘겨도 오류가 없다. `T extends string | number | bigint | Date` 로 제한해야 비교할 수 없는 값이 걸러진다.

## 9. 배열 메서드에 숨은 연산

`sort()` 는 비교 함수를 생략하면 문자열로 바꿔 비교한다. `[1, 10, 9].sort()` 는 `[1, 10, 9]` 그대로다. `number[]` 에서도, 객체 배열에서도 인자 없는 호출은 통과한다.

`sort((a, b) => a > b)` 는 TS2345 로 막힌다. 실행하면 `true` 가 1, `false` 가 0이 되어 음수가 나오지 않으므로 `[3, 1, 2]` 가 정렬되지 않았다. 타입 검사가 실제 버그를 잡아 주는 경우다.

선택적 필드로 정렬하면 `a.n - b.n` 이 TS18048 을 낸다. `!` 로 눌러 버리고 실행하니 `[3, undefined, 1, 2]` 가 나왔다. `NaN` 이 섞인 비교는 그 주변의 순서까지 망가뜨린다. `(a.n ?? Infinity) - (b.n ?? Infinity)` 도 둘 다 없을 때 `NaN` 이므로, 없는 값을 먼저 나누고 나머지를 정렬한다.

`reduce((a, b) => a + b, '')` 는 숫자 배열에서도 통과하고 타입은 `string` 이다. 초기값 하나가 덧셈을 결합으로 바꾼다.

## 10. 빈자리를 린트로 채우기

타입 정보를 쓰는 typescript-eslint 규칙을 켜고 같은 코드를 검사했다.

| 코드 | 컴파일러 | 걸린 규칙 |
|---|---|---|
| `s + o` (객체) | 통과 | `restrict-plus-operands`, `no-base-to-string` |
| `${o}` | 통과 | `restrict-template-expressions`, `no-base-to-string` |
| `${date}` | 통과 | `restrict-template-expressions` |
| `String(o)` | 통과 | `no-base-to-string` |
| `ids.sort()` (숫자 배열) | 통과 | `require-array-sort-compare` |
| `s + undefined 가능` | 통과 | 기본 설정에서는 통과 |
| `o < o` | 통과 | 켠 규칙 중에는 없음 |
| `'상태: ' + f ? 'A' : 'B'` | 통과 | 켠 규칙 중에는 없음 |

기본 설정은 `undefined` 를 허용하므로 화면에 `undefined` 가 찍히는 문제까지 잡으려면 `restrict-plus-operands` 의 `allowNullish` 와 템플릿 규칙의 같은 옵션을 `false` 로 둔다. 기존 코드에서는 경고가 많이 나올 수 있어 새 폴더부터 적용하는 편이 현실적이다.

사용자 문구나 키를 만드는 지점이 몇 곳으로 모여 있다면 태그 함수로 타입을 좁힐 수 있다.

```ts
type Printable = string | number | bigint | boolean;

function msg(strings: TemplateStringsArray, ...values: Printable[]) {
	return String.raw({ raw: strings }, ...values);
}

msg`안녕하세요 ${user}`;         // TS2345
msg`안녕하세요 ${user.name}`;
```

태그 함수의 인자는 평범한 함수 인자로 검사된다. 객체와 `undefined` 가 모두 막힌다. 캐시 키와 메시지처럼 틀리면 비싼 문자열에만 쓰고 나머지는 린트에 맡긴다.

리뷰할 때는 문자열 `+` 의 상대가 `any`, 객체, `undefined` 일 수 있는지, 문자열 결합 안에 괄호 없는 삼항이 있는지, 비교 함수가 필드가 아니라 객체를 비교하지 않는지를 본다. 셋 다 컴파일은 통과한다.

## 참고

- ECMAScript, Additive Operators 와 ApplyStringOrNumericBinaryOperator: https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html
- ECMAScript, IsLessThan: https://tc39.es/ecma262/multipage/abstract-operations.html
- typescript-eslint, restrict-plus-operands: https://typescript-eslint.io/rules/restrict-plus-operands/
- typescript-eslint, restrict-template-expressions: https://typescript-eslint.io/rules/restrict-template-expressions/
- typescript-eslint, no-base-to-string: https://typescript-eslint.io/rules/no-base-to-string/
- MDN, Array.prototype.sort: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort
