# 1. 사용가능한 API 목록
- 서버 주소 : http://3.35.226.74

<br>

### GET
|  번호  | 구분     | URL   |
| :----: | :-----: | ----- |
|1| 게임목록화면 |/games|
|2| 게임진행화면(공격) |/games/{gameId}/offense|
|3| 게임진행화면(수비) |/games/{gameId}/defense|
|4| 게임별 모든정보 |/games/{gameId}|
|5| 팀별 승점 정보 |/teams|
|6| 팀 정보(숫자로) | /teams/num/{teamId}|
|7| 팀 정보(문자로) | /teams/{teamName}|

> 5월 13일 수정
 - 기존 (변경 전) : 
   - /games/offense/{gameId}
   - /games/defense/{gameId}
 - 수정 (변경 후) : 
   - /games/{gameId}/offense
   - /games/{gameId}/defense

<br>

### POST
|  번호  | 구분    | URL   |
| :----: | -------- | :---: |
|1| 경기 시작하기 |/games/start/{gameId}|
|2| 경기 종료하기 |/games/end/{gameId}|
|3| 경기 진행(투수 공던지기) |/games/throws/{gameId}|
> 5월 13일 수정
- 기존(변경 전) : 
  - /games/start/{gameId}
  - /games/end/{gameId}
  - /games/throws/{gameId}
- 수정(변경 후) : 
  - /games/{gameId}/start
  - /games/{gameId}/end
  - /games/{gameId}/throws

- 포스트맨 혹은 curl 명령어를 통한 POST 요청을 보내는 예시
- 1번 : 게임 시작하기(start)
  - REQUEST : iOS >> Server 보내기
  ```shell
  curl -X POST http://3.35.226.74/games/1/start
  ```
  - RESPONSE : iOS << Server 응답
  ```
  {
    "code": 200,
    "status": "OK",
    "explanation": ""
  }
  ```

- 2번 : 게임 종료하기(end)
  - REQUEST : iOS >> Server 보내기
  ```shell
  curl -X POST http://3.35.226.74/games/1/end
  ```
  - RESPONSE : iOS << Server 응답
  ```
  {
    "code": 200,
    "status": "OK",
    "explanation": ""
  }
  ```
- 3번 : 게임 진행하기, 방어팀의 투수 공 던지기(throws)
  - REQUEST : iOS >> Server 보내기
  ```shell
  curl -X POST http://3.35.226.74/games/1/throws
  ```
  - RESPONSE : iOS << Server 응답
  ```
  {
    "code": 200,
    "status": "OK",
    "explanation": ""
  }
  ```


<br><br><br>

# 2. Response 포맷
<br>

### 1. 게임목록화면 GET >> /games
- 링크 : http://3.35.226.74/games
```json
{
    "matchUpList": [
        {
            "matchId": 1,
            "home": "Tigers",
            "away": "Bears"
        },
        {
            "matchId": 2,
            "home": "Bears",
            "away": "Twins"
        },
        {
            "matchId": 3,
            "home": "Twins",
            "away": "Dinos"
        },
        {
            "matchId": 4,
            "home": "Dinos",
            "away": "Lions"
        },
        {
            "matchId": 5,
            "home": "Lions",
            "away": "Eagles"
        },
        {
            "matchId": 6,
            "home": "Eagles",
            "away": "Giants"
        },
        {
            "matchId": 7,
            "home": "Giants",
            "away": "Tigers"
        }
    ]
}
```
<br>

### 2. 게임진행화면(공격) >> /games/{gameId}/offense
- 링크 : http://3.35.226.74/games/1/offense
```json
{
    "matchId": 13,
    "away": "awayteam to string",
    "home": "hometeam to string",
    "inning": 1,
    "offenseTeam": "offenseTeam to String",
    "firstBase": [],
    "secondBase": [],
    "thirdBase": [],
    "pitcher": "kim",
    "batter": "dong",
    "strike": 0,
    "ball": 0,
    "out": 0,
    "homePoint": 0,
    "awayPoint": 0
}
```
<br>

### 3. 게임진행화면(수비) >> /games/{gameId}/defense
- 링크 : http://3.35.226.74/games/1/defense
```json
{
    "matchId": 13,
    "away": "awayteam to string",
    "home": "hometeam to string",
    "inning": 1,
    "offenseTeam": "offenseTeam to String",
    "firstBase": [],
    "secondBase": [],
    "thirdBase": [],
    "pitcher": "kim",
    "batter": "dong",
    "strike": 0,
    "ball": 0,
    "out": 0,
    "homePoint": 0,
    "awayPoint": 0
}
```
<br>

### 4. 게임별 모든정보 GET >> /games/{gameId}
- 링크 : http://3.35.226.74/games/1
```json
{
    "matchInfomation": {
        "matchId": 1,
        "home": "Tigers",
        "away": "Bears"
    },
    "progressInfoList": [
        {
            "matchId": 1,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "dong",
            "strike": 0,
            "ball": 0,
            "out": 0,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 2,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "dong",
            "strike": 1,
            "ball": 0,
            "out": 0,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 3,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "dong",
            "strike": 2,
            "ball": 0,
            "out": 0,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 4,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "dong",
            "strike": 3,
            "ball": 0,
            "out": 1,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 5,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "hun",
            "strike": 0,
            "ball": 0,
            "out": 1,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 6,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "hun",
            "strike": 0,
            "ball": 1,
            "out": 1,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 7,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "hun",
            "strike": 0,
            "ball": 2,
            "out": 1,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 8,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "hun",
            "strike": 1,
            "ball": 2,
            "out": 1,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 9,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "honux",
            "strike": 0,
            "ball": 0,
            "out": 1,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 10,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "honux",
            "strike": 1,
            "ball": 0,
            "out": 1,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 11,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "honux",
            "strike": 2,
            "ball": 0,
            "out": 1,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 12,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "honux",
            "strike": 3,
            "ball": 0,
            "out": 1,
            "homePoint": 0,
            "awayPoint": 0
        },
        {
            "matchId": 13,
            "away": "awayteam to string",
            "home": "hometeam to string",
            "inning": 1,
            "offenseTeam": "offenseTeam to String",
            "firstBase": [],
            "secondBase": [],
            "thirdBase": [],
            "pitcher": "kim",
            "batter": "dong",
            "strike": 0,
            "ball": 0,
            "out": 0,
            "homePoint": 0,
            "awayPoint": 0
        }
    ]
}
```
<br>

