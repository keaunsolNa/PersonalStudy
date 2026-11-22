Notion 원본: https://www.notion.so/4205a06fd6d38149bc6de8980f18bc37

# TypeScript 객체 키 열거의 타입: Object.keys 가 string[] 인 이유, 구조적 타이핑과 열린 객체, for...in·Object.entries·fromEntries 타이핑과 안전한 헬퍼 설계

> 2026-11-22 신규 주제 · 확장 대상: Javascript(객체 순회), TypeScript(구조적 타이핑·keyof)

## 학습 목표

- 표준 라이브러리의 `Object.keys`·`entries`·`fromEntries` 선언을 읽고 반환 타입이 넓게 잡힌 근거를 서브타입 객체로 재현한다
- `for...in` 변수의 타입 규칙과 TS7053 이 발생하는 지점을 구분하고, 바깥 변수 선언으로 우회했을 때 생기는 런타임 오류를 확인한다
- 키 집합이 닫혀 있다고 말할 수 있는 경우(`as const` 객체, 키 배열 원본, `Map`)를 골라 단언 없이 순회한다
- `fromEntries` 가 잃어버리는 키 정보를 제네릭 래퍼로 복원하고, 숫자·심벌·열거 불가·상속 프로퍼티가 열거 결과와 `keyof` 사이에 만드는 차이를 표로 정리한다

## 1. 선언부터 읽기

`Object.keys` 의 반환 타입이 `(keyof T)[]` 가 아니라는 점은 TypeScript 를 쓰면서 가장 자주 부딪히는 불편 중 하나다. 선언은 다음과 같다. TypeScript 7.0.2 에 포함된 lib 파일에서 그대로 옮겼다.

```typescript
// lib.es5.d.ts
keys(o: object): string[];

// lib.es2015.core.d.ts
keys(o: {}): string[];

// lib.es2017.object.d.ts
values<T>(o: { [s: string]: T; } | ArrayLike<T>): T[];
values(o: {}): any[];
entries<T>(o: { [s: string]: T; } | ArrayLike<T>): [string, T][];
entries(o: {}): [string, any][];

// lib.es2019.object.d.ts
fromEntries<T = any>(entries: Iterable<readonly [PropertyKey, T]>): { [k: string]: T; };
fromEntries(entries: Iterable<readonly any[]>): any;
```

`keys` 에는 제네릭이 아예 없다. 인자의 타입이 무엇이든 결과는 `string[]` 이다. ES2015 선언이 `object` 대신 `{}` 를 받는 것은 ES2015 부터 원시값을 넘겨도 예외 없이 객체로 변환되기 때문이며, 실제로 `Object.keys(123)` 은 `--target es2022` 에서 오류 없이 통과했다. `values` 와 `entries` 는 값 타입 `T` 를 추론하지만 키는 여전히 `string` 이다. 이 선언들은 실수로 넓게 잡힌 것이 아니라 타입 시스템의 성질에서 나온 결론이다.

## 2. 타입은 하한이지 전체 목록이 아니다

TypeScript 의 객체 타입은 "이 프로퍼티들이 최소한 있다" 를 말할 뿐 "이것만 있다" 를 말하지 않는다. `{ id: number; name: string }` 타입의 변수에는 프로퍼티가 더 많은 객체를 넣을 수 있다. 그러므로 `keyof User` 는 컴파일러가 아는 키의 목록이고, `Object.keys` 는 런타임 객체가 실제로 가진 키의 목록이다. 둘이 같다는 보장이 없다. 반환 타입을 `(keyof T)[]` 로 단언했을 때 어떤 일이 생기는지 실행해 보았다.

```typescript
interface User { id: number; name: string }

function describe(o: User): string {
	const parts: string[] = [];
	for (const k of Object.keys(o) as (keyof User)[]) {
		const v: string | number = o[k];
		parts.push(typeof v === "number" ? v.toFixed(0) : v.toUpperCase());
	}
	return parts.join(",");
}

const admin = { id: 2, name: "lee", roles: ["a", "b"], active: true };
console.log(Object.keys(admin));
console.log(describe(admin));
```

