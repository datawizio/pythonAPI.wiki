<h3>Up_DW.upload_people_traffic - uploads to server clients traffic at shop.</h3>

_Uploads to server clients traffic at shop._

Gets a list of objects in the format
```
        [
            {
                "traffic_id": <traffic_id>,
                "date": <date>,
                "shop_id": <shop_id>
            }
            ...
        ]
```
or a path to the file *.csv.

<p><b>Parameters:</b></p>

* `columns: list,
                default: ['traffic_id', 'shop_id', 'date']` 
Sorted list of columns in the table in the file <filename>.csv.

- `splitter: str, default: ";"`   
Splitter of data in the file <filename>.csv.

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_people_traffic('/home/user/people_traffic.csv')
```
