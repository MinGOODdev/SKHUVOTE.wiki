# JWT (JSON Web Token)을 이용한 API 인증
* REST API에 대한 보안과 인증에 대해 많이 언급되는 것이 OAuth인데, 근래에 들어서 화두가 되고 있는 것이 JWT 라는 표준이다.

***

## Claim기반 토큰의 개념
* OAuth에 의해서 발급되는 access_token은 random string으로 Token 자체는 특별한 정보를 가지고 있지 않다.
* API 또는 서비스를 제공하는 서버 입장에서 access_token을 통해 사용자에 연관된 권한을 식별한 뒤 권한을 허용해주는 구조이다. 즉, 서비스를 제공하는 입장에서는 token을 가지고 그 token과 연관된 정보를 서버에서 찾아야 한다.

### JSON으로 Claim을 기술한 Token의 형태
<pre><code>{
    "id" : "minkuk",
    "role" : ["user", "admin"],
    "department" : "software"
}</code></pre>

***

## OAuth Token의 경우
![String Token에 의한 API 권한 인증 흐름](http://cfile9.uf.tistory.com/image/266EC05054CAE28510F183)
1. API Client가 Authorization Server(토큰 발급 서버)로 Token을 요청한다. 이때, 토큰 발급을 요청하는 사용자의 계정, 비밀번호를 넘기고 이와 함께 토큰의 권한(용도)를 요청한다.
2. 토큰 생성 요청을 받은 Authorization Server는 사용자 계정을 확인한 후, 이 사용자에게 요청된 권한을 부여해도 되는지 계정 시스템 등에 물어본 후, 사용자에게 해당 토큰 발급이 가능하면 토큰을 발급하고 토큰에 대한 정보를 내부(Token Storage)에 저장해놓는다.
3. 생성된 토큰은 API Client에 저장된다.
4. API Client는 API를 호출할 때 이 토큰을 이용해서 Resource Server(API Server)에 있는 API를 호출한다.
5. 이때 호출되는 API는 관리자 권한을 가지고 있어야 사용할 수 있기 때문에 Resource Server가 Token Storage에서 토큰에 관련된 사용자 계정, 권한 등의 정보를 가져온다. 이 토큰에 admin 권한이 부여되어 있다면 API 호출을 허용한다.
6. API 서버는 응답을 보낸다.

***

## JWT와 같은 Claim기반의 토큰 흐름
![Claim기반의 토큰을 이용한 API 권한 인증 흐름](http://cfile1.uf.tistory.com/image/2573FD5054CAE2870DCC87)
1. 토큰 생성을 요청하는 방식은 동일하다. 마찬가지로 사용자를 인증한 다음 토큰을 생성한다.
2. 다른점은 연관되는 사용자 정보나 권한 등을 토큰 자체에 넣어 저장한다는 점이다.
3. API를 호출하는 방식도 동일하다.
4. Resource Server(API Server)는 토큰 내에 들어있는 사용자 정보를 가지고 권한 인가 처리를 하고 결과를 리턴한다.
5. 결과적으로 토큰을 생성하는 단계에서는 생성된 토큰을 별도로 서버에서 유지할 필요가 없으며 토큰을 사용하는 API Server 입장에서는 API 요청을 검증하기 위해 토큰을 가지고 사용자 정보를 별도로 계정 시스템 등에서 조회할 필요가 없다는 것이다.

***

## JWT에 대한 소개

### Claim 정의
* JWT는 Claim을 JSON 형태로 표현하는 것인데 JSON은 "\n"등 개행문자가 있기 때문에, REST API 호출시 HTTP Header 등에 넣기가 매우 불편하다. 그래서 JWT에서는 이 Claim JSON 문자열을 BASE64 인코딩을 통해 하나의 문자열로 변환한다.

### 변조 방지
* 무결성을 보장하는 방법 중 많이 사용되는 방법이 서명(Signature) 또는 HMAC을 사용하는 것이다. 즉, 원본 메세지에서 해시값을 추출한 후 비밀키를 이용해 복호화 시켜 토큰의 뒤에 붙인다. 이것이 HMAC 방식인데, 누군가 이 메세지를 변조했다면 변조된 메세지에서 생성한 해시값과 토큰 뒤에 붙어있는 HMAC 값이 다르기 때문에 변조되었음을 알 수 있다.

### 서명 생성 방식
* {"SignatureAlgorithm" : "HS256", "type" : "JWT"} -> JSON으로 서명 생성 방식을 SHA1-256으로 정의한 예

### 전체 메세지 포맷
* 위에서 설명한 서명 방식, JSON 기반의 Claim, 서명(Signature)까지 포함된 전체적인 JWT 토큰의 구조를 보면 다음과 같다.
![JWT 토큰 구조](http://cfile1.uf.tistory.com/image/2554A05054CAE2881928F2)
* 결과로 나온 JWT 토큰은 eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.ew0KICAiaWQiOiJ0ZXJyeSINCiAgLCJyb2xlIjpbImFkbWluIiwidXNlciJdDQogICwiY29tcGFueSI6InBlcHNpIg0KfQ0K.i22mRxfSB5gt0rLbtrogxbKj5aZmpYh7lA82HO1Di0E

***

* 참고 자료 (http://bcho.tistory.com/999)