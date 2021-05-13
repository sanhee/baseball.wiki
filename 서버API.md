
# 서버 도메인: baseball.san.r-e.kr

# https://documenter.getpostman.com/view/14857650/TzRSho8L


<br>
<br>

## 2021-05-11 업데이트

## 팀 리스트
### 클라이언트
> ✔ GET /api/game_list

### 서버
```json

[
  {
    "game_id": 1,
    "in_Progress": true,
    "home": "Backend1",
    "away": "Backend2"
  },
  {
    "game_id": 2,
    "in_Progress": true,
    "home": "Frontend1",
    "away": "Frontend2"
  },
  {
    "game_id": 3,
    "in_Progress": false,
    "home": "BE+FE",
    "away": "IOS1"
  }
]

```

## 팀 선택

### 클라이언트
> ✔ GET: /api/select_team/{team_name}

- 팀 정보와, 선수 정보를 출력합니다.
- 해당 팀과 동일한 게임ID를 가진 상대팀 또한 동시에 조회됩니다.


### 서버
```json
[
  {
    "team_info": {
      "home": true,
      "team_name": "Backend1",
      "selected": true
    },
    "player": [
      {
        "pitcher": true,
        "name": "Tree",
        "uniform_number": 1
      },
      {
        "pitcher": false,
        "name": "Pyro",
        "uniform_number": 2
      },
      {
        "pitcher": false,
        "name": "MJ",
        "uniform_number": 3
      },
      {
        "pitcher": false,
        "name": "Bibi",
        "uniform_number": 4
      },
      {
        "pitcher": false,
        "name": "Bongf",
        "uniform_number": 5
      },
      {
        "pitcher": false,
        "name": "Nas",
        "uniform_number": 6
      },
      {
        "pitcher": false,
        "name": "Woody",
        "uniform_number": 7
      },
      {
        "pitcher": false,
        "name": "노을",
        "uniform_number": 8
      },
      {
        "pitcher": false,
        "name": "Starve",
        "uniform_number": 9
      },
      {
        "pitcher": false,
        "name": "마르코",
        "uniform_number": 10
      }
    ]
  },
  {
    "team_info": {
      "home": false,
      "team_name": "Backend2",
      "selected": true
    },
    "player": [
      {
        "pitcher": true,
        "name": "Isaac",
        "uniform_number": 1
      },
      {
        "pitcher": false,
        "name": "이노",
        "uniform_number": 2
      },
      {
        "pitcher": false,
        "name": "Jane",
        "uniform_number": 3
      },
      {
        "pitcher": false,
        "name": "Jung",
        "uniform_number": 4
      },
      {
        "pitcher": false,
        "name": "August",
        "uniform_number": 5
      },
      {
        "pitcher": true,
        "name": "새리",
        "uniform_number": 6
      },
      {
        "pitcher": true,
        "name": "Bat",
        "uniform_number": 7
      },
      {
        "pitcher": true,
        "name": "yeon",
        "uniform_number": 8
      },
      {
        "pitcher": true,
        "name": "coco",
        "uniform_number": 9
      },
      {
        "pitcher": true,
        "name": "프레디",
        "uniform_number": 10
      }
    ]
  }
]
```

## 게임 진행

### 클라이언트
#### - 타자가 끝날 때마다 게임 정보를 POST해서 데이터베이스 갱신

> ✔ POST : /api/update_player

```json
{
    "round": 1,
    "teamName": "Backend1",
    "teamScore": 99999,
    "playerName": "노을",
    "hit" : true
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
> ✔ GET: /api/detailScore/{game_id}


### 서버

```json=

[
  {
    "name": "Backend1",
    "scores": [
      1,
      1,
      2,
      1,
      1,
      1,
      -1,
      -1,
      -1,
      -1
    ]
  },
  {
    "name": "Backend2",
    "scores": [
      1,
      2,
      2,
      2,
      1,
      1,
      1,
      -1,
      -1,
      -1
    ]
  }
]
```

## 선수 명단 팝업(실시간) 
 - GET -> 선수 리스트 전달

### 클라이언트
> ✔ GET: /api/playerList/{game_id}

### 서버

```json=

[
  {
    "teamDto": {
      "teamName": "Backend1",
      "selected": true,
      "home": true
    },
    "playerDtos": [
      {
        "uniform_number": 1,
        "player_name": "Tree",
        "plate_appearance": 1000,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 2,
        "player_name": "Pyro",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 3,
        "player_name": "MJ",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 4,
        "player_name": "Bibi",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 5,
        "player_name": "Bongf",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 6,
        "player_name": "Nas",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 7,
        "player_name": "Woody",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 8,
        "player_name": "노을",
        "plate_appearance": 1,
        "hits": 1,
        "outs": 0
      },
      {
        "uniform_number": 9,
        "player_name": "Starve",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 10,
        "player_name": "마르코",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      }
    ]
  },
  {
    "teamDto": {
      "teamName": "Backend2",
      "selected": true,
      "home": false
    },
    "playerDtos": [
      {
        "uniform_number": 1,
        "player_name": "Isaac",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 2,
        "player_name": "이노",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 3,
        "player_name": "Jane",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 4,
        "player_name": "Jung",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 5,
        "player_name": "August",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 6,
        "player_name": "새리",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 7,
        "player_name": "Bat",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 8,
        "player_name": "yeon",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 9,
        "player_name": "coco",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      },
      {
        "uniform_number": 10,
        "player_name": "프레디",
        "plate_appearance": 0,
        "hits": 0,
        "outs": 0
      }
    ]
  }
]

```
