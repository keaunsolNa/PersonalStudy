Notion 원본: https://www.notion.so/4495a06fd6d381ebb7fcee9f969ecd20

# TypeScript 접근자 타이핑: 읽기·쓰기 타입 분리, 매핑 타입의 쓰기 타입 유실, getter 전용 readonly 의 구멍, 대입 후 내로잉, 필드와 접근자 재정의, auto-accessor

> 2027-01-01 신규 주제 · 확장 대상: TypeScript, Javascript(클래스)

## 학습 목표

- getter 와 setter 의 타입이 다를 때 읽기, 쓰기, 인덱스 접근이 각각 어느 쪽을 쓰는지 구분한다.
- getter 만 있는 프로퍼티가 타입 검사를 통과하고도 실행 중 실패하는 경로를 찾는다.
- 접근자에 대입한 뒤의 내로잉을 믿어도 되는지 판단한다.
- 필드와 접근자를 상속에서 섞었을 때의 오류와 실행 결과를 설명하고 고친다.

## 1. 확인 환경

TypeScript 7.1.2 와 5.9.3, `strict`, `target: es2022` 로 확인했다. 아래에 적은 오류 번호와 위치는 두 버전이 같았다. 실행 결과는 Node 22.24.0 에서 얻었다.

접근자는 문법은 메서드처럼 쓰고 사용은 프로퍼티처럼 한다. 타입 시스템은 이것을 메서드가 아니라 프로퍼티로 취급한다. 그래서 프로퍼티라면 성립하는 가정, 예를 들어 "방금 대입한 값이 다시 읽힌다" 같은 가정이 접근자에도 적용된다. 이 노트에서 다루는 함정은 대부분 이 가정이 깨지는 지점이다.

## 2. 읽기 타입과 쓰기 타입은 따로 있다

TypeScript 4.3 부터 getter 와 setter 의 타입을 다르게 적을 수 있다. 처음에는 getter 타입이 setter 타입에 대입 가능해야 했고, 5.1 에서 둘 다 타입을 명시하면 아무 관계가 없어도 되도록 풀렸다.

```ts
class Schedule {
	#at = new Date(0);

	get at(): Date {
		return this.#at;
	}

	set at(value: Date | string | number) {
		this.#at = new Date(value);
	}
}

const s = new Schedule();
s.at = '2027-01-01';     // 쓰기: Date | string | number
s.at.getTime();          // 읽기: Date
```

입력은 넓게 받고 출력은 하나로 정규화하는 모양이다. DOM 의 `element.style` 이 대표적이다. 문자열을 대입할 수 있지만 읽으면 `CSSStyleDeclaration` 이 나온다.

setter 의 매개변수 타입을 생략하면 getter 의 반환 타입을 따른다. getter 없이 setter 만 있으면 읽기 타입도 setter 의 매개변수 타입이 된다. 이 경우가 위험하다.

```ts
class Sink {
	set only(value: number) {}
}

new Sink().only.toFixed();   // 컴파일 통과, 실행하면 undefined 를 읽는다
```

실행하면 getter 가 없는 프로퍼티의 값은 `undefined` 다. 컴파일러는 쓰기 전용이라는 개념을 갖고 있지 않다. setter 만 필요하다면 접근자 대신 `setOnly(value)` 메서드로 만드는 편이 안전하다.

복합 대입은 두 타입을 모두 쓴다. `c.n += 1` 은 읽기 타입으로 더하고 그 결과를 쓰기 타입에 대입한다. getter 가 `number`, setter 가 `number | string` 이면 `c.n += 'a'` 도 통과한다. 더한 결과가 문자열이고 setter 가 문자열을 받기 때문이다.

## 3. 쓰기 타입은 프로퍼티를 직접 쓸 때만 살아 있다

인덱스 접근 타입 `Schedule['at']` 은 읽기 타입인 `Date` 다. 쓰기 타입을 꺼내는 타입 연산자는 없다. 그래서 프로퍼티를 한 단계라도 추상화하면 쓰기 타입이 사라진다.

