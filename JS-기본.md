## let과 const
- var 사용 지양하기
- let은 값을 수정할 수 있는 변수를 선언할 때 사용
- const는 상수 선언할 때 사용. 

## arrow functions
- 일반적인 함수는 
```
function myFnc() { ... }
```
화살표 함수는
``` 
const myFnc = ()=>{ ... }
```
- 인수 목록은 비어있지만 몇몇의 인수를 가질 수 있다.
- this 문제를 해결할 수 있다.
- 화살표 함수 안에 this를 사용하면 항상 정의한 객체를 나타내어 실행 중 불변성을 가진다.

## Exports와 Imports
- 미리 만든 객체 파일이 있을 때 default로 정의하여 export 한다. default는 파일에서 어떤 것을 가져오면 항상 보낸 객체, const person을 유지한다.

![image](https://user-images.githubusercontent.com/78198709/217738077-a4cc7e3c-f43f-4ef5-8180-cac8637584f1.png)
``` 
import person from'./person.js'
import prs from './person.js'
```
- 변수와 함수를 저장한 파일도 있다. 파일에서 정확하게 가리키기 위해 export에서 이름으로 불러온다.(default로 정의하지 않았기 때문) 이름 변경은 as '변경할이름'으로 변경할 수 있다.

![image](https://user-images.githubusercontent.com/78198709/217738186-bf9771a3-4978-4fb0-8899-f2511d272c9a.png)
```
import { baseData } from './utility.js'
import { clean } from './utility.js'
```

## 클래스
```
class Human{
  constructor() {
    this.gender = 'male';
  }
  printMyName() {
    console.log(this.gender);
  }
}
class Person extends Human{
  constructor() {
    super(); // 상속받으면 부모 생성자 실행 필수
    this.name = 'Max';
    this.gender = 'female';
  }
  printMyName() {
    console.log(this.name);
  }
}
const person = new Person();
person.printMyName();
person.printGender();
```
- 이 방법은 ES6에서 사용하던 것으로 ES7에서는 간단하게 처리한다.
```
class Human{
  gender = 'male';
  printMyName = () => {
    console.log(this.gender);
  }
}
class Person extends Human{
  name = 'Max';
  gender = 'female';
  
  printMyName = () => {
    console.log(this.name);
  }
}
const person = new Person();
person.printMyName();
person.printGender();
```

## 스프레드와 나머지 연산자
- 스프레드는 배열의 원소나 객체의 프로퍼티를 나누는데 사용된다.
```
const numbers= [1, 2, 3];
const newObject = {...numbers, 4}
```
- rest는 매개변수가 몇개든 받을 수 있다.
```
function filter = (...args) => {
  return args.filter(el => el === 1); 
// 필터링하였기 때문에 위 배열을 넣으면 1이 출력
}
```

## 구조분해할당
```
const numbers = [1, 2, 3];
[num1, ,num3] = numbers;
console.log(num1, num3); // 1,3출력
```

## 참조형 및 원시형 타입
```
const person = {
  name : 'Max'
};
const secondPerson = person;
person.name = 'Manu';
console.log(secondPerson); 
// Manu가 출력됨. 즉 주소를 복사하는 것 이것을 피하려면 스프레드를 사용함
const thirdPerson = {
  ...person
};
```

## 배열 함수 새로고침
```
const numbers = [1,2,3];
const doubleNumArray = numbers.map((num) => {
  return num*2;
});
console.log(doubleNumArray); // 2,4,6출력
// numbers 값은 그대로 유지
```