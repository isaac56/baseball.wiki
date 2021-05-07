## 개발 우선순위
1. 기본 기능 (Json을 받아서 UI 그려주고, 네트워크 요청하고 등등) (Authorization 은 임시로 넣어 놓고 사용자 구분)
2. Web socket 연결 추가 (refresh 타이밍 알려 줄 수 있도록)
3. Authorization으로 인증 및 로그인

## Database 스키마 설계
![](https://github.com/isaac56/baseball/blob/dev/BE/docs/database/Schema.png)

## OAuth Flow Chart
![OAuth_flow](https://user-images.githubusercontent.com/56751259/117400886-7b83cb00-af3e-11eb-8ac0-6656c87c72b4.png)

## API 설계

1. 게임방 목록
GET /room/list

- Response Body
```
{
[
  {
   "id": 1
   "title": "방제목"
   "home": "팀이름"
   "away": "팀이름"
   "available": true or false 
  },
  {
   "id": 2
   "title": "방제목"
   "home": "팀이름"
   "away": "팀이름"
   "available": true or false 
  }
]
}
```

거의 모든 요청에 붙여야 합니다.
- Request Header
```
  Authorization: "Access token"
```

2. 게임 입장 요청
POST /room

- Request Body
```
{
  "id": 1
  "toJoin": "home" or "away"
}
```

- Response Body (성공 시)
```
{
  "result": true
}
```

- Response (실패 시)
응답코드: 400 
```
{
  "error": "방이 꽉 찼습니다."
}
```

3. 게임 상황
- Response
```
{
  "home": 
   { 
     "team": "이름",
     "score": 3,
     "position": attack or defense,
     "player": "류현진",
     "playerStatus": "#39",
   }
  "away": 
   { 
     "team": "이름",
     "score": 2,
     "position": attack or defense,
     "player": "박찬호"
     "playerStatus": "1타석 0안타",
   }
  "strike": 1,
  "ball": 4,
  "out": 2,
  "stage": "1S" or "1E",
  "myRule": "attack",
  "base1": "타자이름" or null,
  "base2": "타자이름" or null,
  "base3": "타자이름" or null,
  [
    {
     "result": strike
     "log": "2-3"
    }
  ]
}
```

4. pitch 요청
- Request
볼 스트라이크 안타

- Response
```
{
  "result": "OK"
  "stacked": "2-3"
}
```

5. game history 요청
GET /room/history


```
{
  "away": 
  {
    "name": "이름",
    "total": 5,
    "scores": 
     [ 
       1, 2, 3, 8
     ]
    "타율리스트":
    [
      { 
        "id": 1, "이름": "류현진", "타석": 3, "안타": 2, "아웃": 1, "평균": 1.82, playing: true or false
      },
      { 
        "id": 2, "이름": "박찬호", "타석": 3, "안타": 2, "아웃": 1, "평균": 1.82, playing: true or false
      },
      { 
        "id": 3, "이름": "이승엽", "타석": 3, "안타": 2, "아웃": 1, "평균": 1.82, playing: true or false
      },
    ]
  }
  "home": 
  {
    "name": "이름",
    "total": 5,
    "scores": 
     [ 
       1, 2, 3
     ]
    "타율리스트":
    [
      { 
        "id": 1, "이름": "류현진", "타석": 3, "안타": 2, "아웃": 1, "평균": 1.82, playing: true or false
      },
      { 
        "id": 2, "이름": "박찬호", "타석": 3, "안타": 2, "아웃": 1, "평균": 1.82, playing: true or false
      },
      { 
        "id": 3, "이름": "이승엽", "타석": 3, "안타": 2, "아웃": 1, "평균": 1.82, playing: true or false
      },
    ]
  }
  "stage": "1S" or "1E",


}
```
