## 상수

상수는 대문자와 스네이크 표기법을 사용합니다.

- 스네이크 표기법 : `namimg_conventions`

```jsx
const USER_NAME;
```

## 변수 및 함수

변수 및 함수는 카멜 케이스를 사용합니다.

- 카멜 케이스 : `camelCase`

```jsx
// 배열 : 복수형으로 사용
const dataLists = [];

// 정규표현식 : 'r'로 시작
const rNamePattern = /.*/;

// 이벤트 핸들러 : 'on'으로 시작
const onClick = () => {};
const onChange = () => {};

// 불린 값 : 'is'로 시작
const isLoading = false;

// Fetch 함수 : HTTP 메서드로 시작
const getEngineList = () => {};
```

## boolean 타입 변수

`boolean` 타입의 변수는 `is`, `has` 접두사를 사용합니다.

```jsx
let isBoolean = true;
const IS_BOOLEAN = true; // 불변의 불린 값
let hasBoolean = false;
const HAS_BOOLEAN = false;
```

## 컴포넌트 네이밍

컴포넌트는 파스칼 케이스를 사용합니다.

- 파스칼 케이스 : `PascalCase`

```jsx
// 컴포넌트 예시
function PascalCase() {
  return <></>;
}
```

## 이벤트 핸들러 네이밍 규칙

- props로 전달되는 이벤트 리스너는 on~ 형식으로 작성합니다. (ex : `onClick`, `onChange`)
- 함수는 동작을 나타내는 handle~ 형식으로 작성합니다. (ex : `handleClick`, `handleSubmit`)

```jsx
<MyComponent onClick={handleClick} />

function MyComponent({ onClick }) {
  return <p onClick={onClick}>클릭</p>;
}
```


## 태그 네이밍 규칙

- Styled Component 태그 생성 시, 태그명을 명확하게 작성하여 의미를 전달하는 데 중점을 둡니다.
- 길더라도 의미를 명확히 전달할 수 있도록 작성합니다.
- 네이밍 규칙
    - 전체 영역 : `Container`
    - 영역의 묶음 : `{Name}Area`
    - 의미 없는 태그에는 `<>` 를 사용합니다.

```jsx
<Container>
  <ContainerArea>
    <Contents />
    ...
  </ContainerArea>
</Container>
```

## 폴더 네이밍 규칙

폴더 이름은 카멜 케이스를 사용하되, 컴포넌트 폴더는 파스칼 케이스로 작성합니다.

- 카멜 케이스 : `componentName`
- 파스칼 케이스 : `ComponentName`

## 파일 네이밍 규칙

- 컴포넌트 파일에만 `.jsx` 확장자를 사용하고, 그 외에는 `.js`를 사용합니다.
- `customHook` 파일은 “use + 함수명” 형식으로 작성합니다. (ex : `useFetch.js`)
- context 파일은 이름 뒤에 Context를 붙여서 작성합니다. (ex : `ThemeContext.js`)