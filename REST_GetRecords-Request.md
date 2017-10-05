This HTTP Request is used to retrieve a set of records from a 4D Database. It takes a query string and will send back the result of that query.

The POST request payload must include the following arguments/attributes:
- **TableName**: name of the table to get records from
- **QueryString**: a JS44D query string (see documentation here)
- **Columns**: a JSON Array describing columns and data to retrieve for each record resulting from the query _(Base64 encoded)_
- **StartRec**: starting record # to return, from the resulting record set
- **NumRecs**: max # of records to return, from the resulting record set (if empty or set to -1, indicates the total numer of records selected)
- **FilterOptions**: Record filter JS44D query string, applied to the query results to further filter down the record selection to return
- **OrderBy**: a JS44D order by string (see documentation here), indicating the fields to sort the resulting record set

The Table name must be a valid table in the host database structure.

The JS44D **QueryString** is used to select the records to return. To that selection the **FilterOptions**, if non empty, will be applied to eventually further reduce the selected record set. The **OrderBy** instruction, again if not empty, are then applied to the final record set. **StartRec** and **NumRecs** are then used to delimit the records to be sent back to the requester.

The **Columns** array lists the fields, or calculated values, to be sent back in the response. Each entry in the array is a JSON object with the following possible attributes:
- **name**: the attribute name to use in the response JSON object (usually the field name)
- **field**:
- **formula**:
- **joinFK**:
- **joinPK**:
