The **REST_PostData** HTTP Request is used to create, update or delete one single record in a 4D Database.

The POST request payload must include the following arguments/attributes:
- **TableName**: name of the table to act upon
- **RecordNum**: the database record number to be updated/deleted; not needed when adding a new record to the Database
- **Action**: the action to be performed:
  - **Add**: to add a new record to the Table
  - **Update**: to update a selected record in the Table
  - **Delete**: to delete a selected record from the Table
- **CallBackMethod**: _(optional)_ a 4D expression to be executed after the record has been retrieved and populated, and before saving or deleting the record; it allows for additional validation on a delete action, or to populate extra fields on an insert/update action
- **cascadeDelete**: _(optional)_ for a **delete** action, this attribute (_true/false_) will indicate if the delete action should be a **cascade** delete, or a single record delete action 
- **VariablesList**: a JSON Array describing fields and the data to create or update a record in the Database _(Base64 encoded)_

The **TableName** must be a valid table in the host database structure, and the Record Number must exist in the database, for **update** or **delete** actions.

If set, the **CallBackMethod** will be executed after the record has been retrieved for a _delete_ action, or before the record is saved, for _insert/update_.

The **VariablesList** is a JSON object with the following attributes:
- **table**: name of the table to act upon (must match the **TableName** above)
- **recnum**: the database record number to be updated/deleted; not needed when adding a new record to the Database  (must match the **RecordNum** above)
- **timestamp**: _(optional)_ the _**timestamp**_ value for the current record (see Time Stamp handling [here](#time-stamp-handling)), used only on an **update** action
- **fields**: a JSON object, which lists all the fields & data to populate in the record; each property/attribute in the object will correspond to a field to be populated; the property **name** corresponds to the field name, and the property **value** contains the value to be set in that field.

The **REST_PostData** response is a JSON object with the following properties:
- **returnCode**: the operation's return code, where "**OK**" means the operation was executed successfully; in case of any error, this attribute will return an error message; some examples are:
  - *Record not in database! Nothing to delete*: the record indicated in the request does not exist in the database
  - *Record in use in the database, cannot be deleted...*: that means that there are dependent records in the database, that is, the selected record has related many children, and thus cannot be deleted as that would affect the database's relational integrity
  - *Record is locked by some other user updating the same data...*: record could not be updated/deleted as it was locked by another user
  - *Record has been modified by another user...*: *timeStamp* value does not match the record, indicating the record might have been modified by another user ([see](#time-stamp-handling)); *this behavior is disabled by default*
  - *...record aleady in the database, duplicates not allowed...*: insert/update actions validate record contents and reject duplicates for **unique** fields
  - *... **field** is mandatory...*: insert/update actions validate record contents and make sure all required/mandatory fields are indeed populated
- **recordNum**: the inserted/updated/deleted record number; useful for insert operations as it returns the newly inserted record number
- **recordID**: the inserted/updated record ID, the value for the table's primary key field
- **timeStamp**: the inserted/updated record time stamp (see Time Stamp handling [here](#time-stamp-handling))

***

## Sample Request

![https://gyazo.com/6554496ff6e2a15daa1b0e38a27f942f](https://i.gyazo.com/6554496ff6e2a15daa1b0e38a27f942f.png)

The **VariablesList** in the request above, which are sent Base64 encoded, correspond to the following JSON string:
```
{"table":"Location",
"recnum":0,
"timeStamp":"2017/08/10;14:48:31;admin;46.189.216.200;Web Process;Administrator;WIN-4K8CMNVUHRO",
"fields":{"Location.GeoLocation":"?"}}
```
This request is updating an existing record and setting field *GeoLocation* to the string `"?"`.

The response to the request above would look something like:

![https://gyazo.com/222a82f185fdc21ea6e60b1f4021ca50](https://i.gyazo.com/222a82f185fdc21ea6e60b1f4021ca50.png)

## Time Stamp Handling

A field named as **TimeStamp**, if present on the record structure, will be automatically populated on **inserts** or **updates**, and it will hold a special Time Stamp string with the following format: 
```
YYYY/MM/DD;HH:MM:SS;username;client IP address;web process name;current machine owner;current machine name
```

Example: `2017/10/07;20:32:08;admin;189.32.13.130;Web Process;Administrator;WIN-4K8CMNVUHRO`

You can enable _(by modifying the code in **REST_PostData**)_ some special handling of the **TimeStamp** field, that activates additional validation on **updates**. The **TimeStamp** value sent on an **update** request is matched to the current value in the record to be updated. If values do not match the update will be rejected, on the basis that user might be trying to update a different (older?) version of that record. (more details [here](https://github.com/fourctv/FourDRESTApi#special-database-fields))