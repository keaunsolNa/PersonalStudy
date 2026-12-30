Notion 원본: https://www.notion.so/4465a06fd6d38164a84eeb07eca136a5

# TypeScript 정규식 타이핑: 리터럴 구문 검사 범위, 캡처 그룹의 undefined 구멍, replace 콜백의 any, g 플래그 상태, 그룹 이름 추출 타입

> 2026-12-30 신규 주제 · 확장 대상: Javascript(정규식), TypeScript(템플릿 리터럴 타입)

## 학습 목표

- 컴파일러가 정규식 리터럴에서 잡는 오류와 잡지 못하는 오류를 구분한다.
- `exec`, `match`, `matchAll`, `replace` 의 결과 타입과 런타임 값이 어긋나는 지점을 찾는다.
- `g` 플래그 정규식을 재사용할 때 생기는 상태 버그를 재현하고 막는다.
- 패턴 문자열에서 그룹 이름을 뽑는 타입을 작성하고 그 한계를 정한다.

## 1. 정규식은 타입 시스템의 사각지대다

정규식 리터럴의 타입은 패턴과 무관하게 항상 `RegExp` 다. 그룹이 몇 개인지, 어떤 그룹이 선택적인지, 이름이 무엇인지 타입에 남지 않는다. 그래서 결과를 꺼내 쓰는 코드는 겉으로 `string` 이지만 실제로는 `undefined` 일 수 있다.

대신 컴파일러는 5.5 부터 리터럴의 구문을 검사한다. 구문 검사와 결과 타입은 별개다. 전자는 꽤 촘촘하고 후자는 거의 비어 있다. 이 문서는 그 둘의 경계를 확인한다.

실험은 TypeScript 7.1.2 `--strict` 와 Node 22.24.0 에서 했다. 오류 메시지는 실제 출력이다.

## 2. 리터럴 구문 검사가 잡는 것

아래는 전부 컴파일 오류다.

| 패턴 | 오류 |
|---|---|
| `/(\d+)-(\w+/` | TS1005 `')' expected` |
| `/\2(a)/` | TS1533 없는 그룹을 가리키는 역참조 |
| `/(?<y>\d{4})-\k<year>/` | TS1532 `year` 라는 그룹이 없음 |
| `/[z-a]/` | TS1517 범위 순서 뒤집힘 |
| `/a{3,1}/` | TS1506 수량자 순서 뒤집힘 |
| `/\p{Script=Hangull}/u` | TS1526 없는 유니코드 속성 값 |
| `/x/gg` | TS1500 플래그 중복 |
| `/x/uv` | TS1502 `u` 와 `v` 동시 사용 |
| `/\-/u` | TS1535 `u` 모드에서 불필요한 이스케이프 |
| `/a**/` | TS1507 반복할 대상 없음 |

TS1532 와 TS1533 은 특히 쓸모가 있다. JavaScript 는 `u` 플래그가 없을 때 없는 그룹의 `\2` 를 오류로 보지 않고 8진 이스케이프로 읽는다. 매칭이 안 될 뿐 아무 신호가 없는 버그를 컴파일러가 대신 알려 준다.

검사는 `target` 에도 반응한다. 이름 있는 그룹은 ES2018 미만에서 TS1503, `v` 플래그는 ES2024 미만에서 TS1501, `(?i:a)` 같은 부분 수정자는 ES2025 미만에서 TS18062 가 난다. 이 오류는 문법이 틀렸다는 뜻이 아니라 배포 대상 엔진이 모를 수 있다는 뜻이다. 컴파일러는 정규식을 낮은 버전 문법으로 바꿔 주지 않으므로, `target` 만 올려 오류를 없애면 구형 브라우저에서 스크립트 전체가 구문 오류로 멈춘다.

그룹 이름 중복은 위치에 따라 갈린다. `/(?<n>a)(?<n>b)/` 는 언제나 TS1515 다. `/(?<n>a)|(?<n>b)/` 처럼 서로 다른 분기에 있으면 ES2025 부터 허용되고, 그 아래에서는 TS18063 이다.

## 3. 잡지 못하는 것

```typescript
const a = new RegExp("(");        // 통과. 실행하면 SyntaxError: Unterminated group
const b = new RegExp("a", "gg");  // 통과. 플래그도 그냥 string
const c = /(?<=a+)b/;             // target ES2015 에서도 통과
const d = /[A-z]/;                // 통과. '_' 도 매칭된다
const e = /^\d+|\d+$/;            // 통과. '12abc' 가 true
```

