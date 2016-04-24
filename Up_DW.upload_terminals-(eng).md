####Up_DW.upload_terminals - uploads data about terminals to the server.

_Uploads information about terminals to the server._

Gets a list of objects of the terminal 

```
        [
            {
                'terminal_id': <terminal_id>,
                'shop_id': <shop_id>,
                'name': <name>
            }
            ...
        ]
```
or a path to the file *.csv.

####Parameters:
- `columns: list, default: ['terminal_id', 'shop_id', 'name']`   
Sorted list of columns in the table in the file *.csv.

- `splitter: str, default: ";"`   
Splitter of data in the file *.csv.

- `skip_chunks: int, default: 0`   
Number of data blocks that have to be omitted.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_terminals('/home/user/terminals.csv', skip_chunks=2)
```