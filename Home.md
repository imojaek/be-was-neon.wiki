## 공부

### HTTP
- 시작 (Request, Status Line)
  - 요청 라인 : 메서드, 리소스의 경로, HTTP 버전. ex) GET /index.html HTTP/1.1
  - 응답 라인 : HTTP 버전, 상태 코드, 간략한 상태 설명. ex) HTTPS/1.1 200 OK
- 헤더
  - HTTP 전송에 필요한 부가적인 정보를 담는 부분. 정보 하나에 한 줄씩 입력해서 전달한다.
  - field: value 의 형태로 입력한다. ex) Content-Type: text/html; charset=utf-8
  - field의 값에는 공백이 허용되지 않지만, value에는 허용된다.
- 공백
  - 헤더에는 라인의 제한이 없기 때문에, 헤더와 바디의 구분을 위해 내용이 없는 한 줄을 삽입한다.
- 바디
  - 실제로 전송되는 데이터가 포함되는 부분.
  - HTTP 메시지에 바디 부분이 없는 경우도 있다. 언제? 전송될 데이터가 없을 때.

### HTTP 메시지 예시
- Request
```HTTP
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.99 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
```
- Response
```HTTP
HTTP/1.1 200 OK
Date: Fri, 11 Mar 2024 12:00:00 GMT
Server: Apache/2.4.48 (Unix)
Last-Modified: Tue, 22 Feb 2024 11:02:04 GMT
Content-Length: 1234
Content-Type: text/html; charset=UTF-8

<!DOCTYPE html>
<html>
<head>
    <title>Example Page</title>
</head>
<body>
    <h1>Welcome to Example Page</h1>
    <p>This is an example page.</p>
</body>
</html>
```
---

이런 식으로 제공되는 HTTP 요청은 필요한 것을 한 번에 모두 요청하는 것이 아니다. 미션을 예로 들면 `GET /index.html ~~` 의 요청에 대해 index.html 의 내용을 응답해준다고 하자.

브라우저는 응답으로 받은 html파일 내용을 읽다가 css, png 등 추가적인 파일이 필요한 경우에 해당 파일에 대한 요청을 새로 보내게 된다. `GET /ASDF.png ~~`, `GET /ASDF.css ~~`

---

## Java에서 제공하는 http 관련 라이브러리?

- HttpUrlConnection
- HttpClient

---

자바 스레드 모델

- 버전별 변경점

유저 레벨 스레드 -> 네이티브 쓰레드 -> 가상 쓰레드

---
HTML

input 필드에서 ID / Name 차이
- Name : 우리가 서버로 전송받아 사용하게 될 데이터의 참조명.
- ID : 프론트에서 사용한다고 함... 

