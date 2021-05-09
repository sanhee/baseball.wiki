> 현재 플레이하고 있는 타자, 투수는 프론트쪽에서?

## 팀 리스트 (📣💥 2021-05-10 구현하면서, selected가 2개로 분리됨.)
### 클라이언트
> ✔ GET /game_list

### 서버
```json

[
    {
    "game_id": 1,
    "home": "Backend1",
    "home_selected": true,
    "away": "Backend2",
    "away_selected": false
    },
    {
    "game_id": 2,
    "home": "Frontend1",
    "home_selected": false,
    "away": "Frontend2",
    "away_selected": false
    },
    {
    "game_id": 3,
    "home": "BE+FE",
    "home_selected": false,
    "away": "IOS1",
    "away_selected": false
    }
]

```

## 팀 선택

### 클라이언트
> ✔ POST : /select-team  

``` 
body: { 
   team = "Twins" 
}
```

### 서버
```json
    "team_info": [
     {
        "teamName": "Twins",
        "selected": true, // 플레이어가 선택 했는지?
        "isHome" : true,
        "player": [
            {
            "Name": "류현진",
            "isPicher": true,
            },
            ...외 9명
        ]
      },

      {
        "teamName": "Codesquad",
        "selected": false,
        "isHome" : false,
        "player": [
            {
            "Name": "호눅스",
            "isPicher":false,  // 투수는 1명이고, 결정 기준은 랜덤
            },
            ...외 9명
        ]
      }
    ]
```

## 게임 진행

### 클라이언트
#### - 타자가 끝날 때마다 게임 정보를 POST해서 데이터베이스 갱신

> ✔ POST : /update-player

```json
body:  {
    "Round": 2 // 상세점수에서 라운드로 점수 구분하기 위해 필요함.
    "team": "Captain", 
    "team_score": 5,
    "name": "김광진"
    "hit": false, // true면 아웃
    //"타석" : 타석은 자동으로 +1 해주면 되므로 굳이 전달해줄 필요가 없다.
}
```

### - 공격일때? PITCH X
#### timer 맞춰서 POST

### 서버:

 DB 저장
 -- 라운드마다 팀별 점수 저장

<BR>

## 상세 점수 팝업(실시간)

### 클라이언트
> ✔ GET: /detale-score/{game_id}


### 서버

```json=

"detale-score":[
  {
    "name": "Twins",
    "scores": [1,1,0,1,1,2,1,-1,-1,-1,-1,-1]; // 점수가 없는건 -1로 설정
    ]
  },
  {
    "Name": "CodeSquad",
    "scores": [1,1,0,1,1,2,1,-1,-1,-1,-1,-1]; // 점수가 없는건 -1로 설정
  },
]
```

## 선수 명단 팝업(실시간) 
 - GET -> 선수 리스트 전달

### 클라이언트
> ✔ GET: /player-list/{game_id}

### 서버

```json=

"player-list":[
  "home": {
    "Name": "Twins",
    "Players":[
        {
        "id":1 // 플레이어 구분용
        "name":"류현진",
        "타석":1,
        "안타":1,
        "아웃":1
        },
        ...
    ]
  },
  "away": {
    "Name": "CodeSquad",
    "Players":[
        {
        "name":1 // 플레이어 구분용
        "Name":"김노을",
        "타석":1,
        "안타":1,
        "아웃":1
        },
        ...
    ]
  }, 
]
