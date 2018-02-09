# 관리자 로그인 (/admin)

***

## 로그인
<table>
<tr>
<td>메소드</td>
<td>경로</td>
</tr>
<tr>
<td>POST</td>
<td>/signin</td>
</tr>
</table>

### 요청 헤더
<pre><code>Content-Type: application/json</code></pre>

### 요청 바디
<pre><code>{
	"id" : "201132000",
	"password" : "1234"
}</code></pre>

### 응답 바디
* 로그인 성공
<pre><code>{
    "status": "SUCCESS",
    "data": {
        "id": "201132000",
        "name": "선관위원장",
        "password": "d404559f602eab6fd602ac7680dacbfaadd13630335e951f097af3900e9de176b6db28512f2e000b9d04fba5133e8b1c6e8df59db3a8ab9d60be4b97cc9e81db",
        "departmentName": "인문융합자율학부",
        "type": "2",
        "lastLogin": 1517893822000
    },
    "msg": "선관위원장으로 로그인하셨습니다."
}</code></pre>

* 로그인 실패
<pre><code>{
    "status": "FAIL",
    "data": null,
    "msg": "올바른 정보를 입력하세요."
}</code></pre>

* 중복 로그인 시도
<pre><code>{
    "status": "FAIL",
    "data": null,
    "msg": "이미 로그인되어있습니다."
}</code></pre>

***

## 로그아웃
<table>
<tr>
<td>메소드</td>
<td>경로</td>
</tr>
<tr>
<td>GET</td>
<td>/signout</td>
</tr>
</table>

### 요청 헤더
<pre><code>Content-Type: application/json</code></pre>

### 응답 바디
* 로그아웃 성공
<pre><code></code></pre>

