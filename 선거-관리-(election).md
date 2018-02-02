# 선거 관리 (/election)

***

## 선거 목록 조회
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
            "voteId": 1,
            "voteName": "총학생회선거",
            "allCount": 100,
            "voteCount": 50,
            "startTime": 1514764800000,
            "endTime": 1517389200000,
            "target": 1,
            "candidates": [
                {
                    "candidateId": 1,
                    "campName": "선본1",
                    "leaderName": "회장1",
                    "leaderDeptName": "소프",
                    "subLeaderName": "부회장1",
                    "subLeaderDeptName": "소프",
                    "photo": "*.jpg"
                },
                {
                    "candidateId": 2,
                    "campName": "선본2",
                    "leaderName": "회장2",
                    "leaderDeptName": "정통",
                    "subLeaderName": "부회장2",
                    "subLeaderDeptName": "정통",
                    "photo": "*.jpg"
                }
            ]
        }
}</code></pre>

***

## 선거 등록 (GET)
<table>
<tr>
<td>메소드</td>
<td>경로</td>
</tr>
<tr>
<td>GET</td>
<td>/create</td>
</tr>
</table>

### 응답 바디
<pre><code>{
    "status": "SUCCESS",
    "data": {
        "voteName": null,
        "startTime": null,
        "endTime": null,
        "target": 0
    },
    "msg": "선거를 등록하려 합니다."
}</code></pre>

***

## 선거 등록 (POST)
<table>
<tr>
<td>메소드</td>
<td>경로</td>
</tr>
<tr>
<td>POST</td>
<td>/create</td>
</tr>
</table>

### 요청 헤더
<pre><code>Content-Type: application/json</code></pre>

### 요청 바디
<pre><code>{
	"voteName" : "테스트",
	"startTime" : "2018-02-04T18:00:00",
	"endTime" : "2018-02-07T19:00:00",
	"target" : 1
}</code></pre>

### 응답 바디
<pre><code>{
    "status": "SUCCESS",
    "data": {
        "voteName": "테스트",
        "startTime": 1517767200000,
        "endTime": 1518030000000,
        "target": 1
    },
    "msg": "선거를 등록했습니다."
}</code></pre>

***

## 선거 삭제 (DELETE)
<table>
<tr>
<td>메소드</td>
<td>경로</td>
</tr>
<tr>
<td>DELETE</td>
<td>/{voteId}</td>
</tr>
</table>

### 응답 바디
<pre><code>DB CASCADE 필요 ??</code></pre>