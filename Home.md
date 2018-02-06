# DATABASE (MySQL)

***

## ADMIN
* id (varchar(45) PK): 학번
* name (varchar(45)): 이름
* password (varchar(255)): 비밀번호
* departmentName (varchar(100)): 소속 학과 이름
* type (varchar(45)): 선관위원장 or 선관위원
* lastLogin (datetime): 마지막 로그인 시간

***

## CANDIDATE
* candidateId (int AI, PK): 가상 ID
* campName (varchar(100)): 선본 이름
* leaderName (varchar(45)): 회장 이름
* leaderDepName (varchar(100)): 회장 소속 학과 이름
* subLeaderName (varchar(45)): 부회장 이름
* subLeaderDepName (varchar(100)): 부회장 소속 학과 이름
* photo (text): 사진이 저장된 URL
* voteId (int FK): 소속된 선거 - CASCADE 설정 필요 (해당 선거를 삭제하면 후보자도 모두 삭제되어야 하기 때문)

***

## DEPARTMENT
* deparmentId (int AI PK): 가상 ID
* departmentName (varchar100): 학과 이름

***

## USER
* id (varchar(45) PK): 학번
* name (varchar(45)): 이름
* departmentId (int FK): 소속된 학과
* userType (varchar(45)): 투표권 여부
* tel (varchar(45)): 전화번호
* confirmCheck (tinyint): 투표 여부

***

## VOTEINFO
* voteId (int AI, PK): 가상 ID
* voteName (varchar(45)): 선거 이름
* allCount (int): 총 유권자 수 ?
* voteCount (int): 총 투표 수 ?
* startTime (datetime): 선거 시작 시가
* endTime (datetime): 선거 종료 시각
* target (int): 투표 대상

***

# CORS (Cross-Origin Resource Sharing 표준)

***

* 웹 브라우저가 사용하는 정보를 읽을 수 있도록 허가된 출처 집합을 서버에게 알려주도록 허용하는 HTTP Header를 추가함으로써 동작한다.
* @Component 필요

***

# ExcelUpload (REST API)

***

* @RequestParam(value = "file", required = true) MultipartFile excelFile) throw Exception
* 선관위 업로드 - password (SHA512)