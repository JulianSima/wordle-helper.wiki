## Create Tournament
**POST** /tournaments

### Body
<pre lang="json">
{
    "name": "Superliga",
    "languages": ["ES", "EN"],
    "startDate": "2022-04-07",
    "endDate": "2022-05-07",
    "visibility": "PRIVATE"
}
</pre>

### Parameters
| Name | Description |
| --------------- | --------------- |
| - | - |

### Uses
> **_Description:_**  This endpoint will allow to create a new tournament.

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 200 </td>
<td>
OK
<pre lang="json">
{
    "id": 3,
    "name": "Superliga",
    "startDate": "2022-04-07",
    "endDate": "2022-05-07",
    "languages": ["ES", "EN"],
    "visibility": "PRIVATE",
    "participants": []
}
</pre>
</td>
</tr>
<tr> <td> 400 </td> <td> Bad Request </td> </tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>

## Add User to Tournament
**POST** /tournaments/:idTournament/participants

### Body
<pre lang="json">
{
    "idParticipant": 1
}
</pre>

### Parameters
| Name | Description |
| --------------- | --------------- |
| - | - |

### Uses
> **_Description:_**  This endpoint will allow adding a user to any tournament.
1. If the tournament is private, a successful response will only be obtained if the user who is trying to add a person is the creator of the tournament.
2. If the tournament is public, a successful response will only be obtained if the user is trying to add himself (Be able to join a public tournament).
3. It will be validated that the tournament has not started, otherwise players cannot be added to the tournament

### Responses
<table>
<th> Code </th><th> Description </th>
<tr> <td> 204 </td> <td> No Content </td> </tr>
<tr> <td> 400 </td> <td> Bad Request </td> </tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>

## List Tournaments
**GET** /tournaments

### Body

### Parameters
| Name | Description | Value |
| --------------- | --------------- | --------------- |
| status | tournament status | notStarted/started/finished |
| role | user's tournament's role | owner/participant|

### Uses
> **_Description:_**  This endpoint will allow to list the existing tournaments based on the filters that are sent in the request.
1. Get the tournaments you created <**self=true**>
2. Get public tournaments created by other users <**self=false**> (returns the tournaments in which you are not registered).
3. Get all the tournaments in which you are registered <**do not send the query param self**> (returns the tournaments you created and the public tournaments in which you are registered).
4. Get the tournaments that have not started <**status=notStarted**>
5. Get the tournaments that have started <**status=started**>
6. Get the tournaments that have finished <**status=finished**>

### Responses
<table>
<th> Code </th><th> Description </th>
<tr> 
<td> 200 </td>
<td> OK 
<pre lang="json">
{
  "users": [
       {
        "id": 1,
        "username": "Julian"
       }
  ]
}
</pre>
</td> 
</tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>

## Get Position Table
**GET** /tournaments/:idTournament/leaderboard

### Body

### Parameters
| Name | Description |
| --------------- | --------------- |
| - | - |

### Uses
> **_Description:_**  This endpoint allows querying the standings of the tournament specified by idTournament.

### Responses
<table>
<th> Code </th><th> Description </th>
<tr> 
<td> 200 </td> 
<td> OK 
<pre lang="json">
{
  "leaderboard": [
       {
        "username": "Julian",
        "totalScore": 10,
       },
       {
        "username": "Lionel",
        "totalScore": 8,
       }
  ]
}
</pre>
</td> 
</tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>