첫 두 줄은 생성자 인자가 `string` 이라 검사 대상이 아니다. 동적으로 만들 이유가 없으면 리터럴로 쓰는 것만으로 검사를 얻는다.

세 번째는 의외다. 룩비하인드는 ES2018 문법인데 이름 있는 그룹과 달리 `target` 검사가 붙지 않는다. `target` 오류가 없다는 사실을 호환성 보증으로 읽으면 안 된다.

나머지는 문법상 옳고 뜻이 틀린 경우다. `[A-z]` 에는 대문자와 소문자 사이의 `[ \ ] ^ _` 와 백틱이 들어간다. `^\d+|\d+$` 는 "숫자로 시작하거나 숫자로 끝나는" 이다. 전체가 숫자여야 한다면 `^(?:\d+|...)$` 로 묶는다. 이런 오류는 테스트로만 잡힌다.

사용자 입력을 패턴에 끼워 넣는 것도 타입으로 막을 수 없다. `new RegExp("a.b")` 는 `axb` 에 매칭된다. `RegExp.escape` 는 `--lib esnext` 에서 타입이 보이지만 Node 22.24.0 에는 구현이 없어 `typeof` 결과가 `undefined` 였다. 타입 선언과 런타임이 따로 움직이는 전형적인 예다.

## 4. exec 결과: 그룹이 string 이라는 거짓말

```typescript
const m = /(?<y>\d+)-(\d+)?/.exec("2026-");
if (m) {
	m[2].length;            // 타입 string, 실제 undefined → TypeError
	m[9];                   // 타입 string. 그룹이 9개나 없지만 오류 없음
	m.groups!.zzz.length;   // 타입 string. 그런 이름은 없음
}
```

`RegExpExecArray` 는 `string[]` 을 확장하고, `groups` 는 `{ [key: string]: string } | undefined` 다. 선택적 그룹, 매칭되지 않은 분기의 그룹, 존재하지 않는 번호와 이름이 모두 `string` 으로 보인다. `/(a)|(b)/.exec("b")` 의 실제 값은 `["b", undefined, "b"]` 다.

`noUncheckedIndexedAccess` 를 켜면 `m[0]` 만 `string` 이고 나머지는 전부 `string | undefined` 가 된다. `m[0]` 이 예외인 이유는 `RegExpExecArray` 가 `0: string` 을 따로 선언하기 때문이다. 이 옵션은 `strict` 에 포함되지 않으므로 별도로 켜야 한다.

| 식 | strict 만 | noUncheckedIndexedAccess 추가 |
|---|---|---|
| `m[0]` | `string` | `string` |
| `m[1]`, `m[9]` | `string` | `string \| undefined` |
| `m.groups!.y` | `string` | `string \| undefined` |
| `const [, y] = re.exec(s)!` | `string` | `string \| undefined` |
| `m.index` | `number` | `number` |
| `m.indices` | `... \| undefined` | `... \| undefined` |

옵션을 켜면 반대 문제가 생긴다. 항상 존재하는 필수 그룹에도 검사를 요구한다. 그 자리에 `!` 를 붙이기 시작하면 정작 위험한 선택적 그룹까지 `!` 로 덮인다. 그래서 필수 그룹 확인을 함수 하나에 모으는 편이 낫다.

```typescript
function requireGroups<K extends string>(
	m: RegExpExecArray | null,
	...keys: K[]
): Record<K, string> | null {
	if (m === null) {
		return null;
	}
	const out = {} as Record<K, string>;
	for (const key of keys) {
		const value = m.groups?.[key];
		if (value === undefined) {
			throw new Error(`missing group: ${key}`);
		}
		out[key] = value;
	}
	return out;
}

const d = requireGroups(/(?<y>\d+)-(?<m>\d+)?/.exec("2026-12"), "y", "m");
d?.y;   // string
```

매칭 실패는 `null`, 그룹 부재는 예외로 나눴다. 앞의 것은 입력 문제이고 뒤의 것은 패턴과 코드가 어긋난 프로그래밍 오류이기 때문이다. `"2026-"` 을 넣으면 `missing group: m` 으로 멈춘다.

## 5. match, matchAll, split 의 차이

`match` 는 `g` 유무에 따라 전혀 다른 값을 돌려주지만 타입은 하나다.

```typescript
"aXbX".match(/X/g);          // ["X", "X"]
"aXbX".match(/X/g)!.index;   // 타입 number | undefined, 실제 undefined
"aXbX".match(/X/)!.index;    // 타입 number | undefined, 실제 1
```

`g` 가 있으면 전체 매칭 문자열만 남고 그룹과 `index` 가 사라진다. `RegExpMatchArray` 의 `index` 가 선택적인 이유다. 위치가 필요하면 `exec` 이나 `matchAll` 을 쓴다. 이쪽의 `index` 는 `number` 로 확정돼 있다.

`matchAll` 에는 다른 구멍이 있다. `"x".matchAll(/a/)` 는 타입 검사를 통과하지만 실행하면 `called with a non-global RegExp argument` 라는 TypeError 가 난다. 플래그가 타입에 없으니 컴파일러가 알 방법이 없다. `replaceAll` 에 `g` 없는 정규식을 넘겨도 똑같이 통과하고 실행 중에 실패한다.

`split` 의 반환 타입은 `string[]` 이다. 구분자에 캡처 그룹이 있으면 그룹 값이 결과에 끼어든다. `"a;b,c".split(/(;)|,/)` 는 `["a", ";", "b", undefined, "c"]` 다. 여기서도 `undefined` 가 `string[]` 안에 숨는다. 구분자를 버릴 생각이면 `(?:...)` 로 묶는다.

## 6. replace 콜백: 매개변수가 any 다

```typescript
s.replace(/(a)?b/g, (whole, a, offset) => a.toUpperCase());
```

`a` 와 `offset` 에 오류가 없는 이유는 타입이 좁혀져서가 아니라 `any` 이기 때문이다. 표준 라이브러리 선언이 `(substring: string, ...args: any[]) => string` 이다. `noImplicitAny` 는 문맥에서 온 `any` 를 보고하지 않는다. 위 코드는 입력이 `"b"` 면 `Cannot read properties of undefined` 로 죽는다.

직접 타입을 적어도 검증되지 않는다. 그룹이 두 개인 패턴에서 두 번째를 `b: number` 로 적어도 통과했다. `any` 는 무엇에든 대입되기 때문이다. 따라서 주석은 검사가 아니라 선언이다. 선택적 그룹은 스스로 `string | undefined` 로 적어 두어야 이후 줄에서 보호를 받는다.

```typescript
s.replace(/(a)?b/g, (whole, a: string | undefined) => a?.toUpperCase() ?? "");
```

인자의 순서도 패턴에 따라 밀린다. `/(?<y>\d+)-(\d+)/` 로 콜백 인자를 찍으면 전체, 그룹 1, 그룹 2, 오프셋, 원본 문자열, 이름 그룹 객체 순서다. 그룹을 하나 추가하면 오프셋 자리에 문자열이 들어온다. 오프셋이나 이름 그룹이 필요하면 `matchAll` 로 순회하는 쪽이 안전하다.

치환 문자열에는 `$` 규칙이 있다. `"price".replace("price", "$&100")` 의 결과는 `price100` 이다. 금액이나 사용자 입력처럼 `$` 가 들어올 수 있는 값은 `() => value` 로 감싸면 그대로 들어간다.

## 7. g 플래그 정규식은 상태를 가진다

```typescript
const HAS_A = /a/g;
["a1", "a2", "a3", "a4"].filter((x) => HAS_A.test(x));
// ["a1", "a3"]
```

네 개가 모두 매칭돼야 하는데 절반만 남는다. `g` 나 `y` 가 있는 정규식은 `test` 와 `exec` 이 성공할 때 `lastIndex` 를 다음 위치로 옮기고, 다음 호출은 거기서 시작한다. 다른 문자열을 넘겨도 초기화되지 않는다. 실패하면 0 으로 돌아가므로 하나 걸러 하나씩 성공한다.

모듈 상수로 뽑은 정규식에서 자주 나온다. 단위 테스트가 한 번만 호출하면 통과하고, 서버에서는 요청마다 결과가 번갈아 바뀐다. `RegExp` 타입에 플래그 정보가 없어 컴파일러는 도와주지 못한다. 규칙은 간단하다. `test` 에 쓸 정규식에는 `g` 를 붙이지 않는다. 여러 건을 찾을 때는 `matchAll` 을 쓴다. `matchAll` 은 정규식을 복제해 순회하므로 원본의 `lastIndex` 를 건드리지 않는다.

플래그를 타입으로 드러내고 싶다면 브랜드를 붙이는 방법이 있다. 다만 리터럴마다 팩토리를 거쳐야 하므로 비용에 비해 얻는 것이 적다. 대부분의 팀에는 린트 규칙이나 코드 리뷰 항목이 현실적이다.

## 8. 그룹 이름을 타입으로 뽑기

리터럴에서는 불가능하지만 패턴을 문자열로 받으면 템플릿 리터럴 타입으로 이름을 읽을 수 있다.

```typescript
type Names<S extends string> =
	S extends `${infer H}(?<${infer R}`
		? H extends `${string}\\` ? Names<R>
		: R extends `${"=" | "!"}${string}` ? Names<R>
		: R extends `${infer N}>${infer T}` ? N | Names<T>
		: never
	: never;

type Match<S extends string> = { [K in Names<S>]: string | undefined };

export function named<const S extends string>(source: S, flags = "") {
	const re = new RegExp(source, flags);
	return (input: string): Match<S> | null => {
		re.lastIndex = 0;
		const m = re.exec(input);
		return m === null ? null : ({ ...m.groups } as Match<S>);
	};
}

const ym = named("^(?<year>\\d{4})-(?<month>\\d{2})$");
const r = ym("2026-12");
if (r) {
	r.year;   // string | undefined
	r.day;    // TS2339: Property 'day' does not exist
}
```

처음 구현은 `(?<` 와 `>` 사이를 한 번에 추론했다. 그러자 `(?<=a)(?<x>b)` 에서 `=a)(?<x` 를 이름으로 읽고, 룩비하인드로 판정해 버리면서 뒤의 `x` 까지 잃었다. `(?<` 바로 뒤 글자를 먼저 보고 `=` 나 `!` 면 건너뛰도록 고치자 `"x"` 가 나왔다. 재귀 파서는 구분자를 넓게 잡을수록 이런 식으로 조용히 틀린다. `Names` 의 결과를 고정하는 타입 테스트를 같이 두는 이유다.

한계도 분명하다. 첫째, `String.raw` 로 쓴 패턴은 반환 타입이 `string` 이라 이름이 하나도 나오지 않는다. 역슬래시를 두 번 써야 한다. 둘째, 문자 클래스 안의 `(?<` 나 겹친 역슬래시를 정확히 해석하지 않는다. 셋째, 리터럴을 포기하므로 2절의 구문 검사를 잃는다.

| 방식 | 구문 검사 | 그룹 이름 | 선택적 그룹 |
|---|---|---|---|
| 리터럴 + `exec` | 있음 | 없음 | `string` 으로 보임 |
| 리터럴 + `noUncheckedIndexedAccess` | 있음 | 없음 | 전부 `undefined` 포함 |
| 리터럴 + `requireGroups` | 있음 | 호출부에 직접 기재 | 누락 시 예외 |
| `named("...")` | 없음 | 추론 | 전부 `undefined` 포함 |

기본값은 세 번째다. 구문 검사를 유지하면서 결과 타입도 정확하다. 네 번째는 라우트 패턴처럼 문자열 패턴이 이미 설정값인 경우에 맞다.

## 9. 한글과 유니코드에서 생기는 차이

`u` 플래그가 없으면 `\p{Lu}` 는 속성이 아니라 글자 `p` 로 읽힌다. `/\p{Lu}/.test("A")` 는 `false` 다. TypeScript 는 이것을 TS1530 으로 잡아 주므로 리터럴로 쓰는 이득이 크다. `.` 도 `u` 없이는 UTF-16 단위로 센다. `/^.$/.test("😀")` 는 `false`, `u` 를 붙이면 `true` 다.

이름 검증에 흔히 쓰는 `/^[가-힣]+$/` 는 완성형만 받는다. 자모가 분리된 NFD 문자열은 화면에 똑같이 보여도 `false` 다. macOS 에서 올라온 파일명처럼 NFD 가 섞이는 경로라면 검사 전에 `normalize("NFC")` 를 거친다.

정리하면 정규식은 리터럴로 써서 구문 검사를 받고, 결과는 `string` 이라는 타입을 믿지 말고 한 함수에서 확인한다. `test` 용 정규식에 `g` 가 붙어 있는지는 사람이 본다.

## 참고

- TypeScript 5.5 Release Notes, Regular Expression Syntax Checking: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-5.html
- TypeScript TSConfig, noUncheckedIndexedAccess: https://www.typescriptlang.org/tsconfig/#noUncheckedIndexedAccess
- MDN, RegExp.prototype.lastIndex: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/lastIndex
- MDN, String.prototype.replace: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace
- MDN, String.prototype.matchAll: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/matchAll