```ts
function setAt<T, K extends keyof T>(target: T, key: K, value: T[K]) {
	target[key] = value;
}

setAt(new Schedule(), 'at', '2027-01-01');
// TS2345: Argument of type 'string' is not assignable to parameter of type 'Date'

const picked: Pick<Schedule, 'at'> = s;
picked.at = '2027-01-01';
// TS2322: Type 'string' is not assignable to type 'Date'
```

`Pick`, `Partial`, 직접 만든 `{ [K in keyof T]: T[K] }` 가 모두 같다. 매핑 타입은 `T[K]` 로 새 프로퍼티를 만들고, 그 프로퍼티는 접근자가 아니라 평범한 프로퍼티다.

구조 분해와 객체 리터럴에서도 읽기 타입만 쓰인다. `{ get v(): string; set v(x: string | number) }` 타입의 변수를 `{ v: 1 }` 로 초기화하면 TS2322 가 난다. 초기화는 setter 를 호출하는 일이 아니라 객체를 만드는 일이므로 읽었을 때 나올 값이 `string` 이어야 한다.

정리하면 다음과 같다.

| 사용 위치 | 쓰이는 타입 |
|---|---|
| `s.at = x` | 쓰기 타입 |
| `[s.at] = [x]`, `({ v: s.at } = { v: x })` | 쓰기 타입 |
| `s.at` 읽기, `const { at } = s` | 읽기 타입 |
| `Schedule['at']`, `Pick`, `Partial`, 매핑 타입 | 읽기 타입 |
| 객체 리터럴 초기화 | 읽기 타입 |

폼 라이브러리처럼 필드 이름과 값을 제네릭으로 다루는 코드와 섞어 쓸 클래스라면 읽기와 쓰기 타입을 나누지 않는 편이 낫다. 변환은 `setAtFrom(value: string)` 같은 메서드로 드러내면 제네릭 코드가 잃어버릴 정보가 없다.

## 4. 호환성 검사는 쓰기 타입을 보지 않는다

두 타입의 할당 가능성은 읽기 타입끼리만 비교한다. 쓰기 쪽이 어긋나도 오류가 없다.

```ts
interface Flexible {
	get x(): number;
	set x(value: number | string);
}

class Plain implements Flexible {
	x = 1;
}

const f: Flexible = new Plain();
f.x = 'abc';          // 통과
f.x.toFixed();        // 통과, 실행하면 f.x.toFixed is not a function
```

인터페이스는 문자열을 받아 숫자로 바꿔 주겠다고 약속했지만 `Plain` 은 변환하지 않는 필드로 구현했다. `implements` 검사는 이를 알아채지 못한다. 읽기와 쓰기 타입이 다른 접근자를 인터페이스에 적으면 그 약속은 구현자의 주의에만 의존한다.

하위 클래스가 setter 를 좁히는 것도 통과한다. 부모가 `number | string` 을 받고 자식이 `number` 만 받아도 오류가 없다. 부모 타입 변수로 문자열을 대입하면 자식의 setter 가 받을 준비가 안 된 값을 받는다. 프로퍼티가 읽기 타입 기준으로 공변인 것과 같은 불건전성이 쓰기 타입에까지 번진 것이다.

## 5. getter 전용은 readonly 지만 막지는 못한다

setter 가 없으면 프로퍼티는 자동으로 `readonly` 가 된다. 직접 대입하면 TS2540 이다.

```ts
class Counter {
	get value() {
		return 1;
	}
}

new Counter().value = 2;
// TS2540: Cannot assign to 'value' because it is a read-only property.

const writable: { value: number } = new Counter();   // 통과
writable.value = 2;
// 실행: TypeError: Cannot set property value of #<Counter> which has only a getter
```

`readonly` 프로퍼티는 수정 가능한 프로퍼티에 대입할 수 있다. 일반 `readonly` 필드라면 이 구멍을 지나도 값이 바뀔 뿐이지만, getter 전용이면 실행 중 `TypeError` 가 난다. 엄격 모드가 아닌 스크립트에서는 예외 없이 무시된다.

실무에서는 객체를 받아 일부를 채우는 유틸리티에서 터진다. `Object.assign(target, patch)` 는 대상의 setter 를 호출하므로, `patch` 에 getter 전용 이름이 섞여 있으면 중간까지 복사한 뒤 예외를 던진다. 계산된 값인 `fullName` 을 API 응답에서 그대로 되돌려 넣는 코드가 전형적이다.

