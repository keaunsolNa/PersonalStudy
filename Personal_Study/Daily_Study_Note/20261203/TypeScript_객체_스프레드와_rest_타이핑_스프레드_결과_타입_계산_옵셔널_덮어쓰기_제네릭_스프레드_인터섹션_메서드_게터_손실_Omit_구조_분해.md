Notion 원본: https://www.notion.so/42a5a06fd6d381ff8468f97e7f631595

# TypeScript 객체 스프레드와 rest 타이핑: 스프레드 결과 타입 계산, 옵셔널·undefined 덮어쓰기, 제네릭 스프레드의 인터섹션 근사, 메서드·게터·프로토타입 손실, rest 구조 분해와 Omit, Object.assign 과의 차이

> 2026-12-03 신규 주제 · 확장 대상: TypeScript(객체 타입 연산), Javascript(스프레드·구조 분해)

## 학습 목표

- `{ ...a, ...b }` 의 결과 타입을 프로퍼티 단위로 계산하고, 옵셔널 프로퍼티에서 타입과 런타임 값이 어긋나는 지점을 짚는다.
- 제네릭 스프레드가 `T & U` 로 근사되는 이유와 그 근사가 거짓이 되는 입력을 구분한다.
- 클래스 인스턴스·게터·배열을 스프레드했을 때 타입에 남는 것과 런타임에 남는 것을 비교한다.
- rest 구조 분해·`Omit`·`Object.assign` 의 차이를 근거로 병합 헬퍼의 반환 타입을 직접 선언한다.

## 1. 스프레드 결과 타입은 프로퍼티 단위로 왼쪽에서 오른쪽으로 접힌다

객체 스프레드는 런타임에서 원본의 열거 가능한 own 프로퍼티를 왼쪽부터 차례로 새 객체에 정의한다. 타입 검사기도 같은 순서로 접는다. 같은 키가 양쪽에 있으면 오른쪽 타입이 이기고, 오른쪽이 옵셔널이면 왼쪽 값이 남을 수 있다고 보아 왼쪽 타입과의 유니온을 만든다. 아래 결과는 모두 TypeScript 7.0.2, `--strict` 에서 `--declaration` 출력으로 확인한 것이다.

```typescript
declare const a: { id: number; name: string; tag?: string };
declare const b: { name: number; tag?: boolean; extra?: Date };
export const r1 = { ...a, ...b };
// { id: number; tag?: string | boolean | undefined; name: number; extra?: Date }

declare const l: { v: string };
declare const lo: { v?: string };
declare const ro: { v?: number };
declare const rq: { v: number };
export const r4 = { ...l, ...ro };  // { v: string | number }
export const r5 = { ...lo, ...rq }; // { v: number }
export const r6 = { ...lo, ...ro }; // { v?: string | number | undefined }
```

| 왼쪽 | 오른쪽 | 결과 프로퍼티 |
| --- | --- | --- |
| 필수 `L` | 필수 `R` | 필수 `R` |
| 필수 `L` | 옵셔널 `R` | 필수 `L \| R` |
| 옵셔널 `L` | 필수 `R` | 필수 `R` |
| 옵셔널 `L` | 옵셔널 `R` | 옵셔널 `L \| R` |
| 필수 `L` | 필수 `R \| undefined` | 필수 `R \| undefined` |

결과는 인터섹션이 아니라 새로 만든 익명 객체 타입이다. 이름이 충돌해도 `never` 가 되지 않는다.

스프레드로 들어온 프로퍼티에는 초과 프로퍼티 검사가 걸리지 않는다. `const p: Point = { ...wide }` 는 `wide` 에 `z` 가 있어도 통과하고, 리터럴에 직접 적은 `{ ...wide, w: 4 }` 의 `w` 만 TS2353 으로 잡힌다.

## 2. 옵셔널 프로퍼티에 담긴 undefined 가 값을 덮는다

1절의 "왼쪽이 남는다"는 가정은 프로퍼티가 아예 없을 때만 참이다. 기본 설정에서 `timeout?: number` 는 `undefined` 를 값으로 넣는 것도 허용하고, 스프레드는 `undefined` 값도 그대로 복사한다.

```typescript
const base = { timeout: 3000, retries: 2 };
const p: { timeout?: number } = { timeout: undefined };
const merged = { ...base, ...p };          // 타입: { timeout: number; retries: number }
console.log(JSON.stringify(merged), "timeout" in merged, merged.timeout);
// {"retries":2} true undefined
merged.timeout.toFixed(0);
// TypeError: Cannot read properties of undefined (reading 'toFixed')
```

