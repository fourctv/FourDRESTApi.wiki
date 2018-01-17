The **REST_GetListOfTables** HTTP POST Request is used to retrieve a list of all 4D Choice List names in the database.

The POST request does not take any arguments.


The Request returns a JSON object with the following attributes:
- **tableCount**: an integer indicating the number of Table names returned.
- **tableList**: an Array of strings with the names for all visible Tables in the database.

Only "visible" tables will be listed, that is, any table marked as **invisible** will not come up on the `tableList`.

***

Here is a sample response from a **REST_GetListOfTables** request:

![https://gyazo.com/6b1ee6d48a246631f980e9d8448b6bae](https://i.gyazo.com/6b1ee6d48a246631f980e9d8448b6bae.png)
