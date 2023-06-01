# Server

오픈소스 `whereami`에서 로컬에 저장했던 위치정보를 MongoDB로 변경
```json
// 여기서 사용되는 AP들은 모두 SSID가 GC_free_WiFi이어야 함.
// 핫스팟 등의 유동적인 AP들은 학습 데이터에 포함시키지 않기 위해서임
{
	"signals": [
		"AA-AA-AA-AA-AA-AA": 85
		"BB-BB-BB-BB-BB-BB": 90
		...
	]
}
```

의 형식으로 MongoDB에 저장

```json
{
  "start": "409",
  "end": "426",
  "path": [
    {
      "cardinal_direction": "20",
      "distance": "20.0"
    },
    {
      "cardinal_direction": "230",
      "distance": "83.0"
    }
  ]
}
```

`start` : 현재 위치
`end` : 도착점

`cardinal_direction` 

> 방위 표현
북을 0도, 동을 90, 남을 180, 서를 270으로 했을때 0~359 사이의 숫자로 표현
> 

`distance`

> 전진거리
미터 단위,소수점 없음
>

# Client
adminApp: 학교 와이파이만 스캔하도록 수정, 와이파이 스캔 결과 파싱 형식 변경, 불필요한 import 제거, train 버튼 추가, train 버튼 클릭시https://finger.yanychoi.site/train/ 로 POST 


userApp: 학교 와이파이만 스캔하도록 수정, 와이파이 스캔 결과 파싱 형식 변경, 사용자 앱 UI 구성, 네비게이션 화면 UI 구성, 이미지 삽입 함수화, 핸드폰 방위각 계산 기능 추가