`private set` 은 다른 선택지다. getter 를 공개하고 setter 를 `private` 으로 두면 바깥에서의 대입은 TS2341 이 된다. 다만 이것도 타입 수준의 제한이라 실행 중에는 setter 가 존재하고 호출된다.

## 6. 대입 후 내로잉은 setter 를 모른다

프로퍼티에 값을 대입하면 제어 흐름 분석이 그 참조의 타입을 좁힌다. 접근자도 프로퍼티로 취급하므로 똑같이 좁힌다. setter 가 값을 바꾸거나 버릴 수 있다는 사실은 반영되지 않는다.

```ts
class Amount {
	#value?: number;

	get value(): number | undefined {
		return this.#value;
	}

	set value(input: number | string | undefined) {
		const parsed = Number(input);
		this.#value = Number.isNaN(parsed) ? undefined : parsed;
	}
}

const a = new Amount();
a.value = 3;
a.value.toFixed();     // number 로 좁혀져 통과

a.value = '3';
a.value.toFixed();     // TS18048: 'a.value' is possibly 'undefined'
```

`number` 를 대입하면 읽기 타입 `number | undefined` 중 대입한 타입에 맞는 `number` 만 남는다. `string` 을 대입하면 읽기 타입에 겹치는 구성원이 없어 좁히지 못하고 선언된 읽기 타입으로 돌아간다. 두 번째 결과는 안전하지만 첫 번째는 setter 가 정직할 때만 맞다. 위 코드에서 `a.value = NaN` 을 대입하면 타입은 `number` 이고 실제 값은 `undefined` 다.

조건문의 내로잉도 같은 이유로 깨진다.

```ts
let calls = 0;
const source = {
	get token(): string | undefined {
		return calls++ % 2 === 0 ? 'abc' : undefined;
	},
};

if (source.token) {
	source.token.length;   // 통과, 실행하면 undefined 의 length 를 읽는다
}
```

getter 를 두 번 호출했고 두 번째 결과가 달랐다. 만료 시각을 확인하는 토큰, 지연 로딩된 연관 객체, 큐의 첫 원소처럼 호출할 때마다 달라질 수 있는 값을 getter 로 노출하면 이런 일이 생긴다. 지역 변수에 한 번 담아 쓰면 해결된다. 만드는 쪽에서는 부수 효과가 있거나 값이 흔들리는 것을 getter 로 만들지 않고 메서드로 만든다. 메서드 호출 결과는 내로잉 대상이 아니므로 쓰는 쪽이 자연스럽게 변수에 담는다.

## 7. 필드와 접근자를 상속에서 섞으면

부모가 필드인데 자식이 접근자로 재정의하면 TS2611, 반대로 부모가 접근자인데 자식이 필드로 재정의하면 TS2610 이다. 각각 이유가 있다.

```js
// 부모: 필드를 생성자에서 대입, 자식: getter 만
class A { constructor() { this.x = 1; } }
class B extends A { get x() { return 2; } }
new B();   // TypeError: Cannot set property x of #<B> which has only a getter

// 부모: 접근자, 자식: 필드
class C { get x() { return 1; } set x(v) { console.log('setter', v); } }
class D extends C { x = 5; }
new D().x;  // 5, 'setter' 는 출력되지 않는다
```

두 번째에서 자식 필드는 인스턴스에 자체 데이터 프로퍼티를 만든다. ES2022 의 클래스 필드는 대입이 아니라 정의이므로 부모의 setter 를 거치지 않고 가린다. setter 안에서 검증이나 변경 알림을 하고 있었다면 조용히 사라진다.

부모 멤버가 `abstract` 이거나 인터페이스에서 온 것이면 어느 쪽으로 구현해도 된다. 부모 쪽에 실제 저장 공간이 없어 충돌할 것이 없기 때문이다. 재정의를 허용하려는 프로퍼티는 `abstract` 로 선언하거나 처음부터 접근자로 만들어 둔다.

