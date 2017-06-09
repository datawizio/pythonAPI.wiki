## 27. Resource `/supplier-refunds/` (List of refunds to supplier, Collection)
With the help of `/supplier-refunds/` resource one can get access to the list of returns to supplier and add new returns.
### 27.1. Structure of refunds
#### 27.1.1. `supplier-refunds` object structure
<table>
<thead>
<tr>
<th align="left">Field name</th>
<th align="left">Field type</th>
<th>Size</th>
<th>Required</th>
<th>Read only</th>
<th>Remark</th>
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
<td align="left"><code>document_id</code></td>
<td align="left">line</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>identifier of refund</td>
</tr>
<tr>
<td align="left"><code>supplier_id</code></td>
<td align="left">line</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>supplier identifier</td>
</tr>
<tr>
<td align="left"><code>supplier_url</code></td>
<td align="left">URL</td>
<td></td>
<td>no</td>
<td>yes</td>
<td>link to a supplier</td>
</tr>
<tr>
<td align="left"><code>shop_id</code></td>
<td align="left">line</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>shop identifier</td>
</tr>
<tr>
<td align="left"><code>shop_url</code></td>
<td align="left">URL</td>
<td></td>
<td>no</td>
<td>yes</td>
<td>link to a shop</td>
</tr>
<tr>
<td align="left"><code>date</code></td>
<td align="left">line</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>return date</td>
</tr>
<tr>
<td align="left"><code>responsible</code></td>
<td align="left">line</td>
<td></td>
<td>no</td>
<td>no</td>
<td>person responsible for return</td>
</tr>
<tr>
<td align="left"><code>description</code></td>
<td align="left">line</td>
<td></td>
<td>no</td>
<td>no</td>
<td>additional notes</td>
</tr>
<tr>
<td align="left"><code>products</code></td>
<td align="left">list</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>list of returned products</td>
</tr>
</tbody>
</table>

#### 27.1.2. Products object structure
<table>
<thead>
<tr>
<th align="left">Field name</th>
<th align="left">Field type</th>
<th>Size</th>
<th>Required</th>
<th>Read only</th>
<th>Remark</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>no</td>
<td>yes</td>
<td>link to a returned product</td>
</tr>
<tr>
<td align="left"><code>product_id</code></td>
<td align="left">line</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>product identifier</td>
</tr>
<tr>
<td align="left"><code>product_url</code></td>
<td align="left">URL</td>
<td></td>
<td>no</td>
<td>yes</td>
<td>link to a product</td>
</tr>
<tr>
<td align="left"><code>receive_document_id</code></td>
<td align="left">line</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>Complex identifier of refund document (<code>&lt;shop identifier&gt;_&lt;document identifier&gt;</code>)</td>
</tr>
<tr>
<td align="left"><code>receive_document_url</code></td>
<td align="left">URL</td>
<td></td>
<td>no</td>
<td>yes</td>
<td>link to a document for receiving products</td>
</tr>
<tr>
<td align="left"><code>qty</code></td>
<td align="left">number</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>quantity of items</td>
</tr>
<tr>
<td align="left"><code>price</code></td>
<td align="left">number</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>product price</td>
</tr>
<tr>
<td align="left"><code>total_price</code></td>
<td align="left">number</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>total price of products</td>
</tr>
</tbody>
</table>

### 27.2. Available commands
The following commands are used with the `/supplier-refunds/` resource: 

* `GET` - to receive one page from collection 
* `POST` - to add new refund document or list of documents 
* `OPTIONS` - meta information about the object structure 
* `HEAD` - similar to GET, but shows only heading of the response

#### 27.2.1. `GET /supplier-refunds/` - to receive one page of a collection.

Command type: `GET http://api.datawiz.io/api/v1/supplier-refunds/`

Suffixes:

* `.json` - to receive a response from a server in JSON format
* `.api` - to receive a response from a server in HTML format (test platform)   

Parameters:

* `format = json | api - similar to the stated above suffixes
* `page_size = {nn}` - to establish a page size equal to `{nn}` objects
* `page = {n}` - to load a page `{n}`
* `Ordering = url | date | order_id` - to sort fields in ascending order
* `Ordering = -url | -date | order_id` - to sort fields in reverse order

Server's response:

The "collection" object consists of four fields (`count`, `next`, `previous’, `results`).

An example of an empty collection returned b server:

`GET http://api.datawiz.io/api/v1/supplier-refunds/`

```
{
     "count": 0, 
     "next": null, 
     "previous": null, 
     "results": [] 
} 
```

Example of a 2-element collection: 

`GET http://api.datawiz.io/api/v1/supplier-refunds/?format=json&page_size=2:`

