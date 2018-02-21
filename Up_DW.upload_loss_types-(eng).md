<h3>Up_DW.upload_loss_types - uploads types of write-offs.</h3>

_Uploads information about types of write-offs._

Gets a list of objects in the format 

```
        [
            {
                "loss_type_id": <loss_type_id>,
                "name": <name>,
            }
        ]
```
or a path to the file *.csv

<p><b>Parameters:</b></p>

* `columns: list,
                default: ['loss_type_id', 'name']` 
Sorted list of columns in the table in the file *.csv.
- `splitter: str, default: ";"`   
Splitter of data in the file *.csv.

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_loss_types('/home/user/loss_types.csv')
```