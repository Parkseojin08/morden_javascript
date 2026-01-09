# prototype and class를 공부해 보자

## 목차
- [prototype](#prototype)
- [class](#class)

## prototype
### 사용이유
메모리 효율: 객체마다 동일한 함수를 복사하지 않고 공유
많은 객체 생성 시 함수 복사로 인한 메모리 낭비 방지

비효율 ex)
```
const userData = () => {
  this.name = "seojin";
  this.age = 19;
  this.say(){
    console.log(`${this.name}, ${this.age}`님 환영합니다!)
  }
}
```

효율 ex)
```
const userData = () => {
  this.name = "seojin";
  this.age = 19;
}

userData.prototype.say(){
    console.log(`${this.name}, ${this.age}`님 환영합니다!)
}

```
say 함수는 모든 객체가 공유
메모리 효율 ↑, 코드 관리 용이

## class