```
HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept
{
"count": 2,
"next": null,
"previous": null,
"results": [
{
"url": "http://api.datawiz.io/api/v1/supplier-refunds/test-document_1147/",
"supplier_id": "supplier-1",
"supplier_url": "http://api.datawiz.io/api/v1/suppliers/supplier-1/",
"shop_id": "37a9969a-1ce0-11e6-b15d-00505600b73b",
"shop_url": "http://api.datawiz.io/api/v1/shops/37a9969a-1ce0-11e6-b15d-00505600b73b/",
"date": "2017-01-01T15:39:00",
"identifier": "test-document",
"responsible": null,
"description": null,
"products": [
{
"url": "http://api.datawiz.io/api/v1/supplier-refunds/test-document_1147/products/4/",
"product_id": "43b9900b-78b0-11e5-ab16-000c29883704",
"product_url": "http://api.datawiz.io/api/v1/products/43b9900b-78b0-11e5-ab16-000c29883704/",
"receive_document_url": "http://api.datawiz.io/api/v1/receive-documents/9856d0f5-0929-11e5-80d8-7054d2c57800_1111/",
"qty": "1.0000",
"price": "5.0000",
"total_price": "5.0000"
}
]
},
{
"url": "http://api.datawiz.io/api/v1/supplier-refunds/test-document2_1147/",
"supplier_id": "supplier-1",
"supplier_url": "http://api.datawiz.io/api/v1/suppliers/supplier-1/",
"shop_id": "37a9969a-1ce0-11e6-b15d-00505600b73b",
"shop_url": "http://api.datawiz.io/api/v1/shops/37a9969a-1ce0-11e6-b15d-00505600b73b/",
"date": "2017-01-01T15:39:00",
"identifier": "test-document2",
"responsible": null,
"description": null,
"products": [
{
"url": "http://api.datawiz.io/api/v1/supplier-refunds/test-document2_1147/products/5/",
"product_id": "43b9900b-78b0-11e5-ab16-000c29883704",
"product_url": "http://api.datawiz.io/api/v1/products/43b9900b-78b0-11e5-ab16-000c29883704/",
"receive_document_url": "http://api.datawiz.io/api/v1/receive-documents/9856d0f5-0929-11e5-80d8-7054d2c57800_1111/",
"qty": "1.0000",
"price": "5.0000",
"total_price": "5.0000"
}
]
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

#### 27.2.2. `POST /supplier-refunds/` - to add new refund document

Command type: `POST http://api.datawiz.io/api/v1/supplier-refunds/?format=json`

Suffixes:

* `.json` - to interact with a server in JSON format
* `.api` - to interact with a server in HTML format (test platform)   

Parameters:

* `format=json` - to interact with a server in JSON format
* `format=api` - to interact with a server in HTML format (test platform)

Request data:

The request contains JSON object describing a refund.

Example of correct requests to add new document:

` POST http://api.datawiz.io/api/v1/supplier-refunds/.json`

```

{
    "supplier_id": "supplier-1",
    "shop_id": "37a9969a-1ce0-11e6-b15d-00505600b73b",
    "date": "2017-1-1 15:39:00",
    "document_id": "test-document",
    "products": [{"product_id": "43b9900b-78b0-11e5-ab16-000c29883704", "qty": 1, "price": 5, "total_price": 5, "receive_document_id": "9856d0f5-0929-11e5-80d8-7054d2c57800_1111"}]
}
```

Server's response:

At a particular request processing the server returns  201 status code and object creation details.

Example of a server's response:

```
HTTP 201 CREATED 
Content-Type: application / json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/supplier-refunds/
Allow: GET, POST, HEAD, OPTIONS 
{
            "created": 1,
            "updated": 0
} 
```

Error report:

In case of an error, server returns a response with a corresponding status and an error report next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the key `non_field_errors`.

Example of server's response with an error (`brand_id` field is empty):

```
HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     "document_id": [
         "This field is required." 
     ] 
} 
```

#### 27.2.3. `OPTIONS /supplier-refunds/` - meta information about an object structure

The following JSON structure returns at this command:

`OPTIONS /api/v1/supplier-refunds/`

```
HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Supplier Refund List",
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
            "url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "supplier_id": {
                "type": "integer",
                "required": true,
                "read_only": false,
                "label": "Supplier id"
            },
            "supplier_url": {
                "type": "integer",
                "required": false,
                "read_only": true,
                "label": "Supplier url"
            },
            "shop_id": {
                "type": "integer",
                "required": true,
                "read_only": false,
                "label": "Shop id"
            },
            "shop_url": {
                "type": "integer",
                "required": false,
                "read_only": true,
                "label": "Shop url"
            },
            "date": {
                "type": "datetime",
                "required": true,
                "read_only": false,
                "label": "Date"
            },
            "identifier": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Identifier",
                "max_length": 150
            },
            "responsible": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Responsible",
                "max_length": 150
            },
            "description": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Description",
                "max_length": 200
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
                        "url": {
                            "type": "field",
                            "required": false,
                            "read_only": true,
                            "label": "Url"
                        },
                        "product_id": {
                            "type": "integer",
                            "required": true,
                            "read_only": false,
                            "label": "Product id"
                        },
                        "product_url": {
                            "type": "integer",
                            "required": false,
                            "read_only": true,
                            "label": "Product url"
                        },
                        "receive_document_id": {
                            "type": "string",
                            "required": true,
                            "read_only": false,
                            "label": "Receive document id",
                            "max_length": 300
                        },
                        "receive_document_url": {
                            "type": "field",
                            "required": false,
                            "read_only": true,
                            "label": "Receive document url"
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
                        "total_price": {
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
