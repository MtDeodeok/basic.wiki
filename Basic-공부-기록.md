# 로그인/회원가입

## 비밀번호 암호화 방법

> 암호화 관련 참고  
> https://mkyong.com/java/java-sha-hashing-example/

참조한 함수는 `src/main/java/com/basic/util/SHAUtils.java` 이 파일로 구현  
로그인/회원가입 시 입력한 비밀번호를 `SHAUtils.java`의 `encodingPw()`로 전달하여 암호화된 값을 리턴 받아 사용해 봄.

### Annotation 미적용에 의한 Bean 생성 에러 발생
MemberServiceImpl에서 연동하기 위해 `ShaUtils.java`에 `@Service`를 적용시켜 Bean으로 인식 시킴

### 알고리즘 적용 후 문자열 변경 로직 수정 시도
암호화 진행 중 결과물을 `StringBuilder`와 `for`문 대신 문자열로 변경하는 부분을 `array`의 기본 메서드로 처리를 해보려 했음.  
결과적으로 각 바이트 값을 문자로 변경하기 위한 추가 로직 필요로 기존보다 좋지 않다고 생각하여 참조한 방법대로 구현

-----

## 회원가입 - 프로필 이미지 등록/노출
회원가입시 프로필 이미지로 사용할 파일을 등록할 수 있게 함.

### 파일이 등록되지 않는 문제가 발생함.
`/profileImg/` 경로에 회원가입시 이미지를 업로드하였으나 에러가 발생함.

**원인**  
1. 경로 값을 윈도우 방식의 경로를 사용함 (ex. `c:\...\profileImg`)
2. 존재하지 않는 경로를 저장 경로로 지정

**해결**  
경로 상에 각 폴더 존재 여부를 체크하여 생성하도록 처리함.

### 로그인 후 프로필 이미지가 없는 경우 기본 이미지를 노출하려 했으나 오류가 발생
프로필 이미지가 존재하는 경우는 문제가 없었으나, 기본 이미지 경로가 `unknown`으로 출력 되는 문제가 발생함.
> <img src(unknown)>

**원인**
1. 타임리프의 선택 변수 표현식(`*{..}`)을 사용한 삼항 연산 처리에서 정확한 원인을 알 수 없는 결과가 나옴
```
<img th:src="${#strings.isEmpty('*{profile}')} ? '/profileImg/null.jpg' : *{profile}" />
```

**해결**
1. 선택 변수 표현식(`*{..}`)에 사용 하는 방식을 변수 표현식(`${..}`)으로 변경
```
<img th:src="${#strings.isEmpty(loginMember.profile)} ? '/profileImg/null.jpg' : ${loginMember.profile}" />
```

**수정된 코드**
```diff
- <img th:src="${#strings.isEmpty('*{profile}')} ? '/profileImg/null.jpg' : *{profile}" />
+ <img th:src="${#strings.isEmpty(loginMember.profile)} ? '/profileImg/null.jpg' : ${loginMember.profile}" />
```