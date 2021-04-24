The 4D REST Api Component provides some powerful Query functionality, that is available to **REST_GetRecords** Requests.

The **Query String** in a **REST_GetRecords** request is a JSON object with the following format:
```
{query action: [ query terms ]}
```

The *query action* property can take different values and the type/content of the *query terms* items is dependent on the *query action*. Possible values for the *query action* are:
- **query**: a simple 4D query, where the items in the *query terms* array are similar to 4D Query lines and have the following format: `table.field; comparator ; argument; [and, or]`. Query line *parts* are separated by **";"**:
  - **table.field**: the 4D field to query on, in the long dot format
  - **comparator**: the query comparator, which can take the following values:
    - "=" or "is equal to" : field value must be equal to the "argument"
    - "#" or "is not equal to" : field value must be different from the "argument"
    - ">" or "is greater than" : field value must be greater than the "argument"
    - ">=" or "is greater than or equal to" : field value must be greater than or equal to the "argument"
    - "<" or "is less than" : field value must be less than the "argument"
    - "<=" or "is less than or equal to" : field value must be less than or equal to the "argument"
    - "begins with" : field value begins with the "argument"
    - "ends with" : field value ends with the "argument"
    - "contains" : field value contains with the "argument"
  - **argument**: the argument value to compare the field to:
    - if an _alpha_ or _text_ field, the string value to compare to; of course it can contain 4D's "@" wildcard
    - if a _numeric_ field, the value to compare to
    - if a _date_ field, the date value to compare to in a `YYYYMMDD` format
    - if a _time_ field, the time value to compare to in a `hh:mm:ss` format
    - if a _boolean_ field, a `true` or `false` string value to compare to
  - **connector**: _(optional)_ the query term connector, when multiple query lines are present, and can be **And** or **Or**; if omitted the default value is **And** _(same as 4D)_; _beware that this will be translated to 4D Query lines and thus follows 4D's handling of multiple query lines, where **Or**s must appear before **And**s._
- **sql**: value is a SQL Where clause string, that is used on a QUERY BY SQL on 4D side; _sql query string must follow the requirements and restrictions of a QUERY BY SQL statement, with regards to joins_
- **union**: the *query terms* array is a series of query blocks: `{query action:[ query terms ]}`, and the result is the union of all selection sets resulting from each *query block*
- **intersection**: the *query terms* array is a series of query blocks: `{query action:[ query terms ]}`, and the result is the intersection of all selection sets resulting from each *query block*, that is, only records that match each and all *query blocks*
- **join**: the *query terms* array is a series of query blocks: `{query action:[ query terms ]}`, and they will apply to a separate table to be *joined* to the main table to produce a record selection; a **join** action requires additional properties:
  - **joinTable**: the name of the table to use for the Join operation, and to which the terms in the *query block* applies to
  - **joinPK**: name of the field in the **one** table, to use in the Join operation
  - **joinFK**: name of the field in the **many** table; the terms in the *query block* will be used to query on the *joinTable* and the result will then be mapped to the main table by joining the *joinPK* and *joinFK* fields
- **custom**: the property value is the name of a 4D Method that will be called to retrieve the desired records; additional properties can be present in the object and will be available to the custom Method; the query action object is passed as $1 to the custom method; the method takes the *custom* json object as $1 and should leave a current selection for the target table

## All Records Query

There is one special query for All Records, which is `{query:["All"]}`, where the _query term_ is just "All".

# Examples
## Simple queries
```
{"query":["Theater.TheaterName;contains;b"]}
```
Query records in the *Theater* table, where field *TheaterName* contains the string **"b"**

```
{"query":["Theater.RecordID;=;3"]}
```
Query records in the *Theather* table, where field *RecordID* is equal to **"3"**

```
{"query":[
          "Theater.TheaterName;begins with;AMC;AND",
          "Theater.Description;contains;Weston;AND"
          ]}
```
Query records in the *Theather* table, where field *TheaterName* begins with string **"AMC"**, and field *Description* contains string **"Weston"**

## Complex Queries

### A Join Query

```
{"joinTable":"Parts", "joinFK":"Parts.CommercialID", "joinPK":"Commercial.CommercialID",
   "join":"{\"query\":[\"Parts.CommercialID;#;;AND\", \"Parts.HSMSFilename;ends with;.mp4;AND\"]}"}
```
In this example, there is a relation between **Commercial** and **Parts** tables, where **Parts** is the many table. The query looks for records in **Parts** where field *CommercialID* is non-empty and field *HSMSFilename* ends with string ".mp4". *Parts* found record set is then joined to *Commercial* by fields *Parts.CommercialID* relating to *Commercial.CommercialID*. In summary, the result will be those **Commercial** records, whose subordinate *Parts* have an *HSMSFilename* ending in ".mp4".

### An Intersection Query

```
{"intersection": [
                  {"joinTable":"Parts", "joinFK":"Parts.CommercialID", "joinPK":"Commercial.CommercialID",
                        "join":"{\"query\":[\"Parts.CommercialID;#;;AND\", \"Parts.HSMSFilename;ends with;.mp4;AND\"]}"}
                  {"query":["Commercial.Status;=;ready]},
```
This is a more complex example that adds an extra query to the same *join* above. The resulting *Commercial* record set will be those records from the *join* above, but that also have field *Status* equal to "ready".

### A Custom Query

```
{"custom":"MGSEFilterViewerContent","tableName":"Features","filter":"control","userID":2,"profileID":0}
```
In this example, the query is performed by a database method named _MGSEFilterViewerContent_. That method takes additional parameters (properties), like _tablename_, _filter_, _userID_ and _profileID_.
