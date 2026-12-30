Notion 원본: https://www.notion.so/4465a06fd6d381b1a9afe5f3be71f021

# TypeScript DOM 이벤트 타이핑: target 과 currentTarget 의 타입 차이, querySelector 제네릭의 무검증 단언, 이벤트 맵과 폴백 오버로드, CustomEvent 확장

> 2026-12-30 신규 주제 · 확장 대상: Javascript(DOM·이벤트), React(이벤트 처리)

## 학습 목표

- `addEventListener` 의 두 오버로드가 언제 선택되는지 이벤트 이름의 타입으로 판단한다.
- `event.target` 이 `EventTarget | null` 인 이유를 설명하는 런타임 상황을 재현한다.
- `querySelector<T>` 를 런타임 검증이 있는 헬퍼로 바꾼다.
- 사용자 정의 이벤트를 전역 맵 확장과 타입 있는 버스 두 방식으로 작성하고 고른다.

## 1. DOM 타입은 선언일 뿐이다

`lib.dom.d.ts` 는 브라우저 명세에서 생성된 선언 파일이다. 컴파일러는 HTML 을 읽지 않으므로 어떤 요소가 실제로 있는지 모른다. 따라서 DOM 코드의 타입은 태그 이름과 이벤트 이름이라는 문자열 리터럴에서 최대한 짐작한 결과다. 짐작이 맞는 범위와 틀리는 범위를 아는 것이 핵심이다.

타입 실험은 TypeScript 7.1.2 `--strict --lib es2022,dom,dom.iterable`, 런타임 실험은 Chromium 159 에서 했다. 다른 브라우저의 동작은 확인하지 않았다.

## 2. querySelector: 선택자를 얼마나 이해하는가

| 호출 | 결과 타입 |
|---|---|
| `querySelector("button")` | `HTMLButtonElement \| null` |
| `querySelector("svg")` | `SVGSVGElement \| null` |
| `querySelector("button.save")` | `Element \| null` |
| `querySelector("form > input")` | `Element \| null` |
| `querySelector<HTMLInputElement>(".save")` | `HTMLInputElement \| null` |
| `getElementById("x")` | `HTMLElement \| null` |
| `el.closest("button")` | `HTMLButtonElement \| null` |
| `querySelectorAll("li")` | `NodeListOf<HTMLLIElement>` |

태그 이름 하나일 때만 `HTMLElementTagNameMap` 의 키로 인식된다. 클래스 하나만 붙어도 선택자를 해석하지 않고 `Element` 로 떨어진다.

다섯 번째 줄이 문제다. 선언은 `querySelector<E extends Element = Element>(selectors: string): E | null` 이다. `E` 는 반환 위치에만 나타나므로 인자로 확인할 방법이 없다. 형태만 제네릭이고 실제로는 `as HTMLInputElement` 와 같다. `.save` 가 `div` 여도 컴파일은 통과하고, `div.value` 는 오류 없이 `undefined` 가 된다. 제약이 막는 것은 `querySelector<string>` 같은 경우뿐이다.

생성자를 값으로 넘기면 타입과 검증이 함께 생긴다.

```typescript
export function must<E extends Element>(
	selector: string,
	ctor: new () => E,
	root: ParentNode = document,
): E {
	const el = root.querySelector(selector);
	if (!(el instanceof ctor)) {
		throw new Error(`${selector}: expected ${ctor.name}, got ${el?.constructor.name ?? "null"}`);
	}
	return el;
}

const amount = must("#amount", HTMLInputElement);   // HTMLInputElement
```

`E` 가 인자 위치에 나타나므로 추론이 되고, 마크업이 바뀌면 사용 지점이 아니라 조회 지점에서 멈춘다. `null` 처리도 한 번에 끝난다. 없을 수 있는 요소라면 예외 대신 `null` 을 돌려주는 짝을 하나 더 만든다.

## 3. addEventListener 의 두 오버로드

`HTMLInputElement` 의 선언을 줄이면 이렇다.

```typescript
addEventListener<K extends keyof HTMLElementEventMap>(
	type: K,
	listener: (this: HTMLInputElement, ev: HTMLElementEventMap[K]) => any,
	options?: boolean | AddEventListenerOptions): void;
addEventListener(
	type: string,
	listener: EventListenerOrEventListenerObject,
	options?: boolean | AddEventListenerOptions): void;
```

