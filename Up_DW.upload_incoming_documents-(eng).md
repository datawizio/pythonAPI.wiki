<h3>Up_DW.upload_incoming_documents - uploads posting documents.</h3>

_Uploads information about posting documents._

Gets a list of objects in the format 
```
        [
            {
                "document_id": <document_id>,
                "document_date": <document_date>,
                "shop_id": <shop_id>,
                "stuff_id": <stuff_id>,
                "products": {
                            "product_id":<product_id>,
                            "qty": <qty>,
                            "price": <price>,
                            "total_price": <total_price>
                         }
            }
            ...
        ]
```
or a path to the file *.csv

<p><b>Parameters:</b></p>

* `columns: list,
                default: ['document_id', 'date',
                           'shop_id', 'stuff_id',
                           'product_id', 'qty',
                           'price', 'total_price']` 
Sorted list of columns in the table in the file *.csv.
- `splitter: str, default: ";"`   
Splitter of data in the file *.csv.

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_incoming_documents('/home/user/incoming_doc.csv')
```