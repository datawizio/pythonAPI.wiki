<h3>Up_DW.upload_units - uploads data about units of measurement to the server.</h3.

_Uploads information about units of measurement to the server._

Gets a list of objects of the units of measurement

```
        [
            {
                   'unit_id': <unit_id>,
                   'name': <name>,
            }
            ...
        ]
```
or a path to the file *.csv.

<p><b>Parameters:</b></p>
<li><code>columns: list, default: ['unit_id', 'name']</code>
<p>Sorted list of columns in the table in the file *.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
<p>Splitter of data in the file *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Number of data blocks that have to be omitted.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_units('/home/user/units.csv', skip_chunks=2)
```