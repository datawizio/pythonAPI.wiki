## 11. Resource `/loyalty/` (List of clients taking part in loyalty program, Collection)
_List of clients taking part in loyalty program_ - is a register of customers, who registered in loyalty program of the shop network. With the help of the list shop owners can study their customers, monitor frequency of their purchases, make sales promotions and others. With `/loyalty/` resource one can get access to the list of clients taking part in loyalty program and add new participants to the list.

### 11.1. Object structure:
<table>
<thead>
<tr>
<th>Field name</th>
<th>Field type</th>
<th style="text-align:center">Size</th>
<th style="text-align:center">Required</th>
<th>Read only</th>
<th style="text-align:left">Remark</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td>yes</td>
<td style="text-align:left">url of this object</td>
</tr>
<tr>
<td><code>loyalty_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">has to be unique and correspond to an <code>id</code> of the loyalty program participant from a client's accounting application</td>
</tr>
<tr>
<td><code>cardno</code></td>
<td>line</td>
<td style="text-align:center">20</td>
<td style="text-align:center">no</td>
<td>no</td>
<td style="text-align:left">discount card number</td>
</tr>
<tr>
<td><code>discount</code></td>
<td>number</td>
<td style="text-align:center">20.4</td>
<td style="text-align:center">no</td>
<td>no</td>
<td style="text-align:left">discount</td>
</tr>
<tr>
<td><code>client_name</code></td>
<td>line</td>
<td style="text-align:center">200</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">full name of the customer - participant of loyalty program</td>
</tr>
<tr>
<td><code>client_birthday</code></td>
<td>дата</td>
<td style="text-align:center"></td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">birthday of the customer - participant of loyalty program</td>
</tr>
<tr>
<td><code>is_male</code></td>
<td>boolean</td>
<td style="text-align:center">1</td>
<td style="text-align:center">no</td>
<td>no</td>
<td style="text-align:left">customer sex 0 - female, 1 - male</td>
</tr>
</tbody>
</table>

### 11.2. Available commands

The following commands are used with the `/loyalty/` resource:

* `GET` - to receive one page on a collection
* `POST` - to add an entry or several entries to _the List of clients taking part in loyalty program_.
* `OPTIONS` - meta information about an object structure
* `HEAD` - similar to GET, but you receive only a heading of a response

#### 11.2.1. `GET /loyalty/` - to receive one page of a collection.

Command type: `GET http://api.datawiz.io/api/v1/loyalty/`

Suffixes:

* `.json` - to receive a response from a server in JSON format
* `.api` - to receive a response from a server in HTML format (test platform)

Parameters:

* `format = json | api` - similar to the stated above suffixes
* `page_size = {nn}` - to establish a page size equal to `{nn}` objects
* `page = {n}` - to load a page `{n}`
* `is_male={True,False}` - show only: `True`-_male_ or `False` - _female_
* `search = {substring}` - to show only the objects, where strings `client_name` or `cardno` contain "{substring}"
* `ordering=cardno|client_name|client_birthday|identifier` - to sort strings alphabetically (ascending)
* `ordering = cardno|client_name|client_birthday|-identifier` - to sort strings in the reverse order

_Remark_: `identifier` - to sort according to the string  `loyalty_id`

Server's response:

The "collection" object consists of four fields (`count`, `next`, `previous`, `results`).

An example of an empty collection returned by server:

`GET http://api.datawiz.io/api/v1/loyalty/.json/?search=unknown-string`

```
{
     "count": 0, 
     "next": null, 
     "previous": null, 
     "results": [] 
}
```


Example of a 2-element collection: 
`GET http://api.datawiz.io/api/v1/loyalty/?format=json&page_size=2:`

```
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS
{
"count": 3,
"next": "http://api.datawiz.io/api/v1/loyalty/?page=2&amp;page_size=2",
"previous": null,
"results": [
{
"url": "http://api.datawiz.io/api/v1/loyalty/3/",
"loyalty_id": "3",
"cardno": "33",
"discount": "15.00",
"client_name": "Mariya",
"client_birthday": "1982-11-17T00:00:00",
"is_male": false,
},
{
"url": "http://api.datawiz.io/api/v1/loyalty/2/",
"loyalty_id": "2",
"cardno": "22",
"discount": "10.00",
"client_name": "Vlad",
"client_birthday": "1976-05-12T00:00:00",
"is_male": true,
}
]
}
```

Error report:

In case of an error, server returns a response with a corresponding status and an error report in `detail` key:

```
HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 
{
"detail": "Not found"
}
```

#### 11.2.2. `POST /loyalty/` - to add an entry  to _the List of clients taking part in loyalty program_.

Command type: `POST http://api.datawiz.io/api/v1/loyalty/?format=json`

Suffixes:

* `.json` - to interact with a server in JSON format
* `.api` - to interact with a server in HTML format (test platform)

Parameters:

* `format=json` - to interact with a server in JSON format
* `format=api` - to interact with a server in HTML format (test platform)

Request data:

A request contains a JSON-object of dictionary type describing a new item. Important fields: `loyalty_id`, `client_name`, `client_birthday`. The order of fields is not important.


Example of request to add new object to _the List of clients taking part in loyalty program_:

`POST http://api.datawiz.io/api/v1/loyalty/.json`

```
{
    "loyalty_id": "3", 
    "cardno": "33", 
    "discount": "15", 
    "client_name": "Mariya", 
    "client_birthday": "1982-11-17", 
    "is_male": false, 
}
```

Server's response:

At a particular request processing the server returns  201 status code and object creation details.

Example of a server's response:

```
HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/loyalty/3/ 
Allow: GET, POST, HEAD, OPTIONS 
{
"updated": 0,
"inserted": 1
}
```

Conditions and constraints:

* If an object with `loyalty_id` already exists on the server, the request will replace the object on server without notification.
* Date format in `client_birthday` field  should be: `YYYY-MM-DD`
* All other fields  can be null

Error report:

In case of an error, server returns a response with a corresponding status and an error report next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the key `non_field_errors`.

Example of server's response with an error ( `client_birthday` field has a mistake):

```
HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS
{
"client_birthday": [
"Date has wrong format. Use one of these formats instead: YYYY[-MM[-DD]], YYYY-MM-DD"
]
}
```

#### 11.2.3. `POST /loyalty/` - _bulk_ adding new objects to _the List of clients taking part in loyalty program_.

Command type: `POST http://api.datawiz.io/api/v1/loyalty/?format=json`

Suffixes:

* `.json` - to interact with a server in JSON format
* `.api` - to interact with a server in HTML format (test platform)

Parameters:

* `format=json` - to interact with a server in JSON format
* `format=api` - to interact with a server in HTML format (test platform)

Request data:

The request contains a JSON object of _list_ type with one or more objects describing new loyalty client. Sending list type objects to server increases the speed of work.

Example of request to bulk add 3 new object to _the List of clients taking part in loyalty program_:
`POST http://api.datawiz.io/api/v1/loyalty/.json`

```
[
    {
        "loyalty_id": "10", 
        "cardno": "332", 
        "discount": "5", 
        "client_name": "Customer #1", 
        "client_birthday": "10/20/1970", 
        "is_male": true, 
    },
    {
        "loyalty_id": "11", 
        "cardno": "333", 
        "discount": "5", 
        "client_name": "Customer #2", 
        "client_birthday": "4/12/1994", 
        "is_male": false, 
    },
    {
        "loyalty_id": "12", 
        "cardno": "334", 
        "discount": "5", 
        "client_name": "Customer #3", 
        "client_birthday": "6/11/1985", 
        "is_male": false, 
    }
]
```

Server's response:

At a particular request processing the server returns  201 status code and statistics of added/altered objects.

Example of a server's response:

```
HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS
{
"updated": 1,
"inserted": 2
}
```

Conditions and constraints:

* If an object with `loyalty_id` already exists on the server, the request will replace the object on server without notification.
* Date format in `client_birthday` field  should be: `YYYY-MM-DD`
* All other fields can be null

Error report:

In case of an error, server returns a response with a corresponding status and an error report in the object next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the key `non_field_errors`.

Example of server response in case of an error:

```
HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS
[
{},
{},
{
"discount": [
"Enter a number."
]
}
]
```

As you can see, the error occurred in the third object in `name` field.  An error reason is also included here.

#### 11.2.4. `OPTIONS /loyalty/` - meta information about an object structure

The following JSON structure returns at this command:

`OPTIONS /api/v1/loyalty/`

```
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS
{
"name": "Loyalty List",
"description": "Loyalty",
"renders": [
"application/json",
"text/html"
],
"parses": [
"application/json",
"application/x-www-form-urlencoded",
"multipart/form-data"
],
"actions": {
"POST": {
"url": {
"type": "field",
"required": false,
"read_only": true
},
"loyalty_id": {
"type": "string",
"required": true,
"read_only": false,
"max_length": 50
},
"cardno": {
"type": "string",
"required": false,
"read_only": false,
"label": "cardno",
"max_length": 20
},
"discount": {
"type": "decimal",
"required": false,
"read_only": false,
"label": "discount"
},
"client_name": {
"type": "string",
"required": false,
"read_only": false,
"label": "client name",
"max_length": 200
},
"client_birthday": {
"type": "date",
"required": true,
"read_only": false
},
"is_male": {
"type": "boolean",
"required": false,
"read_only": false,
"label": "is male"
}
}
}
}
```

## 12. Resource `/loyalty/{id}` - particular object from _the List of clients taking part in loyalty program_.
With the help of  `/loyalty/{id}` resource you can get from server, fully or partially modify, or delete a particular object from _the List of clients taking part in loyalty program_. To choose a particular object, one should change an `{id}` in the resource URL into an identifier of existing object form `loyalty_id` field. _The list of available objects and their identifiers can be received using_  `GET /loyalty/` command (for more details see chapter 11). _Resource_ `/loyalty/` (_List of clients taking part in loyalty program, Collection_)

### 12.1. Object structure:

<table>
<thead>
<tr>
<th>Field name</th>
<th>Field type</th>
<th style="text-align:center">Size</th>
<th style="text-align:center">Required</th>
<th>Read only</th>
<th style="text-align:left">Remark</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td>так</td>
<td style="text-align:left">url of this object</td>
</tr>
<tr>
<td><code>loyalty_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">has to be unique and correspond to an <code>id</code> of the loyalty program participant from a client's accounting application</td>
</tr>
<tr>
<td><code>cardno</code></td>
<td>line</td>
<td style="text-align:center">20</td>
<td style="text-align:center">ні</td>
<td>ні</td>
<td style="text-align:left">discount card number</td>
</tr>
<tr>
<td><code>discount</code></td>
<td>number</td>
<td style="text-align:center">20.4</td>
<td style="text-align:center">ні</td>
<td>ні</td>
<td style="text-align:left">discount</td>
</tr>
<tr>
<td><code>client_name</code></td>
<td>line</td>
<td style="text-align:center">200</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">full name of the customer - participant of loyalty program</td>
</tr>
<tr>
<td><code>client_birthday</code></td>
<td>date</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">birthday of the customer - participant of loyalty program</td>
</tr>
<tr>
<td><code>is_male</code></td>
<td>boolean</td>
<td style="text-align:center">1</td>
<td style="text-align:center">ні</td>
<td>ні</td>
<td style="text-align:left">customer sex 0 - female, 1 - male</td>
</tr>
</tbody>
</table>

### 12.2. Available commands:
The following commands are used with the `/loyalty/{id}` resource:

* `GET` - to get an object with `loyalty_id={id}`
* `PUT` - to replace an object on server with a new object
* `PATCH` - to change the value of particular fields of an object
* `DELETE` - to delete form _the List of clients taking part in loyalty program_ object with `loyalty_id={id}`
* `OPTIONS` - meta information about an object structure
* `HEAD` - similar to `GET`, but you receive only a heading of a response

#### 12.2.1. `GET` - to get an object with `loyalty_id={id}`
Command type: `GET http://api.datawiz.io/api/v1/loyalty/4` - to get an object with `loyalty_id=4`

Suffixes:

* `.json` - to receive a response from a server in JSON format
* `.api` - to receive a response from a server in HTML format (test platform)

Parameters:

* `Format = json | api` - to set a data format. Similar to stated above suffixes

Server's response:

If one sends to server `GET /loyalty/{id}` command with an empty body, the server returns an object of a requested structure in JSON format or an error report.

For example `GET http://api.datawiz.io/api/v1/loyalty/4/.json:`

```
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
{
"url": "http://api.datawiz.io/api/v1/loyalty/4/",
"loyalty_id": "4",
"cardno": "331",
"discount": "3.00",
"client_name": "Mariya Dyvna",
"client_birthday": "1986-09-01T00:00:00",
"is_male": false,
}
```

Error report:

In case of an error, server returns a response with a corresponding status and an error report in `detail` key:

```
HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 
{
"detail": "Not found"
}
```
12.2.2. `PUT /loyalty/{id}/` - to replace an object on server with a new object
This request works as two sequential requests:

1. to delete an object with old `loyalty_id = {id}` (`DELETE`) 

2.  to create a new object with new `loyalty_id` (`POST`)

Command type: `PUT http://api.datawiz.io/api/v1/loyalty/4/.json` -  to replace the object with `loyalty_id="4"` into another

Suffixes:

* `.json	 - to interact with a server in JSON format
* `.api` - to interact with a server in HTML format (test platform)

Parameters:

* `format=json` - to interact with a server in JSON format
* `format=api` - to interact with a server in HTML format (test platform)

Request data:

Request contains JSON object with new value of an object

Only the field `loyalty_id` is important, all other fields can be `null`

Example of a request to replace an object in _the Catalog of measurement units_.

`PUT http://api.datawiz.io/api/v1/loyalty/4/.json`

```
{
    "url": "http://api.datawiz.io/api/v1/loyalty/4/", 
    "loyalty_id": "4", 
    "cardno": "331", 
    "discount": "4.00", 
    "client_name": "Mariya Dyvna", 
    "client_birthday": "9/1/1986", 
    "is_male": false, 
}
```

Here the discount string should be replaced. It should be stated that when changing the value of a key string (`identifier`, in this case - `loyalty_id`) the string will change everywhere and all relations will be saved.

Server's response:

At a particular request processing the server returns  200 status code and a changed object with filled url field.

_Remark_. If the `loyalty_id` field was changed, the `url` field will change as well.

Example of a server's response:
```
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
{
"url": "http://api.datawiz.io/api/v1/loyalty/4/",
"loyalty_id": "4",
"cardno": "331",
"discount": "4.00",
"client_name": "Mariya Dyvna",
"client_birthday": "9/1/1986",
"is_male": false,
}
```

Constraints:

* If an object with `loyalty_id` already exists on the server, the request will replace the object on server without notification.
* Date format in `client_birthday` field  should be: `YYYY-MM-DD`
* All other fields can be null

Error report:

In case of an error, server returns a response with a corresponding status and an error report next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the key `non_field_errors`.

Example of servers response for an error (field `discount` with number, field `client_birthday` - wrong data format):

```
HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS
{
"discount": [
"Enter a number."
],
"client_birthday": [
"Date has wrong format. Use one of these formats instead: YYYY-MM-DD"
]
}
```

#### 12.2.3. `PATCH /loyalty/{id}/` - to change the value of particular fields of an object
`PATCH` command is used to change particular fields of an object  `PATCH` is similar to `PUT`, but here you can state not only an entire object, but only fields that have to be changed.

Command type: `PATCH http://api.datawiz.io/api/v1/loyalty/5/.json` - to remove particular fields of the object with `loyalty_id=5` into another

Suffixes:

* `.json` - to interact with a server in JSON format
* `.api` - to interact with a server in HTML format (test platform)

Parameters:

* `format=json` - to interact with a server in JSON format
* `format=api` - to interact with a server in HTML format (test platform)

Request data:

Request contains JSON object with new value of particular field of an object

Only the field `loyalty_id` is important. All other fields can be `null`

Example of a request to change the value of the field `discount` for the object with `loyalty_id=4`:

`PATCH http://api.datawiz.io/api/v1/loyalty/4/.json`

```
{
    "discount": "5.00", 
}
```

Server's response:

At a particular request processing the server returns  200 status code and a changed object with filled url field.

_Remark_. If the `loyalty_id` field was changed, the `url` field will change as well.

Example of a server's response:
```
HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
"url": "http://api.datawiz.io/api/v1/loyalty/4/",
"loyalty_id": "4",
"cardno": "331",
"discount": "5.00",
"client_name": "Mariya Dyvna",
"client_birthday": "1986-09-01T00:00:00",
"is_male": false,
}
```

Constraints:

* If an object with `loyalty_id` already exists on the server, the request will replace the object on server without notification.
* Date format in `client_birthday` field  should be: `YYYY-MM-DD`
* All other fields can be null

Error report:

In case of an error, server returns a response with a corresponding status and an error report next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the key `non_field_errors`.

Example of server's response with an error ( `client_birthday` field has wrong data format):

```
HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS
{
"client_birthday": [
"Date has wrong format. Use one of these formats instead: YYYY-MM-DD"
]
}
```

#### 12.2.4. `Delete /loyalty/{id}` - to delete a particular object from _the List of clients taking part in loyalty program_.

`DELETE` command is used to delete a particular object from _the List of clients taking part in loyalty program_.

Command type: `DELETE http://api.datawiz.io/api/v1/loyalty/100/` - delete an object with `loyalty_id=100`

Suffixes:

* `.json` - to interact with a server in JSON format
* `.api` - to interact with a server in HTML format (test platform)

Parameters:

* `format=json` - to interact with a server in JSON format
* `format=api` - to interact with a server in HTML format (test platform)

Request data:

The request doesn't have to contain anything.

Server's response:

At a particular request processing the server returns  _204 NO CONTENT_.

Example of a server's response:

```
HTTP 204 NO CONTENT 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
```

Constraints:

* Impossible to delete a measurement unit already used in receipts.

Error report:

In case of an error, server returns a response with a corresponding status and an error report in `detail` key:

```
HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 
{
"detail": "Not found"
}
```

#### 12.2.5. `OPTIONS /loyalty/{id}/` - meta information about an object structure

The following JSON structure returns at this command:

`OPTIONS /api/v1/loyalty/100/`

```
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
{
"name": "Loyalty Instance",
"description": "Loyalty",
"renders": [
"application/json",
"text/html"
],
"parses": [
"application/json",
"application/x-www-form-urlencoded",
"multipart/form-data"
],
"actions": {
"PUT": {
"url": {
"type": "field",
"required": false,
"read_only": true
},
"loyalty_id": {
"type": "string",
"required": true,
"read_only": false,
"max_length": 50
},
"cardno": {
"type": "string",
"required": false,
"read_only": false,
"label": "cardno",
"max_length": 20
},
"discount": {
"type": "decimal",
"required": false,
"read_only": false,
"label": "discount"
},
"client_name": {
"type": "string",
"required": false,
"read_only": false,
"label": "client name",
"max_length": 200
},
"client_birthday": {
"type": "date",
"required": true,
"read_only": false
},
"is_male": {
"type": "boolean",
"required": false,
"read_only": false,
"label": "is male"
}
}
}
}
```
