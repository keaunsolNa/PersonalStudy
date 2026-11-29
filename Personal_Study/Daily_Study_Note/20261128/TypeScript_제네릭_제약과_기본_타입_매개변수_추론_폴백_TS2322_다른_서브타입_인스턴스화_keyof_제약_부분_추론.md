Notion 원본: https://www.notion.so/4275a06fd6d381c1816ec207b67743ec

# TypeScript 제네릭 제약과 기본 타입 매개변수: 추론 실패 시 폴백 순서, "다른 서브타입으로 인스턴스화될 수 있다"(TS2322) 의 의미, keyof 제약, 기본값 규칙과 부분 추론의 부재

> 2026-11-28 신규 주제 · 확장 대상: TypeScript(제네릭·타입 추론), JAVA(제네릭 bounded type)

## 학습 목표

- 타입 인자를 추론할 근거가 없을 때 결과가 `unknown`, 제약, 기본값 중 무엇이 되는지 선언 파일 출력으로 확인한다
- 제네릭 함수 본문에서 제약을 만족하는 구체 값을 `T` 로 반환할 때 나는 TS2322 를 호출 측 반례로 재현한다
- `K extends keyof T` 와 `keyof T` 매개변수의 반환 타입 차이를 비교하고 프로퍼티 접근 헬퍼를 설계한다
- 타입 인자를 일부만 명시하면 나머지가 추론되지 않는 동작을 확인하고 커링·기본값으로 우회한다

## 1. 제약은 상한이지 타입 자체가 아니다

`T extends { id: number }` 는 "T 는 `{ id: number }` 에 대입 가능한 어떤 타입" 이라는 상한 선언이다. 함수 본문은 호출자가 고를 모든 T 에 대해 타입이 맞아야 하므로, 본문 안에서 T 는 "제약을 만족하는 미지의 타입" 으로 다뤄진다. 아래 코드는 TypeScript 7.0.2 의 `tsc --strict --noEmit --target es2022` 로 검사했다.

```typescript
function mk<T extends { id: number }>(): T {
  return { id: 1 };
}
function first<T extends string>(a: T): T {
  return "a";
}
```

두 `return` 모두 TS2322 다. `mk` 의 메시지는 다음과 같다.

```
Type '{ id: number; }' is not assignable to type 'T'.
  '{ id: number; }' is assignable to the constraint of type 'T', but 'T' could be
  instantiated with a different subtype of constraint '{ id: number; }'.
```

메시지 둘째 줄이 이유를 그대로 말한다. 호출자는 `mk<{ id: number; name: string }>()` 처럼 제약의 서브타입을 넘길 수 있고, 그러면 반환값에 `name` 이 있어야 하는데 본문은 `{ id: 1 }` 만 만든다. `first` 도 같다. `first<"b">("b")` 로 호출하면 반환 타입은 `"b"` 인데 본문은 `"a"` 를 돌려준다. Java 의 `<T extends Comparable<T>> T make() { return new Foo(); }` 가 컴파일되지 않는 것과 같은 이유다.

고치는 방법은 의도에 따라 갈린다. 반환 타입이 입력과 무관하게 제약 그 자체라면 제네릭이 필요 없다(`function mk(): { id: number }`). 입력을 그대로 돌려주는 경우에만 `T` 를 반환 타입으로 쓴다. 타입 매개변수가 시그니처에 한 번만 등장하면 대개 제네릭이 불필요하다는 신호다.

한 가지 통과하는 형태가 있다. 스프레드로 덮어쓴 객체는 검사를 통과했다.

```typescript
function withId<T extends { id: number }>(x: T): T {
  return { ...x, id: 2 };
}
```

`{ ...x, id: 2 }` 의 타입은 `T & { id: number }` 로 계산되고 이는 `T` 에 대입 가능하다. 그러나 `withId<{ id: 1 }>({ id: 1 })` 로 호출하면 반환 타입은 `{ id: 1 }` 인데 실제 값은 `{ id: 2 }` 다. 컴파일러가 잡지 못하는 불건전 지점이므로, 제네릭 값의 프로퍼티를 덮어쓰는 함수는 반환 타입을 `Omit<T, "id"> & { id: number }` 처럼 따로 적는 편이 안전하다.

## 2. 추론할 근거가 없을 때의 폴백 순서

타입 매개변수가 인자 위치에 나타나지 않으면 추론 후보가 없다. 이때 무엇으로 채워지는지 `tsc --declaration --emitDeclarationOnly` 가 출력한 `.d.ts` 로 확인했다.

```typescript
declare function make<T>(): T;
declare function make2<T extends object>(): T;
declare function make3<T = string>(): T;
declare function make4<T extends object = Date>(): T;
export const m1 = make(), m2 = make2(), m3 = make3(), m4 = make4();
```

| 선언 | 추론 결과 |
| --- | --- |
| `<T>` | `unknown` |
| `<T extends object>` | `object` |
| `<T = string>` | `string` |
| `<T extends object = Date>` | `Date` |

순서는 "추론 후보 → 기본값 → 제약 → `unknown`" 이다. 기본값이 제약보다 먼저 쓰인다는 점이 `make4` 에서 드러난다. `JSON.parse` 를 감싼 `function parse<T>(s: string): T` 같은 시그니처는 호출자가 타입 인자를 빠뜨리면 조용히 `unknown` 이 되고, 타입 인자를 적으면 검증 없는 단언과 같아진다. 반환 위치에만 나타나는 타입 매개변수는 `as` 를 숨긴 것과 동일하므로, 런타임 검증 함수를 인자로 받는 형태(`parse<T>(s: string, guard: (v: unknown) => v is T)`)로 바꿔야 타입 매개변수가 인자에서 추론된다.

## 3. 추론 후보가 여러 개일 때와 제약의 영향

같은 `T` 가 두 인자에 나타나면 후보가 둘 생긴다. 결과가 직관과 다르다.

```typescript
declare function pair<T>(a: T, b: T): T;
declare function pairK<T extends string | number>(a: T, b: T): T;
const p1 = pair(1, 2);
const p2 = pair(1, "a");
const p5 = pairK("x", "y");
let lx = "x";
const p6 = pairK(lx, "y");
```

| 호출 | 결과 |
| --- | --- |
| `pair(1, 2)` | `number` |
| `pair(1, "a")` | TS2345 `Argument of type '"a"' is not assignable to parameter of type '1'.` |
| `pair<number \| string>(1, "a")` | 통과 |
| `pairK("x", "y")` | `"x" \| "y"` |
| `pairK(lx, "y")` | `string` |

`pair(1, "a")` 에서 컴파일러는 후보 `1` 과 `"a"` 를 유니온으로 합치지 않는다. 서로 무관한 원시 타입 후보는 첫 후보로 고정하고 둘째 인자를 에러로 보고한다. 호출 실수를 잡기 위한 설계다. 유니온을 원하면 타입 인자를 명시한다.

`pair(1, 2)` 가 `number` 인데 `pairK("x", "y")` 가 `"x" | "y"` 인 차이는 제약에서 나온다. 제약에 원시 타입(`string`, `number` 등)이 포함되면 추론된 리터럴 타입이 넓혀지지 않고 유지된다. 제약이 없으면 리터럴 후보는 `number` 로 넓혀진다. 리터럴을 보존하려고 `T extends string` 을 쓰는 관용구가 이 규칙에 기대고 있다. `lx` 처럼 이미 `string` 으로 넓혀진 변수를 섞으면 결과도 `string` 이다.

## 4. keyof 제약: K 를 타입 매개변수로 두는 이유

프로퍼티 접근 헬퍼는 키를 별도 타입 매개변수로 받아야 반환 타입이 키마다 달라진다.

```typescript
function get<T, K extends keyof T>(o: T, k: K): T[K] { return o[k]; }
function getBad<T>(o: T, k: keyof T) { return o[k]; }
const u = { id: 1, name: "a" };
const g1 = get(u, "name");
const g2 = get(u, "age");
const g3 = getBad(u, "name");
```

`g1` 은 `string`, `g3` 은 `string | number` 로 추론됐다. `getBad` 의 반환 타입은 `T[keyof T]` 이고, 이는 모든 프로퍼티 타입의 유니온이다. `get` 에서는 인자 `"name"` 으로부터 `K = "name"` 이 추론되어 `T[K]` 가 `string` 으로 좁혀진다. `g2` 는 TS2345 `Argument of type '"age"' is not assignable to parameter of type '"id" | "name"'` 로 막힌다.

제약은 자기 자신이나 다른 타입 매개변수를 참조할 수 있다. Java 의 `<T extends Comparable<T>>` 에 대응하는 형태다.

```typescript
function maxOf<T extends { compareTo(o: T): number }>(a: T, b: T): T {
  return a.compareTo(b) >= 0 ? a : b;
}
class V {
  constructor(public n: number) {}
  compareTo(o: V) { return this.n - o.n; }
}
const v = maxOf(new V(1), new V(2));
const bad = maxOf(1, 2);
```

`maxOf(1, 2)` 는 TS2345 `Argument of type 'number' is not assignable to parameter of type '{ compareTo(o: 1 | 2): number; }'` 다. 추론은 먼저 인자에서 `T` 후보(`1 | 2`)를 모으고, 그다음 후보가 제약을 만족하는지 검사한다. 제약은 추론을 이끄는 정보가 아니라 사후 검증이다. 그래서 에러 메시지에 이미 추론된 `1 | 2` 가 제약 안에 대입된 채로 나온다.

## 5. 기본 타입 매개변수의 규칙

기본값 선언에는 세 가지 제한이 있고 모두 컴파일 에러로 확인된다.

```typescript
type A1<T = string, U> = [T, U];
type A2<T, U = T[]> = [T, U];
type A3 = A2<number>;
type A4<T extends string = number> = T;
```

| 선언 | 결과 |
| --- | --- |
| `A1` | TS2706 `Required type parameters may not follow optional type parameters.` |
| `A2`, `A3` | 통과. `A3` 은 `[number, number[]]` |
| `A4` | TS2344 `Type 'number' does not satisfy the constraint 'string'.` |

기본값이 있는 매개변수는 뒤쪽에 몰아야 하고, 기본값은 앞선 매개변수를 참조할 수 있으며, 기본값 자체가 제약을 만족해야 한다. 함수 매개변수의 기본값 규칙과 같은 모양이다.

타입 별칭·인터페이스·클래스는 함수와 달리 추론할 인자가 없으므로, 기본값이 없으면 타입 인자를 반드시 적어야 한다. `interface Box<T = unknown> { v: T }` 로 선언하면 `const b: Box = { v: 1 }` 이 통과한다. 라이브러리에서 타입 매개변수를 뒤늦게 추가할 때 기본값을 주면 기존 사용처가 깨지지 않는다. 클래스는 생성자 인자에서 추론을 시도하고, 근거가 없으면 2절의 폴백을 따른다. `class Repo<T extends { id: number } = { id: number }>` 에서 `new Repo()` 는 `Repo<{ id: number }>` 로 추론됐다.

## 6. 부분 추론은 없다

타입 인자는 전부 추론하거나 전부 명시하거나 둘 중 하나다. 일부만 적으면 나머지는 추론되지 않고 기본값으로 떨어진다.

```typescript
declare function conv<In, Out = In>(x: In): Out;
declare function conv2<Out, In = unknown>(x: In): Out;
const c1 = conv(1);
const c2 = conv<number, string>(1);
const c4 = conv2<string>(1);
```

`c1` 은 `number`, `c2` 와 `c4` 는 `string` 이다. `conv2<string>(1)` 에서 `In` 은 인자 `1` 로부터 추론되지 않고 기본값 `unknown` 이 된다. 인자 타입 정보를 잃는다. 기본값이 없으면 TS2558 (`Expected 2 type arguments, but got 1`) 이 난다.

반환 타입만 명시하고 입력은 추론하고 싶을 때 쓰는 우회가 두 가지 있다. 첫째는 커링으로 타입 매개변수 목록을 둘로 나누는 것이다.

```typescript
function to<Out>() {
  return <In>(x: In, f: (v: In) => Out): Out => f(x);
}
const r = to<string>()(1, (v) => String(v));
```

