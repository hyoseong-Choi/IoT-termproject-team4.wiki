# Server
`whereami` : RSSI Fingerprinting Indoor Positiioning Open-Source Package

`whereami` 소스코드에 `Python`으로 REST API 웹서버 프레임워크인 `FastAPI` 접목

AWS EC2 `t2.micro`에 docker로 배포, ALB 사용해서 `finger.yanychoi.site`로 도메인 연결하여 HTTPS 지원

### **Endpoints**

POST **`/store/location`**

현재 위치의 AP RSSI 정보를 받으면, 현재 위치의 이름으로 labeling하여 저장함.

POST **`/find/{destination}`**

현재 위치의 AP RSSI 정보와 목적지 이름을 받으면 이를 토대로 현재 위치를 알아내고, 도착점까지의 경로를 다익스트라로 찾아냄.

- 다익스트라를 이용한 알고리즘 코드
```python
def get_directions(current_location: str, destination: str) -> List[Dict[str, str]]:
    with open('map.json', 'r') as f:
        graph = json.load(f)

    # Dijkstra 이용해 최단 경로 계산
    dijkstra = Dijkstra(current_location, destination, graph['routes'])
    shortest_path = dijkstra.calculate()

    if not shortest_path:
        return None

    directions_dict = {}
    current_edge = None

    # 경로에서 각각의 경로의 방향과 거리 계산
    for i in range(len(shortest_path) - 1):
        current = shortest_path[i]
        next_ = shortest_path[i + 1]
        edge = [e for e in graph['routes'] if e['loc_1'] == current.name and e['loc_2'] == next_.name][0]
        # 현재 경로와 다음 경로가 다른 라인인 경우
        if current_edge is None or edge['direction'] != current_edge['direction']:
            directions_dict[edge['direction']] = round(edge['distance'], 1)
        # 현재 경로와 다음 경로가 같은 라인인 경우
        else:
            directions_dict[edge['direction']] += round(edge['distance'], 1)
        current_edge = edge

    # 방향과 거리 정보 저장 그리고 소수점 반올림
    directions = [{'cardinal_direction': k, 'distance': round(v, 0)} for k, v in directions_dict.items()]

    return directions
```

POST **`/train`**

labeling 하여 보관한 정보들을 Random Forest를 사용하여 학습시킴.

# Client
adminApp: UI 구성 완료, 와이파이 스캔, 서버로 요청 전송 기능 완료, 측정 버튼 클릭시 와이파이 스캔 후 json형태로 파싱, https://finger.yanychoi.site/store/{location}으로 POST
***
userApp: 와이파이 스캔, 서버로 요청 전송 기능 완료, 측정 버튼 클릭시 1초마다 와이파이 스캔 후 json형태로 파싱, https://finger.yanychoi.site/find/{destination}으로 POST