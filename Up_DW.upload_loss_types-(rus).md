#### Up_DW.upload_loss_types - загружает на сервер словарь типов списаний.

_Загружает на сервер словарь типов списаний._

Принимает список объектов в формате:

```
        [
            {
                "loss_type_id": <loss_type_id>,
                "name": <name>,
            }
        ]
```
Или путь к файлу *.csv.

#### Parameters:

* `columns: list,
                default: ['loss_type_id', 'name']` 
Упорядоченный список колонок таблицы в файле <filename>.csv
- `splitter: str, default: ";"`   
Разделитель данных в файле <filename>.csv.

#### Examples:

```
dwup = datawiz_upload.Up_DW()
dwup.upload_loss_types('/home/user/loss_types.csv')
```
