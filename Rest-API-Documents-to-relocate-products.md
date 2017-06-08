## 22. Resource `/relocate-documents/` (Documents to relocate products, Collection, Read only)
_Documents to relocate products_ - are documents containing details about relocating goods between storing facilities and shops. With the help of `/relocate-documents/` you can get access to the list of documents to relocate products and to add new documents for relocation of products.
### 22.1. Relocate documents object structure:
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
<td><code>relocate_id</code></td>
<td>line</td>
<td style="text-align:center"></td>
<td style="text-align:center">yes</td>
<td style="text-align:center">no</td>
<td style="text-align:left">document identifier</td>
</tr>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">url of this object</td>
</tr>
<tr>
<td><code>price_total</code></td>
<td>number</td>
<td style="text-align:center"></td>
<td style="text-align:center">yes</td>
<td style="text-align:center">no</td>
<td style="text-align:left">total price</td>
</tr>
<tr>
<td><code>relocate_date</code></td>
<td>time and date</td>
<td style="text-align:center">50</td>
<td style="text-align:center">yes</td>
<td style="text-align:center">no</td>
<td style="text-align:left">time and date of document for relocation of products</td>
</tr>
<tr>
<td><code>responsible</code></td>
<td>line</td>
<td style="text-align:center"></td>
<td style="text-align:center">yes</td>
<td style="text-align:center">no</td>
<td style="text-align:left">responsible person</td>
</tr>
<tr>
<td><code>sender_shop_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">no</td>
<td style="text-align:center">no</td>
<td style="text-align:left">sender shop identifier</td>
</tr>
<tr>
<td><code>sender_shop_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">url of this object</td>
</tr>
<tr>
<td><code>receiver_shop_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">no</td>
<td style="text-align:center">no</td>
<td style="text-align:left">receiver shop identifier</td>
</tr>
<tr>
<td><code>receiver_shop_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">url of this object</td>
</tr>
<tr>
<td><code>products</code></td>
<td>list</td>
<td style="text-align:center"></td>
<td style="text-align:center">yes</td>
<td style="text-align:center">no</td>
<td style="text-align:left">array of products</td>
</tr>
</tbody>
</table>

#### 22.1.1. `PRODUCTS` object structure:
Each product has some characteristics that can be shown in the next structure:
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
<td><code>product_id</code></td>
<td align="left">line</td>
<td>200</td>
<td>yes</td>
<td align="left">no</td>
<td>product identifier from <em>the Catalog of products</em> (see .[<code>/products/</code>])</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td align="left">URL</td>
<td></td>
<td>no</td>
<td align="left">yes</td>
<td>product identifier url</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>number</td>
<td style="text-align:center"></td>
<td style="text-align:center">yes</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">quantity</td>
</tr>
<tr>
<td><code>price</code></td>
<td align="left">number</td>
<td></td>
<td>no</td>
<td align="left">no</td>
<td>real product price (if the field is absent, or <code>price</code>*<code>qty</code> &lt;&gt; <code>price_total</code>, it calculates as <code>price_total</code>/<code>qty</code>)</td>
</tr>
<tr>
<td><code>price_total</code></td>
<td align="left">number</td>
<td></td>
<td>yes</td>
<td align="left">no</td>
<td>total cost of the item (=price*quantity)</td>
</tr>
</tbody>
</table>

### 22.2. Available commands
To manage the `/relocate-documents/` resource, the following commands are used:

* `GET` - to receive one page on a collection
* `POST` - to load documents to relocate products
* `OPTIONS` - meta information about an object structure
* `HEAD` - similar to GET, but you receive only a heading of a response

#### 22.2.1. `GET /relocate-documents/` - to receive one page of a collection.

Command type: `GET http://api.datawiz.io/api/v1/relocate-documents`

Suffixes:

* `.json` - to receive a response from a server in JSON format
* `.api` - to receive a response from a server in HTML format (test platform)

Parameters:

* `format = json | api` - similar to the stated above suffixes
* `page_size = {nn}` - to establish a page size equal to `{nn}` objects
* `page = {n}` - to load a page `{n}`
* `search = text` - to show only the objects, which `name` contain "text"
* `ordering = name | identifier` - to sort fields alphabetically (ascending)
* `ordering = -name | -identifier` - to sort fields in the reverse order

Server's response:

The "collection" object consists of four fields (`count`, `next`, `previous`, `results`).

An example of an empty collection returned by server:

`GET http://api.datawiz.io/api/v1/relocate-documents/.json/?search=unknown-string`

```
{
     "count": 0,
     "next": null,
     "previous": null,
     "results": [] 
}
```

Example of a 2-element collection: 

`GET http://api.datawiz.io/api/v1/relocate-documents/?format=api&page_size=2:`

