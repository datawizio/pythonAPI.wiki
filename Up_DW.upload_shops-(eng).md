<h3>Up_DW.upload_shops - uploads data about shops to the server.</h3>

_Uploads information about shops to the server._

Gets a list of objects of the shop 

```
        [
            {
                'shop_id': <shop_id>,
                'name': <name>,
                'address': <address>,
                'open_date': <open_date>
            }
            ...
        ]
```
or a path to the file *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list, default: ['shop_id', 'name', 'address', 'open_date']</code>
<p>Sorted list of columns in the table in the file *.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
<p>Splitter of data in the file *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Number of data blocks that have to be omitted.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_shops('/home/user/shops.csv', skip_chunks=2)
```