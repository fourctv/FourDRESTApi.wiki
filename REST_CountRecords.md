The **REST_CountRecords** HTTP Request is used to calculate the number of records in a 4D Database Table that matches a given query string.

The POST request payload must include the following arguments/attributes:
- **TableName**: name of the table to get records from
- **QueryString**: a JS44D query string (see documentation [here](https://github.com/fourctv/FourDRESTApi/wiki/The-JS44D-Query-String))
- **FilterOptions**: Record filter is also a JS44D query string, applied to the query results to further filter down the record selection to return

The Table name must be a valid table in the host database structure.

The JS44D **QueryString** is used to select the record count to return. To that selection the **FilterOptions**, if non empty, will be applied to eventually further reduce the selected record count. 

Both **QueryString** and **FilterOptions** are documented in [The JS44D Query String](https://github.com/fourctv/FourDRESTApi/wiki/The-JS44D-Query-String) page.

**StartRec** and **NumRecs** are useful if you want to implement paging when retrieving records from the database. It is used to define the portion of records to return from the selected record set.

The **REST_CountRecords** response is a JSON object with the following attributes:
- **valid**: true or false to indicate if the parameters given are valid or not
- **selected**: the total number of records selected, after applying the **QueryString** and the **FilterOptions**

## Sample Request

Here is a sample request:

![https://gyazo.com/344a369a89993de6b45d6677a97e6499](https://i.gyazo.com/344a369a89993de6b45d6677a97e6499.png)


And the response to the request above would look something like:

![https://gyazo.com/3c59ff5a8540718b3b3601a60f282c22](https://i.gyazo.com/3c59ff5a8540718b3b3601a60f282c22.png)
