<h3>Up_DW.upload_receipts - uploads data about receipts to the server.</h3>

_Uploads information about receipts to the server._

<p>Gets a list of objects of the receipt in the format</p>

```
       [{
                   'order_id': <order_id>,
                   'date': <date>,
                   'terminal_id': <terminal_id>,
                   'cartitems': [
                            {
                            "order_no": <order_no>,
                            "product_id": <product_id>,
                            "base_price": <base_price>,
                            "price": <price>,
                            "qty": <qty>,
                            "total_price": <total_price>
                            }
                            ...
                   ]
                   'loyalty_id': <loyalty_id>,
                   'cashier_id': <cashier_id>,
                   'shop_id': <shop_id>
        }
        ...
            ]
```
<p>or a path to the file *.csv.</p>

<p><b>Parameters:</b></p>

<li><code>columns: list,</code></li>

``` 
default: [
                        'shop_id',
                        'terminal_id',
                        'cashier_id',
                        'loyalty_id',
                        'order_id',
                        'date',
                        'product_id',
                        'base_price',
                        'qty',
                        'total_price']
```
Sorted list of columns in the table in the file *.csv.

<li><code>`splitter: str, default: ";"</code>
<p>Splitter of data in the file *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Number of data blocks that have to be omitted.</p></li>