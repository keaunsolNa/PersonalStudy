Notion 원본: https://www.notion.so/4215a06fd6d381b9aba1dcfaf55248fd

# TypeScript 타입 단언(as)의 의미론: 비교 가능성(comparable) 규칙, 객체 리터럴 단언과 satisfies 차이, 이중 단언, non-null·확정 할당 단언, 타입 가드로 대체하기

> 2026-11-23 신규 주제 · 확장 대상: TypeScript(타입 추론·타입 가드), Javascript(런타임 타입)

## 학습 목표

- `as` 단언이 통과하는 조건과 TS2352 가 나는 조건을 비교 가능성 규칙으로 구분한다
- 객체 리터럴에 붙인 `as`, 타입 주석, `satisfies` 가 누락·초과 프로퍼티를 각각 어떻게 처리하는지 컴파일 결과로 비교한다
- `!`(non-null 단언)과 `name!: string`(확정 할당 단언)이 끄는 검사와 런타임 결과를 재현한다
- 단언이 필요한 지점을 타입 서술어·단언 함수·스키마 검증으로 바꾼다

## 1. 단언은 변환이 아니라 검사 생략이다

`as` 는 Java 의 캐스트와 문법이 닮았지만 동작이 다르다. Java 의 `(Cfg) obj` 는 런타임에 `checkcast` 바이트코드가 실행되어 타입이 맞지 않으면 `ClassCastException` 이 난다. TypeScript 의 `obj as Cfg` 는 컴파일러에게 "이 표현식을 `Cfg` 로 취급하라" 고 지시할 뿐이고, 방출된 JavaScript 에는 흔적이 남지 않는다. 아래 코드를 TypeScript 7.0.2(`tsc --strict --target es2022`)로 컴파일해 Node.js 22 에서 실행했다.

```typescript
type Cfg = { port: number; host: string };
const raw: unknown = JSON.parse('{"port":"8080"}');
const cfg = raw as Cfg;
console.log(typeof cfg.port, cfg.host);
console.log(cfg.port.toFixed(0));
```

방출 결과의 해당 줄은 `const cfg = raw;` 이다. 실행하면 첫 `console.log` 는 `string undefined` 를 출력하고, 다음 줄에서 `TypeError: cfg.port.toFixed is not a function` 이 난다. 타입은 `port: number`, `host: string` 이라고 말하지만 실제 값은 문자열 `"8080"` 과 `undefined` 다. 에러는 단언한 줄이 아니라 값을 처음 사용하는 줄에서 나므로, 단언이 계층을 여러 개 건너 전달되면 원인 위치를 찾기 어렵다. 단언은 타입 검사기의 판단을 사람의 판단으로 덮어쓰는 연산이고, 그 판단이 틀렸을 때의 비용은 런타임이 치른다.

## 2. 통과 조건: 두 타입 중 한쪽이 다른 쪽과 비교 가능해야 한다

아무 타입으로나 단언할 수 있는 것은 아니다. 컴파일러는 원본 타입 `S` 와 대상 타입 `T` 가 "충분히 겹치는지" 검사하고, 겹치지 않으면 TS2352(`Conversion of type 'S' to type 'T' may be a mistake because neither type sufficiently overlaps with the other`)를 낸다. 겹침의 기준은 `S` 가 `T` 에 비교 가능(comparable)하거나 `T` 가 `S` 에 비교 가능한 것이다. 비교 가능성은 할당 가능성보다 조금 느슨한 관계로, 대략 "상위 타입으로 올리기(upcast)와 하위 타입으로 내리기(downcast)는 허용, 서로 무관한 타입은 거부" 로 이해하면 된다. 아래 표는 각 줄을 `tsc --strict --noEmit` 으로 검사한 결과다. `A = { a: string }`, `B = { a: string; b: number }`, `C = { c: boolean }` 이다.

| 단언 | 결과 | 이유 |
| --- | --- | --- |
| `"hello" as number` | TS2352 | 무관한 원시 타입 |
| `a as B` (A → B) | 통과 | B 가 A 에 할당 가능 (내리기) |
| `b as A` (B → A) | 통과 | 올리기 |
| `a as C` | TS2352 | `c` 가 A 에 없고 `a` 가 C 에 없음 |
| `a as B & C` | 통과 | `B & C` 는 A 의 하위 타입 |
| `u as string` (`string \| number`) | 통과 | 유니온 구성원으로 내리기 |
| `u as boolean` | TS2352 | 구성원 어느 것과도 무관 |
| `str as "GET" \| "POST"` | 통과 | `string` 에서 리터럴로 내리기 |
| `[1, 2] as [number, number]` | 통과 | 배열 리터럴을 튜플로 |
| `[1, 2, 3] as [number, number]` | TS2352 | 요소 개수 불일치 |
| `na as string[]` (`number[]`) | TS2352 | 요소 타입 무관 |
| `an as Dog` (Animal → Dog) | 통과 | 인터페이스 내리기 |
| `dt as RegExp` (Date) | TS2352 | 구조가 무관 |
| `fn as (x: number) => number` (`(x: string) => number`) | TS2352 | 매개변수 타입 무관 |
| `fn as () => number` | 통과 | 매개변수가 적은 함수는 할당 가능 |
| `E1.X as E2` | TS2352 | 서로 다른 enum |

