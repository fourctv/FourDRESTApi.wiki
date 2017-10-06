The **REST_GetListOf4DLists** HTTP POST Request is used to retrieve a list of all 4D Choice List names in the database.

The POST request does not take any arguments.


The Request returns a JSON object with the following attributes:
- **listCount**: an integer indicating the number of Choice Lists returned.
- **listNames**: an Array of strings with the names for all Choice Lists in the database.

<br/>
Here is a sample response from a **REST_GetListOf4DLists** request:

```
{"listCount":4,"listNames":["ListOfTables","Test List","List2","List3"]}
```