컴파일 오류는 없다. `exactOptionalPropertyTypes` 를 켜면 `?:` 가 "키가 없음"만 뜻하게 되어 같은 코드의 2행이 `error TS2375` 로 막힌다. 이 플래그 아래에서는 `{ timeout?: number }` 를 펼치면 `timeout: number`, `{ timeout?: number | undefined }` 를 펼치면 `timeout: number | undefined` 로 계산되어 위험이 타입에 드러난다. 플래그 없이는 둘 다 `timeout: number` 다.

플래그는 서드파티 타입 선언과의 TS2375 충돌을 늘린다. 켜기 어려우면 외부 입력 경계에서 `Object.entries(o).filter(([, v]) => v !== undefined)` 로 `undefined` 값을 걸러 낸 뒤 펼친다. 거른 뒤의 병합 결과는 `{ timeout: 3000, retries: 2 }` 다.

## 3. TS2783: 어차피 덮일 프로퍼티를 앞에 적으면 오류다

리터럴에 적은 프로퍼티가 뒤따르는 스프레드에 반드시 덮이면 `error TS2783: 'a' is specified more than once, so this usage will be overwritten.` 이 난다. "반드시"의 판정은 뒤 스프레드 타입에서 그 키가 필수인지다.

```typescript
declare const req: { a: number; b: number };
declare const opt: { a?: number; b: number };
declare const un: { a: number } | { c: string };
export const x1 = { a: 1, ...req }; // TS2783 'a'
export const x2 = { a: 1, ...opt }; // 통과: a 가 옵셔널이라 기본값 구실을 한다
export const x3 = { b: 1, ...opt }; // TS2783 'b'
export const x5 = { a: 1, ...un };  // 통과: 유니온 한쪽에 a 가 없다
function g<T extends { a: number }>(t: T) { return { a: 1, ...t }; } // TS2783 'a'
```

필수 판정에는 `a: number | undefined` 도 포함된다. 이 검사는 `strictNullChecks` 가 켜져 있을 때만 동작한다. `--strictNullChecks false` 로 같은 파일을 컴파일하면 TS2783 은 전부 사라진다.

기본값 패턴 `{ a: 1, ...opts }` 에서 TS2783 이 나면 그 기본값은 죽은 코드다. 기본값을 지우거나 `opts.a` 를 옵셔널로 고친다.

## 4. 제네릭 스프레드는 T & U 로 근사된다

타입 파라미터는 프로퍼티 목록을 모르므로 1절의 접기를 할 수 없다. 검사기는 이를 인터섹션으로 표현한다.

```typescript
export function merge<T extends object, U extends object>(t: T, u: U) { return { ...t, ...u }; }
// 추론된 반환 타입: T & U
export const m1 = merge({ id: 1, name: "a" }, { name: 42 });
// { id: number; name: string } & { name: number }  →  m1.name 은 never
console.log(typeof m1.name); // number
```

키가 겹치지 않으면 `T & U` 는 정확하다. 겹치면 스프레드는 "오른쪽 승"인데 인터섹션은 "양쪽 동시 만족"이라 `string & number`, 곧 `never` 가 된다. `m1.name.toUpperCase()` 는 TS2339 로 막히지만, `never` 는 모든 타입에 대입되므로 `const s: string = m1.name` 은 통과한다. `{ ...t, id: 1 }` 형태도 `T & { id: number }` 로 추론되어 같은 문제가 생긴다.

공개 헬퍼에서는 반환 타입을 직접 적어 근사를 끊는다.

```typescript
type Spread<L, R> = Omit<L, keyof R> & R;
export function merge2<T extends object, U extends object>(t: T, u: U): Spread<T, U> {
  return { ...t, ...u };
}
export const m2 = merge2({ id: 1, name: "a" }, { name: 42 });
const n: number = m2.name; // 통과
```

`Spread` 도 `R` 의 옵셔널 키는 고려하지 않는다(1절 표의 2행).

## 5. 클래스 인스턴스 스프레드: 메서드·접근자·private 가 타입에서 빠진다

스프레드는 프로토타입 체인을 복사하지 않는다. 검사기는 이를 반영해 클래스 선언에서 온 메서드와 접근자, private/protected 멤버를 결과 타입에서 제거하고 `readonly` 도 벗긴다.

