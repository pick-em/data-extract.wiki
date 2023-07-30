Source: https://gist.github.com/nntrn/ee26cb2a0716de0947a0a4e9a157bc1c

# sports.core.api.espn.com

## Team
### Get all teams
https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/teams?limit=32

### Get single team
Data for individual team by team ID
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/{YEAR}/teams/{TEAM_ID}

Example:
```
YEAR = 2023
TEAM_ID = 1 (Atlanta Falcons)
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2023/teams/1
```

## Season
### Get all season-years
https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons

### Get single season-year
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/{YEAR}

Includes each season type
```
Preseason
id / type = 1

Regular Season
id / type = 2

Postseason
id / type = 3
```

Example:
```
YEAR = 2023
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2023
```
