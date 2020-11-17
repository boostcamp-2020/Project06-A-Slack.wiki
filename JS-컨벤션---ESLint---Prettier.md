## 논의 주제

```tsx
1. async await vs .then().catch()
좌

2. asyncWrapper vs try catch
우

3. module.exports = {
a: function(){
} vs
function a(){}
module.exports = {a,}

import / export default
export {}

4. function vs arrow function
우

5. error 를 핸들러를 통해 처리 vs error 를 error 미들웨어로 처리
app.js 마지막 라우터에서 처리

6. package.json, package-lock.json 관리
- 한번에 세팅 후 시작

7. 무조건 중괄호로 묶기
if (true) {
    return 0;
}

if (1) return 0;

8. () => ();

() => {
    return 0;
}
일단 자율적으로 하고, 코드리뷰때 리뷰하던지 합시당.
- (x)
export default function App() {

}

- (o)
const App = () => {

}
export default App;
export { a, b, c, ... }

```

# ESlint 설정

```
'prettier/prettier': 'error', // prettier, eslint 충돌 없애는 것
'no-var': 'warn',             // var 쓰면 warn  
'no-unused-vars': 'warn',     // 사용되지 않은 변수들 체크
'prefer-const': 'on',
'no-console': 'warn',         // console에 warn
'no-plusplus': ['error', { allowForLoopAfterthoughts: true }],   // loop 안에서만 허용
'no-unused-expressions': 'error',    // expression이 사용되지 않은 경우
'import/prefer-default-export': 'off',  // export default off
'no-param-reassign': 'error',    // param 넘어온것 재할당 하는것
'no-constant-condition': ['error', { checkLoops: false }],    // 반복문엔 되고, if문엔 안되고.
'import/no-unresolved': 'off',     // alias 쓸때 error 띄우는것
'class-methods-use-this': 'off',    // 클래스에 this를 안쓰면 스태틱으로 바꿔야한다? no.
'no-restricted-globals': 'warn',
```

# Prettier 설정


```json
{
  "printWidth": 100,
  "tabWidth": 2,
  "singleQuote": true,
  "trailingComma": "all",
  "bracketSpacing": true,
  "semi": true,
  "useTabs": false,
  "arrowParens": "always", 
  "endOfLine": "auto"
}

```
