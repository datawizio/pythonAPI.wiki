<h3>Up_DW.upload_loss_types - завантажує на сервер словник типів списань.</h3>

_Завантажує на сервер словник типів списань._

Приймає список об`єктів в форматі:
```
        [
            {
                "loss_type_id": <loss_type_id>,
                "name": <name>,
            }
        ]
```
Aбо шлях до файлу *.csv.

<p><b>Parameters:</b></p>

* `columns: list,
                default: ['loss_type_id', 'name']` 
Упорядкований список колонок таблиці в файлі <filename>.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі <filename>.csv.

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_loss_types('/home/user/loss_types.csv')
```
