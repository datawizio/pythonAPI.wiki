####Up_DW.upload_categories - uploads data about categories to the server.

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

####Parameters:
- `columns: list, default: ['category_id', 'name', 'parent_id']`   
Sorted list of columns in the table in the file *.csv.

- `splitter: str, default: ";"`   
Splitter of data in the file *.csv.

- `skip_chunks: int, default: 0`   
Number of data blocks that have to be omitted.

####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_categories('/home/user/categories.csv', skip_chunks=2)
```
