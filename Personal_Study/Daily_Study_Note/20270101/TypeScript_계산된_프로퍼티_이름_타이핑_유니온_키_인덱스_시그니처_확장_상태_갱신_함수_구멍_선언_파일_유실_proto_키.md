Notion 원본: https://www.notion.so/4495a06fd6d381ff9516d59258c8de65

# TypeScript 계산된 프로퍼티 이름 타이핑: 리터럴 키와 유니온 키의 갈림, 인덱스 시그니처 확장, 검사를 통과하는 잘못된 값, 상태 갱신 함수, 선언 파일 유실, `__proto__` 키

> 2027-01-01 신규 주제 · 확장 대상: TypeScript, Javascript(객체), React(상태 갱신)

## 학습 목표

- `{ [key]: value }` 의 타입이 키의 타입에 따라 어떻게 갈리는지 예측한다.
- 유니온 키와 `string` 키에서 잘못된 값이 검사를 통과하는 이유를 설명한다.
- 필드 이름을 받는 상태 갱신 함수를 값까지 검사되도록 작성한다.
- 외부 입력을 키로 쓸 때 `__proto__` 와 정수형 키가 만드는 문제를 막는다.

## 1. 확인 환경

TypeScript 7.1.2 와 5.9.3 을 `strict` 로 실행했고 아래에 적은 결과는 두 버전이 같았다. 실행 결과는 Node 22.24.0 이다.

계산된 프로퍼티 이름은 대괄호 안의 식을 평가해 키로 쓰는 문법이다. 자바스크립트에서는 아무 식이나 쓸 수 있다. 타입 시스템에서는 그 식의 타입이 "키 하나로 확정되는가"가 전부다. 확정되면 정확한 프로퍼티가 생기고, 확정되지 않으면 인덱스 시그니처로 뭉개진다.

## 2. 키 하나로 확정되는 경우

```ts
const NAME = 'name';
const a = { [NAME]: 1 };              // { name: number }

const sym = Symbol('id');
const b = { [sym]: 1 };               // { [sym]: number }, sym 은 unique symbol

enum Key { A = 'a', B = 'b' }
const c = { [Key.A]: 1 };             // { a: number }

const ACTION = { ADD: 'todo/add', DEL: 'todo/del' } as const;
const handlers = {
	[ACTION.ADD]: (id: number) => id,
	[ACTION.DEL]: (name: string) => name,
};
handlers['todo/add']('x');
// TS2345: Argument of type 'string' is not assignable to parameter of type 'number'
```

`const` 변수, `unique symbol`, enum 멤버, `as const` 객체의 프로퍼티처럼 리터럴 타입 하나를 가진 식이면 된다. `c.b` 는 TS2339 로 막힌다.

`as const` 를 빼면 `ACTION.ADD` 의 타입이 `string` 이 되고 `handlers` 는 `{ [x: string]: ... }` 로 바뀐다. 존재하지 않는 키 `handlers['nope']` 도 통과한다. 상수 파일에서 `as const` 한 번을 빠뜨리면 그것을 키로 쓰는 모든 객체가 검사력을 잃는데, 오류가 나는 곳이 없으니 발견되지 않는다.

템플릿 문자열은 안에 든 값이 확정되어 있으면 계산된다.

```ts
const prefix = 'p';
const t1 = { [`${prefix}-x`]: 1 };    // { "p-x": number }

let changing = 'p';
const t2 = { [`${changing}-x`]: 1 };  // { [x: string]: number }

const t3 = { ['a' + 'b']: 1 };        // { [x: string]: number }
```

`+` 로 이은 문자열은 양쪽이 리터럴이어도 `string` 이다. 키를 조합해야 한다면 템플릿 문자열을 쓴다.

## 3. 유니온 키는 유니온이 되지 않는다

가장 많이 오해하는 부분이다.

```ts
declare const field: 'a' | 'b';
const o = { [field]: 1 };
// 기대: { a: number } | { b: number }
// 실제: { [x: string]: number }
```

컴파일러는 유니온을 나누지 않고 `string` 인덱스 시그니처로 넓힌다. 키가 `a` 와 `b` 중 하나라는 정보가 버려진다. 그래서 정당해 보이는 대입이 실패하고, 막혀야 할 대입이 통과한다.

```ts
const r: Record<'a' | 'b', number> = { [field]: 1 };
// TS2739: missing the following properties ... a, b

const p: { a?: number } = { [field]: 'text' };
// 오류 없음
```

첫 번째 오류는 옳다. 키 하나로는 두 프로퍼티를 채울 수 없다. 두 번째는 잘못된 값이 들어가는데도 조용하다. 선택적 프로퍼티만 있는 대상에 인덱스 시그니처를 가진 객체 리터럴을 대입할 때, 이름이 정해지지 않은 값과 선택적 프로퍼티를 대조하지 않기 때문이다.

제네릭 키도 같다. `function f<T extends string>(k: T) { return { [k]: 1 }; }` 를 `f('q')` 로 부르면 반환 타입은 `{ q: number }` 가 아니라 `{ [x: string]: number }` 이고, `f('q').anything` 이 통과한다.

키 타입별로 정리하면 다음과 같다.

| 키 식의 타입 | 결과 타입 |
|---|---|
| 리터럴 하나, enum 멤버 | 그 이름의 프로퍼티 |
| `unique symbol` | 그 심벌의 프로퍼티 |
| 리터럴 유니온, `string`, 제네릭 `T extends string` | `{ [x: string]: V }` |
| `x-${string}` 템플릿 리터럴 패턴 | `{ [x: string]: V }`, 패턴은 유지되지 않음 |
| `number` | `{ [x: number]: V }` |
| `symbol` (`let` 으로 선언) | `{ [x: symbol]: V }` |
| 객체 타입 | TS2464 |

## 4. 다른 프로퍼티와 섞였을 때

`string` 키와 이름 있는 프로퍼티를 함께 적으면 인덱스 시그니처의 값 타입이 모두를 포함하도록 넓어진다.

```ts
declare const key: string;
const mixed = { [key]: 1, label: 'x' };
// { [x: string]: string | number; label: string }
mixed.label;      // string
```

`key` 가 실행 중에 `'label'` 이면 나중에 적은 쪽이 이긴다. 순서를 바꿔 `{ label: 'x', [key]: 1 }` 로 적으면 실제 값은 숫자 1인데 타입은 여전히 `string` 이다. 기본값 객체에 동적 키를 덮어쓰는 코드에서 실제로 생긴다.

필수 프로퍼티가 있는 대상에 섞어도 동적 키는 검사를 피한다.

```ts
const x1: { a: number } = { a: 1, [key]: 2 };     // 통과
const x2: { a: number } = { a: 1, ['b']: 2 };
// TS2353: ... '['b']' does not exist in type '{ a: number; }'
```

초과 프로퍼티 검사는 이름이 확정된 것만 본다. `['b']` 는 리터럴이라 걸리고 `[key]` 는 걸리지 않는다.

스프레드를 거치면 정보가 더 줄어든다. `{ ...{ [key]: 1 }, z: 2 }` 의 타입은 `{ z: number }` 다. 동적 키로 넣은 값이 들어 있다는 흔적이 타입에서 사라졌다.

같은 이름을 두 번 적는 실수는 리터럴 키끼리 잡힌다. `{ a: 1, ['a']: 2 }` 는 TS1117 이다.

## 5. 상태 갱신 함수의 구멍

React 나 리듀서에서 흔히 쓰는 모양이다.

```ts
type Form = { name: string; age: number };
let form: Form = { name: '', age: 0 };

function update(key: keyof Form, value: string | number) {
	form = { ...form, [key]: value };     // 통과
}
update('age', '서른');                    // 통과
```

`{ ...form, [key]: value }` 의 타입은 `{ name: string; age: number }` 로 계산된다. 유니온 키로 덮어쓴 값은 결과 타입에 반영되지 않는다. 확인해 보니 `value` 자리에 `true` 를 넣어도, 키를 `string` 으로 바꿔도 통과했다. `update('agee', 3)` 을 허용하는 코드는 오타 난 프로퍼티를 추가하고 끝난다.

제네릭으로 키와 값을 묶으면 호출하는 쪽은 안전해진다.

