## 팀 리스트 

> ✔ GET /game_list


```json

{
  "game_list" : [
    {
      "home" : "captin",
      "away" : "marvel",
      "isStart" : true,   // 게임이 진행중인지 판단, 네이밍 변경 필요
      "game_id" : 0
    },
    {
      "home" : "twins",
      "away" : "tigers",
      "isStart" : false,
      "game_id" : 1
    },
    {
      "home" : "rockets",
      "away" : "dodgers",
      "isStart" : false,
      "game_id" : 2
    }
  ]
}
```

## 팀 선택

> ✔ POST : /selectTeam  

``` 
body: { 
   team = "Twins" 
}
```

```json
{
    "team_info": [
     {
        "teamName": "Twins",
        "selected": true, // 플레이어가 선택 했는지?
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
        "player": [
            {
            "Name": "호눅스",
            "isPicher":false,
            },
            ...외 9명
        ]
      }
    ]
}
```

## 게임 진행

### 클라이언트:

 타자가 끝날 때마다 POST해서 데이터베이스를 업데이트한다.
 
 ```json

{
    "Round": 2 // 일단 넣기
    "team": "Captain",
    "score": 5,
    "name": "김광진",
    "안타": false,
    "아웃": true
  //"타석" : 타석은 자동으로 +1되므로 필요가 없다?
}
 
 ```
### 서버:

 DB 저장
 -- 라운드마다 팀별 점수 저장


## 상세 점수 팝업

### 클라이언트


/game?game=1&score="detail"
or 

POST : { game1 : "Twins" }


### 서버


```json=

[
  {
    Name: Twins,
    ScorePerRound: [1,1,0,1,1,2,1,0,0,0,0,0];
    
    ]
  },
  {
    Name: CodeSquad,
    ScorePerRound: [1,1,0,1,1,2,1,0,0,0,0,0];
  },
  
]



```



## 선수 명단 팝업(실시간) -  실시간
 - GET -> 선수 리스트 전달


### 서버


```json=

[
  {
    Name: Twins,
    Player:[
        {
        Name:류현진,
        타석:1,
        안타:1,
        아웃:1
        },
        ...
    ]
  },
  {
    Name: CodeSquad,
    Player:[
        {
        Name:김노을,
        타석:1,
        안타:1,
        아웃:1
        },
        ...
    ]
  },
  
]
