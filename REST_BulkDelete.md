The **REST_BulkDelete** HTTP Request is used to bulk delete a selection of records from a 4D Database Table, that matches a given query string.

The POST request payload must include the following arguments/attributes:
- **TableName**: name of the table to get records from
- **QueryString**: a JS44D query string (see documentation [here](https://github.com/fourctv/FourDRESTApi/wiki/The-JS44D-Query-String))
- **FilterOptions**: Record filter is also a JS44D query string, applied to the query results to further filter down the record selection to return

The Table name must be a valid table in the host database structure.

The JS44D **QueryString** is used to select the records to delete. To that selection the **FilterOptions**, if non empty, will be applied to eventually further reduce the selected record set. 

Both **QueryString** and **FilterOptions** are documented in [The JS44D Query String](https://github.com/fourctv/FourDRESTApi/wiki/The-JS44D-Query-String) page.

The **REST_BulkDelete** response is a JSON object with the following attributes:
- **valid**: true or false to indicate if the parameters given are valid or not
- **deleted**: the total number of records deleted, after applying the **QueryString** and the **FilterOptions**
- **message**: the error message returned by the request, in case 'valid' is false.

## Sample Request

Here is a sample request:

![https://gyazo.com/5d1d7cf83bada4c335f03a24e377e9a4](https://i.gyazo.com/5d1d7cf83bada4c335f03a24e377e9a4.png)

And the response to the request above would look something like:

![https://gyazo.com/66fbead0d4cade00fcc745f8cc76f029](https://i.gyazo.com/66fbead0d4cade00fcc745f8cc76f029.png)