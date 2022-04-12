## Get Possible Words
**GET** /helper/words

### Parameters
<table>
<th> Name </th> 
<th> Description </th>
<tr>
<td> body </td>
<td>
<pre lang="json">
{
   "attemptedPlay": {
      "letters": [
         {
            "letter": "A",
            "position": 3,
            "color": "GREEN"
         }
      ]
   }
}
</pre>
</td>
</tr>
</table>

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 200 </td>
<td>
OK
<pre lang="json">
{
   "possibleWords": [
      "ALLOW",
      "AGLOW"
   ]
}
</pre>
</td>
</tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>