이벤트 이름이 맵의 키면 첫 번째가 선택돼 `"click"` 은 `PointerEvent`, `"input"` 은 `InputEvent`, `"change"` 는 `Event` 가 된다. 키가 아니면 두 번째로 떨어진다.

오타가 조용한 이유가 여기 있다. `"clik"` 은 사용자 정의 이벤트일 수 있으므로 두 번째 오버로드가 받아 주고 `e` 는 `Event` 가 된다. 오류는 콜백 안에서 `e.clientX` 를 쓸 때에야 나타나고, `Event` 의 멤버만 쓰면 끝까지 나타나지 않는다. 이름이 `let type: string` 처럼 넓어진 변수일 때도 마찬가지로 두 번째가 선택된다. 이름을 표로 관리한다면 `as const` 로 리터럴을 지킨다.

콜백 매개변수를 틀리게 적으면 오류는 나지만 메시지가 엉뚱하다.

```
inp.addEventListener("click", (e: KeyboardEvent) => {});
// TS2769: No overload matches this call.
//   The last overload gave the following error.
//     Type 'Event' is missing the following properties from type 'KeyboardEvent': ...
```

실제 원인은 `PointerEvent` 와 `KeyboardEvent` 의 불일치인데 메시지는 마지막 오버로드 기준으로 `Event` 를 말한다. 매개변수 표기를 지우고 추론된 타입을 확인하는 것이 빠르다. `inp.onclick = ...` 에 같은 콜백을 대입하면 오버로드가 없어 `PointerEvent` 가 바로 보인다.

## 4. target 이 넓은 이유

`event.target` 은 `EventTarget | null` 이고, 구체 타입이 붙은 이벤트에서도 그렇다. 이벤트는 거품처럼 올라오므로 리스너를 붙인 요소와 이벤트가 시작된 요소가 다르기 때문이다.

```html
<button id="b" data-id="7"><svg><circle /></svg></button>
```

버튼에 클릭 리스너를 달고 원을 누르면 `target` 은 `circle` 이다. Chromium 에서 확인한 값은 다음과 같다.

| 식 | 결과 |
|---|---|
| `e.target instanceof HTMLElement` | `false` |
| `e.target instanceof Element` | `true` |
| `e.target.closest("[data-id]").dataset.id` | `"7"` |

아이콘이 들어간 버튼에서 `(e.target as HTMLElement).dataset.id` 가 가끔 `undefined` 가 되는 버그가 이것이다. `dataset` 자체는 SVG 요소에도 있어 예외도 나지 않는다. 좁힐 때는 `HTMLElement` 가 아니라 `Element` 를 쓰고, 원하는 조상을 `closest` 로 찾는다.

```typescript
export function delegate<K extends keyof HTMLElementEventMap, E extends Element>(
	root: HTMLElement,
	type: K,
	selector: string,
	ctor: new () => E,
	handler: (event: HTMLElementEventMap[K], matched: E) => void,
	signal?: AbortSignal,
): void {
	root.addEventListener(type, (event) => {
		if (!(event.target instanceof Element)) {
			return;
		}
		const matched = event.target.closest(selector);
		if (matched instanceof ctor && root.contains(matched)) {
			handler(event, matched);
		}
	}, { signal });
}

delegate(document.body, "click", "button[data-id]", HTMLButtonElement, (e, button) => {
	button.disabled = true;   // e: PointerEvent, button: HTMLButtonElement
});
```

`root.contains` 가 필요한 이유는 `closest` 가 루트 바깥 조상까지 올라가기 때문이다.

`instanceof` 도 만능은 아니다. iframe 안에서 만든 요소는 다른 전역의 생성자를 쓰므로 바깥의 `HTMLElement` 로 검사하면 `false` 였다. 섀도 DOM 안에서 난 이벤트를 `document` 에서 받으면 `target` 이 호스트 요소로 바뀌어 있다. 실제 시작점은 `composedPath()[0]` 이며, 이 값은 이벤트 전달이 끝난 뒤에는 빈 배열이 된다.

## 5. currentTarget: 의미는 정확하고 타입은 넓다

`currentTarget` 은 리스너를 붙인 바로 그 요소다. 그런데 `lib.dom` 에서는 역시 `EventTarget | null` 이다. `Event` 타입에 요소 매개변수가 없기 때문이다. 리스너를 붙일 때 쓴 변수를 클로저로 그대로 쓰는 것이 가장 간단하다.

```typescript
inp.addEventListener("input", (e) => {
	inp.valueAsNumber;   // 단언이 필요 없다
});
```

