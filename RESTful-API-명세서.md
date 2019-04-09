# API 명세서 (ver20190409)

***

## 회사명 자동 완성
입력한 텍스트로 매치가 되는 회사명을 모두 검색

특수문자 검색 기능을 하기 위해서는 Query문은 Urlencode 처리가 되어야 함

[Request]
> ``` [GET]  http://{host}:{port}/company/autocomplete?input={text} ```

[Parameters]
> ``` input : 조회할 검색 문자열 ```

[Response]

content-type : application/json
```{.json}
{
 "count": 0 , // number형 조회된 회사 수
 "data": [ ], // array형 조회된 회사 이름
}
```

[example]
> ``` [GET] http://{host}:{port}/company/autocomplete?input=in ```

```{.json}
content-type: application/json
{
 "count": 6, 
 "data": [ 
   "infobank", 
   "SM Entertainment Japan", 
   "株式会社SM Entertainment Japan",
   "Luna Marketing Group", 
   "대상홀딩스(주) - existing", 
   "까브드뱅(Cave de Vin)"
 ]
}
```

***
## 태그명으로 회사 검색
완전히 일치하는 태그명으로만 검색이 됨

특수문자 검색 기능을 하기 위해서는 Query문은 Urlencode 처리가 되어야 함

[Request]
> ``` [GET]  http://{host}:{port}/company/tag?input={text} ```

[Parameters]
> ``` input : 조회할 태그 문자열 ```

[Response]

content-type : application/json
```{.json}
{
 "count": 0 , // number형 조회된 회사 수
 "data": [ ], // array형 조회된 회사 이름
}
```

[example]
> ``` [GET] http://{host}:{port}/company/tag?input=태그_20 ```

```{.json}
content-type: application/json
{
	"count": 7,
	"data": [
	  "원티드랩",
	  "Wantedlab",
	  "바이럴네이션",
	  "홈스토리생활",
	  "이베스트투자증권",
	  "Machipopo Inc.",
	  "시니어벤처스"
	],
}
```

***

## 태그 추가
입력된 회사 정보에 태그 추가
추가할 회사가 없다면 응답 데이터에 count 값이 0으로 응답
[Request]

content-type : application/json
> ``` [POST]  http://{host}:{port}/company/tag ```

[body]

JSON포맷
```{.json}
{
  "company": {name}, // string 찾을 회사 명 
  "tag": {tag} // string 추가할 태그 명
} 
```

[Response]
content-type : application/json
```{.json}
{
 "count": 0 // number 추가된 회사 수
}
```

[example]
```{.json}
[POST] http://{host}:{port}/company/tag 
[HEADER] content-type: application/json
[BODY] {"company":"원티드랩", "tag": "태그_6"}
```

```{.json}
content-type: application/json
{
	"count": 2
}
```

***
## 태그 삭제
입력된 회사 정보에 태그 삭제
[Request]

content-type : application/json
> ``` [DELETE]  http://{host}:{port}/company/tag ```

[body]

JSON포맷
```{.json}
{
  "company": {name}, // string 찾을 회사 명 
  "tag": {tag} // string 삭제할 태그 명
} 
```

[Response]
content-type : application/json
```{.json}
{
 "count": 0 // number 삭제된 회사 수
}
```

[example]
```{.json}
[POST] http://{host}:{port}/company/tag 
[HEADER] content-type: application/json
[BODY] {"company":"원티드랩", "tag": "태그_6"}
```

```{.json}
content-type: application/json
{
	"count": 2
}
```

***
## 에러 처리
API 호출 결과의 정상/비정상 판단은 HTTPStatusCode 값으로 구분
사용되는 코드 테이블

Code  | HTTP                 | 설명  
------|----------------------|---------------------------------
200   | OK                   | 정상
400   | BadRequest           | 조회 API 호출 시 Parameters가 정상적이지 않을 경우 발생
500   | InternalServerError  | 서버 내부 오류 시 발생

200이 아닌 경우 에러 일 때에는 reason 메시지가 담긴 Json 데이터를 반환
```{.json}
[예시]
{
  "reason": "The input parameter field is required when calling the api"
}
```