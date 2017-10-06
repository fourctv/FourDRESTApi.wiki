The **REST_Update4DList** HTTP POST Request is used to update the items on a given 4D Choice List.

The POST request payload must include the following arguments/attributes:
- **listName**: the 4D Choice List Name to be updated
- **listValues**: a Base64 encoded JSON object with the following attributes:
  - **items**: a string Array with all items of the indicated 4D Choice List

<br/>

The Request will replace all items in that given Choice List, replacing them with the values in the request.

The Request does not generate any response. It sends a back an empty response.

<br/>

Here is a sample payload sent on a call to **REST_Update4DList**:

![https://gyazo.com/e14408c1cfb4bfc301df209abc4f64a1](https://i.gyazo.com/e14408c1cfb4bfc301df209abc4f64a1.png)

The decoded content of the **listValues** parameters on the request above reads as:

```
{"items":["New Item # 1","New Item # 2","New Item # 3","New Item # 4","New Item # 5"]}
```
