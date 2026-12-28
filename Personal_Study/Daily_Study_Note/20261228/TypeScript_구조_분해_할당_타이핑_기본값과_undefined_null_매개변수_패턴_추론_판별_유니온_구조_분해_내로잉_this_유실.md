Notion 원본: https://www.notion.so/4445a06fd6d3817f84d6d265df55c706

# TypeScript 구조 분해 할당 타이핑: 기본값과 undefined·null 차이, 매개변수 패턴 추론, 판별 유니온 구조 분해 내로잉의 성립 조건, 메서드 분리와 this 유실

> 2026-12-28 신규 주제 · 확장 대상: TypeScript(내로잉·추론), Javascript(ES6 구조 분해)

## 학습 목표

- 기본값이 제거하는 타입과 남기는 타입을 `.d.ts` 출력으로 계산한다.
- 매개변수 패턴에서 안쪽 기본값과 바깥쪽 기본값이 호출부 시그니처를 어떻게 바꾸는지 대조한다.
- 판별 유니온을 구조 분해한 뒤에도 내로잉이 이어지는 조건과 끊기는 모양을 재현한다.
- 구조 분해가 만드는 런타임 예외와 `this` 유실을 컴파일 단계에서 잡는 표기를 적용한다.

## 1. 패턴의 콜론은 타입 표기가 아니다

구조 분해 패턴 안에서 콜론은 "이 프로퍼티를 저 이름의 변수로 받는다"는 뜻이다. 타입은 패턴 전체의 뒤에 붙인다. 이 규칙을 모르고 함수 매개변수에 타입을 쓰면 엉뚱한 변수가 생긴다. 이 문서의 진단과 타입은 TypeScript 7.1.2 `--strict` 에서 실행해 얻었다.

```typescript
function f({ a: number }) { return number; }
// error TS7031: Binding element 'number' implicitly has an 'any' type.

function g({ a }: { a: number }) { return a; }   // 올바른 표기
```

첫 함수는 `a` 를 `number` 라는 이름의 변수로 받는다. `noImplicitAny` 가 꺼져 있으면 오류 없이 통과하고, 본문에서 `a` 를 쓸 때에야 이상을 알아차린다. 오류 메시지의 `Binding element 'number'` 가 원인을 그대로 알려 주는 단서다.

선언 없이 이미 있는 변수에 대입할 때는 문장 전체를 괄호로 감싼다. 문장 맨 앞의 여는 중괄호는 블록으로 해석되기 때문이다.

```typescript
let zz: string;
{ zz } = { zz: "a" };     // TS2809: Declaration or statement expected. ...
({ zz } = { zz: "a" });   // 통과
```

세미콜론을 생략하는 코드 스타일에서는 이 괄호가 앞 줄의 식과 붙어 함수 호출로 읽힐 수 있다. 배열 교환 `[i, j] = [j, i]` 도 대괄호로 시작하므로 같은 위험이 있다.

## 2. 기본값은 undefined 만 대체한다

기본값은 값이 `undefined` 일 때만 평가된다. `null` 은 그대로 통과한다. 타입도 같은 규칙을 따른다.

```typescript
type P = {
  name: string; age?: number; nick: string | null;
  tags?: string[]; addr?: { city: string };
};
declare const p: P;

export const { age = 0, nick = "x", name: alias } = p;
// age: number, nick: string | null, alias: string
export const { tags = [] } = p;                       // string[]
export const { addr: { city } = { city: "none" } } = p; // string
```

`nick = "x"` 를 붙였는데도 타입에 `null` 이 남는다. DB 조회 결과나 JSON 응답은 값이 없을 때 필드를 생략하지 않고 `null` 을 보내는 경우가 많다. 이때 구조 분해 기본값은 아무 일도 하지 않으므로 `const nick = p.nick ?? "x"` 로 써야 한다.

```javascript
const { a = 1, b = 2, cc = 3 } = { a: undefined, b: null };
console.log(a, b, cc);   // 1 null 3

let n = 0; const d = () => { n++; return 9; };
const { p = d() } = { p: 1 };
const { r = d() } = {};
console.log(n);          // 1  (값이 있으면 기본값 식은 평가되지 않음)

const { k = 1, l = k + 1 } = {};   // 1 2, 앞에서 받은 변수를 참조할 수 있음
const { k2 = l2, l2 = 1 } = {};    // ReferenceError: Cannot access 'l2' before initialization
```

