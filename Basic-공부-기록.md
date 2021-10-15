# 로그인/회원가입

## 비밀번호 암호화 방법

> 암호화 관련 참고  
> https://mkyong.com/java/java-sha-hashing-example/

참조한 함수는 `src/main/java/com/basic/util/SHAUtils.java` 이 파일로 구현

### 알고리즘 적용 후 문자열 변경 로직 수정 시도
암호화 진행 중 결과물을 `StringBuilder`와 `for`문 대신 문자열로 변경하는 부분을 `array`의 기본 메서드로 처리를 해보려 했음.  
결과적으로 각 바이트 값을 문자로 변경하기 위한 추가 로직 필요로 기존보다 좋지 않다고 생각하여 참조한 방법대로 구현

MemberServiceImpl에서 연동하기위해 ShaUtils에 @Service를 적용시켜 Bean으로 인식 시킴
그 후 encodingPw를 만들어 전달받은 pw를 암호화 후 되돌려 받음

-----
-----

## 회원가입 - 프로필 이미지 등록/노출
회원가입시 프로필 이미지로 사용할 파일을 등록할 수 있게 함.

### 파일이 등록되지 않는 문제가 발생함.
`/profileImg/` 경로에 회원가입시 이미지를 업로드하였으나 에러가 발생함.

**원인**  
1. 경로값을 윈도우 방식의 경로를 사용함 (ex. `c:\...\profileImg`)
2. 존재하지 않는 경로를 저장 경로로 지정

**해결**  
경로 상에 각 폴더 존재 여부를 체크하여 생성하도록 처리함.

### 로그인 후 이미지가 없는 경우 기본 이미지를 노출하려했으나 오류가 발생
프로필 이미지가 존재하는 경우는 문제가 없었으나, 기본 이미지 경로가 `unknown`으로 출력되는 문제가 발생함.

**원인**
1. 타임리프의 선택 변수 표현식(`*{..}`)을 사용한 삼항 연산 처리에서 정확한 원인을 알 수 없는 결과가 나옴
```
<img th:src="${#strings.isEmpty(loginMember.profile)} ? '/profileImg/null.jpg' : ${loginMember.profile}" />
```

**해결**
1. 선택 변수 표현식(`*{..}`)에 사용 하는 방식을 변수 표현식(`${..}`)으로 변경
```
<img th:src="${#strings.isEmpty(loginMember.profile)} ? '/profileImg/null.jpg' : ${loginMember.profile}" />
```

**수정된 코드**
```diff
- <img th:src="${#strings.isEmpty('*{profile}')} ? '/profileImg/null.jpg' : ${loginMember.profile}" />
+ <img th:src="${#strings.isEmpty(loginMember.profile)} ? '/profileImg/null.jpg' : ${loginMember.profile}" />
```


-----
-----

## 회원가입시 프로필 이미지 등록
img 태그에 기본값 지정 후 input 타입 file로 이미지 파일을 업로드 받음  
업로드를 한 이미지 파일을 script를 사용하여 기본 이미지 부분을 변경  

## 파일을 서버에 저장하고 불러오기
회원가입 화면에서 프로필 이미지 등록하기 위해 파일 업로드 부분을 생성  
회원가입시 데이터 전달되는 것 확인

`원하던 경로 resources/static/profileImg`
`세션에서 뜨는 경로 c:/.../tomacat-docbase/...`

DB의 컬럼엔 경로(profileImg/id+파일명.확장자)로 저장되는 것 확인

#### 파일 저장을 위해 지속적인 검색
결과 :
1. 파일 경로를 다 작성하고 생성해 주는 것을 만들지 않아 경로가 없어 찾지 못 함
2. 파일 경로를 지우고 실행 -> 이미지 저장되는 것 확인
3. 파일 경로를 적어주고 폴더 없을 시 생성 코드 작성 후 실행 -> 폴더 생성 안되는 것 확인
4. 원인을 찾던 중 파일 경로를 출력하도록 코드 작성 -> 경로의 구분자가 \로 되어있는 것 확인
    (작성한 경로의 구분자는 폴더이름/였음)
5. \로 변경 후 실행 -> 폴더 생성 후 이미지 저장되는 것 확인

> 구분자 주의 할 것, OS에 따라 /와 \\를 구별해 사용해야 한다.
> 절대 경로와 상대 경로에 따라 다르게 출력 될 수도 있으니 사용에 주의해야 한다.

### 메인 페이지에서 이미지 불러오기

삼항연산자 사용하여 기본 이미지 또는 DB에 있는 경로 가져와서 불러오기
 > 불러오는데 있어서 경로 지정이 잘못된 것을 확인하여 수정(절대경로가 DB에 저장됨)  
 > DB에 경로 저장을 안 한 경우 이미지 경로 인식이 안되는 현상이 확인됨  
  `> 삼항연산자 조건과 결과 값 부분 수정`  
  `> 다른 방식을 찾으며 여러 번의 수정을 거쳤으나 기존 삼항연산자를 사용한 방식을 만듦`

* Message Expression : #{}
* Variable Expression : ${}
* Selection Variable Expression : *{}
* Link URL Expression : @{}