### 5. 팀별 승점 정보 GET >> /teams
- 링크 : http://3.35.226.74/teams
```json
[{
	"teamId": 7,
	"win": 12,
	"lose": 8,
	"draw": 2,
	"victoryPoint": 38,
	"teamName": "Giants"
}, {
	"teamId": 1,
	"win": 10,
	"lose": 10,
	"draw": 2,
	"victoryPoint": 32,
	"teamName": "Tigers"
}, {
	"teamId": 6,
	"win": 9,
	"lose": 11,
	"draw": 2,
	"victoryPoint": 29,
	"teamName": "Eagles"
}, {
	"teamId": 5,
	"win": 7,
	"lose": 13,
	"draw": 2,
	"victoryPoint": 23,
	"teamName": "Lions"
}, {
	"teamId": 4,
	"win": 5,
	"lose": 15,
	"draw": 2,
	"victoryPoint": 17,
	"teamName": "Dinos"
}, {
	"teamId": 3,
	"win": 3,
	"lose": 17,
	"draw": 2,
	"victoryPoint": 11,
	"teamName": "Twins"
}, {
	"teamId": 2,
	"win": 1,
	"lose": 19,
	"draw": 2,
	"victoryPoint": 5,
	"teamName": "Bears"
}]
```

<br><br><br>

### 6. 팀 정보(숫자로) >> /teams/num/{teamId}
- 링크 : http://3.35.226.74/teams/num/2
```json
{
	"teamId": 2,
	"teamName": "Bears",
	"win": 1,
	"lose": 19,
	"draw": 2,
	"victoryPoint": 5,
	"members": [{
		"name": "손민한",
		"uniformNumber": 411,
		"playedGames": 120,
		"atBat": 355,
		"hit": 158,
		"ball": 111,
		"strike": 1,
		"battingAverage": null
	}, {
		"name": "김응국",
		"uniformNumber": 140,
		"playedGames": 720,
		"atBat": 645,
		"hit": 158,
		"ball": 41,
		"strike": 201,
		"battingAverage": null
	}, {
		"name": "로드리게스",
		"uniformNumber": 229,
		"playedGames": 200,
		"atBat": 5445,
		"hit": 444,
		"ball": 112,
		"strike": 132,
		"battingAverage": null
	}, {
		"name": "산쵸스",
		"uniformNumber": 224,
		"playedGames": 839,
		"atBat": 144,
		"hit": 445,
		"ball": 456,
		"strike": 485,
		"battingAverage": null
	}, {
		"name": "효도르",
		"uniformNumber": 345,
		"playedGames": 3245,
		"atBat": 123,
		"hit": 235,
		"ball": 152,
		"strike": 998,
		"battingAverage": null
	}, {
		"name": "김추찬",
		"uniformNumber": 2247,
		"playedGames": 567,
		"atBat": 546,
		"hit": 346,
		"ball": 823,
		"strike": 662,
		"battingAverage": null
	}]
}
```

<br><br><br>

### 7. 팀 정보(문자로) >> /teams/{teamName}
- 링크 : http://3.35.226.74/teams/Tigers
```json
{
	"teamId": 1,
	"teamName": "Tigers",
	"win": 10,
	"lose": 10,
	"draw": 2,
	"victoryPoint": 32,
	"members": [{
		"name": "최동원",
		"uniformNumber": 411,
		"playedGames": 120,
		"atBat": 355,
		"hit": 1518,
		"ball": 111,
		"strike": 120,
		"battingAverage": null
	}, {
		"name": "이대호",
		"uniformNumber": 140,
		"playedGames": 720,
		"atBat": 6454,
		"hit": 158,
		"ball": 411,
		"strike": 201,
		"battingAverage": null
	}, {
		"name": "윤학길",
		"uniformNumber": 229,
		"playedGames": 2200,
		"atBat": 545,
		"hit": 444,
		"ball": 112,
		"strike": 132,
		"battingAverage": null
	}, {
		"name": "손섭",
		"uniformNumber": 2224,
		"playedGames": 839,
		"atBat": 144,
		"hit": 445,
		"ball": 456,
		"strike": 485,
		"battingAverage": null
	}, {
		"name": "강민호",
		"uniformNumber": 345,
		"playedGames": 345,
		"atBat": 123,
		"hit": 235,
		"ball": 152,
		"strike": 98,
		"battingAverage": null
	}, {
		"name": "염김종석",
		"uniformNumber": 247,
		"playedGames": 567,
		"atBat": 546,
		"hit": 346,
		"ball": 83,
		"strike": 662,
		"battingAverage": null
	}]
}
```

<br><br><br>

