## Log in
**POST** /sessions

### Body
<pre lang="json">
{
    "username": "Carlos",
    "password": "***342",
}
</pre>

### Parameters
| Name | Description |
| --------------- | --------------- |
| - | - |

### Uses
> **_Description:_**  This endpoint will create a session and log in.

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 201 </td>
<td>
CREATED
<pre lang="json">
{
    "token": "token"
}
</pre>
</pre>
</td>
</tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>

## Delete session or log out
**DELETE** /sessions/:token

### No Body

### Parameters
| Name | Description |
| --------------- | --------------- |
| token (String) | The session token|

### Uses
> **_Description:_**  This endpoint deletes the session and log out.

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 204 </td>
<td>
NO CONTENT
</td>
</tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>


## Create user
**POST** /users

### Body
<pre lang="json">
{
    "username": "Carlos",
    "password": "***342",
}
</pre>

### Parameters
| Name | Description |
| --------------- | --------------- |
| - | - |

### Uses
> **_Description:_**  This endpoint will allow to create a new user.

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 201 </td>
<td>
CREATED
<pre lang="json">
{
    "id": 3,
    "username": "Carlos",
    "password": "***sda"
}
</pre>
</td>
</tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>

## Get all users
**GET** /users

### No Body

### Parameters
| Name | Description |
| --------------- | --------------- |
| - | - |

### Uses
> **_Description:_**  This endpoint returns all users.

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 200 </td>
<td>
OK
<pre lang="json">
{
    "users": [
         {
             "id": 1,
             "username": "Carlos",
             "password": "***sda"
         },{
             "id": 2,
             "username": "Pedro",
             "password": "***sfa"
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

## Get user by id
**GET** /users/:id

### No Body

### Parameters
| Name | Description |
| --------------- | --------------- |
| id (Long) | The user id|

### Uses
> **_Description:_**  This endpoint returns the user requested by id.

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 200 </td>
<td>
OK
<pre lang="json">
{
    "user": {
         "id": 1,
         "username": "Carlos",
         "password": "***sda"
     }
}
</pre>
</td>
</tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>

## Delete user
**DELETE** /users/:id

### No Body

### Parameters
| Name | Description |
| --------------- | --------------- |
| id (Long) | The user id|

### Uses
> **_Description:_**  This endpoint deletes the user requested by id.

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 204 </td>
<td>
NO CONTENT
</td>
</tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>

## Modify user
**PUT** /users/:id

### Body
<pre lang="json">
{
    "username": "Carlos",
    "password": "***342",
}
</pre>

### Parameters
| Name | Description |
| --------------- | --------------- |
| id (Long) | The user id|

### Uses
> **_Description:_**  This endpoint deletes the user requested by id.

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 204 </td>
<td>
NO CONTENT
</td>
</tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>

## Upload Results
**POST** /users/:idUser/results

### Body
<pre lang="json">
{
    "language": "ES",
    "score": 5,
    "date": "2022-04-07"
}
</pre>

### Parameters
| Name | Description |
| --------------- | --------------- |
| - | - |

### Uses
> **_Description:_**  This endpoint will allow loading the results of a specific day, both for English and Spanish. Therefore only two results can be uploaded per day.

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 204 </td>
<td>
NO CONTENT
</td>
</tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>