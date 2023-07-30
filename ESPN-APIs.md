Source: https://gist.github.com/nntrn/ee26cb2a0716de0947a0a4e9a157bc1c

# Data fetch flow

## Teams
1. Get all teams
   - API: http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/season/2023/teams
2. Iterate through all teams, and get each individual team
   - API: http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2023/teams/1
3. As needed, look at fetching:
   - Injuries
   - Notes
   - ATS Records
   - Franchise (slightly different from Team)
   - Coaches
   - All events/games

## Seasons + Games
1. For each season type, get all season-weeks
   - API: http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2023/types/1/weeks
2. Get each season-week
   - API: http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2023/types/1/weeks/1
3. For each season-week, get all events
   - API: http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2023/types/1/weeks/1/events
4. Iterate through all events, and get each event 
   - API: http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401547654

# sports.core.api.espn.com

## Team
### Get all teams
https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/{YEAR}/teams?limit=32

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

Example:
```
YEAR = 2023
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2023
```

### Get single season-year by season-type
https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/{YEAR}/types/{SEASON_TYPE}

Season types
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
SEASON_TYPE = 2
https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2023/types/2
```

## Season Week
### Get all season weeks
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/{YEAR}/types/{SEASON_TYPE}/weeks

Example:
```
YEAR = 2023
SEASON_TYPE = 2
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2023/types/2/weeks
```

### Get single season week
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/{YEAR}/types/{SEASON_TYPE}/weeks/{SEASON_WEEK}

Example:
```
YEAR = 2023
SEASON_TYPE = 2
SEASON_WEEK = 1
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2023/types/2/weeks/1
```

## Event (aka Game)
### Get all events for single season week
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/{YEAR}/types/{SEASON_TYPE}/weeks/{SEASON_WEEK}/events

Example:
```
YEAR = 2023
SEASON_TYPE = 2
SEASON_WEEK = 1
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2023/types/2/weeks/1/events
```

### Get single event by ID
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/{EVENT_ID}

Example:
```
EVENT_ID = 401547353 (KC Chiefs vs DET Lions)
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401547353
```

# Odds
## Get Odds for a single event + competition by ID
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/{EVENT_ID}/competitions/{COMPETITION_ID}/odds

*NOTE: Event and Competition IDs appear to be the same thing*

Example:
```
EVENT_ID = 401547353
COMPETITION_ID = 401547353
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401547353/competitions/401547353/odds
```