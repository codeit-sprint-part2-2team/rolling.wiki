## 블록 구문

한 줄짜리 블록일지라도 `{}` 를 생략하지 않고, 명확히 줄바꿈을 합니다.

```jsx
// bad
if (true) return 'hello';

// good
if (true) {
  return 'hello';
}
```


## 함수

컴포넌트는 `function()` 키워드를 사용하여 선언합니다.

```jsx
// bad
const Component = () => {
  return <p>컴포넌트</p>;
};

// good
function Component() {
  return <p>컴포넌트</p>;
}
```

일반 함수나 비컴포넌트 함수는 화살표 함수를 사용합니다.

```jsx
// bad
function fnName() {};

// good
const fnName = () => {};
```

바로 반환하는 경우, 중괄호와 `return` 을 생략합니다.

```jsx
// bad
const foo = () => { return 'bar'; };

// good
const foo = () => 'bar';
```


## 파일 및 폴더 구조

- 각 컴포넌트는 독립된 폴더에 배치하여 유지보수성과 재사용성을 높입니다.

```jsx
src/
├── components/
│   ├── Button/
│   │   ├── Button.js
│   │   ├── Button.styles.js // button 공통 styled components
│   │   ├── ~~Button.test.js~~ // 테스트 파일
│   │   └── ~~Button.stories.js~~ // storybook
│   └── ...
├── pages/
│   ├── Home/
│   │   ├── Home.js
│   │   ├── Home.module.css
│   │   └── H~~ome.test.js~~
│   └── ...
├── styles/ // styled components 공통 스타일
│   ├── theme.js
│   ├── mixins.js
└── ...
```


## Props 및 상태관리

- `props`는 명확한 네이밍을 사용합니다.

```jsx
function UserProfile({ name, age }){ ... }
```

- `Hooks`는 항상 최상위에서 호출하며, 조건문이나 반복문 내에서 호출하지 않습니다.

```jsx
function UserProfile(){
  const [name, setName] = useState('');

  useEffect(()=>{...},[]);
	
  const handleClick = () => { ... };
  return <p>그냥 태그</p>
}
```


## 컴포넌트 분리 및 재사용성

- 단일 책임 원칙을 적용하여, 각 컴포넌트는 하나의 책임만 가집니다. 단, 페이지와 같은 큰 단위는 예외로 두며 컴포넌트로 치지 않습니다.
- 재사용을 기준으로 재사용되는 컴포넌트들만 컴포넌트로 분리하고 명명합니다.
- 공통된 UI 요소는 재사용 가능한 컴포넌트로 분리합니다. 예를 들어, `Button.styles.js`는 공통 스타일링을 관리하는 파일입니다.


## 의미 있는 주석 작성

- 복잡한 로직이나 중요한 부분에 주석을 추가해, 코드 이해를 돕도록 작성합니다.

## [Comment Anchors](https://marketplace.visualstudio.com/items?itemName=ExodiusStudios.comment-anchors) 확장 프로그램 활용

- **주석 탐색 기능**: 코드나 문서의 주석에 앵커를 생성해 특정 위치로 빠르게 이동 가능.
- **태그 사용**: 주석에 태그나 키워드를 추가해 중요한 주석을 쉽게 식별.
- **작업 효율 향상**: 코드 리뷰, 협업, 유지보수 시 중요한 정보를 빠르게 접근하여 효율성을 높임.


## 컴포넌트 타입 지정

`PropTypes` 는 React애서 컴포넌트에 전달되는 props의 타입을 검증하는 도구로, 컴포넌트가 예상한 타입의 데이터를 받도록 보장합니다. 이를 통해 코드의 오류를 사전에 방지할 수 있습니다.

```jsx
// src/components/Button/Button.js
import React from 'react';
import PropTypes from 'prop-types';
import { StyledButton } from './Button.styles';

const Button = ({ label, onClick, variant, disabled }) => (
  <StyledButton onClick={onClick} variant={variant} disabled={disabled}>
    {label}
  </StyledButton>
);

Button.propTypes = {
  label: PropTypes.string.isRequired, // isRequired : 필수 값
  onClick: PropTypes.func,
  variant: PropTypes.oneOf(['primary', 'secondary']),
  disabled: PropTypes.bool,
};

// 기본값
Button.defaultProps = {
  onClick: () => {},
  variant: 'primary',
  disabled: false,
};

export default Button;
```

**타입 종류**

- `PropTypes.number` : 숫자
- `PropTypes.bool` : 불리언
- `PropTypes.func` : 함수
- `PropTypes.array` : 배열
- `PropTypes.object` : 객체
- `PropTypes.symbol` : 심볼

**추가 활용**

- `PropTypes.arrayOf(PropTypes.type)` : 특정 타입의 배열을 지정
- `PropTypes.objectOf(PropTypes.type)` : 특정 타입의 값들을 가진 객체를 지정
- `PropTypes.oneOf(['Option1', 'Option2'])` : 특정 값들 중 하나만 허용
- `PropTypes.oneOfType([PropTypes.type1, PropTypes.type2])` : 여러 타입 중 하나를 허용
- `PropTypes.shape({ key: PropTypes.type })` : 특정 형태를 가진 객체를 정의
- `PropTypes.exact({ key: PropTypes.type })` : 정확히 일치하는 형태의 객체만 허용


## Import 순서

```jsx
// React 관련 라이브러리
import { Hooks } from 'react';

// API 관련
import { create, update, get, delete } from '../api';

// 스타일 컴포넌트 관련
import styled from 'styled-components';
import { Container, Button } from './StyledComponents';

// 이미지 관련
import LOGO_IMAGE from '../assets/logo.png';

// 컴포넌트 관련
import RollingCard from './RollingCard.jsx';
import MessgeCard from './MessgeCard.jsx';
```

1. 순서
    
    외부 라이브러리 👉 API 관련 👉 스타일 컴포넌트 관련 👉 이미지 관련 👉 컴포넌트 순서로 정렬합니다.
    
2. 그룹화
    
    관련된 `import`를 그룹으로 묶고, 각 그룹 사이에 빈 줄을 추가하여 시각적으로 구분합니다.
    
3. 주석 사용
    
    각 그룹의 목적을 설명하는 주석을 추가하여 가독성을 높입니다.