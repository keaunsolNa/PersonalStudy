Notion 원본: https://www.notion.so/42d5a06fd6d3811ea22bfa7e14e9cdc9

# TypeScript 클래스 접근 제어자: private 와 #private 의 차이, protected 접근 규칙, 접근 제어자가 만드는 명목적 호환, 상속·implements 제약, 매개변수 프로퍼티와 erasableSyntaxOnly

> 2026-12-05 신규 주제 · 확장 대상: TypeScript(클래스·구조적 타이핑), Javascript(클래스 필드)

## 학습 목표

- `private` 과 `#private` 이 방출 JS, `Object.keys`, `JSON.stringify`, `Proxy` 에서 갈리는 지점을 실행 결과로 구분한다.
- `private`·`protected` 멤버가 구조적 타이핑을 선언 출처 비교로 바꾸는 규칙을 오류 메시지 단위로 짚는다.
- `protected` 접근이 허용되는 수신자 타입 조건과 TS2445·TS2446 의 차이를 코드로 대조한다.
- 매개변수 프로퍼티가 `erasableSyntaxOnly` 와 Node 타입 스트리핑에서 거부되는 이유를 방출 코드로 확인한다.

## 1. private 은 타입 검사에만 존재한다

TypeScript 의 `private` 키워드는 타입 검사기가 접근 위치를 검사하는 표시일 뿐이고 방출된 JavaScript 에는 흔적이 남지 않는다. 아래 코드와 이후 모든 결과는 TypeScript 7.0.2, `--strict`, `target: es2022`, Node 22 에서 확인했다.

```typescript
class Account {
  private balance = 100;
  #pin = 1234;
  protected owner = "kim";
  constructor(public readonly id: string, private memo?: string) {}
  static has(o: object) { return #pin in o; }
}
const acc = new Account("a-1");

console.log(Object.keys(acc), JSON.stringify(acc));
// [ 'id', 'memo', 'balance', 'owner' ] {"id":"a-1","balance":100,"owner":"kim"}
console.log((acc as any).balance);  // 100
```

`balance` 와 `owner` 는 평범한 자기 소유 프로퍼티라서 열거되고 직렬화되며, `any` 단언 한 번으로 읽힌다. 로그·API 응답에 객체를 그대로 `JSON.stringify` 하면 `private` 필드가 함께 나간다. 타입 검사 안에서도 우회로가 하나 열려 있다.

```typescript
acc.balance;     // TS2341
acc["balance"];  // 통과
```

```text
error TS2341: Property 'balance' is private and only accessible within class 'Account'.
```

대괄호 표기 접근은 `private`·`protected` 검사를 하지 않는다. 테스트 코드에서 내부 상태를 들여다볼 수 있게 남겨 둔 의도된 탈출구다. 따라서 `private` 은 "실수로 건드리지 않게 하는 약속"이고, 값을 숨기는 수단으로 쓸 수 없다.

## 2. #private 은 런타임이 강제한다

`#pin` 은 ECMAScript 표준의 프라이빗 이름이다. 프로퍼티 키가 아니라 클래스 본문 스코프에 묶인 별도의 슬롯이므로 리플렉션으로 열거되지 않는다. 위 출력에서 `#pin` 은 `Object.keys` 와 `JSON.stringify` 어디에도 나타나지 않았고, `structuredClone(acc)` 결과에도 빠진다. 메서드와 정적 멤버에도 같은 표기를 쓴다.

```typescript
class Counter {
  static #created = 0;
  #value = 0;
  #step(): number { return 1; }
  inc(): number { this.#value += this.#step(); return this.#value; }
  static create(): Counter { Counter.#created++; return new Counter(); }
  static get created(): number { return Counter.#created; }
}
const c = Counter.create();
console.log(c.inc(), c.inc(), Counter.created);  // 1 2 1
console.log(Object.getOwnPropertyNames(c), Reflect.ownKeys(Counter.prototype));
// [] [ 'constructor', 'inc' ]
```

`#step` 은 프로토타입에도 올라가지 않는다. 슬롯 보유 여부는 `#pin in o` 로 검사하며, 위 `Account.has(acc)` 는 `true`, `Account.has({})` 는 `false` 를 돌려준다. `instanceof` 와 달리 프로토타입 조작에 속지 않는 브랜드 검사다.

