Notion 원본: https://www.notion.so/4495a06fd6d381af87ffcaed64dacdde

# TypeScript instanceof 내로잉: 구조적 타이핑과의 충돌, else 분기의 거짓말, realm 과 중복 패키지, `Symbol.hasInstance`, 생성자를 받는 도우미

> 2027-01-02 신규 주제 · 확장 대상: TypeScript, Javascript(프로토타입)

## 학습 목표

- `instanceof` 의 타입 판정과 실행 판정이 어긋나는 입력을 찾아낸다.
- else 분기가 `never` 나 다른 클래스로 좁혀질 때 그 타입을 믿어도 되는지 판단한다.
- iframe, `vm`, 중복 설치된 패키지에서 `instanceof` 가 실패하는 원인을 진단한다.
- 클래스를 인자로 받는 검사 함수를 추상 클래스까지 받도록 작성한다.

## 1. 확인 환경

TypeScript 7.1.2 와 5.9.3 을 `strict` 로 실행했고, 적어 둔 타입은 두 버전이 같았다. 실행 결과는 Node 22.24.0 이다.

`instanceof` 는 두 세계에서 서로 다른 질문을 한다. 실행 중에는 "왼쪽 객체의 프로토타입 체인에 오른쪽의 `prototype` 이 있는가"를 묻는다. 타입 검사기는 "이 값의 타입 후보 중 오른쪽 인스턴스 타입에 맞는 것은 무엇인가"를 계산한다. TypeScript 의 대입 규칙은 모양만 보므로 프로토타입이 없는 객체도 클래스 타입의 변수에 들어갈 수 있다. 이 차이가 이 글에서 다루는 문제 대부분의 원인이다.

## 2. 기본 내로잉 규칙

왼쪽 타입에 따라 참 분기의 결과가 갈린다.

```ts
class Dog { name = 'd'; bark() { return 1; } }
class Cat { name = 'c'; meow() { return 1; } }

declare const u: unknown;
if (u instanceof Dog) { u; }        // Dog

declare const pet: Dog | Cat;
if (pet instanceof Dog) { pet; }    // Dog
else { pet; }                       // Cat

interface Animal { name: string }
declare const an: Animal;
if (an instanceof Dog) { an; }      // Dog, Dog 가 Animal 의 하위 타입이라 바로 교체

interface Other { zip: string }
declare const ot: Other;
if (ot instanceof Dog) { ot; }      // Other & Dog, 관계가 없으면 인터섹션
```

유니온이면 후보를 거르고, 하위 타입이면 그 타입으로 바꾸고, 관계가 없으면 교차한다. 마지막 경우가 오류가 아닌 점은 기억할 만하다. `Other` 를 구현하면서 `Dog` 를 상속한 클래스가 있을 수 있으니 논리적으로는 맞지만, 엉뚱한 변수를 검사한 실수도 조용히 지나간다.

왼쪽이 원시 타입 하나면 TS2358 로 막힌다. `'s' instanceof String` 은 실행해도 `false` 다. `string | Date` 처럼 객체가 섞인 유니온은 허용되고 참 분기가 `Date`, 거짓 분기가 `string` 이 된다.

제네릭 클래스는 타입 인자를 알 수 없어 `any` 로 채워진다.

| 검사 | `unknown` 에서 좁힌 결과 |
|---|---|
| `v instanceof Array` | `any[]` |
| `v instanceof Map` | `Map<any, any>` |
| `v instanceof Promise` | `Promise<any>` |
| 직접 만든 `Gen<T>` | `Gen<any>` |

`if (v instanceof Array) { v[0].anything.goes; }` 가 통과한다. `unknown` 으로 받아 안전하게 시작했는데 검사 한 번으로 `any` 가 들어온 셈이다. 원소까지 쓸 생각이면 좁힌 직후 `const items: unknown[] = v` 로 다시 가둔다. 선언 타입이 `Map<string, number> | string` 이었다면 `Map<string, number>` 로 남으므로 이 문제가 없다.

