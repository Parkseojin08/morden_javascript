# 2-6  alert, prompt, confirm 상호작용

### alert

알림창 역할

```jsx
alert("hello world!");
```

메시지가 있는 작은 창 모달 창이다. OK버튼만 있다.

### prompt

입력창 역할

```jsx
const name = prompt("이름을 입력해주세요.", "user")
```

input박스가 있고 OK and Cancel 버튼이 있는 모달을 띄워준다.

prormpt(이름을 입력해주세요 → 사용자에게 보여주는 문자열,   “user” → [default]값)

default 값이 없으면 null을 반환ㄴ

### comfire

```jsx
const gender = confirm("남성이신가요?");
```

comfire(보여줄 문자)

ok and Cancel 측 여기서는 true or false 만 반환한다.