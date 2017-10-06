The **REST_PostData** HTTP Request is used to create, update or delete one single record from a 4D Database.

The POST request payload must include the following arguments/attributes:
- **TableName**: name of the table to get the record from
- **RecordNum**: the number of the record to be updated/deleted; not needed when adding a new record to the Database
- **Action**: the action to be performed, whose values can be:
  - **Add**: to add a new record to the Database
  - **Update**: to update a selected record in the Database
  - **Delete**: to delete a selected record from the Database
- **CallBackMethod**: _(optional)_ a 4D expression to be executed after the record has been retrieved and populated, and before saving or deleting the record; it allows for additional validation on a delete action, or to populate extra fields on a insert/update action
- **cascadeDelete**: _(optional)_ for a **delete** action, this attribute (_true/false_) will indicate if the delete action should be a **cascade** delete, or a single record delete action 
- **VariablesList**: a JSON Array describing fields and the data to create or update a record in the Database _(Base64 encoded)_

The Table name must be a valid table in the host database structure, and the Record Number must exist in the database, for an **update** or **delete** action.

If set, the **CallBackMethod** will be executed after the record has been retrieved for a delete action, or before the record is saved, for insert/updated.

The **VariablesList** is a JSON object with the following attributes:
- **fields**: a JSON object, which lists all the fields & data to populate the selected record; each property/attribute in the object will correspond to a field to e populated; the property name corresponds to the Field name, and the property value is the value to set in that field.

The **REST_LoadData** response is a JSON object whose attributes correspond to each of the Fields/Values listed in the **VariablesList**. Each attribute in the response object are named according to the **name** attribute in the corresponding **VariablesList** entry.

***

Here is a sample request:

![https://gyazo.com/6554496ff6e2a15daa1b0e38a27f942f](https://i.gyazo.com/6554496ff6e2a15daa1b0e38a27f942f.png)

The **VariablesList** in the request above, which are sent Base64 encoded, correspond to the following JSON string:
```
{"table":"Location","recnum":0,"timeStamp":"2017/08/10;14:48:31;admin;46.189.216.200;Web Process;Administrator;WIN-4K8CMNVUHRO",
"fields":{"Location.GeoLocation":"?"}}
```

And the response to the request above would look something like:

![https://gyazo.com/f4cc76bd8c6d1ea5c11d315671131aeb](https://i.gyazo.com/f4cc76bd8c6d1ea5c11d315671131aeb.png)