왼쪽이 `any` 일 때는 예외가 하나 있다. `v instanceof Date` 는 `Date` 로 좁혀지지만 `v instanceof Object` 와 `v instanceof Function` 은 `any` 그대로다. 이 둘로는 검사해도 아무 보호를 얻지 못한다.

## 3. else 분기는 증명이 아니다

구조적 타이핑과 부딪치는 지점이다.

```ts
function speak(x: Dog | Cat) {
	return x instanceof Dog ? x.bark() : x.meow();
}

speak({ name: 'x', bark: () => 1 });   // 컴파일 통과
// 실행: TypeError: x.meow is not a function
```

인자로 넘긴 객체 리터럴은 `Dog` 와 모양이 같으므로 대입된다. 그러나 프로토타입이 `Dog` 가 아니어서 `instanceof` 는 거짓이고, else 에서 `Cat` 으로 취급된다. 타입 검사기는 "`Dog` 타입이면 `instanceof Dog` 도 참"이라고 가정하는데, 이 가정은 `new Dog()` 로 만든 값에만 맞는다.

실무에서 더 자주 만나는 모양은 JSON 이다.

```ts
interface Row { at: Date }
const row = JSON.parse(text) as Row;

if (row.at instanceof Date) {
	row.at.toISOString();
} else {
	row.at;      // never
}
```

`at` 은 실제로 문자열이라 항상 else 로 간다. 선언이 `Date` 이니 else 의 타입은 `never` 이고, `never` 는 어디에나 대입되므로 그 안에서는 어떤 코드를 써도 오류가 없다. else 에 들어온 시점에 이미 선언이 거짓이었다는 뜻인데, 검사기는 침묵한다.

방어는 경계에서 한다. 외부에서 온 값의 타입을 `Date | string` 처럼 실제에 맞게 적으면 else 가 `string` 이 되어 처리를 강제한다. 절대 오지 않아야 하는 else 라면 `throw` 를 적어 둔다. `never` 라서 불필요해 보이는 그 한 줄이 잘못된 단언을 처음으로 드러내는 곳이 된다.

클래스 쪽에서 막는 방법도 있다. `private` 이나 `#` 필드가 하나라도 있으면 객체 리터럴은 그 클래스 타입에 대입되지 않는다. 그러면 `speak` 호출 자체가 오류다. `instanceof` 로 분기할 클래스에는 비공개 필드를 하나 두는 편이 안전하다.

## 4. 모양이 같은 클래스

본문이 빈 오류 클래스는 서로 모양이 같다.

```ts
class NotFound extends Error {}
class Forbidden extends Error {}

const errors = [new NotFound(), new Forbidden()];
// (NotFound | Forbidden)[]
for (const e of errors) {
	if (e instanceof NotFound) { e; }   // NotFound
	else { e; }                         // Forbidden
}
```

두 버전 모두 유니온이 합쳐지지 않았고 분기도 기대대로 갈렸다. 내로잉은 모양이 같더라도 선언이 다르면 구분해 준다.

대신 대입이 구분되지 않는다. `function handle(e: NotFound)` 에 `new Forbidden()` 을 넘겨도 통과한다. 함수 시그니처를 보고 "여기에는 `NotFound` 만 온다"고 읽으면 틀린다. `readonly kind = 'not-found'` 를 추가하면 문제가 달라질 것 같지만, 타입이 리터럴로 유지되어야 효과가 있으므로 `readonly` 를 빠뜨리면 둘 다 `string` 이 되어 다시 같아진다.

`instanceof` 대신 `constructor` 를 비교하는 코드도 있다.

```ts
if (pet.constructor === Dog) { pet; }   // Dog
else { pet; }                           // Dog | Cat, 좁혀지지 않음
```

참 분기만 좁혀진다. 하위 클래스의 인스턴스가 else 로 갈 수 있으니 옳은 계산이다.

## 5. 부정과 별칭

우선순위 실수는 타입 검사가 잡아 준다.

```ts
if (!u instanceof Dog) {}      // TS2358, (!u) instanceof Dog 로 해석
if (!(u instanceof Dog)) {}    // 의도한 코드
```

