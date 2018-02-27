## 33. Resource `/loss-types/` (List of write-off types, Collection)
_List of write-off types_. With the help of `/loss-types/` resource one can get access to the list of write-off types and add new.

### 33.1. Write-off type structure

#### 33.1.1. Write-off type object structure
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
<td align="left"><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>no</td>
<td>yes</td>
<td>url of this object</td>
</tr>
<tr>
<td align="left"><code>loss_type_id</code></td>
<td align="left">line</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>write-off type identifier</td>
</tr>
<tr>
<td align="left"><code>name</code></td>
<td align="left">line</td>
<td></td>
<td>no</td>
<td>no</td>
<td>write-off type name</td>
</tr>
</tbody>
</table>

### 33.2. Available commands

The following commands are used with the `/loss-types/` resource: 

* `GET` - to receive one page from collection 
* `POST` - to add new write-off type or list of write-off types
* `OPTIONS` - meta information about the object structure 
* `HEAD` - similar to `GET`, but shows only heading of the response

#### 33.2.1. `GET /loss-types/` - to receive one page of a collection.

Command type: `GET http://api.datawiz.io/api/v1/loss-types/`

Suffixes:

* `.json` - to receive a response from a server in JSON format
* `.api` - to receive a response from a server in HTML format (test platform)   

Parameters:

* `format = json | api - similar to the stated above suffixes
* `page_size = `{nn}` - to establish a page size equal to `{nn}` objects
* `page = {n}` - to load a page `{n}`
* `Ordering = url | date | order_id` - to sort fields in ascending order
* `Ordering = -url | -date | order_id` - to sort fields in reverse order

Server's response:

The "collection" object consists of four fields (`count`, `next`, `previous`, `results`).

An example of an empty collection returned by server:

`GET http://api.datawiz.io/api/v1/loss-types/?max_date=0000-00-00`

```
{
     "count": 0, 
     "next": null, 
     "previous": null, 
     "results": [] 
} 
```

Example of a 2-element collection: 

`GET http://api.datawiz.io/api/v1/loss-types/?format=json&page_size=2:`

```
HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept
{
"count": 1650,
"next": null,
"previous": "http://api.datawiz.io/api/v1/loss-types/?page=164",
"results": [
{
"url": "http://api.datawiz.io/api/v1/loss-types/18/",
"loss_type_id": "18",
"name": "Write-off #1"
},
{
"url": "http://api.datawiz.io/api/v1/loss-types/19/",
"loss_type_id": "19",
"name": "Write-off #2"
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

#### 33.2.2. `POST /loss-types/` - to add new write-off type

Command type: `POST http://api.datawiz.io/api/v1/loss-types/?format=json`

Suffixes:

* `.json` - to interact with a server in JSON format
* `.api` - to interact with a server in HTML format (test platform)   

Parameters:

* `format=json` - to interact with a server in JSON format
* `format=api` - to interact with a server in HTML format (test platform)

Request data:

The request contains JSON object describing write-off type. Two fields are important: `loss_type_id` and `name`.

Example of correct requests to add new write-off type: 

`POST http://api.datawiz.io/api/v1/types/.json`

```
{
            "loss_type_id": "20",
            "name": "Write-off #3"
} 
```

Server's response:

At a particular request processing the server returns  201 status code and object creation details.

Example of a server's response:

```
HTTP 201 CREATED 
Content-Type: application / json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/loss-types/
Allow: GET, POST, HEAD, OPTIONS 
{
"created": 1,
"updated": 0
} 
```

Constraints:

One can not add to server a write-off type if there is already one with an indicated `loss_type_id`

Error report:

In case of an error, server returns a response with a corresponding status and an error report next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the key `non_field_errors`.
 
Example of server's response with an error (`loss_type_id` field is empty):

```
HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     "loss_type_id": [
         "This field is required." 
     ] 
} 
```

#### 33.2.3. `OPTIONS /loss-types/` - meta information about an object structure

The following JSON structure returns at this command:

`OPTIONS /api/v1/loss-types/`

```
HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Loss Type List",
    "description": "Each object supports full create/delete options",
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
                "type": "string",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "loss_type_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Loss type id"
            },
            "name": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Name",
                "max_length": 200
            }
        }
    }
}
```
