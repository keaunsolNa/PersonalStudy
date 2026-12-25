Notion 원본: https://www.notion.so/4415a06fd6d3811a97ffcd373780bc19

# TypeScript 옵셔널 체이닝과 널 병합: 단락 평가 범위, ?? 와 || 의 결과 타입, 진릿값 내로잉의 falsy 구멍, 항상 참·항상 널 검사(TS2869·TS2872·TS2774)

> 2026-12-25 신규 주제 · 확장 대상: TypeScript(strictNullChecks·내로잉), Javascript(연산자·형 변환)

## 학습 목표

- `?.` 의 단락 평가가 어디까지 이어지고 괄호와 `!` 가 이를 어떻게 바꾸는지 타입과 실행 결과로 대조한다.
- `??`, `||`, `&&` 의 결과 타입에서 어떤 값이 제거되고 어떤 falsy 리터럴이 남는지 계산한다.
- 진릿값 검사가 `string`, `number`, `unknown` 을 좁히지 못하는 분기를 `.d.ts` 출력으로 확인한다.
- TS2869, TS2871, TS2872, TS2774, TS2801 이 잡는 실수와 잡지 못하는 실수를 구분한다.

## 1. 옵셔널 체이닝은 체인 전체를 단락시킨다

`a?.b.c` 에서 `a` 가 `null` 이나 `undefined` 이면 `.b` 뿐 아니라 뒤에 이어진 `.c` 와 호출 인자까지 평가되지 않는다. 결과는 언제나 `undefined` 이고, `a` 가 `null` 이어도 `null` 이 나오지 않는다. 아래 타입은 TypeScript 7.1.2 `--strict --declaration` 출력이다.

```typescript
type User = { name: string; age?: number; addr?: { city?: string; zip: string }; hook?: () => number };
declare const u: User | undefined;

export const a1 = u?.name;              // string | undefined
export const a2 = u?.addr?.zip.length;  // number | undefined
export const a3 = u?.hook?.();          // number | undefined
export const a5 = u?.addr!.zip;         // string | undefined
```

`a2` 에서 `zip` 뒤에는 `?.` 를 붙이지 않았다. `zip` 은 필수 프로퍼티라 `addr` 이 있으면 반드시 있고, `addr` 이 없으면 `.length` 까지 도달하지 않는다. 모든 점에 `?.` 를 붙이는 습관은 "이 값은 없을 수 있다"는 거짓 정보를 코드에 남긴다. 실제로 없을 수 있는 자리에만 붙이면 스키마가 바뀌었을 때 컴파일러가 새로 필요한 자리를 알려 준다.

단락 범위는 괄호에서 끊긴다.

```typescript
(u?.addr).zip;
// error TS2532: Object is possibly 'undefined'.
```

```javascript
let calls = 0; const o = null;
console.log(o?.a.b.c(calls++), calls);   // undefined 0   (인자도 평가되지 않음)
(o?.a).b;                                // TypeError: Cannot read properties of undefined (reading 'b')
```

괄호로 감싸면 `u?.addr` 이 하나의 완결된 식이 되고, 그 결과인 `undefined` 에 다시 접근한다. 타입 검사기도 같은 규칙으로 판단한다. 반면 `u?.addr!.zip` 의 `!` 는 체인을 끊지 않는다. `!` 는 `addr` 의 `undefined` 만 지우고, `u` 가 없을 때의 단락은 그대로 남아 결과가 `string | undefined` 다.

`?.()` 는 "값이 `null`·`undefined` 이면 호출하지 않는다"는 뜻이지 "함수가 아니면 건너뛴다"는 뜻이 아니다. `({ a: 1 }).a?.()` 는 실행 중 `is not a function` TypeError 를 낸다.

## 2. 쓸 수 없는 자리와 우선순위

옵셔널 체인은 읽기 식이라 대입의 왼쪽에 올 수 없다. 단락되면 대입할 위치가 없기 때문이다.

| 코드 | 결과 |
|---|---|
| `mu?.name = "x"` | TS2779 |
| `new a?.x()` | TS1209 |
| `` a?.b`x` `` | TS1358 |
| `delete u?.name` (필수 프로퍼티) | TS2790 |
| `delete u?.age` (옵셔널 프로퍼티) | 허용 |
| `mb \|\| "a" ?? "b"` | TS5076, 괄호 필요 |

비교 연산과 섞을 때는 결과가 `undefined` 인 경우를 따져야 한다. `u?.age > 3` 은 TS18048 로 거부된다. JavaScript 로는 `undefined > 3` 이 `false` 라 조용히 지나가는 코드다. 등호 비교 `u?.age === 3` 은 허용되고, 이때는 다음 절의 내로잉까지 얻는다.

낮은 타깃으로 컴파일하면 임시 변수를 쓰는 조건식이 된다. `--target es2015` 출력에서 `a?.b.c ?? 1` 은 `(_b = a === null || a === void 0 ? void 0 : a.b.c) !== null && _b !== void 0 ? _b : 1` 로 바뀌었다. 검사가 `=== null || === void 0` 이라는 점이 핵심이다. `0`, `""`, `false` 는 단락 조건이 아니다.

## 3. ?? 와 || 는 제거하는 값이 다르다

`??` 는 왼쪽 타입에서 `null` 과 `undefined` 만 제거한다. `||` 는 falsy 로 확정되는 리터럴까지 제거하고, `&&` 는 반대로 falsy 일 수 있는 부분만 남긴다.

```typescript
declare const n: number | null | undefined;
declare const s: string | undefined;
declare const b: boolean | undefined;
declare const lit: 0 | 1 | "" | "x" | null;

export const c2 = n || 10;        // number
export const c4 = b || "no";      // string | true
export const c5 = b ?? "no";      // string | boolean
export const c6 = lit || "z";     // string | 1
export const c7 = lit ?? "z";     // string | 0 | 1
export const c8 = lit && "z";     // string | 0 | null
export const c9 = n && "pos";     // string | 0 | null | undefined
export const c10 = s && s.length; // number | "" | undefined
```

`c4` 에서는 `false` 가 사라지고 `c5` 에는 남는다. `boolean` 은 `true | false` 유니온이라 falsy 절반을 정확히 떼어 낼 수 있다. `number` 는 `0` 과 `NaN` 을 뺀 타입을 표현할 수 없어 `n || 10` 의 타입은 그냥 `number` 다. 타입이 같아 보여도 값은 다르다.

```javascript
console.log(0 || 10, 0 ?? 10);          // 10 0
console.log("" || "d", "" ?? "d");      // d (빈 문자열)
console.log(NaN ?? 1, false ?? true);   // NaN false
```

할인율 `0`, 빈 비고, 꺼진 플래그 `false` 처럼 falsy 값이 유효한 입력이면 `||` 기본값은 버그다. 컴파일러는 이를 알려 주지 않는다. `n || 10` 은 타입상 정상이기 때문이다. 기본값에는 `??` 를 쓰고, `||` 는 "빈 문자열도 없는 것으로 친다"처럼 falsy 전체를 버리려는 의도가 있을 때만 쓴다. `??` 는 `NaN` 을 걸러내지 않으므로 숫자 파싱 결과에는 `Number.isNaN` 검사가 따로 필요하다.

`c10` 의 `number | "" | undefined` 는 `&&` 를 조건부 값으로 쓸 때 falsy 값이 새어 나온다는 표시다. JSX 에서 `{count && <List/>}` 가 화면에 `0` 을 찍는 현상과 원인이 같다. `count > 0 && ...` 로 왼쪽을 `boolean` 으로 만들면 해결된다.

## 4. 진릿값 내로잉은 거짓 분기에서 새어 나간다

`if (x)` 는 참 분기에서 `null` 과 `undefined` 를 지운다. 거짓 분기에서는 `x` 가 `null` 이라고 단정할 수 없다. 각 분기의 `x` 를 객체에 담아 `.d.ts` 로 출력한 결과를 정리하면 다음과 같다.

| 선언 타입 | `if (x)` 참 | 거짓 |
|---|---|---|
| `string \| number \| null` | `string \| number` | `string \| number \| null` |
| `0 \| 1 \| 2 \| null` | `1 \| 2` | `0 \| null` |
| `bigint \| boolean \| undefined` | `bigint \| true` | `bigint \| false \| undefined` |
| `string[] \| undefined` (`x?.length` 검사) | `string[]` | `string[] \| undefined` |
| `unknown` | `{}` | `unknown` |

리터럴 유니온은 값 단위로 나눌 수 있어 정확히 갈라진다. `string` 은 거짓 분기에 그대로 남는다. 빈 문자열이 거기로 가기 때문이다. `if (!x) return "값 없음"` 뒤에서 `x` 를 `null` 로 취급하는 코드가 타입 오류를 내는 이유가 이것이고, 오류 메시지는 빈 문자열 처리를 빠뜨렸다는 신호로 읽어야 한다.

