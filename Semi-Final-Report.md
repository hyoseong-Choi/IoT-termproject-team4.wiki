# **Workflow**

### **사전 설치**

관리자 앱에서 교실 문당 10번씩 그 호실의 이름으로 해서 현재 위치에서 측정한 AP들의 신호세기를 해시맵으로 저장해서 데이터베이스를 학습시킴

URL : [`https://finger.yanychoi.site/](https://finger.yanychoi.site/learn/directions)store/{location}` (POST)

Request Body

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

`samples`

> AP 신호 리스트
`Key` : AP의 MAC주소
`Value` : $(AP의 RSSI + 100) * 2$
> 

Response

```json
STATUS 200 OK
```

학습이 어느정도 마무리 되었으면 서버에 https://finger.yanychoi.site/train (POST) 를 요청하면 서버 내에서 데이터베이스에서 보관된 데이터를 토대로 Random Forest 기법을 이용해 의사결정트리를 제작함.

데이터 모델은 서버에 `~/.whereami/model.pkl` 로 저장됨.

### **실사용**

사용자 앱에서 가고 싶은 위치를 지정하면 바로 네비게이션 시작.

네비게이션은 1초마다 서버에 요청을 보내서 현재 위치에서 가야하는 방향을 반환받음

URL : [`https://finger.yanychoi.site/find/{destination}`](https://finger.yanychoi.site/find/{destination}) (POST)

Request Body

```json
// 여기서 사용되는 AP들은 모두 SSID가 GC_free_WiFi이어야 함.
// 핫스팟 등의 유동적인 AP들은 학습되어있지 않으므로 현재 위치의 추적에도 도움이 되지 않음.
{
	"signals": [
		"AP의 MAC주소": 2*(RSSI + 100),
		"AP의 MAC주소": 2*(RSSI + 100),
		...
	]
}
```

Response Body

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

`cardinal_direction` 

> 방위 표현
북을 0도, 동을 90, 남을 180, 서를 270으로 했을때 0~359 사이의 숫자로 표현
> 

`distance`

> 전진거리
미터 단위,소수점 없음
>

<br>
<br>

### **API 문서**
<img width="600" alt="Screenshot 2023-06-01 at 4 28 55 PM" src="https://github.com/akdntmrkdjqtsp/IoT-termproject-team4/assets/51287461/7c39b6e2-c9ad-4f99-8ae3-3e3c4b1ecf3f">


### **앱 실행화면**

<img src="https://github.com/akdntmrkdjqtsp/IoT-termproject-team4/assets/51287461/c7593498-f77f-4e2d-a096-bfd5c6fc6379" width="300px" />
<img src="https://github.com/akdntmrkdjqtsp/IoT-termproject-team4/assets/51287461/e8c404f0-1ca8-477f-b0f0-2f2437f1f8c2" width="300px" />
