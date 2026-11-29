Notion 원본: https://www.notion.so/4275a06fd6d3815c9241cabd4e5fe141

# TypeScript 튜플 타입 의미론: 배열 리터럴이 튜플로 추론되는 조건, 옵셔널·rest·레이블 요소, length 리터럴 타입, readonly 튜플, push·pop 불건전성과 스프레드 인자

> 2026-11-28 신규 주제 · 확장 대상: TypeScript(배열·튜플 타입), Javascript(배열·구조 분해·스프레드)

## 학습 목표

- 배열 리터럴이 배열 타입이 아닌 튜플 타입으로 추론되는 네 가지 조건을 선언 파일 출력으로 구분한다
- 옵셔널·rest 요소가 `length` 타입과 대입 가능성에 주는 영향을 에러 코드로 확인한다
- 가변 튜플에 `push`·`pop` 이 허용되어 타입과 런타임 값이 어긋나는 과정을 재현하고 `readonly` 로 차단한다
- 함수 인자 스프레드가 TS2556 으로 거부되는 경우와 통과하는 경우를 튜플 여부로 판정한다

## 1. 배열 리터럴은 기본적으로 배열로 추론된다

`[1, "a"]` 를 변수에 담으면 길이 2 의 튜플이 아니라 `(string | number)[]` 가 된다. JavaScript 배열은 가변 길이가 기본이므로 컴파일러는 근거가 있을 때만 튜플로 추론한다. 아래 결과는 TypeScript 7.0.2 에서 `tsc --strict --declaration --emitDeclarationOnly` 가 출력한 타입이다.

```typescript
const a1 = [1, "a"];
const a2 = [1, "a"] as const;
function tup<T extends unknown[]>(...xs: T): T { return xs; }
const a4 = tup(1, "a");
function tup2<T extends [unknown, ...unknown[]]>(x: T): T { return x; }
const a5 = tup2([1, "a"]);
function tup3<const T extends readonly unknown[]>(x: T): T { return x; }
const a6 = tup3([1, "a"]);
function arr<T extends unknown[]>(x: T): T { return x; }
const a7 = arr([1, "a"]);
```

| 식 | 추론 타입 | 튜플이 된 근거 |
| --- | --- | --- |
| `a1` | `(string \| number)[]` | 없음 |
| `a2` | `readonly [1, "a"]` | `as const` |
| `a4` | `[number, string]` | rest 매개변수가 타입 매개변수 |
| `a5` | `[number, string]` | 제약이 튜플 형태 |
| `a6` | `readonly [1, "a"]` | `const` 타입 매개변수 |
| `a7` | `(string \| number)[]` | 제약이 배열이라 근거 없음 |

여기에 "문맥 타입이 튜플인 경우" (`const a3: [number, string] = [1, "a"]`)를 더하면 튜플 추론 경로가 전부다. `a5` 와 `a7` 의 차이가 실무에서 자주 쓰인다. 제약을 `unknown[]` 로 두면 배열로, `[unknown, ...unknown[]]` 또는 `[] | unknown[]` 처럼 튜플 형태를 섞으면 튜플로 추론된다. `Promise.all` 의 선언이 `T extends readonly unknown[] | []` 를 쓰는 이유다.

표준 라이브러리도 같은 규칙을 따른다. `new Map([["a", 1], ["b", 2]])` 는 생성자 매개변수 타입이 `Iterable<readonly [K, V]>` 라서 안쪽 리터럴이 튜플로 추론되고 `Map<string, number>` 가 됐다. 반면 `new Map([["a", 1], ["b", "x"]])` 는 TS2769 (`No overload matches this call`) 다. V 후보가 `number` 로 고정된 뒤 `"x"` 가 거부된다.

## 2. 길이는 타입의 일부다

튜플은 `length` 가 숫자 리터럴 타입이고, 범위를 벗어난 인덱스 접근과 구조 분해가 컴파일 에러다.

```typescript
const t: [number, string] = [1, "a"];
const e0 = t[2];
const [x, y, z] = t;
const t3: [number, string] = [1, "a", 2];
const t4: [number, string] = [1];
const i: number = 5;
const ei = t[i];
```

| 줄 | 결과 |
| --- | --- |
| `t[2]`, `[x, y, z]` | TS2493 `Tuple type '[number, string]' of length '2' has no element at index '2'.` |
| `t3` | TS2322 `Source has 3 element(s) but target allows only 2.` |
| `t4` | TS2322 `Source has 1 element(s) but target requires 2.` |
| `t[i]` | 통과. 타입은 `string \| number` |

`typeof t["length"]` 는 `2` 다. 마지막 줄이 한계를 보여 준다. 인덱스가 리터럴이 아니라 `number` 이면 컴파일러는 위치를 알 수 없으므로 요소 타입의 유니온을 돌려주고 범위 검사를 하지 않는다. 실행하면 `undefined` 다. `noUncheckedIndexedAccess` 를 켜면 이 경우에 `undefined` 가 유니온에 추가된다. 리터럴 인덱스 `t[0]` 은 옵션과 무관하게 `number` 로 유지된다.

대입은 한 방향만 허용된다. 튜플은 배열에 대입되지만(`const nums: number[] = [1, 2] as [number, number]` 통과), 배열은 튜플에 대입되지 않는다. `const p: [number, number] = [1, 2].map((v) => v * 2)` 는 TS2322 `Target requires 2 element(s) but source may have fewer.` 다. `map` 의 반환 타입은 `number[]` 이고 길이 정보가 없다. 길이를 보존하려면 4절의 매핑된 타입을 쓴다.

## 3. push·pop 은 막히지 않는다

튜플 타입은 `Array<T>` 의 메서드를 그대로 가진다. 길이를 바꾸는 메서드도 호출된다.

```typescript
const t: [number, string] = [1, "a"];
t.push(3);
t.push(true);
t.pop(); t.pop(); t.pop();
const s: string = t[1];
t.length = 0;
```

`t.push(3)` 과 세 번의 `pop()` 은 모두 통과한다. `push(true)` 만 TS2345 (`boolean` 은 `string | number` 에 대입 불가) 로 막히고, `t.length = 0` 은 TS2322 `Type '0' is not assignable to type '2'` 로 막힌다. Node.js 22 에서 같은 순서로 실행하면 배열은 `[]` 가 되고 `t[1]` 은 `undefined` 인데, 타입은 여전히 `string` 이다. `length` 대입은 리터럴 타입 덕분에 잡히지만 메서드 호출은 잡히지 않는다. 메서드 시그니처가 `this` 의 길이 변화를 표현하지 못하기 때문이다.

차단 수단은 `readonly` 튜플이다.

```typescript
const ro: readonly [number, string] = [1, "a"];
ro[0] = 2;
ro.push(1);
const mu: [number, string] = ro;
const ro2: readonly [number, string] = t;
```

`ro[0] = 2` 는 TS2540, `ro.push(1)` 은 TS2339 (`Property 'push' does not exist on type 'readonly [number, string]'`), 가변 튜플로의 대입은 TS4104 다. 반대 방향(가변 → readonly)은 통과한다. `readonly` 튜플은 `ReadonlyArray` 를 기반으로 하므로 변경 메서드가 타입에서 사라진다. 타입 수준 제약일 뿐이라 런타임 객체는 그대로 가변이다. 런타임까지 막으려면 `Object.freeze` 를 함께 쓴다. Node.js 22 의 ES 모듈에서 동결된 배열에 `push` 하면 `TypeError: Cannot add property 2, object is not extensible` 이 발생했다.

`as const` 결과를 가변 배열 매개변수에 넘길 때의 동작은 넘기는 방식에 따라 달랐다. `declare function takeArr(x: number[]): void` 에 대해 `takeArr([1, 2] as const)` 는 통과했고, `const c = [1, 2] as const; takeArr(c)` 는 TS4104 였다. 변수에 담긴 뒤에는 `readonly [1, 2]` 가 확정되어 가변 배열에 대입되지 않는다. 함수 매개변수를 `readonly number[]` 로 선언해 두면 두 경우 모두 받는다. 읽기만 하는 매개변수는 `readonly` 로 선언하는 쪽이 호출자에게 덜 제약적이다.

## 4. 옵셔널·rest·레이블 요소

튜플 요소에는 옵셔널(`?`)과 rest(`...`)를 쓸 수 있고, 위치 규칙이 있다.

```typescript
type O = [number, string?];
type R = [number, ...string[]];
type M = [first: number, ...mid: string[], last: boolean];
type Bad1 = [number?, string];
type Bad2 = [...string[], number?];
type Bad3 = [...string[], ...number[]];
```

| 타입 | 결과 |
| --- | --- |
| `O["length"]` | `1 \| 2` |
| `R["length"]` | `number` |
| `M` | 통과. `[1, true]`, `[1, "a", "b", true]` 모두 대입됨 |
| `Bad1` | TS1257 `A required element cannot follow an optional element.` |
| `Bad2` | TS1266 `An optional element cannot follow a rest element.` |
| `Bad3` | TS1265 `A rest element cannot follow another rest element.` |

옵셔널 요소는 `length` 를 유니온으로 만들고, rest 요소가 하나라도 있으면 `length` 는 `number` 로 넓어진다. rest 요소는 중간에 올 수 있지만(`M`) 하나만 허용된다. 옵셔널 요소의 타입은 `--strict` 에서 `string | undefined` 이며 `const o2: O = [1, undefined]` 도 통과한다. `exactOptionalPropertyTypes` 를 켜면 명시적 `undefined` 대입이 거부된다.

대입 방향도 길이 규칙을 따른다. `[number, string]` 은 `[number, string?]` 에 대입되지만 반대는 TS2322 `Source provides no match for required element at position 1 in target.` 이다. `[number, string, boolean]` 을 `[number, string]` 에 넣는 것도 거부된다. 객체 타입은 프로퍼티가 더 많은 쪽이 서브타입이지만, 튜플은 `length` 리터럴이 달라 서브타입 관계가 성립하지 않는다.

레이블은 문서화 용도이고 타입 검사에 영향을 주지 않는다. `Parameters<typeof f>` 가 레이블을 만들어 낸다.

```typescript
function f(a: number, b?: string, ...c: boolean[]) {}
type P = Parameters<typeof f>;
```

`P` 는 `[a: number, b?: string | undefined, ...c: boolean[]]` 로 출력됐다. 매개변수 목록과 튜플 타입은 같은 구조를 공유한다. 옵셔널 매개변수는 옵셔널 요소, rest 매개변수는 rest 요소에 대응한다.

튜플을 요소별로 변환할 때는 제네릭 매핑된 타입을 거쳐야 한다.

```typescript
type MapP<T> = { [I in keyof T]: Promise<T[I]> };
type X1 = MapP<[number, string]>;
type X2 = { [I in keyof [number, string]]: Promise<[number, string][I]> };
```

`X1` 은 `[Promise<number>, Promise<string>]` 다. `X2` 는 튜플이 아니라 `length`, `toString` 등 배열의 모든 멤버를 `Promise` 로 감싼 객체 타입이 됐다. 매핑된 타입이 튜플을 보존하는 것은 `keyof T` 의 `T` 가 타입 매개변수일 때뿐이다. 옵셔널·rest 수식도 보존된다. `MapP<[number, string?]>` 는 `[Promise<number>, (Promise<string | undefined> | undefined)?]`, `MapP<readonly [number, ...string[]]>` 는 `readonly [Promise<number>, ...Promise<string>[]]` 였다. `keyof [number, string]` 에서 숫자 형태 키만 뽑으면 `"0" | "1"` 이고, `[number, string][number]` 는 요소 유니온 `string | number` 다.

## 5. 스프레드 인자와 튜플

함수 호출에 배열을 펼칠 때 컴파일러는 인자 개수를 알아야 한다.

```typescript
function f(a: number, b?: string, ...c: boolean[]) {}
const args: Parameters<typeof f> = [1];
f(...args);
const loose = [1, "a"];
f(...loose);
const tight = [1, "a"] as const;
f(...tight);
```

`f(...loose)` 만 TS2556 `A spread argument must either have a tuple type or be passed to a rest parameter.` 다. `loose` 는 `(string | number)[]` 라서 길이도 위치별 타입도 알 수 없다. `tight` 와 `args` 는 튜플이므로 위치별로 매개변수와 대조된다. 래퍼 함수를 만들 때 `(...args: Parameters<typeof f>) => f(...args)` 형태가 통과하는 근거가 이 규칙이다.

제네릭 래퍼는 rest 매개변수를 타입 매개변수로 받는다.

```typescript
function logged<A extends unknown[], R>(fn: (...a: A) => R) {
  return (...a: A): R => {
    console.log(a.length);
    return fn(...a);
  };
}
```

`A` 는 호출 대상의 매개변수 튜플로 추론되고, 반환된 함수는 원본과 같은 인자 목록을 요구한다. 1절 표의 `a4` 와 같은 추론 경로다.

## 6. 튜플과 객체, 무엇을 반환할 것인가

React 의 `useState` 처럼 튜플을 반환하면 호출자가 구조 분해로 이름을 자유롭게 붙인다. 객체를 반환하면 이름이 고정되는 대신 순서 실수가 없다.

| 기준 | 튜플 반환 | 객체 반환 |
| --- | --- | --- |
| 이름 변경 | 구조 분해에서 자유롭게 지정 | `{ data: user }` 처럼 별칭 필요 |
| 요소 추가 | 끝에만 추가 가능, 중간 삽입은 호환성 파괴 | 프로퍼티 추가가 호환됨 |
| 같은 타입 요소 혼동 | `[number, number]` 는 순서를 바꿔도 통과 | 이름으로 구분 |
| 일부만 사용 | `[, set]` 처럼 자리 비움 | 필요한 키만 분해 |
| 권장 크기 | 2~3 개 | 제한 없음 |

커스텀 훅에서 튜플을 반환할 때 `return [value, setValue]` 만 쓰면 반환 타입이 유니온 배열로 추론된다(1절 `a1`). `as const` 를 붙이거나 반환 타입을 명시해야 튜플이 된다. 레이블을 붙인 반환 타입(`[value: string, set: (v: string) => void]`)은 에디터 툴팁에 이름이 표시되어 순서 실수를 줄인다.

같은 타입이 연속하는 좌표·범위(`[start: number, end: number]`)는 컴파일러가 순서를 검증하지 못한다. 요소가 서로 다른 의미의 같은 원시 타입이면 객체나 브랜드 타입이 더 안전하다.

## 7. 점검표

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| 리터럴이 `(A \| B)[]` 로 추론됨 | 튜플 추론 근거 없음 | 타입 표기, `as const`, 튜플 형태 제약 |
| TS2556 스프레드 거부 | 스프레드 대상이 배열 타입 | 튜플로 선언하거나 rest 매개변수로 전달 |
| `map` 결과를 튜플에 대입 불가 | `map` 반환은 `U[]` | 제네릭 매핑된 타입 + 단언 헬퍼, 또는 요소별 호출 |
| 타입은 `string` 인데 값이 `undefined` | `pop`·`push`·`number` 인덱스 | `readonly` 튜플, `noUncheckedIndexedAccess` |
| TS4104 readonly 대입 거부 | 매개변수가 가변 배열 타입 | 매개변수를 `readonly T[]` 로 선언 |
| 인라인 매핑된 타입이 객체로 풀림 | `keyof` 대상이 타입 매개변수가 아님 | 제네릭 별칭으로 감싼다 |

## 참고

- TypeScript Handbook, Object Types (Tuple Types, readonly Tuple Types): https://www.typescriptlang.org/docs/handbook/2/objects.html
- TypeScript 3.0 릴리스 노트 (Tuples in rest parameters and spread expressions, Optional elements, Rest elements): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-0.html
- TypeScript 3.1 릴리스 노트 (Mapped types on tuples and arrays): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-1.html
- TypeScript 3.4 릴리스 노트 (readonly tuples, const assertions): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html
- TypeScript 4.0 릴리스 노트 (Variadic Tuple Types, Labeled Tuple Elements): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-0.html
- TypeScript 4.2 릴리스 노트 (Leading/Middle Rest Elements in Tuple Types): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-2.html
- TypeScript 5.0 릴리스 노트 (const Type Parameters): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html
- MDN, Spread syntax: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax
