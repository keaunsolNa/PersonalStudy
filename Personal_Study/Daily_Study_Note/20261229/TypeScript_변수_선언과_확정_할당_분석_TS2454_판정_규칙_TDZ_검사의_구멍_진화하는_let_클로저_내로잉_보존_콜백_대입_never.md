Notion 원본: https://www.notion.so/4455a06fd6d381b4a4ece10be1a86e7c

# TypeScript 변수 선언과 확정 할당 분석: TS2454 판정 규칙, TDZ 검사의 구멍, 진화하는 let 타입, 클로저 내로잉 보존 조건, 콜백 대입 후 never

> 2026-12-29 신규 주제 · 확장 대상: Javascript(스코프·클로저·호이스팅)

## 학습 목표

- 초기값 없는 `let` 에서 TS2454 가 나는 경로와 나지 않는 경로를 구분한다.
- 컴파일러가 잡는 TDZ 접근과 런타임까지 새는 TDZ 접근을 코드로 재현한다.
- 콜백 안에서 내로잉이 유지되는 조건을 `const`, `let`, 매개변수, 프로퍼티별로 판정한다.
- 콜백에서 대입한 변수가 `never` 로 좁혀지는 원인을 찾아 선언 방식을 바꾼다.

## 1. 선언 타입과 흐름 타입은 따로 움직인다

TypeScript 는 변수 하나에 두 가지 타입을 관리한다. 선언 타입은 변수에 넣을 수 있는 값의 범위이고, 흐름 타입은 특정 지점에서 읽었을 때 나올 값의 범위다. 대입문은 선언 타입으로 검사하고, 읽기는 흐름 타입으로 계산한다. 이 문서에 나오는 오류 대부분은 두 타입이 어긋나는 지점에서 생긴다.

확정 할당 분석(definite assignment analysis)은 흐름 타입 계산의 부산물이다. 초기값 없는 `let x: number` 는 선언 직후 "아직 할당되지 않음" 상태에서 시작한다. 읽는 지점까지 오는 모든 경로가 대입을 거쳤으면 통과하고, 하나라도 빠지면 TS2454 를 낸다. 아래 결과는 모두 TypeScript 7.1.2, `strict: true`, `target: es2022` 에서 확인했다.

```ts
declare const cond: boolean;

function partial() {
  let x: number;
  if (cond) { x = 1; }
  return x; // TS2454: Variable 'x' is used before being assigned.
}

function covered() {
  let x: number;
  if (cond) { x = 1; } else { throw new Error(); }
  return x; // 통과. throw 경로는 return 에 도달하지 않는다
}
```

선언 타입에 `undefined` 가 들어 있거나 타입이 `any` 이면 검사 자체가 없다. `let x: number | undefined; return x;` 는 오류가 아니다. 초기값을 빠뜨린 실수를 잡고 싶다면 선언 타입에 습관적으로 `| undefined` 를 붙이지 않아야 한다.

## 2. 경로별 판정: 반복문, switch, try

분석기는 조건식의 값을 거의 계산하지 않는다. 예외는 `true` 같은 리터럴 조건이다. 그래서 사람이 보기에 반드시 실행되는 코드도 경로가 빠졌다고 판정된다.

| 코드 형태 | 결과 | 이유 |
|---|---|---|
| `while (true) { x = 1; break; }` 뒤 읽기 | 통과 | 리터럴 `true` 는 무조건 진입으로 본다 |
| `for (const v of [1, 2]) { x = v; }` 뒤 읽기 | TS2454 | 0회 반복 경로가 있다 |
| 유니온 `"a" \| "b"` 를 전부 처리한 `switch` 뒤 읽기 | 통과 | 남은 타입이 `never` 라 빠지는 경로가 없다 |
| `string` 에 대한 `switch` 뒤 읽기 | TS2454 | 어느 case 에도 안 걸리는 경로가 있다 |
| `try { x = f(); } catch { }` 뒤 읽기 | TS2454 | 대입 전에 예외가 날 수 있다 |
| `try { x = f(); } catch { return 0; }` 뒤 읽기 | 통과 | 예외 경로가 함수를 빠져나간다 |

`try` 사례는 실무에서 자주 만난다. 빈 `catch` 로 예외를 삼키고 뒤에서 값을 쓰는 코드는 실제로 미할당 상태를 읽을 수 있으므로 오류가 정당하다. `let x = 0` 처럼 의미 없는 초기값으로 오류를 지우면 실패와 정상 0 이 섞인다. 실패 경로에서 반환하거나, 대입을 함수로 뽑아 `const` 로 받는 편이 낫다.

```ts
function weight(kind: "a" | "b"): number {
  switch (kind) {
    case "a": return 1;
    case "b": return 2;
  }
}
const w = weight("a"); // 미할당 상태가 존재하지 않는다
```

`const` 는 선언과 동시에 값을 가져야 하므로 확정 할당 문제가 처음부터 없다. 분기마다 다른 값을 넣는 `let` 은 작은 함수로 바꿀 수 있는지 먼저 본다.

## 3. 클로저가 끼면 검사가 느슨해진다

확정 할당 분석은 함수 하나의 흐름 안에서만 동작한다. 콜백 안의 대입은 바깥 흐름에 반영되지 않고, 콜백 안의 읽기는 바깥에서 이미 할당됐다고 가정한다. 두 방향의 오차가 서로 반대다.

```ts
declare function run(f: () => void): void;

function writeInCallback() {
  let x: number;
  run(() => { x = 1; });
  return x; // TS2454. run 이 콜백을 즉시 부르는지 알 수 없다
}

function readInCallback() {
  let x: number;
  const read = () => x; // 오류 없음
  x = 1;
  return read();
}
```

첫 번째는 과잉 보고다. `run` 이 동기 함수라면 실제로는 안전하다. 두 번째는 과소 보고다. `x = 1` 앞에서 `read()` 를 부르면 `undefined` 가 `number` 타입으로 흘러나오지만 컴파일러는 침묵한다.

첫 번째 경우에 쓰는 도구가 확정 할당 단언 `let x!: number` 다. 이 표기는 검사를 끄는 것이지 값을 보장하는 것이 아니다. `run` 이 나중에 비동기로 바뀌면 `undefined` 가 그대로 나온다. 콜백이 값을 돌려주도록 `run` 의 시그니처를 `<T>(f: () => T): T` 로 바꾸는 쪽이 근본적인 해결이다.

## 4. TDZ 검사는 같은 함수 안의 직접 접근만 잡는다

`let`, `const`, `class` 는 선언문이 실행될 때까지 접근하면 `ReferenceError` 가 나는 구간(TDZ)을 가진다. 컴파일러는 같은 흐름에서 선언보다 앞선 접근을 막는다.

```ts
function direct() {
  const y = z; // TS2448 + TS2454
  const z = 1;
  return y;
}

class A { static x = B.y; } // TS2449, TS2729
class B { static y = 1; }

function params(a = b, b = 1) { return a + b; } // TS2373
```

`typeof` 도 예외가 아니다. 선언되지 않은 식별자에 대한 `typeof q` 는 `"undefined"` 를 주지만, 뒤에 `let q` 가 있으면 TDZ 에 걸려 예외가 난다. 컴파일러도 TS2448 로 막는다.

함수를 한 겹 거치면 검사가 사라진다.

```ts
function viaClosure() {
  const get = () => z;
  const r = get(); // 컴파일 통과, 실행하면 ReferenceError
  const z = 1;
  return r;
}
```

콜백은 나중에 호출되는 것이 보통이라 컴파일러가 오류를 내면 정상 코드가 대량으로 막힌다. 그래서 의도적으로 놓아 준다. 같은 구조가 모듈 단위로 커지면 순환 import 문제가 된다. 두 모듈이 서로를 import 하고 한쪽이 최상위에서 상대의 `const` 를 쓰면, 파일 경계를 넘는 TDZ 라 `tsc` 는 알지 못하고 기동 시점에 `Cannot access 'X' before initialization` 이 난다.

`switch` 의 case 절도 함정이다. case 는 블록이 아니어서 `switch` 전체가 스코프 하나를 공유한다.

```ts
function shared(k: number) {
  switch (k) {
    case 0: let a = 1; return a;
    case 1: a = 2; return a; // 컴파일 통과
  }
}
shared(1); // ReferenceError: Cannot access 'a' before initialization
```

case 마다 중괄호를 두면 두 번째 `a` 가 선언되지 않은 이름이 되어 컴파일 단계에서 드러난다. ESLint 의 `no-case-declarations` 가 이 패턴을 잡는다.

## 5. var 는 다른 규칙을 따른다

`var` 는 함수 스코프이고 선언이 끌어올려진다. 블록 안에서 선언해도 밖에서 보이며, 확정 할당 검사는 똑같이 받는다.

```ts
function hoisted() {
  if (cond) { var s = "a"; }
  return s; // TS2454
}

function redeclare() {
  var a = 1;
  var a = "s"; // TS2403: 후속 선언의 타입이 같아야 한다
}
```

`let` 을 안쪽 블록에서 다시 선언하는 것은 가림(shadowing)이라 다른 타입이어도 허용된다. 타입이 다르면 바로 드러나지만 같은 타입이면 조용히 다른 변수를 고치게 된다. ESLint `no-shadow` 는 이 때문에 쓴다.

반복문 클로저의 차이는 실행 결과로 확인된다. `let` 은 반복마다 새 바인딩을 만들고 `var` 는 하나를 공유한다.

```ts
const byLet: (() => number)[] = [];
for (let i = 0; i < 3; i++) { byLet.push(() => i); }
byLet.map((f) => f()); // [0, 1, 2]

const byVar: (() => number)[] = [];
for (var j = 0; j < 3; j++) { byVar.push(() => j); }
byVar.map((f) => f()); // [3, 3, 3]
```

두 코드의 타입은 같으므로 `tsc` 는 차이를 알려 주지 않는다. TypeScript 7.1.2 에서는 `target: ES5` 가 제거되어(TS5108) `let` 을 `var` 로 내리는 다운레벨 변환 결과를 걱정할 일은 없어졌다.

## 6. 타입 표기 없는 let 은 대입에 따라 진화한다

표기도 초기값도 없는 `let x;` 는 `noImplicitAny` 아래에서 자동 타입이 된다. 읽을 때마다 마지막 대입에 맞는 타입이 나온다.

```ts
function evolving() {
  let x;
  x = 1;
  const a = x; // number
  x = "s";
  const b = x; // string
  return [a, b] as const; // readonly [number, string]
}
```

`let x = null` 로 시작해도 마찬가지다. `const arr = []` 도 `push` 한 원소를 모아 `(string | number)[]` 가 된다. 이 추적 역시 한 함수 안에서만 유효하다. 콜백에서 `arr.push(1)` 을 하면 TS7034 와 TS7005 가 나고 결과가 `any[]` 로 떨어진다.

변수 쪽은 더 위험하다. 다음 코드는 오류가 전혀 없지만 반환 타입이 틀린다.

```ts
function wrong() {
  let x;
  run(() => { x = 1; });
  return x; // 추론된 반환 타입: undefined. 실제 값은 1 일 수 있다
}
```

콜백에서 채울 변수에는 반드시 타입을 적는다. 진화 타입은 바로 아래 몇 줄에서 분기로 값을 정하는 정도에만 쓴다.

## 7. 콜백 안에서 내로잉이 유지되는 조건

좁혀진 변수를 콜백에서 읽을 때, 콜백이 실행되는 시점에 값이 바뀌었을 가능성이 있으면 내로잉은 버려진다. TypeScript 5.4 부터는 콜백을 만든 뒤 재대입이 없는 `let` 과 매개변수도 유지된다.

| 상황 | 콜백 안에서 | 근거 |
|---|---|---|
| `const x` 를 검사 | 유지 | 재대입 불가 |
| `let x`, 재대입 없음 | 유지 | 이후 대입이 없다 |
| `let x`, 콜백 생성 전에만 대입 | 유지 | 마지막 대입 뒤에 콜백이 생긴다 |
| `let x`, 콜백 생성 후 대입 | TS18048 | 실행 시점 값이 불확실 |
| 다른 콜백 안에서 `x = undefined` | TS18048 | 언제 실행될지 모른다 |
| `x ??= "d"` 뒤 화살표 함수 | 유지 | 이후 대입이 없다 |
| `x ??= "d"` 뒤 `function g() {}` 선언 | TS18048 | 함수 선언은 끌어올려져 먼저 호출될 수 있다 |
| 객체 프로퍼티 `o.v` | TS18048 | `readonly` 여도 유지되지 않는다 |

마지막 두 줄이 자주 걸린다. 함수 선언문을 화살표 함수로 바꾸는 것만으로 오류가 사라지는 이유가 호이스팅이다. 프로퍼티는 `readonly` 를 붙여도 소용없다. `readonly` 는 이 참조로 쓰지 못한다는 뜻일 뿐 다른 참조가 바꾸는 것을 막지 못하기 때문이다. 지역 `const` 로 꺼내면 해결된다.

```ts
function notify(o: { v?: string }) {
  const { v } = o;
  if (v) { run(() => { console.log(v.length); }); } // 통과
}
```

반대로 함수 호출은 같은 흐름의 내로잉을 무효화하지 않는다. `if (o.v) { run(() => {}); o.v.length; }` 는 통과한다. `run` 이 `o.v` 를 지우더라도 컴파일러는 모른다. 호출마다 내로잉을 버리면 거의 모든 코드가 막히므로 편의를 택한 결과이며, 건전성 구멍이다.

검사 결과를 변수에 담는 방식은 대상이 `const` 이거나 재대입이 없을 때만 동작한다. `const ok = x !== undefined; if (ok) { x.length; }` 에서 `x` 가 `const` 면 통과하고, 뒤에서 `x` 에 다시 대입하면 TS18048 이 난다. 가변 프로퍼티 `o.v` 도 TS18048 이다.

## 8. 콜백에서 대입했는데 never 가 되는 이유

3절의 "콜백 안의 대입은 바깥에 반영되지 않는다"가 내로잉과 만나면 이해하기 어려운 오류가 된다.

```ts
function findLast(items: string[]) {
  let found: string | null = null;
  items.forEach((item) => { found = item; });
  if (found !== null) {
    return found.length; // TS2339: Property 'length' does not exist on type 'never'
  }
  return 0;
}
```

선언 타입은 `string | null` 이지만 초기값 `null` 때문에 흐름 타입이 `null` 로 좁혀진다. `forEach` 안의 대입은 보이지 않으므로 검사 지점에서도 `null` 이고, `null` 을 제외하면 `never` 가 남는다. `never` 에 접근하지 않고 그대로 반환하면 오류 없이 반환 타입이 `null` 로 추론되어 더 위험하다.

해결책은 네 가지이고, 위쪽일수록 낫다.

1. `items.findLast(...)` 처럼 값을 돌려주는 메서드를 쓰고 `const` 로 받는다.
2. `for...of` 로 바꾼다. 반복문의 대입은 같은 흐름이라 `string | null` 이 된다.
3. 초기값 없이 `let found: string | undefined;` 로 선언한다. 대입 내로잉이 일어나지 않아 읽을 때 선언 타입 그대로다.
4. `let found = null as string | null;` 로 초기 내로잉을 피한다.

`await Promise.all(ids.map(async () => { user = ...; }))` 뒤에 `user` 를 읽는 코드도 같은 구조다. `Promise.all` 의 결과 배열을 구조 분해로 받으면 변수 공유 자체가 없어진다.

## 9. 적용 기준

기본은 `const` 다. 재대입이 없으면 확정 할당, TDZ 이후의 상태 변화, 클로저 내로잉 문제가 모두 줄어든다. `let` 이 필요하면 선언과 첫 대입 사이의 거리를 줄이고, 콜백이 대입하는 변수에는 타입을 명시한다.

| 증상 | 원인 | 조치 |
|---|---|---|
| TS2454 인데 콜백에서 대입함 | 콜백 흐름은 분석하지 않음 | 콜백이 값을 반환하게 변경 |
| `never` 에 프로퍼티 없음 | `null` 초기값 내로잉 | `for...of` 또는 값 반환 메서드 |
| 콜백에서만 TS18048 | 이후 재대입 또는 프로퍼티 | 지역 `const` 로 추출 |
| 컴파일은 되는데 기동 시 ReferenceError | 클로저 또는 순환 import 를 거친 TDZ | 초기화 순서 변경, 공통 모듈 분리 |
| case 절 변수에서 ReferenceError | switch 스코프 공유 | case 마다 중괄호 |

린트는 `prefer-const`, `no-var`, `no-shadow`, `no-case-declarations` 네 개면 이 문서의 함정 상당수를 막는다. `!` 확정 할당 단언은 프레임워크가 필드를 채우는 클래스처럼 이유를 설명할 수 있는 곳에만 남긴다.

## 참고

- TypeScript Handbook, Narrowing: https://www.typescriptlang.org/docs/handbook/2/narrowing.html
- TypeScript Handbook, Variable Declaration: https://www.typescriptlang.org/docs/handbook/variable-declarations.html
- TypeScript 5.4 Release Notes, Preserved Narrowing in Closures Following Last Assignments: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-4.html
- TypeScript issue #9998, Trade-offs in Control Flow Analysis: https://github.com/microsoft/TypeScript/issues/9998
- MDN, let 과 Temporal dead zone: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let