의외의 결과도 있었다. `"GET" as "POST"`, `1 as 2`, `true as false` 는 모두 에러 없이 통과했다. 서로 다른 리터럴 타입이라 무관해 보이지만, 단언 검사에서는 표현식에서 추론된 리터럴 타입을 `string`·`number`·`boolean` 으로 넓힌 뒤 비교하기 때문에 "`string` 에서 `"POST"` 로 내리기" 로 처리된다. 리터럴을 넓혀 비교한다는 설명은 컴파일러 구현(`checker.ts` 의 단언 검사에서 `getWidenedType` 적용)에 근거한 것이고, 통과한다는 사실 자체는 위 실행으로 확인했다. 즉 리터럴 값에 다른 리터럴 타입을 단언하는 실수는 컴파일러가 잡아 주지 않는다.

## 3. 객체 리터럴에 붙인 단언은 누락과 초과를 모두 숨긴다

단언이 가장 자주, 그리고 가장 위험하게 쓰이는 곳은 객체 리터럴 뒤다. 같은 리터럴을 세 가지 방식으로 `Cfg` 에 맞춰 봤다.

```typescript
type Cfg = { port: number; host: string };
export const c1 = { port: 80 } as Cfg;
export const c2 = { port: 80 } satisfies Cfg;
export const c3: Cfg = { port: 80 };
export const c4 = { port: 80, host: "h", extra: 1 } as Cfg;
export const c5 = { port: 80, host: "h", extra: 1 } satisfies Cfg;
export const c6 = { port: "80", host: "h" } as Cfg;
```

| 선언 | 결과 |
| --- | --- |
| `c1` (`as`, `host` 누락) | 통과 |
| `c2` (`satisfies`, `host` 누락) | TS2741 `Property 'host' is missing` |
| `c3` (주석, `host` 누락) | TS2741 |
| `c4` (`as`, `extra` 초과) | 통과 |
| `c5` (`satisfies`, `extra` 초과) | TS2353 `Object literal may only specify known properties` |
| `c6` (`as`, `port` 가 문자열) | TS2352 |

`{ port: 80 }` 의 타입은 `{ port: number }` 이고 `Cfg` 는 그 하위 타입이므로 `c1` 은 2절의 "내리기" 로 통과한다. `host` 가 없는 객체가 `Cfg` 로 돌아다니게 된다. `c4` 는 "올리기" 로 통과하며, 주석이나 `satisfies` 에서는 동작하는 초과 프로퍼티 검사가 단언에서는 꺼진다. 오타로 `hots: "h"` 라고 쓴 프로퍼티도 그대로 지나간다는 뜻이다. `c6` 처럼 같은 이름의 프로퍼티가 무관한 타입일 때만 에러가 난다. 선언 방출로 확인한 추론 타입도 다르다. `c1` 은 `{ port: number; host: string }` 로, `satisfies` 를 쓴 값은 리터럴에서 추론된 타입 그대로 방출된다. 정리하면 "이 리터럴이 타입에 맞는지 검사해 달라" 는 의도에는 주석이나 `satisfies` 가 맞고, `as` 는 그 검사를 끄는 수단이다. 테스트 픽스처에서 `{} as User` 로 일부 필드만 채우는 패턴은 필드가 추가될 때 컴파일 에러로 알려 주지 않으므로, 필수 필드를 채우는 팩토리 함수에 `Partial<User>` 를 덮어쓰는 방식이 안전하다.

함수 인자에서도 같다. `takeCfg({ port: 1, host: "h", x: 1 })` 은 TS2353 이 나지만 `takeCfg({ port: 1, host: "h", x: 1 } as Cfg)` 는 통과했다.

## 4. 이중 단언은 2절의 검사까지 끈다

TS2352 메시지는 스스로 우회 방법을 알려 준다. `unknown` 은 모든 타입의 상위 타입이므로 `S → unknown` 은 올리기, `unknown → T` 는 내리기라서 둘 다 통과한다.

