Hier werden einige Serverantworten beispielhaft aufgelistet.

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