`function` 으로 쓰면 `this` 가 `HTMLInputElement` 로 추론되지만, 화살표 함수로 바꾸는 순간 의미가 달라지므로 권하지 않는다.

`null` 이 붙은 것은 형식적인 표기가 아니다. 비동기 핸들러에서 실제로 `null` 이 된다.

```typescript
button.addEventListener("click", async (e) => {
	e.currentTarget;   // button
	await save();
	e.currentTarget;   // null
	e.target;          // 그대로 남아 있다
});
```

브라우저는 전달이 끝나면 `currentTarget` 을 비운다. `await` 뒤에 쓸 값은 앞에서 지역 변수로 옮긴다.

React 의 합성 이벤트는 선언이 다르다. `@types/react` 19.3.4 에서 `MouseEvent<HTMLButtonElement>` 의 `currentTarget` 은 `EventTarget & HTMLButtonElement` 이고 `target` 은 `EventTarget` 이다. 요소 타입은 붙인 쪽에만 보장된다는 뜻이 타입에 드러나 있다. `ChangeEvent<HTMLInputElement>` 는 예외로 `target` 에도 요소 타입이 붙는다. 폼 컨트롤의 변경 이벤트는 자식에서 시작될 일이 없어서 성립하는 약속이다.

## 6. 타입이 런타임보다 낙관적인 지점

`"input"` 은 `InputEvent` 로 선언돼 있다. 텍스트 입력에서는 맞다. 글자 `a` 를 치면 생성자가 `InputEvent` 이고 `inputType` 은 `insertText` 다. 그러나 체크박스와 `select` 에서 난 `input` 이벤트는 그냥 `Event` 였다.

```typescript
form.addEventListener("input", (e) => {
	e.inputType.startsWith("insert");   // 타입 통과, 체크박스에서 TypeError
});
```

폼 전체에 위임하는 자동 저장 코드에서 만난다. `e instanceof InputEvent` 로 먼저 좁힌다.

`"click"` 의 `PointerEvent` 도 비슷하다. 키보드 Enter 로 누르면 생성자는 `PointerEvent` 지만 `pointerType` 은 빈 문자열, `pointerId` 는 -1 이다. 테스트 코드가 `new MouseEvent("click")` 을 보내면 `PointerEvent` 도 아니다. `pointerType === "mouse"` 를 기본 분기로 두면 키보드 사용자가 빠진다.

값을 읽는 쪽도 확인이 필요하다. 빈 `input[type=number]` 의 `valueAsNumber` 는 `number` 타입이고 값은 `NaN` 이다. `FormData.get` 은 `FormDataEntryValue | null` 이라 문자열과 `File` 과 `null` 을 모두 나눠야 한다. 파일을 고르지 않은 파일 입력도 `null` 이 아니라 빈 `File` 을 준다. `MessageEvent.data` 는 `any` 라 `postMessage` 로 받은 값은 스키마 검증을 거쳐야 한다.

## 7. 핸들러 반환 타입과 async

리스너의 반환 타입은 `any` 나 `void` 라서 `async` 함수도 대입된다. 컴파일러는 아무 말도 하지 않는다. 문제는 예외다. 동기 핸들러가 던진 예외는 `window` 의 `error` 이벤트로 간다. `async` 핸들러가 던진 예외는 `unhandledrejection` 으로 간다. 오류 수집기를 `error` 에만 달아 두면 비동기 핸들러의 실패는 기록되지 않는다. 두 경우 모두 `button.click()` 을 호출한 쪽으로는 전파되지 않아 호출 뒤 코드는 계속 실행된다.

`typescript-eslint` 의 `no-misused-promises` 는 `void` 를 기대하는 자리에 Promise 를 돌려주는 함수를 보고한다. 규칙을 끄지 않는다면 핸들러 본문에서 `void run().catch(report)` 형태로 처리 경로를 드러낸다.

## 8. 리스너 해제

`removeEventListener` 는 타입, 함수 참조, 캡처 여부가 모두 같아야 지운다. 하나라도 다르면 아무 일도 하지 않는다. 타입 검사로는 드러나지 않는다.

```typescript
button.addEventListener("click", () => count++);
button.removeEventListener("click", () => count++);   // 다른 함수. 해제되지 않는다

button.addEventListener("click", handler, true);
button.removeEventListener("click", handler);         // 캡처 불일치. 해제되지 않는다
```

둘 다 실행해 보면 리스너가 살아 있다. `AbortSignal` 은 이 조건을 없앤다.