기본값의 타입이 프로퍼티 타입과 달라도 오류가 아니다. 결과가 유니온으로 넓어질 뿐이다. 튜플 `[number, string?]` 에서 `const [t2, t3 = 5] = tup` 을 받으면 `t3` 은 `string | number` 다. 오타로 숫자 자리에 문자열 기본값을 넣은 실수가 한참 뒤의 사용 지점에서 드러나는 이유다.

## 3. 매개변수 패턴의 기본값은 두 자리에 있다

옵션 객체를 받는 함수에서 기본값은 패턴 안쪽과 매개변수 바깥쪽 두 곳에 올 수 있고 역할이 다르다. 안쪽은 "프로퍼티가 없을 때", 바깥쪽은 "인자 자체가 없을 때"를 담당한다.

```typescript
export function f2({ a = 1, b = "x" } = {}) { return { a, b }; }
// (param?: { a?: number | undefined; b?: string | undefined }) => { a: number; b: string }

export function f3({ a, b }: { a?: number; b?: string } = {}) { return { a, b }; }
// 반환 { a: number | undefined; b: string | undefined }

export function f4({ a = 1 }: { a?: number | null }) { return a; }
// 반환 number | null
```

`f2` 는 타입을 하나도 쓰지 않았지만 안쪽 기본값에서 `a?: number`, `b?: string` 이 추론되고 바깥쪽 `= {}` 덕분에 인자도 생략 가능해졌다. 내부 유틸리티에는 편하지만 공개 API 에는 명시 타입을 쓰는 편이 낫다. 기본값을 바꾸는 순간 공개 시그니처가 함께 바뀌기 때문이다.

바깥쪽 기본값 `= {}` 는 인자가 `undefined` 일 때만 작동한다. JavaScript 호출부가 `null` 을 넘기면 `Cannot destructure property 'a' of ... as it is null` TypeError 가 난다. 바깥쪽 기본값으로 필수 프로퍼티가 빠진 객체를 주면 컴파일러가 막는다.

```typescript
function t1({ a, b }: { a: string; b: number } = { a: "x" }) {}
// TS2741: Property 'b' is missing in type '{ a: string; }' but required ...
```

호출부의 초과 프로퍼티 검사는 구조 분해 여부와 무관하게 적용된다. `t3({ a: "x", z: 1 })` 은 TS2353 으로 거부되고, 같은 객체를 변수에 담아 넘기면 통과한다.

## 4. 유니온과 선택적 객체를 풀 때의 오류

구조 분해는 프로퍼티 접근의 다른 표기다. 그래서 접근이 안 되는 자리는 구조 분해도 안 된다. 다만 오류 번호가 달라 원인을 잘못 짚기 쉽다.

```typescript
declare const m: P | undefined;
const { addr: { city } } = p;   // TS2339: Property 'city' does not exist on type '{ city: string; } | undefined'.
const { name } = m;             // TS2339: Property 'name' does not exist on type 'P | undefined'.
```

점 접근이면 TS18048 "possibly undefined" 가 나올 자리에 TS2339 "프로퍼티가 없다"가 나온다. 메시지를 보고 타입 정의에 필드를 추가하러 가면 시간을 버린다. 뒤에 붙은 `| undefined` 를 먼저 봐야 한다.

해결은 `?? {}` 다. 빈 객체 리터럴에는 그 프로퍼티가 없지만 컴파일러는 이 관용구를 이해해 `undefined` 를 섞은 타입을 준다.

```typescript
declare const q: { a: number } | undefined;
const { a } = q ?? {};       // number | undefined
const { a: a1 = 1 } = q ?? {}; // number
```

중첩 기본값은 `null` 에서 다시 깨진다. `{ a?: { b: number } | null }` 에 `const { a: { b } = { b: 0 } }` 를 쓰면 TS2339 가 나고 타입 표시는 `{ b: number; } | null` 이다. 기본값이 `undefined` 만 지웠다는 2절의 규칙이 그대로 드러난다. 두 단계 이상 들어가는 패턴은 `obj.a?.b ?? 0` 이 짧고 `null` 에도 안전하다.

## 5. 배열과 튜플은 검사 강도가 다르다

배열 구조 분해는 이터레이터 프로토콜을 쓴다. 그래서 인덱스 프로퍼티만 있는 객체는 TS2488 로 거부된다. 배열의 첫 요소는 비어 있을 수 있는데도 기본 설정에서는 `undefined` 가 타입에 나타나지 않는다.

