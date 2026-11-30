---
layout: post
title: "TypeScript 기초: 타입 주석부터 유니온, 제네릭까지 정리"
date: 2026-11-30 17:00:00 +0900
categories: [개념]
tags: [typescript, type, union, generic, nextjs]
mermaid: true
---

오늘(11/30)부터 `13_Next` 수업이 시작됐다. Next.js를 배우기 전에 먼저 **TypeScript**를 익혔고, `01_typescript` 폴더에서 `00_intro`부터 `04_generic`까지 다섯 챕터를 실습했다. 이 글은 실습 파일에 적힌 코드와 수업 주석을 따라가며 "타입을 왜 붙이는지"를 정리한 글이다.

> 코드는 수업 실습 파일(`13_Next/01_typescript`)의 내용이다. 실습 환경은 `tsx`로 `.ts` 파일을 바로 실행하고, `tsc`로 타입을 검사하는 구성이다. 주석 처리된 에러 줄은 "주석을 풀면 컴파일 에러가 난다"는 수업 설명이며, 이 글에서 에러 메시지 문구를 직접 확인해 옮긴 것은 아니다.

## 1. 쉽게 말하면: 상자에 이름표를 붙이고 검사원을 세우기

JavaScript의 변수는 이름표 없는 상자다. 숫자가 들어 있는지 글자가 들어 있는지 열어 봐야 안다. 그래서 `10 + '20'`을 더하면 `'1020'`이라는 엉뚱한 결과가 나와도 **프로그램을 실행하기 전에는 아무도 알려 주지 않는다.**

TypeScript는 상자마다 `number`, `string` 같은 **이름표를 붙이게 하고, 실행하기 전에 검사원이 먼저 돌아다니는** 언어다. 숫자 상자에 글자를 넣으려 하면 검사원이 바로 빨간 줄을 긋는다. 실행할 때는 이름표를 다 떼고 평범한 JavaScript로 번역되어 돌아간다.

![이름표 없는 JS 상자와 이름표 붙은 TS 상자 비교]({{ site.baseurl }}/assets/images/2026-11-30-typescript-label-box.svg)

```mermaid
flowchart LR
    A["hello.ts 타입 포함 코드"] --> B["tsc 타입 검사 + 번역"]
    B -->|타입 오류| C["컴파일 에러 실행 전에 발견"]
    B -->|통과| D["hello.js 타입이 지워진 JS"]
    D --> E["Node.js / 브라우저에서 실행"]
```

## 2. 00_intro: JS는 동적 타입, TS는 정적 타입

`hello.ts`에서 같은 덧셈을 두 방식으로 써서 비교했다.

```ts
function js(a: any, b: any){
    return a+b;
}
console.log('js 방식의 문제 :', js(10,'20'));   // 1020 (에러 없이 이상한 결과)

function ts(a:number, b:number ) : number {
    return a+b;
}
// console.log('ts 의 장점:', ts(10,'20'));     // 주석을 풀면 컴파일 시점에 오류
console.log('ts 의 장점:', ts(10,20));
```

| 구분 | JavaScript | TypeScript |
|---|---|---|
| 타입 방식 | 동적 타입 (변수에 아무 값이나 들어감) | 정적 타입 (지정한 타입만 들어감) |
| 오류 발견 시점 | 실행 중(런타임) | 실행 전(컴파일) |
| 실행 방법 | 그대로 실행 | `tsc`로 JS로 번역한 뒤 실행 |
| 협업 | 코드를 읽어야 타입을 짐작 | 타입이 문서 역할 |

Java처럼 변수, 매개변수, 반환값의 타입을 미리 적는 방식이라 Java를 배운 입장에서는 낯설지 않았다. 문법은 Java와 순서가 반대라는 점만 기억하면 된다. Java는 `int a`, TS는 `a: number`처럼 **이름 뒤에 `: 타입`** 을 쓴다.

### tsconfig.json: 꼭 필요한 옵션만

| 옵션 | 의미 |
|---|---|
| `target: es2022` | 번역 결과 JS의 문법 버전 |
| `module: nodenext` | Node.js 기준 모듈 방식 |
| `moduleDetection: force` | 모든 파일을 독립 모듈로 취급 (파일끼리 변수 이름이 겹쳐도 에러 없음) |
| `rootDir` / `outDir` | 원본 `.ts` 위치 / 결과 `.js`가 생기는 `./dist` |
| `strict: true` | 엄격한 검사 (null 체크, 암묵적 any 금지). 항상 켜고 쓴다 |
| `skipLibCheck` | `node_modules` 내부 타입 파일 검사 생략 (속도 향상) |

실습 파일들은 `name`, `User` 같은 이름을 챕터마다 반복해서 쓰는데, `moduleDetection: force` 덕분에 충돌 없이 각각 실행된다.

## 3. 01_type: 기본 타입

### 타입 주석과 타입 추론

타입을 직접 적는 것이 **타입 주석**, 초기값을 보고 TS가 알아서 정하는 것이 **타입 추론**이다.

```ts
let name : String = 'raccoon';   // 타입 주석
let age = 20;                     // 추론: number
```

> 실습 코드에는 `String`(대문자)로 적혀 있다. 이건 원시 타입 `string`이 아니라 래퍼 객체 타입이다. 일반적으로는 소문자 `string`을 쓰는 것이 권장되므로, 직접 코드를 쓸 때는 소문자로 적는 습관을 들이려 한다. (TypeScript 핸드북의 "Everyday Types"에서 `string`, `number`, `boolean`을 원시 타입으로 설명한다.)

### 배열, 튜플, 객체

```ts
let scores  : number[]        = [10,20,30];   // 가장 많이 쓰는 형태
let scores2 : Array<number>   = [10,20,30];   // 제네릭 형태
let person  : [String, number] = ['raccoon', 20];  // 튜플: 길이와 위치별 타입이 고정

let menu: {
    readonly id: number,   // 읽기 전용
    name : string,
    email? : string        // 선택 속성 (있어도, 없어도 됨)
} = {id:1, name:'raccoon'};

// menu.id = 2;        수정 불가
// menu.price = 2000;  정의하지 않은 속성은 추가 불가
```

| 문법 | 의미 | Java로 비유하면 |
|---|---|---|
| `number[]` | 같은 타입의 배열 | `int[]` |
| `Array<number>` | 위와 같은 의미의 제네릭 표기 | `List<Integer>` |
| `[String, number]` | 길이, 위치별 타입 고정 | (딱 맞는 대응이 없음) |
| `readonly` | 한 번 정하면 수정 불가 | `final` |
| `email?` | 있어도 되고 없어도 되는 속성 | 값이 `null`일 수 있는 필드 |

### any와 unknown

둘 다 "아무 값이나 들어간다"는 점은 같지만 **사용하는 쪽에서 갈린다.**

```ts
let test : any = 'hi';
test = 20;
console.log(test.toUpperCase());   // 컴파일은 통과, 실행하면 에러! (20에는 toUpperCase가 없음)

let test2 : unknown = 'hi';
if (typeof test2 === 'string') {
    console.log(test2.toUpperCase());  // 이 블록 안에서는 string이 확실하다
}
```

| 구분 | any | unknown |
|---|---|---|
| 값 대입 | 무엇이든 가능 | 무엇이든 가능 |
| 사용 전 타입 확인 | 불필요 (검사를 포기) | 필수 (안 하면 컴파일 에러) |
| 런타임 에러 위험 | 높음 | 낮음 ("안전한 any") |
| 쓰는 상황 | 가급적 피한다 | 외부 API 응답, `json()` 파싱 결과처럼 타입을 미리 알 수 없을 때 |

`any`를 쓰면 TS를 쓰는 이유 자체를 포기하는 셈이라, 타입을 모를 땐 `unknown`으로 받고 `typeof`로 좁혀서 쓰는 것이 수업의 결론이었다.

### 함수 타입

```ts
function add(a: number, b: number) : string {
    return "a+b 의 결과 : "+(a+b);
}
const multiply = (a: number, b:number): void => console.log(a*b);
```

`function 함수명(매개변수: 타입): 반환타입`이 기본 구조다. 반환값이 없으면 `void`를 쓴다. `add`처럼 숫자를 받아 **문자열을 반환**하도록 해도 반환 타입만 맞으면 문제없다. 반환 타입이 달라지면 호출하는 쪽에서 받는 값의 타입도 달라진다는 점이 핵심이다.

## 4. 02_alias: 타입에 별칭 붙이기

객체 타입을 변수마다 매번 풀어서 쓰면 같은 구조가 여기저기 반복되고, 구조가 바뀌면 전부 찾아 고쳐야 한다. 그래서 `type`으로 **한 번만 선언하고 별칭으로 가져다 쓴다.**

```ts
type User = {
    id : number,
    name: string,
    age : number
}

const user1 : User = {id : 1, name : 'raccoon', age:20};
const user2 : User = {id : 2, name : 'tiger', age:40};
```

수업에서는 Java의 DTO와 같은 역할이라고 설명했다. 구조를 한 곳에 모아 두면, 필드가 바뀔 때 `type User`만 고치면 `User`를 쓰는 모든 곳에서 타입 검사가 다시 걸린다.

## 5. 03_union-intersection: 합치기와 교집합

### 유니온 `|`: A 이거나 B

```ts
let id : string | number | boolean;
id = 1;  id = 'user01';  id = true;   // 모두 허용

type User = {id : number, name : string};

function printUserName(user: User | null): void {
    if (user === null) {
        console.log('로그인 해주세요~');
        return;
    }
    console.log(`${user.name} 님 환영함당`);   // 여기서 user는 User로 확정
}
```

가장 많이 쓰는 형태가 **`타입 | null`** 이다. "값이 없을 수도 있다"를 타입으로 표현하는 것이다. `null` 검사를 먼저 하고 `return`하면, 그 아래에서는 TS가 `user`를 `User`로 확정해 주어 안전하게 `user.name`을 쓸 수 있다. `strict: true`일 때 null 체크가 켜지는 것과 이어지는 내용이다.

