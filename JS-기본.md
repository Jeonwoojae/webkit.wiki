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
