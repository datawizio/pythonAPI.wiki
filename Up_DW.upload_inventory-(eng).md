<h3>Up_DW.upload_inventory - uploads inventory data to the server.</h3>
_Uploads inventory information to the server._

Gets a list of objects of the product 

```
        [
            {
               'shop_id': <shop_id>,
               'product_id': <product_id>,
               'date': <date>,
               'qty': <qty>,
               'original_price': <original_price>,
               'stock_total_price': <price>
            }
        ]
```
or a path to the file *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list</code></li>

```
default:
[              
       'invoice_id', 
       'invoice_inner_id',
       'shop_id',
       'order_id',
       'provider_id', 
       'date', 
       'employee_id',
       'product_id',
       'qty',
       'original_price',
       'stock_total_price'
]
```   
Sorted list of columns in the table in the file *.csv/

<li><code>splitter: str, default: ";"</code>
<p>Splitter of data in the file *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Number of data blocks that have to be omitted.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_inventory('/home/user/inventory.csv', skip_chunks=2)
```