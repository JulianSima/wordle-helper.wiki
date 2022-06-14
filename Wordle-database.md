## Sessions collection (wordle.sessions)
Stores user sessions from the web app. One of its properties is an User Object.
Example:
```json
{
    "_id": ObjectId("629bf87874d75c01d2233ec0"),
    "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJQZXBlR2FsbGluYSIsImp0aSI6IjYyOWJlMDE4NzRkNzVjMDFkMjIzM2ViZCIsIkNMQUlNX1RPS0VOIjpbIlJPTEVfVVNFUiJdLCJpYXQiOjE2NTQzODg4NTYsImlzcyI6IklTU1VFUiIsImV4cCI6MTY1NDM5MjQ1Nn0.-D5W1vc3juJTORfJSyS54UlXCG-1WcHElX73pxSWoNk",
    "user": Object,
    "_class": "com.tacs2022.wordlehelper.domain.user.Session"
}
```
## Telegram Sessions collection (wordle.telegramSessions)
Stores user sessions from the telegram bot.
Example:
```json
{
    "_id": "568324647",
    "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJrdm90aGU4MzgiLCJqdGkiOiI2MmE1ZDVhN2YyOWQ3OTA5ODQzNmY5N2QiLCJDTEFJTV9UT0tFTiI6WyJST0xFX1VTRVIiXSwiaWF0IjoxNjU1MTQyMDg4LCJpc3MiOiJJU1NVRVIiLCJleHAiOjE2NTUxNDU2ODh9.cX5po7Vg36ebSSx_ZTQb9q2CkUKQ9CkRHKhFUuidrK4",
    "_class": "com.tacs2022.wordlehelper.domain.user.TelegramSession"
}
```
## Users collection (wordle.users)
Stores users. One of its properties is an Array of Result Object, detailed below.
Example:
```json
{
    "_id": ObjectId("629bf87874d75c01d2233ec0"),
    "username": "Julian",
    "hashedPass": {
        "$binary": {
            "base64": "EwL+5EqEe2O9nM5Oq2KI21+6q7bP75Mnqdgvz/uJVg4=",
            "subType": "00"
        }
    },
    "salt": {
        "$binary": {
            "base64": "D5YWf9zZjKAtyFOgbcbGyg==",
            "subType": "00"
        }
    },
    "results": Array,
    "_class": "com.tacs2022.wordlehelper.domain.user.User"
}
```
Result example:
```json
{
    "attempts": {
        "$numberInt": "3"
    },
    "language": "EN",
    "date": {
        "$date": {
            "$numberLong": "1654225200000"
        }
    }
}
```
## Tournaments collection (wordle.tournaments)
Stores tournaments. One of its properties is an User Object called "Owner". Also, "Participants" is an Array of User Objects.
Example:
```json
{
    "_id": ObjectId("629bf87874d75c01d2233ec0"),
    "name": "Budokai",
    "startDate": {
        "$date": {
            "$numberLong": "1654311600000"
        }
    },
    "endDate": {
        "$date": {
            "$numberLong": "1654916400000"
        }
    },
    "visibility": "PUBLIC",
    "languages": ["EN", "ES"],
    "owner": Object,
    "participants": Array,
    "_class": "com.tacs2022.wordlehelper.domain.tournaments.Tournament"
}
```