값의 존재 여부가 관심사면 `x == null` 또는 `x != null` 을 쓴다. `number | null | undefined` 에 `x == null` 을 쓰면 참 분기가 `null | undefined`, 거짓 분기가 `number` 로 깨끗하게 갈린다. `unknown` 에서는 `x != null` 의 참 분기가 `{}`, 거짓 분기가 `null | undefined` 다. `==` 를 금지하는 린트 규칙을 쓰더라도 `== null` 만은 예외로 두는 설정이 흔하다.

검사 결과를 변수에 담아도 내로잉은 이어진다. `const ok = x !== undefined; if (ok) return x.length;` 와 `const ok = !!x` 형태 모두 통과한다. 조건식 별칭은 `const` 이고 `x` 가 재대입되지 않는 매개변수나 `const` 일 때만 작동한다.

## 5. 옵셔널 체인도 뿌리 변수를 좁힌다

체인의 결과가 `undefined` 가 아님을 확인하면, 체인이 단락되지 않았다는 뜻이므로 앞쪽 객체도 존재한다.

```typescript
export function t7(x: User | undefined) {
  if (x?.age === 3) { return x.age; }   // x: User, x.age: 3
  return x;                             // User | undefined
}
export function t8(x: User | undefined) {
  if (x?.age !== undefined) { return x.age; }  // x: User, x.age: number
  return x;                                    // User | undefined
}
export function t7b(x: User | undefined, y: number | undefined) {
  if (x?.age === y) { return x; }       // User | undefined (좁혀지지 않음)
  return x;
}
```

`t7b` 가 좁혀지지 않는 이유는 `y` 도 `undefined` 일 수 있어서다. 둘 다 `undefined` 이면 조건이 참이면서 `x` 가 없다. 비교 상대의 타입에 `undefined` 가 없어야만 뿌리가 좁혀진다. `typeof x?.age === "number"` 와 `x?.d instanceof Date` 도 같은 원리로 `x` 를 좁힌다.

부정 비교는 방향을 착각하기 쉽다. `if (x?.age !== 3) { x.name }` 은 TS18048 이다. `x` 가 `undefined` 여도 `undefined !== 3` 이 참이라 분기에 들어온다. 권한 검사에서 `if (user?.role !== "admin")` 안쪽을 "로그인했지만 관리자가 아닌 사용자"로 여기면 비로그인 사용자를 놓친다.

클로저 안에서는 프로퍼티 내로잉이 풀린다. `o.v ||= []; const f = () => o.v.length;` 는 화살표 함수 안에서 TS18048 이 난다. 함수가 나중에 불릴 때까지 `o.v` 가 유지된다는 보장이 없기 때문이다. `const v = (o.v ??= []);` 처럼 지역 상수로 받으면 해결된다.

## 6. 논리 대입 연산자

`x ??= v` 는 `x` 가 `null`·`undefined` 일 때만 대입하고, 대입 뒤 `x` 의 타입에서 `undefined` 가 빠진다.

```typescript
let as1: string | undefined = undefined as string | undefined;
as1 ??= "a";
export const r = as1;                    // string

function push(o: { v?: number[] }) {
  (o.v ??= []).push(1);                  // 통과
  o.v.push(2);                           // 통과: o.v 는 number[]
}
```

`x = x ?? v` 와 달리 이미 값이 있으면 대입 자체가 일어나지 않는다. setter 가 있는 객체에서 확인하면 값이 있을 때 `x.v ??= 5` 는 setter 를 호출하지 않았고, `x.v &&= 6` 은 호출했다. 프록시나 반응형 상태에서 불필요한 갱신 알림을 막는 차이가 된다.

## 7. 단언 ! 과 배열 필터

`x!` 는 `NonNullable<T>` 로 바꾸는 타입 전용 표기이고 실행 코드에는 남지 않는다. 제네릭 `T` 에 대해 `x!` 는 `NonNullable<T>`, `x ?? 1` 은 `number | NonNullable<T>` 로 출력된다. `let zz: string;` 을 대입 전에 읽으면 TS2454 지만, 선언에 `let zy!: string` 처럼 `!` 를 붙이면 검사가 꺼진다. 초기화가 프레임워크에서 일어나는 필드에만 써야 한다.

배열에서 `undefined` 를 걸러낼 때 조건식 모양에 따라 결과 타입이 달라진다.

```typescript
declare const xs: (string | undefined)[];
xs.filter(s => s != null).map(s => s.length);  // 통과
xs.filter(s => !!s).map(s => s.length);        // TS18048
xs.filter(Boolean).map(s => s.length);         // TS18048
```

`s != null` 은 "참이면 `string`, 거짓이면 `undefined`"가 정확히 성립해 타입 술어가 추론된다. `!!s` 는 빈 문자열이 거짓으로 가므로 술어의 거짓 쪽 의미가 깨져 추론되지 않는다. 4절의 표에서 거짓 분기에 `string` 이 남는 것과 같은 이유다.

## 8. 항상 참이거나 항상 널인 검사

TypeScript 5.6 부터 문법만 보고 결과가 정해지는 검사를 오류로 만든다.

```typescript
declare const name: string; declare const mb: string | undefined;
(name + "x") ?? "a";      // TS2869: Right operand of ?? is unreachable because the left operand is never nullish.
!mb ?? "a";               // TS2869
mb === "a" ?? "b";        // TS2869
null ?? "a";              // TS2871: This expression is always nullish.
if (/a/) { }              // TS2872: This kind of expression is always truthy.

declare function chk(): boolean;
if (chk) { }              // TS2774: This condition will always return true since this function is always defined.
async function p(): Promise<boolean> { return true; }
if (p()) { }              // TS2801: This condition will always return true since this 'Promise<boolean>' is always defined.
```

`!mb ?? "a"` 와 `mb === "a" ?? "b"` 는 우선순위 착각이다. `??` 가 `!`, `===`, `+` 보다 약하게 묶이므로 의도는 `!(mb ?? "a")`, `(mb ?? "b") === "a"` 쪽이었을 가능성이 높다. TS2801 은 `await` 누락을 잡는다. 권한 확인 함수가 비동기로 바뀌었는데 호출부에 `await` 를 안 붙이면 모든 요청이 통과하므로 가치가 크다.

검사 범위에는 한계가 있다. `declare const nn: string; nn ?? "a"` 는 타입상 `null` 이 될 수 없는데도 오류가 없다. TS2869 는 식의 구문 형태로 판단하고, 선언된 타입은 외부 데이터 때문에 틀릴 수 있다고 보아 봐준다. 타입 기준으로 불필요한 검사까지 잡으려면 typescript-eslint 의 `no-unnecessary-condition` 이 필요하다.

`strictNullChecks` 를 끄면 이 문서의 내용이 대부분 사라진다. 같은 파일을 `--strictNullChecks false` 로 출력하면 `u?.name` 이 `string`, `n && "pos"` 가 `string` 으로 나온다. 런타임 동작은 같고 경고만 없어진다.

## 9. 진단 요약

| 증상 | 원인 | 해결 |
|---|---|---|
| 값 `0`·`""`·`false` 가 기본값으로 바뀜 | `\|\|` 는 falsy 전체를 버림 | `??` 사용 |
| TS2532 `(a?.b).c` | 괄호가 단락 범위를 끊음 | 괄호 제거 |
| `if (!x)` 뒤 `x` 에 `string` 이 남음 | 빈 문자열이 거짓 분기로 감 | `x == null` 검사 |
| `x?.role !== "a"` 안에서 TS18048 | `x` 가 없을 때도 참 | `x &&` 조건 추가 또는 먼저 반환 |
| `x?.k === y` 후 좁혀지지 않음 | `y` 에 `undefined` 포함 | `y` 를 먼저 좁힘 |
| `filter(Boolean)` 뒤 `undefined` 잔존 | 타입 술어가 아님 | `filter(s => s != null)` |
| 화면에 `0` 출력 | `count && ...` 이 `0` 을 반환 | `count > 0 && ...` |
| TS2801 | `await` 누락 | `await` 추가 |
| 콜백 안에서 내로잉 해제 | 프로퍼티는 변경 가능 | 지역 `const` 로 받기 |

## 참고

- TypeScript Handbook, Narrowing (Truthiness narrowing): https://www.typescriptlang.org/docs/handbook/2/narrowing.html
- TypeScript 3.7 Release Notes (Optional Chaining, Nullish Coalescing, uncalled function checks): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html
- TypeScript 5.5 Release Notes (Inferred Type Predicates): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-5.html
- TypeScript 5.6 Release Notes (Disallowed Nullish and Truthy Checks): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-6.html
- TSConfig Reference, strictNullChecks: https://www.typescriptlang.org/tsconfig/strictNullChecks.html
- ECMAScript Language Specification, Optional Chains: https://tc39.es/ecma262/#sec-optional-chains
- typescript-eslint, no-unnecessary-condition: https://typescript-eslint.io/rules/no-unnecessary-condition/
