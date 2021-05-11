# 1. 사용가능한 API 목록
- 서버 주소 : http://3.35.226.74

<br>

### GET
|  번호  | 구분     | URL   |
| :----: | :-----: | ----- |
|1| 게임목록화면 |/games|
|2| 게임진행화면(공격) |/games/progress/offense|
|3| 게임진행화면(수비) |/games/progress/defense|
|4| 게임별 모든정보 |/games/{gameId}|
|5| 팀별 승점 정보 |/teams|
|6| 팀 정보(숫자로) | /teams/num/{teamId}|
|7| 팀 정보(문자로) | /teams/{teamName}|

<br>

### POST
|  번호  | 구분     | 요청 메서드 | URL   |
| :----: | -------- | :---: | ----- |
|1| |||
|2| |||
|3| |||
|4| |||

<br><br><br>

# 2. Response 포맷
<br>

### 1. 게임목록화면 GET >> /games
- 링크 : http://3.35.226.74/games
```json
[{
	"matchId": 1,
	"home": "Tigers",
	"away": "Bears"
}, {
	"matchId": 2,
	"home": "Bears",
	"away": "Twins"
}, {
	"matchId": 3,
	"home": "Twins",
	"away": "Dinos"
}, {
	"matchId": 4,
	"home": "Dinos",
	"away": "Lions"
}, {
	"matchId": 5,
	"home": "Lions",
	"away": "Eagles"
}, {
	"matchId": 6,
	"home": "Eagles",
	"away": "Giants"
}, {
	"matchId": 7,
	"home": "Giants",
	"away": "Tigers"
}]
```
<br>

### 2. 게임진행화면(공격) >> /games/progress/offense
- 링크 : http://3.35.226.74/games/progress/offense
```json

```
<br>

### 3. 게임진행화면(수비) >> /games/progress/dffense
- 링크 : http://3.35.226.74/games/progress/dffense
```json

```
<br>

### 4. 게임별 모든정보 GET >> /games/{gameId}
- 링크 : http://3.35.226.74/games/{gameId}
```json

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
- 링크 : http://3.35.226.74/teams/num/1
```json
{
	"teamId": 1,
	"teamName": "Tigers",
	"win": 10,
	"lose": 10,
	"draw": 2,
	"victoryPoint": 32,
	"members": [{
		"name": "Seon Dong yeal",
		"uniformNumber": 11,
		"playedGames": 20,
		"atBat": 5,
		"hit": 8,
		"ball": 11,
		"strike": 20,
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
		"name": "Seon Dong yeal",
		"uniformNumber": 11,
		"playedGames": 20,
		"atBat": 5,
		"hit": 8,
		"ball": 11,
		"strike": 20,
		"battingAverage": null
	}]
}
```

<br><br><br>

