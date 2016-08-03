####Up_DW.upload_cashiers - функція завантажує на сервер дані постачальників.

_Функція завантажує на сервер дані постачальників._

Приймає список об’єктів у форматі.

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
Aбо шлях до файлу *.csv.

####Parameters:
- `columns: list,  
                default: ['supplier_id',
                          'name', 'supplier_code',
                          'phone', 'commodity_credit_days',
                          'address']`   
Упорядкований список колонок таблиці в файлі <filename>.csv.

- `splitter: str, default: ";"`   
Розділювач даних в файлі <filename>.csv.
     
      
####Examples:
```
dwup = datawiz_upload.Up_DW()
dwup.upload_suppliers('/home/user/suppliers.csv')
```