```typescript
declare const arr: string[];
const [h, ...tl] = arr;
// 기본 설정:                      h: string,             tl: string[]
// --noUncheckedIndexedAccess:    h: string | undefined, tl: string[]

const [q0, q1, q2] = [1, 2] as [number, number];
// TS2493: Tuple type '[number, number]' of length '2' has no element at index '2'.
```

`"a,b".split(",")` 처럼 길이를 보장할 수 없는 배열을 `const [first, second] = ...` 로 받는 코드는 흔하다. `noUncheckedIndexedAccess` 를 켜지 않으면 `second` 가 없는 입력에서 런타임 오류가 나고 컴파일러는 침묵한다.

이터레이터를 쓴다는 점은 부작용에도 영향을 준다. 무한 이터레이터에 `const [z0, z1] = it` 을 쓰면 값을 두 개만 꺼내고 `return()` 을 호출해 닫는다. 제너레이터를 절반만 소비하고 나중에 이어서 쓰려는 코드는 여기서 멈춘다. 반대로 배열의 앞부분만 필요할 때 `{ 0: first, length: len }` 처럼 객체 패턴으로 받으면 이터레이터를 거치지 않는다.

## 6. 판별 유니온을 풀어도 내로잉이 이어지는 조건

TypeScript 4.6 부터 판별 유니온을 구조 분해한 변수 사이의 상관관계를 추적한다. 판별 변수를 검사하면 같은 패턴에서 나온 다른 변수도 좁혀진다.

```typescript
type U = { k: "a"; v: number } | { k: "b"; v: string };
declare const w: U;

function ok1() { const { k, v } = w; if (k === "a") v.toFixed(); else v.length; }
function ok2({ k, v }: U) { if (k === "a") v.toFixed(); }
function ok3(...[k, v]: ["a", number] | ["b", string]) { if (k === "a") v.toFixed(); }
function ok4() { const { k } = w; if (k === "a") w.v.toFixed(); }   // 원본 객체도 좁혀진다
```

`ok4` 는 놓치기 쉬운 형태다. 판별 프로퍼티만 `const` 로 꺼내 검사해도 원본 `w` 가 좁혀진다. 필드가 많은 유니온에서는 판별자만 꺼내고 나머지는 원본으로 접근하는 방식이 가장 단순하다.

다음은 같은 유니온에서 모두 TS2339 `Property 'toFixed' does not exist on type 'string | number'` 가 나는 모양이다.

| 모양 | 끊기는 이유 |
|---|---|
| `let { k, v } = w` | 재대입 가능한 변수라 둘의 관계를 보장할 수 없다 |
| `const { k, v = 1 } = w` | 기본값이 붙으면 원본 프로퍼티와 다른 값이 될 수 있다 |
| `const { k } = w; const { v } = w` | 서로 다른 패턴에서 나왔다 |
| `const { k, d: { v } } = nested` | `v` 가 한 단계 안쪽에 있다 |
| `const { k, ...rest } = w; rest.v` | rest 객체는 관계 추적 대상이 아니다 |
| 매개변수 `k` 나 `v` 를 본문이나 클로저에서 재대입 | `let` 과 같은 상태가 된다 |

컴파일러가 보는 조건은 "모두 하나의 패턴에서, 기본값 없이, 재대입 없이 꺼냈는가"로 요약된다. 기본값이 필요하면 판별 검사를 먼저 하고 분기 안에서 `??` 를 쓰면 된다.

유니온의 한쪽에만 있는 프로퍼티는 아예 꺼낼 수 없다. `{ k: "a"; v: number } | { k: "b"; s: string }` 에서 `const { k, v }` 는 TS2339 다. 결과 객체 타입을 직접 설계한다면 반대쪽에 `v?: undefined` 를 선언해 두는 방법이 있다. `{ error: Error; data?: undefined } | { error?: undefined; data: string }` 를 풀어 `if (!error) data.length` 를 쓰면 통과한다. 데이터 조회 훅의 반환 타입이 이 모양을 쓰는 이유다.

## 7. 메서드를 꺼내면 this 가 사라진다

메서드를 구조 분해로 꺼내면 호출할 때 `this` 가 전달되지 않는다. 기본 설정의 컴파일러는 이를 알려 주지 않는다.