```
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    "count": 11, 
    "next": "http://api.datawiz.io/api/v1/relocate-documents/?page=2&page_size=2&format=api", 
    "previous": null, 
    "results": [
        {
            "relocate_id": "11112",
            "url": "http://api.datawiz.io/api/v1/relocate-documents/11112/",
            "price_total": "48.0000",
            "relocate_date": "2016-01-01T00:00:00",
            "responsible": "",
            "sender_shop_id": null,
            "sender_shop_url": null,
            "receiver_shop_id": null,
            "receiver_shop_url": null,
            "products": [
                {
                    "product_id": "a26f866b-1465-11e5-80cb-a01d4897e530",
                    "product_url": "http://api.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "2.0000",
                    "price": "10.0000",
                    "price_total": "20.0000"
                }
{
                    "product_id": "a26f866b-1465-11e5-80cb-a01d4897e531",
                    "product_url": "http://api.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e531/",
                    "qty": "2.0000",
                    "price": "14.0000",
                    "price_total": "28.0000"
                }
            ]
        }, 
        {
            "relocate_id": "11114",
            "url": "http://api.datawiz.io/api/v1/relocate-documents/11114/",
            "price_total": "33.0000",
            "relocate_date": "2016-02-01T00:00:00",
            "responsible": "",
            "sender_shop_id": null,
            "sender_shop_url": null,
            "receiver_shop_id": null,
            "receiver_shop_url": null,
            "products": [
                {
                    "product_id": "a26f866b-1465-11e5-80cb-a01d4897e531",
                    "product_url": "http://api.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e531/",
                    "qty": "3.0000",
                    "price": "10.0000",
                    "price_total": "30.0000"
                }
{
                    "product_id": "a26f866b-1465-11e5-80cb-a01d4897e532",
                    "product_url": "http://api.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e532/",
                    "qty": "3.0000",
                    "price": "1.0000",
                    "price_total": "3.0000"
                }
            ]
        }
    ]
}
```

Error report:

In case of an error, server returns a response with a corresponding status and an error report in `detail` key and/or in field `http.response.content`:

```
HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 
{
"detail": "Not found"
}
```

#### 22.2.2 `POST /relocate-documents/` - to add information about documents to relocate products

Command type: `POST http://api.datawiz.io/api/v1/relocate-documents/?format=json`

Suffixes:

* `.json` - to receive a response from a server in JSON format
* `.api` - to receive a response from a server in HTML format (test platform)

Parameters:

* `format = json | api` - similar to the stated above suffixes

Request data:

A request contains a JSON-object of dictionary type describing documents to relocate products. 

Important fields: `relocate_id`, `relocate_date`, `price_total`, `responsible`, `products`, `product_id`, `qty`, `price`. The sequence of fields is not important.

Example of request to load documents to relocate products: 

`POST http://api.datawiz.io/api/v1/relocate-documents/.json`

```
{
            "relocate_id": "11113",
            "price_total": "30.0000",
            "relocate_date": "2016-02-01T00:00:00",
            "responsible": "",
            "sender_shop_id": null,
            "receiver_shop_id": null,
            "products": [
                {
                    "product_id": "a26f866b-1465-11e5-80cb-a01d4897e530",
                    "qty": "3.0000",
                    "price": "10.0000",
                    "price_total": "30.0000"
                }
            ]
        }
```

Server's response:

At a particular request processing the server returns  201 status code and object creation details.

Example of a server's response:

```
HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/relocate-documents/124/
Allow: GET, POST, HEAD, OPTIONS
{
"updated": 0,
"inserted": 1
}
```

Conditions and constraints:

* If an object with `relocate_id` already exists on the server, the request will replace the object on server without notification.
* One can not add to server an object if there is no product with an indicated `product_id`

Error report:

In case of an error, server returns a response with a corresponding status and an error report next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the key `non_field_errors`.

Example of server's response with an error (`product_id` field is empty):

```
HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     "product_id": [
         "This field is required." 
     ] 
}
```

#### 22.2.3. `OPTIONS /relocate-documents/` - meta information about an object structure
The following JSON structure returns at this command:

`OPTIONS /api/v1/relocate-documents/`

```
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept
{
"name": "Relocate Document List",
"description": "this is my text. You can see this text on the REST-page",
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
"relocate_id": {
"type": "string",
"required": true,
"read_only": false,
"label": "Relocate id"
},
"url": {
"type": "field",
"required": false,
"read_only": true,
"label": "Url"
},
"price_total": {
"type": "decimal",
"required": true,
"read_only": false,
"label": "Total price"
},
"relocate_date": {
"type": "datetime",
"required": true,
"read_only": false,
"label": "Relocate date"
},
"responsible": {
"type": "string",
"required": true,
"read_only": false,
"label": "Responsible",
"max_length": 200
},
"sender_shop_id": {
"type": "string",
"required": false,
"read_only": false,
"label": "Sender shop id",
"max_length": 50
},
"sender_shop_url": {
"type": "field",
"required": false,
"read_only": true,
"label": "Sender shop url"
},
"receiver_shop_id": {
"type": "string",
"required": false,
"read_only": false,
"label": "Receiver shop id",
"max_length": 50
},
"receiver_shop_url": {
"type": "field",
"required": false,
"read_only": true,
"label": "Receiver shop url"
},
"products": {
"type": "field",
"required": true,
"read_only": false,
"label": "Products",
"child": {
"type": "nested object",
"required": true,
"read_only": false,
"children": {
"product_id": {
"type": "string",
"required": true,
"read_only": false,
"label": "Product id"
},
"product_url": {
"type": "field",
"required": false,
"read_only": true,
"label": "Product url"
},
"qty": {
"type": "decimal",
"required": true,
"read_only": false,
"label": "Qty"
},
"price": {
"type": "decimal",
"required": true,
"read_only": false,
"label": "Price"
},
"price_total": {
"type": "decimal",
"required": true,
"read_only": false,
"label": "Total price"
}
}
}
}
}
}
}
```

