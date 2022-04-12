## Get Word Definition
**GET** /dictionary/:language/:word

### Parameters
| Name | Description |
| --------------- | --------------- |
| language (String) | The language of the dictionary |
| word (String) | The word name |

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 200 </td>
<td>
OK
<pre lang="json">
{
   "id": "asdf1", 
   "name": "Tree",
   "definition": "A tree is a..."
}
</pre>
</td>
</tr>
<tr> <td> 401 </td> <td> Unauthorized </td> </tr>
<tr> <td> 403 </td> <td> Forbidden </td> </tr>
<tr> <td> 404 </td> <td> Not Found </td> </tr>
</table>

## Get all searched words
**GET** /dictionary/:language/words

### Parameters
| Name | Description |
| --------------- | --------------- |
| language (String) | The language of the dictionary |
| wordName (String) | Request parameter to search by name |

### Responses
<table>
<th> Code </th><th> Description </th>
<tr>
<td> 200 </td>
<td>
OK
<pre lang="json">
{
   "words": [
      {
         "id": "asdf1",
         "name": "Tree", 
         "definition": "A tree is a..."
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