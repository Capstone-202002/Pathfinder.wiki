## io.js

```javascript
function getFileList(baseurl)
```
해당 디렉토리 내에 있는 폴더/파일들의 정보를 불러온다.

#### parameter
* baseurl : 해당 디렉토리의 절대 경로

#### return
리스트 형태의 dictionary 객체 모음.

* name: *string* 파일/폴더 이름
* is_dir : *bool* 디렉토리인지 여부
* size : 파일/폴더의 용량(byte). 실제 디스크에서 차지하는 용량과는 조금 차이가 있을 수 있음. 폴더의 경우는 폴더 전체.
* numOfFiles : 디렉토리 내 파일의 총 개수. 파일만 포함하는 거라 안에 빈 디렉토리 100개, 파일 1개가 있을 경우 1로 카운트됨. 일반 파일의 경우엔 0으로 고정.
* extension : 파일의 확장자 (.txt / .png) 등의 형태를 취함.

```javascript
[ { name: 'Accounts',
    is_dir: true,
    size: 33052012,
    numOfFiles: 39,
    extension: '' },
  { name: 'GameLogs',
    is_dir: true,
    size: 43862,
    numOfFiles: 10,
    extension: '' },
  { name: 'ImageUploads',
    is_dir: true,
    size: 0,
    numOfFiles: 0,
    extension: '' },
 ...
```