런타임 강제에는 비용이 따른다. 슬롯은 생성자가 실행된 그 객체에만 있으므로, 객체를 감싼 `Proxy` 를 수신자로 메서드가 호출되면 슬롯을 찾지 못한다.

```typescript
class T { #v = 1; get v() { return this.#v; } }
const tp = new Proxy(new T(), {});
tp.v;
// TypeError: Cannot read private member #v from an object whose class did not declare it
```

Vue 의 반응형 객체나 일부 ORM·모킹 라이브러리가 인스턴스를 `Proxy` 로 감싸므로, 그런 객체로 쓰일 클래스에 `#` 필드를 넣으면 이 예외를 만난다. 방출 형태도 타깃에 좌우된다. `target` 이 ES2022 이상이면 `#pin` 이 그대로 나가고, `es2015` 로 내리면 클래스 밖에 `_Account_pin = new WeakMap()` 을 두고 `__classPrivateFieldGet` 헬퍼로 읽는 코드로 바뀐다. 접근마다 `WeakMap` 조회가 들어가므로 낮은 타깃에서는 뜨거운 경로의 필드 접근 비용이 달라진다.

## 3. 접근 단위는 인스턴스가 아니라 클래스다

두 방식 모두 "같은 클래스 본문 안인가"만 본다. 같은 클래스의 다른 인스턴스가 가진 비공개 멤버는 읽을 수 있다.

```typescript
class V {
  private v = 1;
  same(o: V) { return o.v === this.v; }  // 통과
}
class W extends V {
  g(o: V) { return o.v; }  // TS2341
}
```

`equals`·`compareTo` 류 메서드가 상대 객체의 내부 필드를 직접 비교할 수 있는 근거다. 반면 서브클래스 `W` 는 `V` 의 본문 밖이므로 `private` 멤버에 접근할 수 없다. 서브클래스에 열어 주려면 `protected` 를 쓴다. `#` 필드에는 `protected` 에 해당하는 단계가 없어서 서브클래스에 노출하려면 접근자 메서드를 따로 둬야 한다.

## 4. 접근 제어자가 붙으면 구조적 타이핑이 선언 출처 비교로 바뀐다

TypeScript 클래스는 원래 구조로 비교되지만, `private` 이나 `protected` 멤버가 하나라도 있으면 그 멤버에 한해 "같은 선언에서 왔는가"를 요구한다.

```typescript
class A { private x = 1; }
class B { private x = 1; }
class C { x = 1; }

const a1: A = new B();  // TS2322
const a2: A = new C();  // TS2322
const c1: C = new A();  // TS2322
class A2 extends A {}
const a3: A = new A2();  // 통과
```

```text
error TS2322: Type 'B' is not assignable to type 'A'.
  Types have separate declarations of a private property 'x'.
error TS2322: Type 'C' is not assignable to type 'A'.
  Property 'x' is private in type 'A' but not in type 'C'.
```

모양이 완전히 같은 `A` 와 `B` 가 호환되지 않는다. `A2` 는 `A` 의 선언을 상속받았으므로 통과한다. 객체 리터럴은 `private` 멤버를 선언할 방법이 없으므로, `private` 멤버가 있는 클래스 타입의 값은 그 클래스(또는 서브클래스)의 생성자를 거쳐야만 만들어진다. 생성자에서 불변식을 검증하는 값 객체에 `private` 필드를 하나 두면 리터럴 위조가 타입 수준에서 막힌다. `#` 필드도 같은 효과를 낸다.

```typescript
class H1 { #x = 1; }
class H2 { #x = 1; }
const h1: H1 = new H2();  // TS2322
const h0: H1 = {};        // TS2741
```

```text
error TS2322: Type 'H2' is not assignable to type 'H1'.
  Property '#x' in type 'H2' refers to a different member that cannot be accessed from within type 'H1'.
error TS2741: Property '#x' is missing in type '{}' but required in type 'H1'.
```

부작용은 같은 패키지가 두 버전으로 설치됐을 때 드러난다. `node_modules` 에 같은 클래스의 선언 파일이 두 벌 있으면 두 선언은 출처가 다르므로, 한쪽 인스턴스를 다른 쪽 타입의 매개변수에 넘길 때 "separate declarations of a private property" 오류가 난다. 이 메시지를 보면 코드보다 의존성 트리 중복(`npm ls <패키지>`)을 먼저 확인한다.