자식이 getter 만 재정의해도 문제가 된다. 부모에 getter 와 setter 가 모두 있는데 자식이 getter 만 적으면 자식의 접근자에는 setter 가 없다. 컴파일러도 이를 반영해 자식 타입에서 그 프로퍼티를 읽기 전용으로 본다(TS2540). 부모 타입 변수로 대입하면 검사를 통과하고 실행 중에 실패한다. 한쪽만 바꾸고 싶어도 `set x(v) { super.x = v; }` 를 함께 적어야 한다.

## 8. 복사하면 사라지는 접근자, auto-accessor

클래스의 접근자는 인스턴스가 아니라 프로토타입에 있다. 스프레드, `Object.keys`, `JSON.stringify` 는 자체 프로퍼티만 본다.

```ts
class User {
	#name = 'lee';
	get name() { return this.#name; }
}

const copy = { ...new User() };
copy.name;   // TS2339: Property 'name' does not exist on type '{}'
```

스프레드는 컴파일러가 알고 있어 오류로 알려 준다. `JSON.stringify(new User())` 는 `{}` 를 반환하는데 이쪽은 아무 경고가 없다. 응답으로 내보낼 클래스라면 `toJSON` 을 정의하거나 일반 객체로 변환하는 함수를 둔다.

객체 리터럴의 getter 는 자체 프로퍼티라 스프레드에 포함된다. 대신 복사하는 순간 getter 가 한 번 실행되고 결과가 값으로 굳는다. 타입도 이에 맞춰 바뀐다. 원본에서는 읽기 전용이던 프로퍼티가 사본에서는 대입 가능하다.

표준 데코레이터와 함께 들어온 `accessor` 키워드는 비공개 저장소와 getter, setter 를 한 번에 만든다.

```ts
class Model {
	accessor count = 0;
}
// es2022 출력
// #count_accessor_storage = 0;
// get count() { return this.#count_accessor_storage; }
// set count(value) { this.#count_accessor_storage = value; }
```

타입은 읽기와 쓰기가 같다. 접근자이므로 스프레드에서는 똑같이 빠진다. 저장소가 `#` 필드라서 생기는 차이가 하나 더 있다. 부모 생성자가 자식이 재정의한 메서드를 호출하고 그 메서드가 `count` 에 대입하면, 아직 저장소가 만들어지지 않아 `Cannot write private member` 로 즉시 실패한다. 일반 필드였다면 대입이 성공한 뒤 필드 초기화가 그 값을 덮어쓴다. 조용히 틀리는 대신 시끄럽게 실패하는 쪽이라 오히려 찾기 쉽다.

## 9. 선택 기준

접근자를 쓸지 정할 때는 세 가지를 묻는다. 대입한 값을 그대로 다시 읽을 수 있는가, 두 번 읽어도 같은가, 이 객체가 복사되거나 직렬화되는가. 앞의 둘이 아니면 메서드로 만들고, 마지막이 그렇다면 일반 프로퍼티나 변환 함수를 쓴다.

| 상황 | 권장 |
|---|---|
| 입력을 정규화해 한 타입으로 보관 | 읽기·쓰기 타입이 다른 접근자, 클래스에만 둔다 |
| 같은 모양을 인터페이스로 공개 | 읽기·쓰기 타입을 같게 하고 변환은 메서드로 |
| 다른 필드에서 계산하는 값 | getter 전용, 갱신 대상에서 이름을 제외 |
| 호출마다 달라지는 값 | 메서드 |
| DTO, API 응답 | 접근자를 쓰지 않는 일반 객체 |

코드 리뷰에서 가장 먼저 볼 것은 setter 만 있는 프로퍼티와, 부모의 접근자를 한쪽만 재정의한 클래스다. 둘 다 컴파일러가 조용하고 결과는 `undefined` 나 `TypeError` 로 나타난다.

## 참고

- TypeScript 4.3, Separate Write Types on Properties: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-3.html
- TypeScript 5.1, Unrelated Types for Getters and Setters: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-1.html
- TypeScript 4.9, Auto-Accessors in Classes: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html
- TypeScript Handbook, Classes: https://www.typescriptlang.org/docs/handbook/2/classes.html
- MDN, Public class fields: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Public_class_fields
- MDN, Object.assign: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign
