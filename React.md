# What is React

## Single Page Application

리액트는 싱글 페이지 어플리케이션을 생성하는 웹 프론트엔드 프레임워크이다.

전통적인 프론트엔드는 각 페이지의 html 코드가 구분되어있어 페이지를 로드(렌더링) 할 때마다 새로고침이 필요하다 -> 멀티 페이지 어플리케이션

리액트는 싱글 페이지 어플리케이션으로 하나의 페이지로 구성되며 필요한 부분만 그때그때 동적으로 렌더링하므로 새로고침이 필요 없다

## Frontend Framework

백엔드(DB)의 json 데이터를 읽어 웹 브라우저가 지원하는 DOM(Document Object Model) 형태로 제공하는 템플릿 엔진

리액트, 뷰, 앵글러 등

### Webpack

모듈 번들러. 웹앱 코드를 배포하기 위해 필요한 모듈을 묶어서 번들로 변환하여 배포를 편리하게 해줌
`npm run build` 를 실행하면 웹팩이 빌드 결과물을 번들로 생성해주고(build 디렉터리) 이를 serve 하면 웹 서버가 배포함

#### Hot Module Replacement (Hot Reloading)

`npm start`와 같이 개발 모드로 배포하고 코드를 수정하면 즉시 변경된 부분만 재빌드하여 배포

### react, react-dom

![image](https://github.com/user-attachments/assets/2612e42d-4d63-4d63-a686-6cc43acb7b90)

### DOM(Document Object Model)

![image](https://github.com/user-attachments/assets/27f5ecbd-fd11-4118-9d99-c0db407cb0c0)

![image](https://github.com/user-attachments/assets/2ee48358-57c4-456e-9e79-4394a43c6274)

#### Physical DOM

DOM 트리에 document가 이해할 수 있는 DOM 객체를 추가

#### Virtual DOM

document가 이해할 수 없는 객체이므로 렌더링이 필요함

리액트는 react-dom 렌더러가 렌더링

렌더링된 가상 DOM 객체가 붙을 물리 DOM 객체가 필요한데 이게 id=root인 div

![image](https://github.com/user-attachments/assets/36b23482-21d6-4e3b-93bc-3a39fe33ed55)

### JSX (Javascript + XML)

React.createElement를 호출할 필요 없이 html 형태로 사용할 수 있음

단, 표현식으로만 작성해야 하고 실행문이면 안됨 (if, for, 함수 등)

# react-create-app 초기 코드 분석

- `public/index.html`: id를 지정하여 화면에 출력할 수 있음

- `src/index.js`: react 앱의 엔트리포인트
  - `<App />`: 앱 구동의 전체 코드
    - `import App from './App';`: 앱 코드가 현재 디렉터리의 App(App.js) 파일에서 비롯됨
  - `const root = ReactDOM.createRoot(document.getElementById('root'));`: id를 root로 하여 렌더링할 것

- `index.css`: index.js의 스타일 지정

- `App.js`
  - 페이지 소스의 전체 코드 리턴
    - `import './App.css';`: 앱의 스타일인 css 값이 App.css 파일에 기록됨

- `App.css`: App.js의 스타일 지정

# react 앱 배포

- `npm run build`: 배포용 파일 생성
- `build/`: 빌드용 파일. 용량 등 최적화
- `npx serve -s build`: build 디렉터리의 index.html을 네트워크로 배포함

# 각종 구성요소 분석

## component

웹 프론트 코드를 모듈화함

## prop

component의 속성 값

```
<a id={topic.id} href={'/read/'+topic.id} onClick={(event) => {
  event.preventDefault();
  props.onChangeMode(event.target.id);
}}>{topic.title}</a>
```
- onClick의 event는 클릭 시 동작
- `event.preventDefault()`: 디폴트 동작을 막음. 예시에서는 href 이동
- `event.target.id`: event.target은 현재 event onClick이 명시된 a 이며 a의 id가 출력됨. 이 때 이 값은 문자열로 넘어감

## state

```
const [mode, setMode] = useState('WELCOME');
```

- useState는 react의 기본 함수로, 인자를 초기값으로 가지고 컴포넌트 렌더링 시 사용되는 변수임
- 이 때 useState의 리턴 값은 첫 번째가 (초기)값(위의 예시에서는 WELCOME), 두 번째가 값을 변경하는 함수임. 이를 통상적으로 변수명, set변수명이라 네이밍함 (바꿔도 관계없음)

- state가 원시 변수(string, number, boolean)인 경우 setState로 설정하면 됨
- state가 범 객체(object, array 등)인 경우 setState로 설정하기 어려우므로, 기존 객체를 복사한 후 값을 수정하고 이를 set하는 방법을 사용함

```
const newTopic = {id: nextId, title: _title, body: _body};
const newTopics = [...topics]; // ...변수 하면 기존 변수를 복사함
newTopics.push(newTopic);
setTopics(newTopics);
```

## 렌더링

- state의 값이 변경되면 state를 보유한 component가 다시 렌더링됨
  - 이 때 가상화 DOM을 사용해서 필요한 부분만 렌더링하여 자원 소모를 줄임
- useEffect는 재랜더링 시 호출될 기능을 작성할 수 있음

# MUI