`tsc --noEmit --strict` 는 오류 없이 통과했다. `admin` 은 `id` 와 `name` 을 가졌으니 `User` 에 할당 가능하고, 변수를 거쳐 넘겼기 때문에 초과 프로퍼티 검사도 적용되지 않는다. 실행 결과는 다음과 같다.

```text
[ 'id', 'name', 'roles', 'active' ]
TypeError: v.toUpperCase is not a function
```

단언 때문에 컴파일러는 `k` 가 `"id" | "name"` 이라고 믿었고, `o[k]` 는 `string | number` 라고 믿었다. 실제로는 `k` 가 `"roles"` 인 반복에서 `v` 에 배열이 들어왔고, `number` 가 아니니 `string` 으로 좁혀진 분기에서 `toUpperCase` 를 호출하다 죽었다. `Object.keys` 가 `(keyof T)[]` 를 반환하도록 선언되어 있었다면 이 코드는 단언 한 줄 없이 같은 오류를 냈을 것이다. `string[]` 반환은 이 경로를 컴파일 단계에서 막는 장치다.

## 3. for...in 의 변수 타입과 TS7053

`for...in` 도 같은 원칙을 따른다. 순회 대상이 구체 타입이면 변수는 `string` 이고, 타입 매개변수 `T` 이면 `Extract<keyof T, string>` 이다.

```typescript
interface Point { x: number; y: number }

function scale(p: Point, f: number): Point {
	const out = { ...p };
	for (const k in p) {
		out[k] = p[k] * f;
	}
	return out;
}
```

```text
a2.ts(6,3): error TS7053: Element implicitly has an 'any' type because expression of type 'string' can't be used to index type '{ x: number; y: number; }'.
  No index signature with a parameter of type 'string' was found on type '{ x: number; y: number; }'.
```

`k` 가 `string` 이라 `Point` 를 인덱싱할 수 없다는 TS7053 이 대입 좌변과 우변 양쪽에서 났다(첫 번째만 옮겼다). 제네릭 함수 안에서 `T extends Point` 인 `p` 를 순회하면 `p[k]` 인덱싱은 허용되지만 그 값을 `number` 에 넣는 순간 `TS2322: Type 'T[Extract<keyof T, string>]' is not assignable to type 'number'` 가 난다. `T` 가 프로퍼티가 더 많은 서브타입일 수 있음을 반영한 결과다.

흔히 권장되는 우회는 루프 바깥에 변수를 미리 선언하는 것이다. `for...in` 의 왼쪽이 이미 선언된 변수이면 컴파일러는 그 변수의 타입을 그대로 받아들인다.

```typescript
let key: keyof Point;
function scale3(p: Point, f: number): Point {
	const out = { ...p };
	for (key in p) { out[key] = p[key] * f; }
	return out;
}
const p3 = { x: 1, y: 2, label: "origin" };
console.log(scale3(p3, 10));
```

오류 없이 컴파일되지만 이것은 단언의 다른 표기일 뿐이다. `label` 이 딸린 객체를 넘겨 실행한 출력은 `{ x: 10, y: 20, label: NaN }` 이었다. 문자열에 10 을 곱한 값이 `Point` 라는 타입 아래 조용히 들어갔다. 예외조차 나지 않으므로 2절의 경우보다 찾기 어렵다.

## 4. entries 와 values 가 값 타입을 추론하는 조건

`entries` 의 첫 번째 오버로드는 인자가 `{ [s: string]: T }` 에 할당 가능할 때 선택된다. 여기서 타입 별칭으로 만든 객체 타입과 인터페이스가 갈린다. 아래 단언은 모두 `tsc --noEmit --strict --target es2022` 를 통과했다.

```typescript
type Equal<A, B> = (<T>() => T extends A ? 1 : 2) extends (<T>() => T extends B ? 1 : 2) ? true : false;

interface User { id: number; name: string }
declare const u: User;
const e1 = Object.entries(u);
const t1: Equal<typeof e1, [string, any][]> = true;

type UserT = { id: number; name: string };
declare const ut: UserT;
const e1b = Object.entries(ut);
const t1b: Equal<typeof e1b, [string, string | number][]> = true;
```