```typescript
export const e02 = "hello" as unknown as number;
export const e17 = a as any as C;
export const el = [1, "a"] as unknown as Array<{ id: number }>;
```

세 줄 모두 에러가 없었고, `el` 은 선언 파일에 `Array<{ id: number }>` 로 방출됐다. 이중 단언은 컴파일러가 가진 마지막 방어선을 끄는 것이므로 코드 리뷰에서 검색 대상으로 삼을 만하다. `as unknown as` 가 정당한 경우는 타입 정의가 틀린 외부 라이브러리를 임시로 보정하거나, 테스트에서 의도적으로 잘못된 입력을 만들 때 정도다. `as any as T` 보다 `as unknown as T` 가 나은 이유는 중간 단계에서 실수로 멈췄을 때 `unknown` 은 아무 연산도 허용하지 않아 바로 드러나기 때문이다.

## 5. non-null 단언과 확정 할당 단언

후위 `!` 는 표현식 타입에서 `null` 과 `undefined` 를 제거한다. `as NonNullable<T>` 의 축약이고 런타임 코드는 만들지 않는다.

```typescript
export function nn(m: Map<string, number>) {
  const v1 = m.get("k");
  const v2 = m.get("k")!;
  return { v1, v2 };
}
```

선언 방출 결과는 `{ v1: number | undefined; v2: number }` 다. 빈 `Map` 에서 `const v = m.get("x")!; console.log(v, v + 1)` 을 실행하면 `undefined NaN` 이 출력됐다. 예외도 없이 `NaN` 이 계산에 섞여 들어가므로 누락을 예외로 드러내려면 `!` 대신 값을 확인하고 던지는 헬퍼가 필요하다.

선언에 붙는 `!` 는 다른 기능이다. `strictPropertyInitialization` 과 "할당 전 사용" 검사를 끈다.

```typescript
export class K { name!: string; age: number; }
let late!: string;
export const useLate = () => late.length;
let late2: string;
console.log(late2);
```

`age` 에는 TS2564(`Property 'age' has no initializer and is not definitely assigned in the constructor`)가, `late2` 사용에는 TS2454(`Variable 'late2' is used before being assigned`)가 났고 `name!` 과 `late!` 에는 에러가 없었다. DI 컨테이너나 ORM 이 필드를 나중에 채우는 클래스(NestJS 엔티티·DTO)에서 흔히 쓰지만, 프레임워크가 채우지 않는 경로로 인스턴스가 만들어지면 타입은 `string` 인데 값은 `undefined` 인 상태가 된다.

## 6. 단언처럼 보이지 않는 단언

코드에 `as` 가 없어도 같은 효과를 내는 구조가 있다. 반환 타입에만 타입 매개변수가 나오는 제네릭 함수가 대표적이다.

```typescript
export function getJson<T>(text: string): T { return JSON.parse(text); }
export const j = getJson<Cfg>('{"port":"80"}');
```

에러 없이 컴파일된다. `JSON.parse` 의 반환 타입이 `any` 라서 `T` 에 그대로 대입되고, 호출자는 `getJson<Cfg>` 라고 적는 순간 검증 없이 `Cfg` 를 얻는다. `axios.get<T>`, `fetch(...).then(r => r.json() as Promise<T>)`, `document.querySelector<HTMLInputElement>(...)` 도 같은 구조다. 타입 인자가 인자 위치 어디에도 쓰이지 않으면 컴파일러가 추론할 근거가 없으므로, 그 타입 인자는 호출자가 적는 단언이다. 서버 응답처럼 프로세스 바깥에서 온 값은 이 지점에서 검증하지 않으면 1절의 상황이 된다.

`catch (e) { (e as Error).message }` 도 단언이다. JavaScript 는 아무 값이나 `throw` 할 수 있으므로 `e instanceof Error` 로 좁히는 쪽이 정확하다. 또 단언은 변수의 타입을 바꾸지 않는다. `(x as string).toUpperCase()` 다음 줄에서 `x.toUpperCase()` 를 쓰자 TS18046(`'x' is of type 'unknown'`)이 났다. 단언은 그 표현식 한 번에만 적용되고, 좁히기(narrowing)처럼 이후 흐름에 전파되지 않는다.

## 7. 단언을 검사로 바꾸기

단언이 필요한 이유는 대부분 "컴파일러는 모르지만 런타임에는 확인할 수 있는 사실" 이 있어서다. 그 확인을 코드로 쓰고 결과를 타입에 연결하는 수단이 타입 서술어(`x is T`)와 단언 함수(`asserts x is T`)다.

