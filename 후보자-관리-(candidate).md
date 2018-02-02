# 후보자 관리 (/candidate)

***

## 후보자 목록 조회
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

### 응답 바디
<pre><code>{
    "status": "SUCCESS",
    "data": [
        {
            "candidateId": 1,
            "campName": "선본1",
            "leaderName": "회장1",
            "leaderDeptName": "소프",
            "subLeaderName": "부회장1",
            "subLeaderDeptName": "소프",
            "photo": "*.jpg"
        }
    ],
    "msg": "후보자 목록입니다."
}</code></pre>

***

## 후보자 등록 (GET)
<table>
<tr>
<td>메소드</td>
<td>경로</td>
</tr>
<tr>
<td>GET</td>
<td>/create/{voteId}</td>
</tr>
</table>

### 응답 바디
<pre><code>{
    "status": "SUCCESS",
    "data": {
        "campName": null,
        "leaderName": null,
        "leaderDepName": null,
        "subLeaderName": null,
        "subLeaderDepName": null,
        "photo": null
    },
    "msg": "후보자를 등록하려 합니다,"
}</code></pre>

***

## 후보자 등록 (POST)
<table>
<tr>
<td>메소드</td>
<td>경로</td>
</tr>
<tr>
<td>POST</td>
<td>/create/{voteId}</td>
</tr>
</table>

### 요청 헤더
<pre><code>Content-Type: application/json</code></pre>

### 요청 바디
<pre><code>{
	"campName" : "test",
	"leaderName" : "leader",
	"leaderDepName" : "leaderDep",
	"subLeaderName" : "subLeader",
	"subLeaderDepName" : "subLeaderDep",
	"photo" : "photo"
}</code></pre>

### 응답 바디
<pre><code>{
    "status": "SUCCESS",
    "data": {
        "campName": "test",
        "leaderName": "leader",
        "leaderDepName": "leaderDep",
        "subLeaderName": "subLeader",
        "subLeaderDepName": "subLeaderDep",
        "photo": "photo"
    },
    "msg": "후보자를 등록했습니다."
}</code></pre>

***

## 후보자 삭제
<table>
<tr>
<td>메소드</td>
<td>경로</td>
</tr>
<tr>
<td>DELETE</td>
<td>/{candidateId}</td>
</tr>
</table>

### 응답 바디
<pre><code>{
    "status": "SUCCESS",
    "data": {
        "candidateId": 13,
        "campName": "test",
        "leaderName": "leader",
        "leaderDeptName": "leaderDep",
        "subLeaderName": "subLeader",
        "subLeaderDeptName": "subLeaderDep",
        "photo": "photo"
    },
    "msg": "해당 유권자가 삭제되었습니다."
}</code></pre>