타입 별칭과 객체 리터럴 타입은 암묵적 인덱스 시그니처를 가진 것으로 취급되어 `{ [s: string]: T }` 에 할당되고, `T` 는 프로퍼티 값들의 유니온으로 추론된다. 인터페이스는 선언 병합으로 나중에 프로퍼티가 추가될 수 있어 암묵적 인덱스 시그니처가 인정되지 않는다. 그래서 두 번째 오버로드로 떨어지고 값이 `any` 가 된다. `any` 는 이후의 모든 검사를 꺼 버리므로 인터페이스 객체에 `Object.entries` 를 쓸 때는 결과를 바로 쓰지 말고 값 타입을 명시해야 한다.

## 5. 키 집합이 닫혀 있다고 말할 수 있는 경우

단언이 위험한 이유는 객체의 출처를 모르기 때문이다. 반대로 객체를 그 자리에서 만들었고 다른 곳에서 대체될 수 없다면 키 집합은 닫혀 있다. 모듈 최상위의 `as const` 객체가 대표적이다.

```typescript
const STATUS_LABEL = { draft: "작성중", submitted: "상신", approved: "승인" } as const;
type Status = keyof typeof STATUS_LABEL;
const STATUSES = Object.keys(STATUS_LABEL) as Status[];
```

이 단언은 참이다. `STATUS_LABEL` 은 `const` 바인딩이고 리터럴로 초기화되었으며, 타입이 값에서 유도되었으므로 타입과 런타임 키가 어긋날 경로가 없다. 단언을 한 곳에 모으고 이후 코드는 `STATUSES` 만 쓰게 하면 된다. 단언 자체를 없애려면 방향을 뒤집어 키 배열을 원본으로 삼는다.

```typescript
const STATUS_LIST = ["draft", "submitted", "approved"] as const;
type Status2 = (typeof STATUS_LIST)[number];
const LABEL2: Record<Status2, string> = { draft: "작성중", submitted: "상신", approved: "승인" };
for (const s of STATUS_LIST) { const l: string = LABEL2[s]; }
```

`Record<Status2, string>` 주석 덕분에 키가 빠지면 컴파일 오류가 나고, 순회는 배열에서 하므로 `Object.keys` 가 필요 없다.

키와 값의 대응이 런타임에 늘고 주는 경우에는 `Map` 이 맞는 자료구조다. `Map<K, V>` 는 키 타입을 타입 인수로 직접 들고 있고 프로토타입이나 구조적 서브타이핑이 끼어들 여지가 없다. `new Map<Status, number>(...)` 에서 `for (const [k, v] of m)` 의 `k` 는 `Status`, `[...m.keys()]` 는 `Status[]` 로 추론되었다.

## 6. 받은 객체를 다루는 헬퍼

매개변수로 받은 객체에서 일부 프로퍼티만 다루고 싶다면 열거에 의존하지 말고 키를 인자로 받는 편이 정확하다.

2절의 `describe` 를 `known: readonly (keyof User)[]` 를 받아 그 배열을 순회하도록 바꾸면 `roles` 를 만나지 않으며, 같은 `admin` 으로 `id=2,name=lee` 를 출력했다. 호출자가 다룰 키를 고르므로 객체에 무엇이 더 붙어 있든 결과가 달라지지 않는다.

외부에서 온 문자열이 키인지 검사하는 타입 가드도 자주 쓴다.

```typescript
function isKeyOf<T extends object>(o: T, k: PropertyKey): k is keyof T {
	return Object.hasOwn(o, k);
}
const raw: string = "approved";
if (isKeyOf(STATUS_LABEL, raw)) { console.log(STATUS_LABEL[raw]); }
```

닫힌 객체 `STATUS_LABEL` 에 대해서는 정확하게 동작해 `승인` 을 출력했다. 그러나 이 가드도 열린 객체 앞에서는 같은 문제를 가진다. `const u: User = admin` 으로 넓힌 뒤 `isKeyOf(u, "roles")` 를 검사하면 런타임 검사는 참이고, 컴파일러는 `u[q]` 를 `string | number` 로 본다. 실행해서 찍은 값은 `object true`, 즉 배열이었다. `k is keyof T` 라는 술어는 "런타임 키이면 선언된 키" 라는, 2절에서 깨진 바로 그 전제를 다시 가정한다. 이 가드는 닫힌 객체에만 써야 한다.

## 7. fromEntries 가 잃는 정보와 복원

`entries` 로 풀었다가 `fromEntries` 로 되돌리는 변환은 타입 정보를 양쪽에서 잃는다.

```typescript
const price = { apple: 1000, pear: 2500 };
const doubled = Object.fromEntries(Object.entries(price).map(([k, v]) => [k, v * 2]));
```

`doubled` 의 타입은 `{ [k: string]: number }` 다. `doubled.banana` 가 `number` 로 통과하고(`--noUncheckedIndexedAccess` 를 켜면 `number | undefined` 가 되어 TS2322 로 드러난다), 반대로 `{ apple: number; pear: number }` 에는 할당되지 않는다. 엔트리가 타입 주석 없는 배열 변수 `[["a", 1], ["b", 2]]` 이면 요소가 튜플이 아니라 `(string | number)[]` 로 추론되어 두 번째 오버로드가 선택되고 결과가 `any` 가 된다. `Map<string, number>` 를 넘기면 `{ [k: string]: number }` 가 나온다.

엔트리 리터럴에서 객체 타입을 복원하는 래퍼는 `const` 타입 매개변수와 키 리매핑으로 만들 수 있다.

```typescript
function fromEntriesTyped<const E extends readonly (readonly [PropertyKey, unknown])[]>(
	entries: E,
): { [P in E[number] as P[0]]: P[1] } {
	return Object.fromEntries(entries) as { [P in E[number] as P[0]]: P[1] };
}
const fe = fromEntriesTyped([["id", 1], ["name", "kim"]]);
```

`fe` 의 타입은 `{ id: 1; name: "kim" }` 로 확인했다. 인자가 리터럴일 때만 의미가 있고, 런타임에 만든 배열을 넘기면 `E` 가 넓어져 다시 인덱스 시그니처로 돌아간다.

## 8. keyof 와 열거 결과가 어긋나는 나머지 축

서브타입 문제를 빼더라도 `keyof` 와 `Object.keys` 는 같은 집합이 아니다. 다음 코드를 실행했다.

```typescript
const sym = Symbol("meta");
class Base { inherited = 1; protoMethod() {} }
class Child extends Base { own = 2; get computed() { return 3; } }
const c = new Child();
Object.defineProperty(c, "hidden", { value: 4, enumerable: false });
(c as any)[sym] = 5;
(Base.prototype as any).protoField = 6;
```

```text
keys: [ 'inherited', 'own' ]
for-in: [ 'inherited', 'own', 'protoField' ]
names: [ 'inherited', 'own', 'hidden' ]
symbols: 1
ownKeys: 4
```

`inherited` 는 부모 클래스에 선언되었지만 클래스 필드는 인스턴스에 직접 정의되므로 자기 프로퍼티로 나온다. 메서드 `protoMethod` 와 접근자 `computed` 는 프로토타입에 있고 열거 불가라 어느 열거에도 나오지 않는데, `keyof Child` 에는 `"protoMethod"` 와 `"computed"` 가 포함된다(두 리터럴을 `keyof Child` 변수에 할당하는 코드가 통과했다). 즉 클래스 인스턴스에 대해 `Object.keys(x) as (keyof T)[]` 는 초과뿐 아니라 누락 방향으로도 틀린다. `for...in` 만 프로토타입 체인의 열거 가능 프로퍼티 `protoField` 를 포함했다.

숫자 키는 반대 방향의 차이를 만든다. `{ 10: "a", 2: "b", z: "c", 1: "d", "-1": "e" }` 의 `Object.keys` 결과는 `[ '1', '2', '10', 'z', '-1' ]` 였다. 정수 인덱스 형태의 키가 오름차순으로 먼저 나오고 나머지가 삽입 순서로 뒤따르며, 전부 문자열이다. 타입 쪽에서는 `keyof` 가 숫자 리터럴 `10` 을 포함해서 `const nk: NK = 10` 은 통과하고 `"10"` 은 거부된다. 런타임 키와 맞추려면 `` `${NK}` `` 처럼 템플릿 리터럴로 문자열화해야 하며 `"10"` 이 이 타입에 할당됨을 확인했다.

| 프로퍼티 종류 | `keyof` | `Object.keys` | `for...in` | `Reflect.ownKeys` |
| --- | --- | --- | --- | --- |
| 자기 소유, 열거 가능, 문자열 키 | 포함 | 포함 | 포함 | 포함 |
| 숫자 리터럴 키 | 숫자 리터럴로 포함 | 문자열로 포함 | 문자열로 포함 | 문자열로 포함 |
| 심벌 키 | 포함 (`unique symbol`) | 제외 | 제외 | 포함 |
| 열거 불가 자기 프로퍼티 | 선언돼 있으면 포함 | 제외 | 제외 | 포함 |
| 프로토타입의 메서드·접근자 | 포함 | 제외 | 제외 (열거 불가) | 제외 |
| 프로토타입의 열거 가능 프로퍼티 | 선언돼 있으면 포함 | 제외 | 포함 | 제외 |
| 타입에 선언되지 않은 추가 프로퍼티 | 제외 | 포함 | 포함 | 포함 |

## 9. 선택 기준

기준은 객체의 출처다. 같은 모듈에서 리터럴로 만든 객체이면 단언을 한 곳에 두고 쓴다. 매개변수나 외부 입력이면 키 목록을 따로 받거나 값을 `unknown` 으로 두고 사용 지점에서 좁힌다. ORM 엔티티, 스프레드로 합친 객체, API 응답처럼 추가 프로퍼티가 붙기 쉬운 값이 여기에 해당하며, 이때 컴파일러는 아무 신호도 주지 않는다. 키가 동적으로 변하는 대응 관계이면 `Map` 으로 옮긴다. 헬퍼 안에 단언을 숨길 때는 닫힌 객체 전용이라는 전제를 이름이나 주석에 드러낸다.

이 문서의 타입 단언과 오류 메시지는 TypeScript 7.0.2 의 `tsc --noEmit --strict --target es2022` 로, 실행 출력은 Node.js 22 로 확인했다. `--lib es5` 의 `keys(o: object)` 는 선언 파일만 읽었고 실행하지 않았다. 반환 타입을 `string[]` 로 유지하는 설계 의도는 참고의 PR #12253 논의로 알려진 내용이며, 이 환경에서 해당 페이지를 열어 확인하지는 않았다.

## 참고

- TypeScript 소스, `lib.es5.d.ts` (`ObjectConstructor.keys`, `getOwnPropertyNames`): https://github.com/microsoft/TypeScript/blob/main/src/lib/es5.d.ts
- TypeScript 소스, `lib.es2017.object.d.ts` (`values`, `entries`): https://github.com/microsoft/TypeScript/blob/main/src/lib/es2017.object.d.ts
- TypeScript 소스, `lib.es2019.object.d.ts` (`fromEntries`): https://github.com/microsoft/TypeScript/blob/main/src/lib/es2019.object.d.ts
- microsoft/TypeScript PR #12253 (`Object.keys` 반환 타입 논의): https://github.com/microsoft/TypeScript/pull/12253
- TypeScript Handbook, Keyof Type Operator: https://www.typescriptlang.org/docs/handbook/2/keyof-types.html
- TypeScript 5.0 릴리스 노트 (const Type Parameters): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html
- ECMAScript 명세, OrdinaryOwnPropertyKeys (키 열거 순서): https://tc39.es/ecma262/#sec-ordinaryownpropertykeys