### 인터섹션 `&`: A 이면서 동시에 B

```ts
type Person  = { name : string, age : number }
type Student = { school : string, salary : number }

type StudentPerson = Person & Student;

const sp : StudentPerson =
    {name : "조평훈", age:20, school:"을지대", salary:300000}
```

두 타입의 속성을 **전부** 가진 새 타입이 된다. 그래서 `sp`에는 네 속성이 모두 있어야 한다. 하나라도 빠지면 컴파일 에러다.

| 구분 | 유니온 `\|` | 인터섹션 `&` |
|---|---|---|
| 읽는 법 | A **이거나** B | A **이면서** B |
| 값이 가져야 할 것 | 둘 중 하나의 구조 | 두 구조의 속성 전부 |
| 대표 용도 | `User \| null`, `string \| number` | 여러 타입을 합쳐 새 타입 만들기 |

## 6. 04_generic: 타입도 매개변수로 받는다

제네릭은 함수를 **호출할 때 타입을 정하는** 문법이다. `<T>`는 "아직 정해지지 않은 타입"의 자리 표시자다.

```ts
function test<T>(value:T): T {
    return value;
}
const num = test<number>(10);      // T = number
const str = test<string>('raccoon');// T = string
```

넣은 값의 타입이 그대로 반환 타입이 된다. 이 부분이 `any`와 다르다. `any`로 받으면 결과의 타입 정보가 사라지지만, 제네릭은 **타입 정보를 유지한 채로** 재사용할 수 있다.

실용적인 예는 배열에서 첫 번째 값을 꺼내는 함수다.

```ts
type Member = { id : number, name:string }

const memberList : Member[] = [
    {id: 1, name : 'raccoon'},
    {id: 2, name : 'tiger'},
];

function getFirst<T>(list:T[]): T {
    return list[0];
}
console.log(getFirst<Member>(memberList));   // { id: 1, name: 'raccoon' }
```

`T[]`를 받아 `T`를 돌려주므로 `Member[]`를 넣으면 `Member`가, `number[]`를 넣으면 `number`가 반환된다. 수업에서는 Java의 `List<MemberDTO>`와 같은 개념이라고 설명했다. 같은 함수 하나로 어떤 타입의 배열이든 처리하면서도 타입 검사는 유지된다.

## 7. 오늘 배운 것 한눈에 보기

| 챕터 | 핵심 문법 | 한 줄 요약 |
|---|---|---|
| 00_intro | `: 타입` | 실행 전에 타입 오류를 잡는다 |
| 01_type | `number[]`, 튜플, `readonly`, `?`, `unknown` | 값의 모양을 정확히 적는다. `any`는 피하고 `unknown`을 쓴다 |
| 02_alias | `type` | 반복되는 객체 구조에 이름을 붙인다 |
| 03_union-intersection | `\|`, `&` | 타입을 합쳐서(이거나) 또는 겹쳐서(이면서) 만든다 |
| 04_generic | `<T>` | 호출 시점에 타입을 정해 재사용한다 |

## 마치며

오늘 가장 크게 와닿은 것은 **"TS의 타입은 실행되는 코드가 아니라, 실행 전에 실수를 막아 주는 장치"** 라는 점이다. `any`를 쓰면 이 장치가 꺼진다는 것을 `toUpperCase()` 예제로 확인했다. 앞으로 React와 Next를 TS로 쓸 때 props와 API 응답에 타입을 붙이게 될 텐데, 특히 `fetch`로 받은 JSON을 어떤 타입으로 받을지가 오늘 배운 `unknown`, `type`, 제네릭과 바로 이어질 것 같다.

## 더 학습하면 좋은 개념

- **타입 좁히기(Type Narrowing)** — `typeof`, `=== null` 검사로 유니온 타입을 하나로 좁히는 원리다. `unknown`과 `User | null`을 안전하게 쓰려면 반드시 필요하다.
- **`type`과 `interface`의 차이** — 둘 다 객체 구조를 정의하는데, 확장 방식(`&` vs `extends`)과 선언 병합 등에서 차이가 있다. React props 타입에서 둘 중 무엇을 쓸지 정할 때 필요하다.
- **리터럴 타입과 열거** — `'success' | 'error'`처럼 정해진 값만 허용하는 유니온이다. 상태값을 문자열 오타 없이 다루는 데 쓰인다.
- **제네릭 제약(`T extends ...`)** — `T`에 "이런 속성은 있어야 한다"는 조건을 거는 문법이다. 제네릭을 `getFirst`보다 넓게 쓰려면 알아야 한다.
- **컴포넌트 props에 타입 붙이기** — 이번 주 React 실습(props, useState, fetch)에 TS를 적용하는 방법이다. 오늘 배운 문법이 실제로 쓰이는 지점이다.

## 참고 자료

- [TypeScript 핸드북 - Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript 핸드북 - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript 핸드북 - Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript - tsconfig 레퍼런스](https://www.typescriptlang.org/tsconfig/)
