# 유권자 명단 관리 (/usermanage)

***

## 유권자 목록 조회
<table>
<tr>
<td>메소드</td>
<td>경로</td>
</tr>
<tr>
<td>GET</td>
<td>/list</td>
</tr>
</table>

### 요청 헤더
<pre><code>Content-Type: application/json</code></pre>

### 응답 바디
<pre><code>{
    "status": "SUCCESS",
    "data": [
        {
            "id": "201132000",
            "name": "조민국",
            "userType": 1,
            "tel": "01012345678",
            "confirmCheck": 1,
            "department": {
                "departmentId": 42,
                "departmentName": "IT융합자율학부 소프트웨어공학전공"
            }
        }
    ],
    "msg": "유권자 목록입니다."
}</code></pre>