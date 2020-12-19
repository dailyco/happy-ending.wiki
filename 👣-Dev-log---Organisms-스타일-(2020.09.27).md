## 오늘의 목표 & 오늘 한 일
- [x]  Organisms - Selection Response (Selection Box) 구현
- [x]  Molecules - Item (TextField → TextArea) 수정
- [x]  Organisms - FullTextField 스타일 분석
- [x]  Organisms - SingleTextFieldSentence 스타일 분석
- [x]  Organisms - MultiTextFieldSentence 스타일 분석
- [x]  Organisms - FullTextField 스타일 적용
- [x]  Organisms - SingleTextFieldSentence 스타일 적용
- [x]  Organisms - MultiTextFieldSentence 스타일 적용

<br/>

## 공유할 내용
1. className 적용
컴포넌트의 className을 개별적으로 받아오니까 너무 길어지는 경향이 있다.  
→ className을 묶어서 받아오는 방법을 사용하는건 어떨까?  
<br/>우리가 전에 강의에서도 들었던 적이 있다.  
<br/><예시>  
className을 묶어서 받아오는 것과 현재 우리가 구현한 것의 차이는 한 가지

```jsx
// Buttons.js
function Button({ text, size, color }) {
  return <button className={`Button ${size} ${color}`}>{text}</button>;
}
```
 - 기존: 각 컴포넌트의 property를 개별적으로 props로 받아와 그대로 className으로 넣어줌  
  → props가 너무 길어지는 느낌이 있고, 사실 우리가 props로 받아오는 것은 클래스 네임(위 코드를 예시로 size, color) 외에도 해당 컴포넌트에서 사용해야할 정보(위 코드를 예시로 들면 text)들도 같이 받아오는데 그 경계가 없는 느낌.

- className을 묶어서 받아오면?
```jsx
// Button.js
function Button({ text, className }) {
  return <button className={`Button ${className}`}>{text}</button>;
}

// classnames 라이브러리를 사용하면
function Button({ text, className }) {
  return <button className={classNames("Button", className)}>{text}</button>;
}

// Button을 사용하는 곳
<Button className={className} text=""></Button>
```
- className을 묶어서 받아오는 것: 해당 컴포넌트를 생성하여 사용할 때, 따로 className을 넘겨주는것  
  → props가 상대적으로 짧고, 해당 컴포넌트에서 사용하는 정보 데이터와 className으로 넘겨주어야하는 것의 경계가 명확해져서 좋을듯?

- 사실 강의에서는 customizing하는 느낌으로 해당 컴포넌트에 특별한 className을 줄 때 사용하는 것처럼 느껴지긴 했는데 (Ex. 해당 버튼은 확인 버튼이라 누르면 다음 페이지로 넘어가는 것을 나타내기 위해 className으로 NextButton을 준다던가) 우리는 사실 atomic design으로 디자인이 비슷한 형태끼리 나누어 뒀기 때문에 위와같이 묶어 사용하는게 더 좋지 않을까 생각!  
<br/>추가로 classnames 라이브러리를 사용해서 클래스 네임 관리를 쉽게 하는건 어떨까?
<br/>
2. classnames 라이브러리  
그래서 classnames 라이브러리 사용법을 살펴보면 아래와 같다.

- 클래스 네임을 좀 더 쉽게 생성하고 관리하기 위해 라이브러리 설치
```bash
yarn add classnames
```

- 설치 후 라이브러리를 사용하기 위해서는 `import`
```jsx
import classNames from 'classnames';
```
<br/>

→ 해당 라이브러리를 사용하면 문자열, 객체, 배열 등(다양한 옵션)을 사용해서 하나의 클래스 네임을 생성해 낼 수 있다.

- 예  
```jsx
classNames('foo', 'bar'); // ⇒ 'foo bar'
classNames('foo', { bar: true }); // ⇒ 'foo bar'
classNames({ 'foo-bar': true }); // ⇒ 'foo-bar'
classNames({ 'foo-bar': false }); // ⇒ ''
classNames({ foo: true }, { bar: true }); // ⇒ 'foo bar'
classNames({ foo: true, bar: true }); // ⇒ 'foo bar'
classNames(['foo',  'bar']); // ⇒ 'foo bar'

// 동시에 여러개의 타입으로 받아올 수도 있습니다.
classNames('foo', { bar: true, duck: false }, 'baz', { quux: true }); // ⇒ 'foo bar bax quux'

// false, null, 0, undefined는 무시됩니다.
classNames(null, false, 'bar', undefined, 0 , 1, { baz: null }, ''); // ⇒ 'bar 1'
```