`keyof` 는 공개 멤버만 모은다. `keyof Account` 는 `"id"` 뿐이라 `const k: keyof Account = "balance"` 는 TS2322 다. 매핑 타입과 `Pick`·`Omit` 도 공개 멤버만 순회하므로 `Partial<Account>` 에는 `balance` 가 없다.

## 5. protected 는 수신자 타입까지 검사한다

`protected` 는 "클래스와 서브클래스 본문 안"이라는 위치 조건에 더해, 접근 대상 객체의 타입이 현재 클래스(또는 그 서브클래스)여야 한다는 조건을 건다.

```typescript
class Base { protected p = 1; }
class D2 extends Base {}
class D1 extends Base {
  f(d: D1, b: Base, e: D2) {
    d.p;  // 통과
    b.p;  // TS2446
    e.p;  // TS2446
  }
}
new Base().p;  // TS2445
```

```text
error TS2446: Property 'p' is protected and only accessible through an instance of class 'D1'. This is an instance of class 'Base'.
error TS2445: Property 'p' is protected and only accessible within class 'Base' and its subclasses.
```

TS2445 는 위치 위반(클래스 계층 밖), TS2446 은 수신자 위반(계층 안이지만 다른 가지의 객체)이다. `D1` 안에서 `Base` 타입 값의 `p` 를 읽게 두면, 그 값이 실제로는 형제 클래스 `D2` 의 인스턴스일 때 `D1` 이 `D2` 의 내부를 들여다보는 셈이 된다. 이 규칙은 Java 의 `protected` 와 방향이 같지만, Java 는 같은 패키지 접근을 추가로 허용하고 TypeScript 에는 패키지 단위 가시성이 없다는 점이 다르다.

## 6. 상속과 implements 에서의 가시성 규칙

서브클래스는 가시성을 넓힐 수만 있다. 또한 부모의 `private` 멤버와 같은 이름을 다시 선언할 수 없다.

```typescript
class Sub2 extends Base { public p = 2; }   // 통과: protected → public
class Sub3 extends Base { private p = 2; }  // TS2415
class Sub extends A { private x = 2; }      // TS2415
```

```text
error TS2415: Class 'Sub3' incorrectly extends base class 'Base'.
  Property 'p' is private in type 'Sub3' but not in type 'Base'.
error TS2415: Class 'Sub' incorrectly extends base class 'A'.
  Types have separate declarations of a private property 'x'.
```

`Sub` 의 경우가 실무에서 문제를 일으킨다. `private` 필드는 런타임에 같은 이름의 프로퍼티 하나이므로, 부모와 자식이 서로 모르는 채 같은 이름을 쓰면 값이 덮인다. TypeScript 는 이를 TS2415 로 막지만, 그 결과 부모 클래스에 `private` 필드를 추가하는 변경이 서브클래스를 깨뜨릴 수 있다. 라이브러리가 공개 클래스에 `private` 필드를 추가하는 일이 호환성 파괴가 되는 경로다. `#` 필드는 클래스마다 별개의 슬롯이므로 부모와 자식이 같은 `#x` 를 선언해도 충돌하지 않는다.

인터페이스가 클래스를 확장하면 비공개 멤버 선언까지 물려받는다. 그런 인터페이스는 원래 클래스의 서브클래스만 구현할 수 있다.

```typescript
interface IA extends A {}
class Impl implements IA { private x = 1; }  // TS2420
```

```text
error TS2420: Class 'Impl' incorrectly implements interface 'IA'.
  Types have separate declarations of a private property 'x'.
```

테스트 대역을 만들려고 구체 클래스 타입을 `implements` 하다가 이 오류를 만나면, 공개 멤버만 뽑은 `Pick<A, keyof A>` 를 구현 대상으로 삼는다. `keyof` 가 공개 멤버만 모으므로 비공개 선언이 떨어져 나간다.

생성자에도 제어자를 붙일 수 있다. `private constructor` 는 외부 `new` 를 TS2673 으로, 상속을 TS2675 로 막아 정적 팩터리만 남긴다. `protected constructor` 는 직접 생성만 막고 상속은 허용한다.

## 7. 매개변수 프로퍼티는 지울 수 없는 문법이다

생성자 매개변수에 제어자를 붙이면 필드 선언과 대입이 생성된다. 1절의 `Account` 는 다음과 같이 방출된다.

```javascript
class Account {
    id;
    memo;
    balance = 100;
    #pin = 1234;
    owner = "kim";
    constructor(id, memo) {
        this.id = id;
        this.memo = memo;
    }
}
```

타입 표기만 지워서는 이 출력이 나오지 않는다. `this.id = id` 라는 실행 코드를 만들어 내야 하기 때문이다. 그래서 타입을 지우기만 하는 실행 경로는 이 문법을 거부한다.

```text
$ node account.ts
SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript parameter property is not supported in strip-only mode

$ tsc --erasableSyntaxOnly account.ts
error TS1294: This syntax is not allowed when 'erasableSyntaxOnly' is enabled.
```

`private balance = 100` 같은 일반 필드의 제어자는 지우면 끝이라 두 경로 모두 통과한다. Node 의 내장 타입 스트리핑으로 `.ts` 를 직접 실행할 계획이면 매개변수 프로퍼티를 명시적 필드 선언과 대입으로 풀어 쓴다. 위 방출 코드에서 한 가지 더 볼 것은 순서다. 매개변수 프로퍼티 필드(`id`, `memo`)가 본문 필드보다 먼저 선언되고, 대입은 필드 초기화가 끝난 뒤 생성자 본문에서 일어난다. `memo` 는 인자를 생략해도 필드 선언 때문에 `undefined` 값으로 존재하게 되며, 1절 출력의 `Object.keys` 에 `memo` 가 들어 있는 이유다.

## 8. 선택 기준과 진단

| 기준 | `private` | `#private` |
|---|---|---|
| 강제 시점 | 타입 검사 | 런타임 |
| `Object.keys`·`JSON.stringify` 노출 | 노출 | 비노출 |
| `obj["x"]`·`any` 우회 | 가능 | 불가 |
| `Proxy` 수신자 | 동작 | TypeError |
| 부모·자식 동명 필드 | TS2415 | 독립 슬롯 |
| ES2022 미만 타깃 | 동일 | `WeakMap` 헬퍼 |
| `protected` 단계 | 있음 | 없음 |
| 매개변수 프로퍼티 | 가능 | 불가 |

값이 직렬화나 로그로 새면 안 되거나 라이브러리 공개 클래스의 내부 상태라면 `#` 을 쓰고, 인스턴스가 `Proxy` 로 감싸이거나 테스트에서 대괄호 접근으로 상태를 확인해야 하면 `private` 을 쓴다.

| 증상 | 원인 | 조치 |
|---|---|---|
| TS2322 `separate declarations of a private property` | 모양은 같지만 선언 출처가 다른 클래스 | 중복 설치 확인, 또는 공개 멤버 인터페이스로 받기 |
| TS2446 `only accessible through an instance of class` | 서브클래스 안에서 부모·형제 타입 값의 `protected` 접근 | 매개변수 타입을 현재 클래스로 좁히거나 공개 메서드 제공 |
| TS2420 (클래스를 확장한 인터페이스 구현) | 비공개 선언까지 상속됨 | `Pick<A, keyof A>` 구현 |
| 응답 JSON 에 내부 필드 노출 | `private` 은 런타임 프로퍼티 | `#` 필드 또는 `toJSON` 정의 |
| `Cannot read private member` | `Proxy` 가 수신자 | `private` 으로 변경하거나 원본에 바인딩 |
| TS1294 / `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` | 매개변수 프로퍼티 | 필드 선언과 생성자 대입으로 풀기 |

## 참고

- TypeScript Handbook, Classes (Member Visibility): https://www.typescriptlang.org/docs/handbook/2/classes.html#member-visibility
- TypeScript 3.8 Release Notes (ECMAScript Private Fields): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html
- TypeScript 4.5 Release Notes (Private Field Presence Checks): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-5.html
- TypeScript 5.8 Release Notes (erasableSyntaxOnly): https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-8.html
- MDN, Private elements: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_elements
- Node.js Documentation, Modules: TypeScript (Type stripping): https://nodejs.org/api/typescript.html