```ts
function update<K extends keyof Form>(key: K, value: Form[K]) {
	form = { ...form, [key]: value };
}

update('age', 31);
update('age', '서른');   // TS2345
```

본문은 여전히 검사되지 않는다. `[key]: value` 를 `[key]: true` 로 고쳐도 오류가 없다. 시그니처가 지켜 주는 것은 입구뿐이고, 본문에서 값을 변환하다 틀리는 것은 사람이 봐야 한다.

본문까지 검사받으려면 계산된 키 대신 인덱스 대입을 쓴다.

```ts
function update<K extends keyof Form>(key: K, value: Form[K]) {
	const next: Form = { ...form };
	next[key] = value;       // value 대신 true 를 적으면 오류
	form = next;
}
```

`next[key]` 의 쓰기 타입은 `Form[K]` 이므로 다른 타입의 값은 막힌다. 얕은 복사본을 수정하는 것이라 원본 불변성은 유지된다. 팀 규칙으로 하나를 고른다면 이 모양이 검사력이 가장 높다.

부분 객체를 만드는 함수에서는 반환 타입에 따라 결과가 갈린다.

```ts
function toPick<K extends keyof Form>(k: K, v: Form[K]): Pick<Form, K> {
	return { [k]: v };
	// TS2322: Type '{ [x: string]: Form[K]; }' is not assignable to type 'Pick<Form, K>'
}

function toPartial<K extends keyof Form>(k: K): Partial<Form> {
	return { [k]: true };    // 통과
}
```

`Pick` 은 정당한 값을 거절하고 `Partial` 은 틀린 값을 받아들인다. `Pick` 쪽에는 `as Pick<Form, K>` 단언이 필요하다. React 클래스 컴포넌트의 `setState({ [key]: value })` 에서 단언을 붙이던 이유가 이것이다.

## 6. 유니온 키를 정확히 표현하는 도우미

키가 유니온일 때 결과도 유니온이길 원하면 타입을 직접 만든다.

```ts
function entry<const K extends PropertyKey, V>(
	key: K,
	value: V,
): { [P in K]: { [Q in P]: V } }[K] {
	return { [key]: value } as never;
}

const one = entry('a', 1);       // { a: number }
declare const field: 'a' | 'b';
const either = entry(field, 1);  // { a: number } | { b: number }

either.a;
// TS2339: Property 'a' does not exist on type '{ b: number; }'
if ('a' in either) {
	either.a;                    // number
}
```

매핑 타입으로 키마다 객체를 만들고 다시 `[K]` 로 꺼내면 유니온으로 분배된다. 구현의 단언은 피할 수 없으니 이런 함수는 프로젝트에 하나만 두고 나머지는 그것을 쓴다.

모든 키를 빠짐없이 채웠는지 검사하는 것이 목적이라면 도우미가 필요 없다. 액션 맵에 `Record` 타입을 붙이면 된다.

```ts
type ActionType = typeof ACTION[keyof typeof ACTION];
const exhaustive: Record<ActionType, () => void> = {
	[ACTION.ADD]: () => {},
};
// TS2741: Property '"todo/del"' is missing
```

## 7. 타입 선언 안의 계산된 키

인터페이스, 타입 리터럴, 클래스에서도 대괄호 키를 쓸 수 있다. 원칙은 리터럴 타입이나 `unique symbol` 이어야 한다는 것이고, `interface I { ['a' + 'b']: number }` 는 TS1169, 클래스 필드는 TS1166 으로 거절된다.

그런데 식이 변수 이름 하나이면 리터럴이 아니어도 통과했다.

```ts
declare const key: string;

interface Loose {
	[key]: number;         // 오류 없음
}
declare const loose: Loose;
loose.whatever;            // 오류 없음
```

`[key: string]: number` 로 적으려던 인덱스 시그니처에서 타입 표기를 빠뜨리고, 마침 같은 이름의 변수가 범위에 있으면 이 모양이 된다. 동작은 인덱스 시그니처처럼 하지만, 이 인터페이스를 `export` 하고 선언 파일을 뽑았더니 `export interface Loose { }` 로 비어 있었다. 두 버전 모두 그랬다. 라이브러리 안에서는 되고 사용하는 쪽에서는 프로퍼티가 없다는 오류가 난다. 패키지를 배포한다면 `d.ts` 를 기준으로 타입 테스트를 돌려야 잡힌다.

구조 분해에서는 키가 `string` 이면 TS2537 로 막히고, 리터럴 유니온이면 각 프로퍼티 타입의 유니온이 나온다. 만들 때는 느슨하지만 꺼낼 때는 정확하다.

## 8. 실행 중의 키

대괄호 안의 값은 심벌이 아니면 문자열로 변환된다. 직접 실행한 결과다.

| 식 | 실제 키 |
|---|---|
| `[1n]` | `1` |
| `[0x10]` | `16` |
| `[-0]` | `0` |
| `[null]` | `null` |
| `[[1, 2]]` | `1,2` |
| `[{}]` | `[object Object]` |

객체를 키로 쓰면 모두 같은 키로 합쳐진다. TypeScript 가 TS2464 로 막지만 `any` 는 통과한다. 객체가 키라면 `Map` 을 쓴다.

정수 모양의 키는 적은 순서와 무관하게 오름차순으로 앞에 나온다. `Object.keys({ b: 1, 2: 1, a: 1, 1: 1 })` 은 `['1', '2', 'b', 'a']` 다. 사번이나 코드 번호를 키로 묶은 뒤 입력 순서를 기대하면 어긋난다. 순서가 의미 있으면 배열이나 `Map` 을 쓴다.

외부 입력을 키로 쓸 때는 `__proto__` 를 조심한다.

```js
const rows = [['__proto__', { admin: true }], ['a', 1]];

const assigned = {};
for (const [k, v] of rows) assigned[k] = v;
assigned.admin;            // true, 프로토타입이 바뀌었다
Object.keys(assigned);     // ['a']

const computed = rows.reduce((o, [k, v]) => ({ ...o, [k]: v }), {});
computed.admin;            // undefined
Object.keys(computed);     // ['__proto__', 'a']
```

계산된 키는 프로퍼티를 정의하므로 프로토타입을 건드리지 않는다. 대입 `o[k] = v` 는 `__proto__` setter 를 호출한다. `Object.fromEntries` 는 정의하는 쪽이라 안전하다. 대괄호 없이 `{ __proto__: x }` 로 적으면 프로토타입 지정이고 `{ ['__proto__']: x }` 로 적으면 평범한 프로퍼티라는 차이도 있다.

## 9. 누적에는 쓰지 않는다

위의 `reduce` 는 안전하지만 느리다. 매번 전체를 복사하므로 항목 수의 제곱에 비례한다.

| 항목 수 | 스프레드와 계산된 키 `reduce` | 반복문 대입 | `Object.fromEntries` |
|---|---|---|---|
| 1,000 | 77ms | 0.2ms | 0.5ms |
| 5,000 | 2,323ms | 0.5ms | 4.2ms |
| 10,000 | 10,459ms | 0.8ms | 3.9ms |

한 번씩만 잰 값이라 절대치보다 증가 모양을 본다. 화면 상태의 필드 하나를 바꾸는 데는 문제가 없지만 목록을 객체로 바꾸는 데 쓰면 수천 건에서 체감된다. `Object.fromEntries(rows.map(r => [r.id, r]))` 가 짧고 빠르며 `__proto__` 에도 안전하다. 키가 외부에서 오고 조회가 목적이면 `Map` 이 가장 단순하다.

리뷰할 때는 대괄호 안 식의 타입부터 확인한다. 리터럴 하나가 아니라면 그 객체의 값은 검사되지 않는다고 보고, 시그니처에서 키와 값을 묶었는지, 본문을 인덱스 대입으로 바꿀 수 있는지를 본다.

## 참고

- TypeScript 2.7, Constant-named properties: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-7.html
- TypeScript 4.4, Symbol and Template String Pattern Index Signatures: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-4.html
- TypeScript 이슈 13948, 유니온 키의 계산된 프로퍼티: https://github.com/microsoft/TypeScript/issues/13948
- MDN, Object initializer 의 Computed property names: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer
- MDN, Object.fromEntries: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/fromEntries
- OWASP, Prototype Pollution Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Prototype_Pollution_Prevention_Cheat_Sheet.html
