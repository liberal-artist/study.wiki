https://opentutorials.org/course/4900

# 환경 구성

- nodejs v20.16.0 설치
- npx create-react-app $디렉터리
- npm start 시 앱 구동

# 초기 코드 분석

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

# 배포

- `npm run build`: 배포용 파일 생성
- `build/`: 빌드용 파일. 용량 등 최적화
- `npx serve -s build`: build 디렉터리의 index.html을 네트워크로 배포함

# React 각종 구성요소 분석

- component: 웹 프론트 코드를 모듈화함
- prop: component의 속성 값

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