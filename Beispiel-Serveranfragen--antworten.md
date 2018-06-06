Hier werden einige Serveranfragen und -antworten beispielhaft aufgelistet.

### Spieltag der aktuellen Saison anzeigen
Request-URL: `/gameday/27`

Antwort:
```
{  
   "season": "2017/18",
   "gameday": 27,
   "matches": [  
      {  
         "id": 1234,
         "date": 1527944400,
         "homeTeam": {  
            "id": 123,
            "name": "Eintracht Frankfurt",
            "logo": "hier eine url",
            "tipScore": 2,
            "realScore": 3
         },
         "awayTeam": {  
            "id": 321,
            "name": "Borussia Dortmund",
            "logo": "hier eine url",
            "tipScore": 1,
            "realScore": 1
         },
         "points": 2
      },
      {  
         "id": 4321,
         "date": 1528023600,
         "homeTeam": {  
            "id": 456,
            "name": "1. FC Kaiserslautern",
            "logo": "hier eine url",
            "tipScore": 0,
            "realScore": null
         },
         "awayTeam": {  
            "id": 789,
            "name": "Bayern München",
            "logo": "hier eine url",
            "tipScore": 2,
            "realScore": null
         },
         "points": null
      }
   ]
}
```

### Tipps für Spieltag abgeben
Request-URL: `/betting/put`

Request-Body:
```
{
  'sessionKey': '099cebb0-6a83-4ff9-807b-b50c5f6d3752',
  'gameday': 27,
  'season': '2017/18',
  'matches': [
    {
      'matchId': 1234,
      'homeTip': 2,
      'awayTip': 1
    },
    {
      'matchId': 4321,
      'homeTip': 3,
      'awayTip': 0
    }
  ]
}
```