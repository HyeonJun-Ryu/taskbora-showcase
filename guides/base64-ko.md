# 한글 Base64가 깨질 때와 API 응답이 JSON으로 열리지 않을 때

API 응답의 한 필드에서 `7JWI64WV`를 받았다고 해보자. 이 여덟 글자는 한글의 UTF-8 바이트를 Base64로 표현한 값이다. [한글 디코더](https://taskbora.com/ko/)에 붙여 넣고 **Base64 디코딩**을 누르면 두 글자 **안녕**이 나온다. 역방향도 확인할 수 있다. [인코더](https://taskbora.com/ko/base64-encode/)에 안녕을 입력하면 같은 여덟 글자가 돌아온다.

API가 Base64 안에 JSON을 담았다면 디코딩 뒤에 문법 검사가 한 번 더 필요하다. [JSON 디코더 프리뷰](https://ea65432b.taskbora.pages.dev/ko/base64-to-json/)에서 **예제 실행**을 누르면 입력값 `eyJvayI6dHJ1ZX0=`가 다음처럼 펼쳐진다.

```json
{
  "ok": true
}
```

결과가 다르면 어느 단계에서 멈췄는지 보자. 입력에 `-`나 `_`가 있다면 URL 안전 Base64 옵션을 켠다. `/w==`가 UTF-8 오류로 표시되는 이유는 디코딩한 단일 바이트 FF가 유효한 UTF-8 텍스트가 아니기 때문이다. 반면 `SGVsbG8gV29ybGQ=`는 UTF-8로 읽으면 Hello World가 되지만 JSON 문법에는 맞지 않는다. 이 경우 일반 텍스트 디코더가 원문 확인에 적합하다.
