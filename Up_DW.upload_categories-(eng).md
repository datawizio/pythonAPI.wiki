<h3>Up_DW.upload_categories - uploads data about categories to the server.</h3>

_Uploads information about categories of products to the server._

Gets a list of objects of the category in the format 

```
        [
            {
                   'category_id': <category_id>,
                   'name': <name>,
                   'parent_id': <parent_id>,
            }
            ...
        ]
```
or a path to the file *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list, default: ['category_id', 'name', 'parent_id']</code>
<p>Sorted list of columns in the table in the file *.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
<p>Splitter of data in the file *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Number of data blocks that have to be omitted.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_categories('/home/user/categories.csv', skip_chunks=2)
```
