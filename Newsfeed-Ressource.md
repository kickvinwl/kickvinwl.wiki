# Gültige News holen - GET

## Aufruf-URL:
`/news/get?token=<token>`
## Antwort - Body:

```json
[
	{
		"id": 79,
		"messageTitle": "TITLE 1",
		"messageText": "YOLO"
	}
]
```
## Antwort: Response Codes

200 (Erfolgreich)

401 (Token nicht vorhanden)

# News-Nachricht anlegen - POST:

## Aufruf-URL:
`/news/create`

##Request-Body:

```json
{
	"token": "kappadmin",
	"messageText": "This is a message1",
	"messageTitle": "This is a Title Number 2",
	"startDate": "2018-06-24 11:00:00",
	"endDate": "2018-07-02 12:00:0"
}
```

## Antwort: Response Codes

- 200 (User wurde angelegt)

- 401 (Token abgelaufen, Token nicht vorhanden oder User kein Admin)
- 400 (Fehler in Übergabedatei oder Date-Format)


# News-Nachricht löschen - POST:

## Aufruf-URL:
`/news/delete/<id>`

## Request-Body:

```json
{
	"token": "kappadmin",
}
```

## Antwort: Response Codes

- 200 (User wurde erfolgreich gelöscht)

- 401 (Token abgelaufen, Token nicht vorhanden oder User kein Admin)
- 400 (Fehler in Übergabedatei oder Date-Format)
- 404 (Nachricht mit Id nicht vorhanden)

