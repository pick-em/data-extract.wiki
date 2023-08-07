### API Responses
- SeasonTeamList
- SeasonTeam
- SeasonWeekList
- SeasonWeek
- SeasonWeekEventList
- Event

### DB Tables
- Team
- Season
- SeasonWeek
- Event

### Raw Data Organization
GCS Project: pickem-sports-dev
GCS Bucket: pickem-data-extract-dev
```
pickem-data-extract-dev/
  |__ fetch-teams/
    |__ <timestamp>/
      |__  debug.log
      |__  teams-list.json
      |__  <team_id_1>-<team_slug>.json
      |__  <team_id_2>-<team_slug>.json
      |__  ...
```