자바스크립트에서는 첫 줄이 언제나 `false` 로 조용히 실행된다. 왼쪽이 `boolean` 이라 TypeScript 가 막는 것이다.

결과를 변수에 담아도 내로잉은 이어진다.

```ts
const isDog = u instanceof Dog;
if (isDog) { u.bark(); }       // 통과
```

`u` 가 `const` 이거나 다시 대입되지 않는 매개변수일 때만 동작한다.

## 6. 프로토타입이 다른 세계

실행 쪽에서 `instanceof` 가 실패하는 대표적인 이유는 같은 이름의 생성자가 둘이라는 것이다. Node 의 `vm` 으로 다른 전역을 만들어 확인했다.

| 값 | 검사 | 결과 |
|---|---|---|
| 다른 전역의 `Error` | `e instanceof Error` | `false` |
| 다른 전역의 배열 | `a instanceof Array` | `false` |
| 다른 전역의 배열 | `Array.isArray(a)` | `true` |
| 다른 전역의 `Date` | `d instanceof Date` | `false` |
| 다른 전역의 `Date` | `util.types.isDate(d)` | `true` |
| `Object.create(null)` | `o instanceof Object` | `false` |
| `Object.create(Date.prototype)` | `o instanceof Date` | `true` |

브라우저의 iframe, Node 의 `vm`, 전역을 분리하는 테스트 러너가 여기에 해당한다. 테스트에서만 `instanceof Error` 가 거짓이 되는 현상을 만나면 먼저 이것을 의심한다. 마지막 줄은 반대 방향의 거짓이다. 진짜 `Date` 가 아니어서 `getTime()` 을 부르면 예외가 나는데도 참이다.

같은 전역 안에서도 생성자는 둘이 될 수 있다. 똑같은 내용의 모듈을 두 경로에 두고 읽었더니 한쪽의 `new AppError()` 는 다른 쪽 `AppError` 의 인스턴스가 아니었다. `node_modules` 안에 같은 패키지가 두 벌 설치되거나 ESM 과 CJS 사본이 함께 로드되면 이렇게 된다. 타입은 모양이 같으니 컴파일은 통과하고, `catch` 의 분기만 빗나가 모든 오류가 500 으로 나가는 식으로 드러난다. `npm ls 패키지명` 으로 중복부터 확인한다.

값이 복사되는 경계에서도 프로토타입이 끊긴다. `structuredClone(new P())` 는 `P` 의 인스턴스가 아니고 `{ ...new P() }` 도 마찬가지다. 오류의 하위 클래스를 복제하면 `instanceof Error` 는 참인데 `instanceof MyError` 는 거짓이었다. 워커로 오류를 넘기는 코드는 클래스가 아니라 `name` 이나 `code` 필드로 구분해야 한다.

라이브러리가 공개하는 오류라면 처음부터 문자열 필드를 함께 둔다.

```ts
class ApiError extends Error {
	readonly code = 'API_ERROR';
}

function isApiError(e: unknown): e is ApiError {
	return e instanceof Error && 'code' in e && e.code === 'API_ERROR';
}
```

사본이 둘이어도 판정이 같다. 전역이 다른 경우까지 견디려면 `instanceof Error` 부분도 `typeof e === 'object' && e !== null` 로 바꾼다.

## 7. ES5 로 내리던 시절의 흔적

`class HttpError extends Error` 를 5.9.3 에서 `--target es5` 로 컴파일해 실행하면 `instanceof HttpError` 가 `false` 이고 메서드 `retry` 도 `undefined` 였다. `Error` 가 `this` 를 무시하고 새 객체를 돌려주기 때문이다. 생성자에 `Object.setPrototypeOf(this, new.target.prototype)` 을 적던 관행이 여기서 나왔다.

7.1.2 는 `--target es5` 를 TS5108 로 거절하므로 이 버전으로 만든 결과물에는 그 줄이 필요 없다. 다른 도구가 ES5 로 한 번 더 내리는 빌드라면 여전히 필요하다.

## 8. Symbol.hasInstance 로 판정을 바꾸면

오른쪽 값에 `Symbol.hasInstance` 메서드가 있으면 프로토타입 대신 그 반환값을 쓴다. 타입 검사기도 이 메서드의 타입 술어를 읽는다.

```ts
class Even {
	static [Symbol.hasInstance](v: unknown): v is number {
		return typeof v === 'number' && v % 2 === 0;
	}
}

declare const v: object | number;
if (v instanceof Even) { v; }     // number
else { v; }                       // number | object

declare const a: any;
if (a instanceof Even) { a; }     // number
```

반환 타입이 그냥 `boolean` 이면 술어가 없으므로 평소처럼 클래스의 인스턴스 타입으로 좁혀진다. 판정을 바꾸면서 술어를 빠뜨리면 실행은 새 규칙, 타입은 옛 규칙이 되어 어긋난다.

사본 문제를 `hasInstance` 에서 `code` 비교로 푸는 라이브러리도 있다. 호출하는 쪽은 `instanceof` 를 그대로 쓸 수 있어 편하지만, 하위 클래스가 정적 메서드를 물려받는다는 점을 잊으면 `x instanceof Sub` 까지 부모의 판정으로 참이 된다. 하위 클래스를 둘 계획이면 판정 함수를 따로 두는 쪽이 읽기 쉽다.

진짜 그 클래스가 만든 객체인지 확인하려면 비공개 필드를 쓴다.

```ts
class Token {
	#secret = 1;
	static is(v: object): v is Token { return #secret in v; }
}
```

`Object.create(Token.prototype)` 은 `instanceof` 를 통과하지만 `Token.is` 는 거짓이었다. 반대로 `new Proxy(new Token(), {})` 도 거짓이 되므로 프록시로 감싸는 환경에서는 쓰기 어렵다.

## 9. 클래스를 인자로 받는 함수

검사할 클래스를 매개변수로 받을 때 타입을 `Function` 으로 적으면 얻는 것이 없다.

```ts
function bad(v: unknown, C: Function) {
	if (v instanceof C) { v; }      // {}
}

type Ctor<T> = abstract new (...args: never[]) => T;

function assertInstance<T>(v: unknown, C: Ctor<T>): asserts v is T {
	if (!(v instanceof C)) throw new TypeError(`${C.name} 이 아님`);
}

function pick<T>(list: readonly unknown[], C: Ctor<T>): T[] {
	return list.filter((v): v is T => v instanceof C);
}

abstract class Shape { abstract area(): number }
pick([], Shape);                    // Shape[]
pick([1, new Date()], Date);        // Date[]
```

`abstract new` 로 적어야 추상 클래스도 받는다. 매개변수를 `never[]` 로 두면 생성자 인자가 무엇이든 대입되고, 이 함수 안에서 실수로 `new C()` 를 부를 수도 없다. 검사만 할 함수에 알맞은 시그니처다.

인터페이스는 값이 아니므로 `u instanceof I` 는 TS2693 이다. 화살표 함수를 오른쪽에 두면 `prototype` 이 없어 실행 중에 예외가 난다.

리뷰에서는 세 가지를 본다. 왼쪽 값이 네트워크, 저장소, 워커, 다른 패키지에서 왔다면 `instanceof` 는 거짓이 될 수 있다. else 가 `never` 이거나 다른 클래스로 확정되는 코드라면 평범한 객체가 들어왔을 때를 따져 본다. 제네릭 클래스를 검사했다면 `any` 가 퍼지지 않는지 확인한다. 같은 모듈 안에서 `new` 로 만든 값을 구분하는 용도라면 `instanceof` 가 가장 짧고 정확하다.

## 참고

- TypeScript Handbook, Narrowing: https://www.typescriptlang.org/docs/handbook/2/narrowing.html
- TypeScript 5.3, instanceof Narrowing Through Symbol.hasInstance: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-3.html
- TypeScript 4.2, abstract Construct Signatures: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-2.html
- MDN, instanceof: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/instanceof
- MDN, Symbol.hasInstance: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/hasInstance
- MDN, structured clone algorithm: https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm
