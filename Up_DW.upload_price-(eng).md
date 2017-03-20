<h3>Up_DW.upload_price - uploads data about prices for products to the server.</h3>

_Uploads information about prices for products to the server._

Gets a list of objects of the price 

```
        [
            {
               'shop_id': <shop_id>,
               'product_id': <product_id>,
               'date': <date>,
               'original_price': <original_price>,
               'price': <price>
            }
        ]
```
or a path to the file *.csv.

<p><b>Parameters:</b></p>
<ul>
<li><code>columns: list, default: ['product_id', 'date', 'shop_id', 'original_price', 'price']</code>   
<p>Sorted list of columns in the file *.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
Splitter of data in the file *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
Number of data blocks that have to be omitted.</p></li>
</ul>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_price('/home/user/price.csv', skip_chunks=2)
```