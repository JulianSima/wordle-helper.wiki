## Get word
**GET** /dictionary/:language/:word

### Parameters
| Name | Description |
| --------------- | --------------- |
| language (String) | The language of the dictionary |
| word (String) | The word name |

### Responses
| Code | Description |
| --------------- | --------------- |
| 200 | OK `{"id": "asdf1", "name": "Tree", "definition": "A tree is a..."}` |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |