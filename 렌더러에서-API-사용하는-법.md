node.js 내장 모듈 사용하려면 `window.require` 문 이용  
자체 모듈(프로젝트 내 js 파일) 사용하려면 `require` 이용  

```javascript
import { getFileList } from "./Component/API/io"
```
해당 파일에서 export로 되어 있는 객체(함수/변수 포함)만 사용 가능함.