```typescript
class C { v = 1; get() { return this.v; } }
const { get } = new C();
get();   // 컴파일 통과, 실행하면 TypeError

class C2 { v = 1; get(this: C2) { return this.v; } }
const { get: g2 } = new C2();
g2();    // TS2684: The 'this' context of type 'void' is not assignable to method's 'this' of type 'C2'.
```

`this` 매개변수를 선언하면 컴파일 오류로 바뀐다. 이미 만들어진 클래스가 많다면 typescript-eslint 의 `unbound-method` 규칙이 같은 역할을 한다. 구조 분해해서 쓰라고 만든 API 라면 메서드 대신 화살표 함수 필드로 제공한다. 이 경우 인스턴스마다 함수 객체가 하나씩 생기는 비용이 있다.

`#private` 필드는 구조 분해할 수 없다. `const { #a: a } = this` 는 TS18064 로 거부되므로 `const a = this.#a` 로 읽는다.

## 8. 미사용 변수와 rest 로 필드 제거하기

민감한 필드를 뺀 복사본을 만들 때 `const { password, ...safe } = user` 를 자주 쓴다. `noUnusedLocals` 를 켜면 쓰지 않는 `password` 가 걸리지 않을까 걱정하지만, rest 와 함께 꺼낸 형제 프로퍼티는 컴파일러가 의도로 보고 봐준다. rest 가 없는 패턴에서 안 쓰는 변수는 TS6133, 패턴 전체가 안 쓰이면 TS6198 이 난다.

rest 결과의 타입은 남은 프로퍼티다. `{ a: string; b: number; c?: boolean }` 에서 `a` 를 뺀 rest 는 `{ b: number; c?: boolean }` 로 선택 표시가 유지된다. 제네릭 `T extends { id: string }` 에서는 `Omit<T, "id">` 가 되고, 이 타입은 `T` 로 되돌려 합쳐도 `T` 에 대입할 수 없다.

타입에 없는 필드는 rest 로도 지워지지 않는다. 런타임 객체에 `passwordHash` 가 함께 들어 있는데 타입이 이를 모르면 `safe` 에 그대로 남아 응답으로 나간다. 외부로 내보내는 객체는 제거할 필드를 나열하지 말고 허용할 필드를 골라 새로 만드는 쪽이 안전하다.

낮은 타깃에서는 rest 가 `__rest` 헬퍼 호출로 바뀐다. `--target es2015` 출력에서 이 헬퍼는 `for...in` 으로 모든 키를 돌며 제외 목록과 비교한다. 큰 배열의 각 요소에 적용하는 뜨거운 경로라면 타깃을 es2018 이상으로 올리는 것만으로 헬퍼가 사라진다.

## 9. 진단 요약

| 증상 | 원인 | 해결 |
|---|---|---|
| TS7031 `Binding element 'number'` | 콜론을 타입 표기로 착각 | 패턴 뒤에 객체 타입 표기 |
| 기본값을 줬는데 `null` 이 들어옴 | 기본값은 `undefined` 에만 작동 | `?? 기본값` |
| TS2339 인데 타입에 필드가 있음 | 원본이 `T \| undefined` | `?? {}` 또는 먼저 반환 |
| 판별 검사 후에도 유니온 그대로 | `let`, 기본값, 별도 패턴, 중첩 | 한 패턴의 `const` 로 통일 |
| 배열 첫 요소가 런타임에 없음 | 기본 설정은 `undefined` 를 숨김 | `noUncheckedIndexedAccess` |
| 꺼낸 메서드에서 TypeError | `this` 유실 | `this` 매개변수, 화살표 필드 |
| TS2809 | 문장이 중괄호로 시작 | 전체를 괄호로 감싸기 |

## 참고

- TypeScript Handbook, Object destructuring: https://www.typescriptlang.org/docs/handbook/variable-declarations.html
- TypeScript 4.6 Release Notes (Control-Flow Analysis for Destructured Discriminated Unions): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-6.html
- TSConfig Reference, noUncheckedIndexedAccess: https://www.typescriptlang.org/tsconfig/noUncheckedIndexedAccess.html
- MDN, Destructuring: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring
- ECMAScript Language Specification, Destructuring Assignment: https://tc39.es/ecma262/#sec-destructuring-assignment
- typescript-eslint, unbound-method: https://typescript-eslint.io/rules/unbound-method/
