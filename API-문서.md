# io.js

* [getFileList()](#getFileListbaseurl)
* [changeFileName()](#changefilenamedir-oldname-newname-callback)
* [changeFileDirectory()](#changefiledirectoryolddir-newdir-filename-callback)
* [openDirectorySelectDialog()](#opendirectoryselectdialogcallback)

***

### getFileList(baseurl)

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

***

### changeFileName(dir, oldname, newname, callback)

해당 파일/디렉토리의 이름을 바꾼다. 이동과 같은 개념이라 함수 조금 개조하면 이동도 가능하니까 필요하면 요청하면 됨.

#### parameter
* dir: 해당 파일이 있는 디렉토리의 절대 경로
* oldname: 원본 파일 or 디렉토리의 이름
* newname: 새로운 파일 or 디렉토리의 이름
* callback: 실행 이후 수행할 콜백

#### callback

err 객체를 하나 반환한다. 이 객체는 성공적으로 함수가 수행했을 시, null을 반환하고 에러가 났을 시 에러 내용이 담긴 객체를 반환한다.

#### example

```javascript
changeFileName("C:\\Users\\Jun\\Desktop\\Temp", "Release", "Release2", (err) => {
    if (err) {
        console.log(err)
        console.log("파일 이름을 바꾸는 중 에러가 발생했습니다. io.js를 확인하세요.")
    }
    else {
        console.log("성공")
        console.log(err)
    }
})
```

에러가 났을시 객체는 이러한 형태이다.
```
{ [Error: ENOENT: no such file or directory, rename 'C:\Users\Jun\Desktop\Temp\Release' -> 'C:\Users\Jun\Desktop\Temp\Release2']
  errno: -4058,
  code: 'ENOENT',
  syscall: 'rename',
  path: 'C:\\Users\\Jun\\Desktop\\Temp\\Release',
  dest: 'C:\\Users\\Jun\\Desktop\\Temp\\Release2' }
```

***

### changeFileDirectory(olddir, newdir, filename, callback)

해당 파일/디렉토리의 위치를 이동한다.

#### parameter
* olddir: 기존에 해당 파일/폴더가 있는 디렉토리의 절대 경로(파일명/폴더명은 제외)
* newdir: 새롭게 이동할 디렉토리의 이름
* filename: 파일 이름. 파일 이름은 따로 변경되지 않음.
* callback: 실행 이후 수행할 콜백

#### callback

err 객체를 하나 반환한다. 이 객체는 성공적으로 함수가 수행했을 시, null을 반환하고 에러가 났을 시 에러 내용이 담긴 객체를 반환한다.

#### example

```javascript
changeFileDirectory("C:\\Users\\Jun\\Desktop\\Temp", "C:\\Users\\Jun\\Desktop\\Temp\\Release2", "SampleFolder", (err) => {
    // Temp 폴더 밑에 있는 SampleFolder 라는 이름의 폴더를 이동시킨다.
    if (err) {
        console.log(err)
        console.log("파일 이름을 바꾸는 중 에러가 발생했습니다. io.js를 확인하세요.")
    }
    else {
        console.log("성공")
        console.log(err)
    }
})
```

에러 객체의 형태는 위의 changeFileName과 같다.


***


### openDirectorySelectDialog(callback)

디렉토리를 선택하는 선택 창을 연다. 필요하면 기본으로 여는 창을 지정할 수 있다.

#### parameter
* callback: 실행 이후 수행할 콜백

#### return
result라는 딕셔너리를 반환하며, 구성 요소는 다음과 같다.

* canceled: *bool* 폴더 선택이 중간에 취소되었는가. 취소되었다면 True임.
* filePaths: 선택된 디렉토리를 리스트 형태로 반환. 리스트로 주는 이유는 설정에 따라 여러 개의 디렉토리를 선택할수도 있기 때문에... 기본적으론 filePaths[0]으로 불러오면 될 듯.

#### example

```javascript
openDirectorySelectDialog( (result) => {
    // result는 원하는 걸로 바꿔도 됨...
    if (!result.canceled){
        console.log(result.filePaths[0])
    }
})
```

***

