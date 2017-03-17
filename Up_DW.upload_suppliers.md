<h3>Up_DW.upload_cashiers - завантажує на сервер дані постачальників.</h3>

_Завантажує на сервер дані постачальників._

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

<p><b>Parameters:</b></p>
<li><code>columns: list,  </code>
                default: ['supplier_id',
                          'name', 'supplier_code',
                          'phone', 'commodity_credit_days',
                          'address']`   
<p>Упорядкований список колонок таблиці в файлі <filename>.csv.</p></li>

<li><code>splitter: str, default: ";"</code>
<p>Розділювач даних в файлі <filename>.csv.</p></li>
     
      
<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_suppliers('/home/user/suppliers.csv')
```
