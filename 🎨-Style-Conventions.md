## 스타일 컴포넌트 선택 이유

컨벤션 작성에 앞서 롤링 프로젝트에서 SASS(SCSS) 대신 스타일 컴포넌트를 선택한 이유는 여러 가지 이점 때문입니다.

- props로 동적 스타일링
- 고유 클래스 이름으로 스타일 충돌 방지
- 컴포넌트 내에 스타일 포함으로 구조화
- 컴포넌트 단위로 재사용

그러나 가장 중요한 이유는 학습입니다. SASS의 고유한 장점도 있지만, 스타일 컴포넌트와 문법이 유사하기 때문에 이번 프로젝트를 통해 충분히 문법을 익힐 수 있을 것으로 판단되어 스타일 컴포넌트를 적용하게 되었습니다.


## 스타일 컴포넌트 설치

**설치의 경우 팀에서 한 명만 진행하시면 됩니다!!!!**

1. 프로젝트의 루트 디렉토리에서 아래 명령어를 실행하세요.

```bash
npm install styled-components
```

1. 설치되었다면 `package.json` 파일에 아래와 같이 추가됩니다.

```jsx
{
  ...
  "dependencies": {
    ...
    "styled-components": "^5.3.5"
  },
}
```


## 파일 및 폴더 구조

컴포넌트 관련 스타일은 `styles.js` 파일로 분리하여 관리합니다.

예시 : `Button.jsx` 의 스타일 컴포넌트 파일 명 `Button.styles.js`


## 네이밍 규칙

스타일 컴포넌트 이름은 컴포넌트의 역할이 명확히 드러내도록 PascalCase를 사용합니다.

예시 : `const StyledButton = styled.button``;`


## 스타일 선언 순서

### 속성별 순서

1. 레이아웃 속성
2. Box 모델 속성
3. bg 속성
4. 타이포 속성
5. 외형 관련 속성
6. 애니메이션 속성
7. 기타속성

### 코드예제

```jsx
.button {
  /* Layout 속성 */
  display: inline-block;
  position: relative;
  z-index: 1;

  /* Box 모델 관련 속성 */
  width: 150px;
  height: 50px;
  padding: 10px;
  margin: 5px;
  border: 1px solid #ccc;

  /* Background 관련 속성 */
  background-color: #f0f0f0;

  /* Typography 관련 속성 */
  color: #333;
  font-size: 16px;
  text-align: center;

  /* Visual 관련 속성 */
  border-radius: 5px;
  box-shadow: 0px 2px 5px rgba(0, 0, 0, 0.2);

  /* Animation 및 Transition 관련 속성 */
  transition: background-color 0.3s ease;

  /* 기타 속성 */
  cursor: pointer;
}
```


## CSS 결합자 사용

너무 깊은 중첩은 피합니다. 필요 시에는 `>`, `+` 등의 연산자를 적절히 사용합니다.

‼️ 결합자를 사용할 때 띄어쓰기 필수

```jsx
// 깊은 중첩의 극단적 예시
const List = styled.div`
  > div {
    background-color: #fff;
    > div {
      background-color: #000;
      > div {
        background-color: #fff;
        > div {
          background-color: #000; // 깊은 중첩, 4단계
        }
      }
    }
  }
`;

// 사용 예시
<List>
  <div>
    <div>
      <div>
        <div>넘 깊어</div>
      </div>
    </div>
  </div>
</List>
```

```jsx
// >, + 등의 연산자 사용 예시
const Parent = styled.div`
  background-color: #fff;

  > div {
    background-color: #000;
  }
  
  + div {
    background-color: #fff;
  }
`;

<Parent>
  <div>첫 번쨰</div>
  <div>두 번째</div>
</Parent>
```


## 반응형 디자인

미디어 쿼리는 필요할 때만 사용하며, 아래 기준에 맞게 작성합니다.

- `max-width: 1200px` : Tablet
- `max-width: 768px` : Mobile

```jsx
// 예시
const Button = styled.button`
  width: 100px;

  @media (min-width: 1200px) {
    width: 80px;
  }

  @media (min-width: 768px) {
    width: 60px;
  }
`;
```

정확한 기준은 팀장님께서 결정 예정


## 주석

- 임시 스타일 주석 제거 : 임시로 적용했던 스타일이나 불필요한 주석은 모두 삭제합니다. 주석은 코드의 가독성을 떨어트릴 수 있으므로, 중요 내용이 아니면 과감히 삭제 부탁드립니다.
- 중요한 부분 주석 유지 : 코드의 핵심 로직이나 이해가 필요한 부분에 대해서는 명확한 주석을 남겨주세요.

‼️ 코드 리뷰 과정에서 주석을 다시 점검하고, 필요 없는 주석은 계속해서 제거하는 습관을 들입시다!!!


## Mixin, Theme 예시

믹스인과 테마는 스타일 컴포넌트에서 공통되는 스타일의 재사용성과 일관성을 높이기 위한 두 가지 방법입니다.

### 1. Mixin (믹스인)

여러 스타일을 하나의 그룹으로 묶어 복수 스타일을 일괄 적용할 때 사용하며, 공통 스타일이 반복될 경우 이를 모아 재사용하는 용도로 활용합니다.

```jsx
import styled, { css } from 'styled-components';

const buttonStyles = css`
  background-color: #000;

  &:hover {
    background-color: #fff;
  }
`;

const Button = styled.button`
  ${buttonStyles}
  font-size: 16px;
`;

<Button>확인</Button>
```

### 2. Theme (테마)

단일 스타일 속성 값들을 정의해, 특정 속성 하나씩 개별적으로 불러와 사용할 때 사용합니다.

```jsx
import styled, { ThemeProvider } from 'styled-components';

const theme = {
  colors: {
    primary: 'blue',
    secondary: 'gray',
    hoverPrimary: 'darkblue',
    hoverSecondary: 'darkgray',
  },
};

const Button = styled.button`
  background-color: ${(props) => props.theme.colors.primary};
`;

const App = () => (
  <ThemeProvider theme={theme}>
    <Button>확인</Button>
  </ThemeProvider>
);
```