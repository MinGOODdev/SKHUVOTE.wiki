# 투표 관리 (/vote)

***

## 실시간 투표율
<table>
<tr>
<td>메소드</td>
<td>경로</td>
</tr>
<tr>
<td>GET</td>
<td>/rate/{voteId}</td>
</tr>
</table>

### 응답 바디
<pre><code>{
    "status": "SUCCESS",
    "data": 70,
    "msg": "실시간 투표율입니다."
}</code></pre>