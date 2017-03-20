#### Up_DW.upload_cashiers - загружает на сервер данные поставщиков.

_Загружает на сервер данные поставщиков._

Принимает список объектов в формате.

```
        [
            {
               'supplier_id': <supplier_id>,
               'name': <name>,
               'supplier_code': <supplier_code>,
               'phone': <phone>,
               'commodity_credit_days': <commodity_credit_days>,
               'address': <address>
            }
            ...
        ]
```
Или путь к файлу *.csv.

#### Parameters:
- `columns: list,  
                default: ['supplier_id',
                          'name', 'supplier_code',
                          'phone', 'commodity_credit_days',
                          'address']`   
Упорядоченный список колонок таблицы в файле <filename>.csv.

- `splitter: str, default: ";"`   
Разделитель данных в файле <filename>.csv.
     
      
#### Examples:

```
dwup = datawiz_upload.Up_DW()
dwup.upload_suppliers('/home/user/suppliers.csv')
```