바깥 호출에서 `Out` 을 명시하고 안쪽 호출에서 `In` 을 추론한다. Zod 의 `z.custom<T>()`, TanStack Query 의 `queryOptions` 류 API 가 이 모양을 쓴다. 둘째는 타입을 값으로 운반하는 인자를 추가하는 것이다(스키마 객체, 클래스 생성자, 타입 가드). 인자가 생기면 추론 대상이 되므로 명시가 필요 없어진다.

## 7. 제네릭 값의 좁히기와 조건부 반환 타입

제약이 유니온이면 본문에서 `typeof` 로 값을 좁힐 수 있다. 다만 좁혀지는 것은 값의 타입이지 `T` 가 아니다.

```typescript
function len<T extends string | string[]>(x: T): number {
  if (typeof x === "string") { return x.length; }
  return x.length;
}
function wrap<T extends string | number>(x: T): T extends string ? "s" : "n" {
  if (typeof x === "string") { return "s"; }
  return "n";
}
```

`len` 은 통과한다. `wrap` 은 두 `return` 이 모두 TS2322 (`Type '"s"' is not assignable to type 'T extends string ? "s" : "n"'`) 다. `x` 를 `string` 으로 좁혀도 `T` 는 여전히 미결정이므로 조건부 타입이 평가되지 않는다. 이 패턴에는 세 가지 선택지가 있다.

| 방법 | 장점 | 비용 |
| --- | --- | --- |
| 오버로드 시그니처 2개 + 넓은 구현 시그니처 | 호출 측 타입이 정확하고 단언이 없다 | 구현 본문은 오버로드와 대조 검사되지 않는다 |
| 본문에서 `as` 단언 | 선언이 한 개로 유지된다 | 분기와 타입의 대응을 사람이 보증한다 |
| 반환 타입을 유니온으로 완화 | 단언·오버로드 불필요 | 호출 측에서 다시 좁혀야 한다 |

분기가 둘 이하이고 호출 지점이 많으면 오버로드가 유리하고, 분기가 키 기반으로 늘어나면 `{ s: ...; n: ... }[K]` 형태의 인덱스 접근 타입으로 바꾸는 편이 유지하기 쉽다.

## 8. 설계 점검표

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| 호출 결과가 `unknown` | 타입 매개변수가 인자에 없음 | 인자에 등장시키거나 제네릭 제거 |
| 본문 `return` 이 TS2322 "different subtype" | 제약을 타입 자체로 취급 | 반환 타입을 제약으로 바꾸거나 입력을 그대로 반환 |
| 리터럴이 `string` 으로 넓혀짐 | 제약에 원시 타입 없음 | `T extends string` 또는 `const T` |
| 키별 반환 타입이 유니온 | 키가 타입 매개변수가 아님 | `K extends keyof T`, 반환 `T[K]` |
| 타입 인자 하나만 적었더니 인자 타입 소실 | 부분 추론 없음 | 커링, 값으로 타입 운반 |
| 서로 다른 타입 두 인자가 에러 | 후보를 유니온으로 합치지 않음 | 타입 인자 명시 또는 매개변수를 분리(`<A, B>`) |

## 참고

- TypeScript Handbook, Generics (Generic Constraints, Using Type Parameters in Generic Constraints, Generic Parameter Defaults): https://www.typescriptlang.org/docs/handbook/2/generics.html
- TypeScript Handbook, More on Functions (Guidelines for Writing Good Generic Functions): https://www.typescriptlang.org/docs/handbook/2/functions.html
- TypeScript Handbook, Type Inference (Best common type): https://www.typescriptlang.org/docs/handbook/type-inference.html
- TypeScript 2.3 릴리스 노트 (Generic parameter defaults): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-3.html
- TypeScript 5.0 릴리스 노트 (const Type Parameters): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html
- TypeScript FAQ (Why can't I return a concrete value for a generic T?): https://github.com/microsoft/TypeScript/wiki/FAQ
- microsoft/TypeScript #26242 (Proposal: Partial Type Argument Inference): https://github.com/microsoft/TypeScript/issues/26242