```typescript
function isCfg(x: unknown): x is Cfg {
  return typeof x === "object" && x !== null
    && typeof (x as Record<string, unknown>).port === "number"
    && typeof (x as Record<string, unknown>).host === "string";
}
function assertCfg(x: unknown): asserts x is Cfg {
  if (!isCfg(x)) throw new TypeError("invalid Cfg: " + JSON.stringify(x));
}
```

실행 결과 `isCfg(raw)` 는 `false`, `isCfg({ port: 1, host: "h" })` 는 `true` 였고, `assertCfg(raw)` 는 `invalid Cfg: {"port":"8080"}` 메시지로 던졌다. 1절에서 사용 지점까지 미뤄졌던 실패가 경계에서 드러난다. 가드 내부의 `x as Record<string, unknown>` 은 `object` 에서 프로퍼티를 읽기 위한 단언인데, 대상 타입의 값이 모두 `unknown` 이라 거짓 정보를 만들지 않는다. 단언의 범위를 가드 함수 안으로 가두고 바깥에서는 좁혀진 타입만 쓰는 구조다. 다만 서술어 함수의 본문이 실제로 그 타입을 보장하는지는 컴파일러가 검증하지 않으므로, 필드가 많으면 Zod 같은 스키마 라이브러리로 검증과 타입을 한 곳에서 유도하는 편이 유지보수에 유리하다.

| 상황 | 단언 | 대체 수단 |
| --- | --- | --- |
| 리터럴이 타입에 맞는지 확인 | `{...} as T` | `satisfies T` 또는 타입 주석 |
| 외부 입력(JSON, 폼, 환경 변수) | `as T`, `get<T>()` | 스키마 검증, 단언 함수 |
| `Map.get`, `find` 결과 | `!` | 확인 후 `throw` 하는 헬퍼, `??` 기본값 |
| 유니온 분기 | `as Member` | 판별 프로퍼티, `in`, `instanceof` |
| 리터럴 타입 유지 | `as "GET"` | `as const`, `satisfies` |

## 8. as const 와 꺾쇠 문법

`as const` 는 이름만 비슷하고 성격이 다르다. 대상 타입을 사람이 지정하지 않고, 리터럴 표현식을 가장 좁은 `readonly` 타입으로 추론하게 한다. `{ m: "GET", list: [1, 2] } as const` 는 `{ readonly m: "GET"; readonly list: readonly [1, 2] }` 로 방출됐다. 값과 타입이 어긋날 여지가 없으므로 2~4절의 위험이 없다. 리터럴이 아닌 표현식에는 쓸 수 없어서 `sv as const`(`sv: string`)는 TS1355 가 났다.

단언의 옛 문법 `<Cfg>raw` 는 `.tsx` 파일에서 JSX 태그와 구분되지 않아 쓸 수 없다. 프로젝트 전체에서 `as` 로 통일하는 것이 일반적이다.

## 9. 린트로 통제하기

컴파일러 옵션에는 단언을 금지하는 스위치가 없으므로 통제는 typescript-eslint 규칙으로 한다. `consistent-type-assertions` 는 문법을 `as` 로 통일하고 `objectLiteralTypeAssertions: "never"` 옵션으로 3절의 객체 리터럴 단언을 막는다. `no-non-null-assertion` 은 후위 `!` 를, `no-unnecessary-type-assertion` 은 타입을 바꾸지 않는 단언을, `no-unsafe-type-assertion` 은 더 좁은 타입으로 내리는 단언을 보고한다. 규칙 이름과 옵션은 typescript-eslint 문서 기준이며 이번에 실행해 검증하지는 않았다. 기존 코드베이스에 한꺼번에 적용하기 어렵다면 API 클라이언트·설정 로더처럼 외부 입력이 들어오는 디렉터리부터 `error` 로 올리고 나머지는 `warn` 으로 두는 순서가 현실적이다.

## 참고

- TypeScript Handbook, Everyday Types (Type Assertions, Non-null Assertion Operator): https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions
- TypeScript Handbook, Narrowing (Using type predicates): https://www.typescriptlang.org/docs/handbook/2/narrowing.html#using-type-predicates
- TypeScript 2.0 릴리스 노트 (Non-null assertion operator): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-0.html
- TypeScript 2.7 릴리스 노트 (Definite Assignment Assertions): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-7.html
- TypeScript 3.7 릴리스 노트 (Assertion Functions): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html
- TypeScript 4.9 릴리스 노트 (The satisfies Operator): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html
- typescript-eslint, consistent-type-assertions: https://typescript-eslint.io/rules/consistent-type-assertions/
- typescript-eslint, no-unsafe-type-assertion: https://typescript-eslint.io/rules/no-unsafe-type-assertion/