```typescript
let calls = 0;
class Account {
  readonly id: number;
  private secret = "s3";
  balance = 100;
  arrow = () => this.balance;
  constructor(id: number) { this.id = id; }
  deposit(n: number) { this.balance += n; return this; }
  get label() { calls++; return `acc-${this.id}`; }
}
const acc = new Account(7);
export const copy = { ...acc };
// 타입: { id: number; balance: number; arrow: () => number }
console.log(Object.keys(copy), copy instanceof Account, "deposit" in copy, calls);
// [ 'id', 'secret', 'balance', 'arrow' ] false false 0
copy.id = 9;        // 통과: readonly 가 사라졌다
acc.balance = 500;
console.log(copy.arrow(), copy.balance); // 500 100
```

`copy.deposit(1)` 은 TS2339, `const back: Account = copy` 는 TS2739(`secret, deposit, label` 누락)다. TS `private` 필드 `secret` 은 런타임에 복사되지만 타입에는 없다(`#secret` 은 복사도 안 된다). 프로토타입 게터 `label` 은 호출조차 되지 않는다. 화살표 함수 프로퍼티는 `this` 가 원본에 묶인 채 복사되어 원본의 `500` 을 돌려준다.

메서드 제거는 클래스 선언에만 적용된다. 인터페이스 타입의 메서드는 own 프로퍼티일 수 있으므로 남긴다. 따라서 `interface Svc { run(): string }` 으로 받은 값이 실제로는 클래스 인스턴스이면 `(s: Svc) => ({ ...s })` 의 반환 타입에 `run(): string` 이 남고, 호출하면 `TypeError: ... run is not a function` 이 난다.

own 게터는 스프레드 시점에 한 번 평가되어 데이터 프로퍼티로 굳는다. `const src = { get now() { return ++n; } }` 를 `{ ...src }` 로 복사하면 타입은 `{ now: number }` 이고, `snap.now` 는 계속 `1`, 디스크립터는 `value: 1` 인 데이터 프로퍼티다. 인스턴스 복제에는 복사 생성자를 쓴다.

## 6. null·undefined·원시값·배열·유니온을 스프레드할 때

런타임은 `null`, 숫자를 스프레드해도 예외 없이 아무것도 복사하지 않는다. 타입 검사는 더 엄격하다.

```typescript
declare const maybe: { a: number } | undefined;
declare const flag: boolean;
declare const un: { kind: "a"; a: number } | { kind: "b"; b: string };
export const n1 = { ...maybe };                     // { a?: number | undefined }
export const n5 = { x: 1, ...(flag && { y: 2 }) };  // { x: number; y?: number | undefined }
export const n11 = { ...un, extra: true };
// { kind: "a"; a: number; extra: boolean } | { kind: "b"; b: string; extra: boolean }
```

| 스프레드 대상 | 검사 결과 | 런타임 결과 |
| --- | --- | --- |
| `T \| undefined`, `T \| null` | `T` 의 프로퍼티가 전부 옵셔널 | 없으면 `{}` |
| 리터럴 `null`·`undefined`, `string`, `number`, `true` | TS2698 `Spread types may only be created from object types.` | 문자열만 `{ '0': 'a', '1': 'b' }`, 나머지 `{}` |
| `number[]` | 배열 멤버 전체(`length`, `map` ...)를 가진 객체 타입 | `{ '0': 10, '1': 20 }` |

배열은 5절의 인터페이스 함정과 같은 원인이다. lib 의 `Array` 가 인터페이스라 메서드가 타입에 남는다. `const copy = { ...[10, 20] }` 뒤의 `copy.map(...)` 은 컴파일되고 `copy.map is not a function` 으로 죽는다.

## 7. rest 구조 분해와 Omit

rest 는 꺼낸 키를 뺀 나머지다. 구체 타입이면 검사기가 프로퍼티를 직접 계산하고, 제네릭이면 `Omit` 으로 표현한다.

```typescript
interface User { id: number; name: string; email?: string; readonly createdAt: Date; password: string }
declare const user: User;
export const { password, ...safe } = user;
// safe: { id: number; name: string; email?: string; createdAt: Date }

export function strip<T extends { password: string }>(t: T) {
  const { password, ...rest } = t;
  return rest;
} // 반환 타입: Omit<T, "password">. 계산된 키 { [k]: _, ...rest } 는 Omit<T, K>
```

구체 타입 rest 는 `Omit<User, "password">` 와 상호 대입 가능하지만 같은 연산은 아니다. 차이는 세 가지다.

첫째, rest 는 `readonly` 를 벗긴다(`createdAt`). `Omit` 은 `Pick` 기반이라 `readonly` 를 보존한다.

둘째, rest 는 유니온에 분배되고 `Omit` 은 분배되지 않는다.

```typescript
type U = { kind: "a"; a: number; id: number } | { kind: "b"; b: string; id: number };
export const viaRest = (u: U) => {
  const { id, ...r } = u; // { kind: "a"; a: number } | { kind: "b"; b: string }
  return r.kind === "a" ? r.a : r.b.length;
};
export const viaOmit = (r: Omit<U, "id">) => (r.kind === "a" ? r.a : 0);
// error TS2339: Property 'a' does not exist on type 'Omit<U, "id">'.
type DistOmit<T, K extends PropertyKey> = T extends unknown ? Omit<T, K> : never;
```

`Omit<U, "id">` 는 `keyof U`(공통 키)에서만 고르므로 `a`, `b` 가 사라진다. 유니온에는 `DistOmit` 을 쓴다.

셋째, 클래스 인스턴스에서는 5절과 같은 제거가 일어난다.

```typescript
export class Entity {
  id = 1; private secret = "s"; protected tier = "t"; readonly ro = 1;
  save() {}
  dump() { const { id, ...r } = this; return r; } // Omit<this, "dump" | "id" | "save">
}
const { id, ...rest } = new Entity();
console.log(Object.keys(rest)); // [ 'secret', 'tier', 'ro' ]
```

타입은 `{ ro: 1 }` 인데 런타임 객체에는 `secret`, `tier` 가 들어 있다. rest 결과를 `res.json` 으로 내보내면 타입상 깨끗해 보여도 private 필드가 직렬화된다. 응답 DTO 는 필요한 필드를 명시적으로 골라 만든다.

## 8. Object.assign 과의 차이, 불변 갱신

`Object.assign` 은 lib 선언의 오버로드로 타이핑된다. 소스 3개까지는 인터섹션, 4개부터는 `any` 다. 스프레드가 항상 새 객체를 만드는 것과 달리 첫 인자를 변경해 그대로 반환한다.

```typescript
const a = { id: 1, name: "a" };
const b: { name: number; flag?: boolean } = { name: 2 };
export const viaSpread = { ...a, ...b };            // { id: number; name: number; flag?: boolean }
export const viaAssign = Object.assign({}, a, b);   // { id: number; name: string } & { name: number; flag?: boolean }
export const five = Object.assign({}, a, b, { c: 1 }, { d: 2 }, { e: 3 }); // any
const target = { id: 1, name: "x" };
const ret = Object.assign(target, { name: 42 });
console.log(ret === target, typeof target.name);    // true number
```

`viaAssign.name` 은 `never` 다. `target` 의 선언 타입은 `name: string` 그대로인데 값은 숫자가 된다. 쓰기 방식도 다르다. 프로토타입에 `set v` 가 있으면 `Object.assign` 은 세터를 호출하고(own 키 `[]`), 스프레드는 own 프로퍼티 `v` 를 정의한다.

불변 갱신에서 스프레드는 얕은 복사다. `{ ...s0, user: { ...s0.user, profile: { ...s0.user.profile, nick: "b" } } }` 는 경로상의 세 객체만 새로 만들고 `profile.tags`, `items` 는 참조를 공유한다. 루프에서 `acc = { ...acc, [k]: v }` 로 누적하면 O(n^2) 복사가 된다.

## 9. 점검표

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| 타입은 `number`, 값은 `undefined` | 옵셔널 프로퍼티의 명시적 `undefined` 가 기본값을 덮음 | `exactOptionalPropertyTypes` 또는 병합 전 `undefined` 제거 |
| TS2783 | 앞에 적은 키가 뒤 스프레드의 필수 키에 덮임 | 죽은 기본값 삭제 또는 스프레드를 앞으로 이동 |
| 병합 헬퍼 결과 프로퍼티가 `never` | 제네릭 스프레드의 `T & U` 근사, 키 충돌 | 반환 타입을 `Omit<T, keyof U> & U` 로 선언 |
| `x.method is not a function` | 클래스 인스턴스·배열·`Map` 을 스프레드 | 복사 생성자 사용, 대상은 plain 객체로 제한 |
| 응답 JSON 에 private 필드 노출 | rest 타입은 private 을 지우지만 런타임은 복사 | 필드를 골라 DTO 생성 |
| `Omit` 후 판별 유니온 좁히기 실패(TS2339) | `Omit` 은 유니온에 분배되지 않음 | rest 구조 분해 또는 분배형 `DistOmit` |

## 참고

- TypeScript 2.1 릴리스 노트(Object Spread and Rest): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html
- TypeScript 3.2 릴리스 노트(Generic spread expressions in object literals, Generic object rest): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-2.html
- TypeScript 4.4 릴리스 노트(Exact Optional Property Types): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-4.html
- TC39 Object Rest/Spread Properties 제안: https://github.com/tc39/proposal-object-rest-spread
- MDN Spread syntax: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax
