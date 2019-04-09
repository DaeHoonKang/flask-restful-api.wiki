# API 명세서 (ver20190409)

***

## 회사명 자동 완성
입력한 텍스트로 매치가 되는 회사명을 모두 검색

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