```typescript
const controller = new AbortController();
button.addEventListener("click", () => save(), { signal: controller.signal });
window.addEventListener("resize", () => layout(), { signal: controller.signal });
controller.abort();   // 둘 다 해제
```

함수 참조를 보관할 필요가 없고 여러 대상의 리스너를 한 번에 정리한다. React 의 `useEffect` 정리 함수에서도 `return () => controller.abort()` 한 줄이면 된다.

## 9. 사용자 정의 이벤트

콜백 매개변수를 `CustomEvent` 로 적으면 바로 오류가 난다.

```typescript
el.addEventListener("user:saved", (e: CustomEvent<{ id: number }>) => {});
// TS2769: Type 'Event' is missing ... from type 'CustomEvent<...>': detail, initCustomEvent
```

두 번째 오버로드의 리스너는 `(evt: Event) => void` 이고, `strictFunctionTypes` 때문에 더 좁은 매개변수를 받을 수 없다. 해결은 두 가지다.

첫째는 전역 이벤트 맵 확장이다.

```typescript
declare global {
	interface DocumentEventMap {
		"user:saved": CustomEvent<{ id: number }>;
	}
}
document.addEventListener("user:saved", (e) => {
	e.detail.id;   // number
});
```

받는 쪽만 타입이 생긴다. `dispatchEvent` 는 `Event` 를 받으므로 `detail` 을 틀리게 만들어 보내도 막지 못한다. 확장은 지정한 맵에만 적용돼 `HTMLElement` 에서 들으려면 `HTMLElementEventMap` 도 확장해야 한다. `new CustomEvent("x")` 의 `bubbles` 기본값은 `false` 라 버튼에서 보낸 이벤트가 `document` 에 도달하지 않는 것도 자주 놓친다.

둘째는 보내는 쪽까지 묶은 버스다.

```typescript
type Handler<T> = (detail: T) => void;

export class TypedBus<Events extends object> {
	readonly #target = new EventTarget();

	on<K extends keyof Events & string>(
		type: K, handler: Handler<Events[K]>, options?: AddEventListenerOptions): void {
		this.#target.addEventListener(
			type, (e) => handler((e as CustomEvent<Events[K]>).detail), options);
	}

	emit<K extends keyof Events & string>(
		type: K, ...args: Events[K] extends undefined ? [] : [detail: Events[K]]): void {
		this.#target.dispatchEvent(new CustomEvent(type, { detail: args[0] }));
	}
}

interface AppEvents { "user:saved": { id: number }; ready: undefined }
const bus = new TypedBus<AppEvents>();
bus.emit("ready");
bus.emit("user:saved", { id: 7 });
bus.emit("user:saved");        // TS2554: Expected 2 arguments, but got 1.
bus.emit("nope", { id: 1 });   // TS2345
```

단언 하나가 클래스 안에 갇히고, 비공개 `EventTarget` 이라 외부에서 다른 모양의 이벤트를 넣을 수 없다. 제약을 `Record<string, unknown>` 이 아니라 `object` 로 둔 것은 `interface` 에 인덱스 시그니처가 없어 대입되지 않기 때문이다. 인자 없는 이벤트를 받는 쪽의 `detail` 은 타입상 `undefined` 지만 실제 값은 `null` 이다. `CustomEvent` 가 비어 있는 `detail` 을 `null` 로 채운다.

| 상황 | 선택 |
|---|---|
| 웹 컴포넌트처럼 DOM 트리를 따라 올라가야 함 | 이벤트 맵 확장 |
| 모듈 사이 통지, DOM 과 무관 | 타입 있는 버스 |
| React 컴포넌트 사이 | 콜백 prop 이나 상태 저장소 |

DOM 코드에서 단언이 늘어난다면 조회와 위임을 헬퍼로 모으는 것이 먼저다. `as` 는 헬퍼 안 한 곳에 남기고, 나머지는 `instanceof` 가 타입과 값을 동시에 확인하게 한다.

## 참고

- TypeScript Handbook, DOM Manipulation: https://www.typescriptlang.org/docs/handbook/dom-manipulation.html
- DOM Standard, Events: https://dom.spec.whatwg.org/#events
- MDN, EventTarget.addEventListener: https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener
- MDN, Event.currentTarget: https://developer.mozilla.org/en-US/docs/Web/API/Event/currentTarget
- MDN, CustomEvent: https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent/CustomEvent
- typescript-eslint, no-misused-promises: https://typescript-eslint.io/rules/no-misused-promises/
