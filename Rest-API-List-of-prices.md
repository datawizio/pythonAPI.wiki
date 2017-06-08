## 17. Resource `/date-prices/` (List of prices, collection, read only)
_List of prices_ - is a list of prices in shops of client's network. With the help of  `/date-prices/` you can get access to the list of product prices and add new prices.
### 17.1. Price object structure

<table>
<thead>
<tr>
<th>Field name</th>
<th>Field type</th>
<th style="text-align:center">Size</th>
<th style="text-align:center">Mandatory</th>
<th style="text-align:center">Read only</th>
<th style="text-align:left">Remark</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>shop_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">yes</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">has to correspond to shop <code>id</code> from the client's accounting application</td>
</tr>
<tr>
<td><code>product_id</code></td>
<td>line</td>
<td style="text-align:center">100</td>
<td style="text-align:center">yes</td>
<td style="text-align:center">no</td>
<td style="text-align:left">has to correspond to product <code>id</code> from the client's accounting application</td>
</tr>
<tr>
<td><code>date</code></td>
<td>line</td>
<td style="text-align:center"></td>
<td style="text-align:center">yes</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">date</td>
</tr>
<tr>
<td><code>original_price</code></td>
<td>number</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">price without extra charges</td>
</tr>
<tr>
<td><code>price</code></td>
<td>number</td>
<td style="text-align:center"></td>
<td style="text-align:center">yes</td>
<td style="text-align:center">no</td>
<td style="text-align:left">price</td>
</tr>
</tbody>
</table>

### 17.2. Available commands

To manage the `/date-prices/` resource, the following commands are used:
* `GET` - to receive one page on a collection
* `POST` - to view information about prices
* `OPTIONS` - meta information about an object structure
* `HEAD` - similar to GET, but you receive only a heading of an response

#### 17.2.1. `GET /date-prices/` - to receive one page of a collection.

Command type: `GET http://api.datawiz.io/api/v1/date-prices`


Suffixes:

* `.json` - to receive a response from a server in JSON format
* `.api` - to receive a response from a server in HTML format (test platform)

Parameters:

* `format = json | api` - similar to the stated above suffixes
* `page_size = {nn}` - to establish a page size equal to `{nn}` objects
* `page = {n} - to load a page `{n}`
* `search = text` - to show only the objects, which `name` contain "text"
* `ordering = name | identifier` - to sort fields alphabetically (ascending)
* `ordering = -name | -identifier` - to sort fields in the reverse order

Server's response:

The "collection" object consists of four fields (`count`, `next`, `previous`, `results`).

An example of an empty collection returned to a request:

`GET http://api.datawiz.io/api/v1/date-prices/.json/?search=unknown-string`

```
{
     "count": 0,
     "next": null,
     "previous": null,
     "results": [] 
}
```

Example of a 2-element collection: 

`GET http://api.datawiz.io/api/v1/date-prices/?format=api&page_size=2:`

```
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    "count": 11, 
    "next": "http://api.datawiz.io/api/v1/date-prices/?page=2&page_size=2&format=api", 
    "previous": null, 
    "results": [
        {
            "shop_id": "3", 
            "product_id": "6313"
            "date": "2016-06-07" 
            "original_price": "49.6600"         
            "price": "0.00"
        }, 
        {
            "shop_id": "3", 
            "product_id": "6314"
            "date": "2016-06-07" 
            "original_price": "21.9000"         
            "price": "0.00"
        }
    ]
}
```

Error report:

In case of an error, server returns a response with a corresponding status and an error report in `detail` key and/or in field `http.response.content:`

```
HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 
{
"detail": "Not found"
}
```

#### 17.2.2 `POST /date-prices/` - to add one or several prices

Command type: `POST http://api.datawiz.io/api/v1/date-prices/?format=json`

Suffixes:

* `.json` - to receive a response from a server in JSON format
* `.api` - to receive a response from a server in HTML format (test platform)

Parameters:

* `format = json | api` - similar to the stated above suffixes

Request data:

A request contains a JSON-object of dictionary type describing a new product price. All the fields are important: `product_id`, `shop_id`, `date`, `original_price` and `price`. The sequence of fields is not important.

Example of request to add one new product price:

`POST http://api.datawiz.io/api/v1/date-prices/.json`

```
{
    "shop_id": "3", 
    "product_id": "631"
    "original_price": "21.9000"         
    "price": "0.00"
    "data": "2016-06-07"
}
```

Server's response:

At a particular request processing the server returns  201 status code and object creation details.

Example of a server's response:

```
HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/date-prices/124/
Allow: GET, POST, HEAD, OPTIONS
{
"updated": 0,
"inserted": 1
}
```

Conditions and constraints:

* If an object with `product_id` already exists on the server, the request will replace the object on server without notification.
* `total_price` should equal `price*qty`. If it doesn't, the `price` field is stated as `total_price/qty`
* One can not add to server an object if there is no shop with an indicated `shop_id`
* All fields can not be empty.

Error report:

In case of an error, server returns a response with a corresponding status and an error report next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the key `non_field_errors`.

Example of server's response with an error ( `price` field is empty):

```
HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     "price": [
         "This field is required." 
     ] 
}
```

#### 17.2.3. `OPTIONS /date-prices/` - meta information about an object structure

The following JSON structure returns at this command:

`OPTIONS /api/v1/date-prices/`

```
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept
{
"name": "Date Prices List",
"description": "",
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
"product_id": {
"type": "string",
"required": true,
"read_only": false,
"label": "Product id"
},
"shop_id": {
"type": "string",
"required": true,
"read_only": false,
"label": "Shop id"
},
"date": {
"type": "date",
"required": true,
"read_only": false,
"label": "Date"
},
"original_price": {
"type": "decimal",
"required": true,
"read_only": false,
"label": "Original price"
},
"price": {
"type": "decimal",
"required": true,
"read_only": false,
"label": "Price"
}
}
}
}
```
