# Server
`whereami` : RSSI Fingerprinting Indoor Positiioning Open-Source Package

`whereami` 소스코드에 `Python`으로 REST API 웹서버 프레임워크인 `FastAPI` 접목

AWS EC2 `t2.micro`에 docker로 배포, ALB 사용해서 `finger.yanychoi.site`로 도메인 연결하여 HTTPS 지원

### **Endpoints**

POST **`/store/location`**

현재 위치의 AP RSSI 정보를 받으면, 현재 위치의 이름으로 labeling하여 저장함.

POST **`/find/{destination}`**

현재 위치의 AP RSSI 정보와 목적지 이름을 받으면 이를 토대로 현재 위치를 알아내고, 도착점까지의 경로를 다익스트라로 찾아냄.

POST **`/train`**

labeling 하여 보관한 정보들을 Random Forest를 사용하여 학습시킴.

# Client
adminApp: UI 구성 완료, 와이파이 스캔, 서버로 요청 전송 기능 완료, 측정 버튼 클릭시 와이파이 스캔 후 json형태로 파싱, https://finger.yanychoi.site/store/{location}으로 POST
***
userApp: 와이파이 스캔, 서버로 요청 전송 기능 완료, 측정 버튼 클릭시 1초마다 와이파이 스캔 후 json형태로 파싱, https://finger.yanychoi.site/find/{destination}으로 POST