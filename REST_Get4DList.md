The **REST_Get4DList** HTTP POST Request is used to retrieve all items on a given 4D Choice List.

The POST request payload must include the following arguments/attributes:
- **listname**: the 4D Choice List Name

<br/>
The Request returns a JSON object with the following attributes:
- **values**: an Array of strings with all Choice List items.

<br/>
Here is a sample payload sent on a call to **REST_Get4DList**:

![https://gyazo.com/1317d83ef9a4c99231b3a05509e6ac58](https://i.gyazo.com/1317d83ef9a4c99231b3a05509e6ac58.png)

And a sample response from the request above:

![https://gyazo.com/2d5dd68cf7a9062c02800e7e4d60b0cb](https://i.gyazo.com/2d5dd68cf7a9062c02800e7e4d60b0cb.png)

