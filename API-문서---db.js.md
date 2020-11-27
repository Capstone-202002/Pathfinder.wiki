# db.js

DB 인스턴스 이니시에이팅은 파일 내에서 자체적으로 하므로 신경쓰지 않아도 됨.

* [SelectDlHistoryAll(callback)](#selectdlhistoryallcallback)
* [addVDirectory(kwargs)](#addvdirectorykwargs)
* [selectVdir(callback)](#selectvdircallback)

***

### SelectDlHistoryAll(callback)

다운로드 히스토리를 모두 불러온다.

#### parameter
* 없음

#### callback

딕셔너리 객체가 모인 리스트가 반환이 된다. 아래와 같이 사용할 수 있다. 결과물이 없을 경우 빈 리스트가 반환된다.

```javasciprt
(result) => {
    console.log(result)
}
```

* ID: *int* 기본 키(id)
* FIlename: *string* 절대 경로
* URL: *string* 다운로드 받은 사이트 URL
* Extension : *string* 파일 확장자
* Place: 최종적으로 파일이 분류된 위치. 추후 작성될 setPlaceofFile API에서 채워질 것.

```javascript
[ { ID: 1,
    FIlename: 'C:\\Users\\Jun\\Downloads\\unnamed.png',
    URL: 'https://www.google.co.kr/',
    Extension: '.png',
    Place: '어딘가' },
  { ID: 2,
    FIlename: 'C:\\Users\\Jun\\Downloads\\스크린샷, 2020-07-26 23-19-31.png',
    URL: 'https://www.google.co.kr/',
    Extension: '.png',
    Place: '어딘가' },
  { ID: 3,
    FIlename: 'C:\\Users\\Jun\\Downloads\\다운로드 (2).jpg',
    URL: 'https://www.google.co.kr/',
    Extension: '.jpg',
    Place: '어딘가' } ]
```  

###

***

### addVDirectory(kwargs)

가상 디렉토리를 추가하는 API이다.

#### parameter
kwargs: 딕셔너리고, 아래와 같은 요소들을 포함해야 한다. 하나라도 없으면 제대로 작동하지 않음.

**아래에 있는 건 모두 TEXT 형태로 줘야 함!!**

* vDir: 지정할 가상 디렉토리 경로.
* FileName: 파일의 이름. 원본과 달라도 될 듯?
* RealPath: 실제 이 파일이 저장되어 있는 경로
* Extension: 확장자
* Size: 파일의 크기 

즉 파라미터는 이런 형태로 주면 된다.

```javascript
TEST_DATA = {
     VDir: '가상 디렉토리',
     FileName: '파일 이름',
     RealPath: '실제 저장경로',
     Extension: '확장자',
     Size: '크기'
}

addVDirectory(TEST_DATA)
```

#### return

없음.

***

### selectVdir(callback)

가상 디렉토리들의 리스트를 조회한다.

#### parameter
* 없음

#### callback
가상 디렉토리들이 담긴 List를 받는다. 아무것도 없을 시 빈 리스트가 반환된다.
사용 방법은 위의 SelectDlHistoryAll와 동일하다.


***



