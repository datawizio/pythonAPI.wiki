<h3>W.get_products_stock - возвращает информацию по остаткам товаров</h3>

**Parameters** 

* `categories: int, list`
id категории или список с id, по которым будет делаться выборка

* `products: int, list`
id товара или список с id, по которым будет делаться выборка

* `shops: int, list`
id магазина или список с id, по которым будет делаться выборка
   
* `date_from: datetime, str {%Y-%m-%d}`
начальная дата выборки
 
* `date_to: datetime, str {%Y-%m-%d}` 
конечная дата выборки.

Если задан только `date_to`, тогда выборка будет проводится за период `date_to` - 30 : `date_to`.
Если задан только `date_from`, тогда выборка будет проводится за период `date_from`: `date_from` + 30.
Если не задан - данные за последние 30 дней клиента.



`by: str,`
```
        {'stock_qty': Количество товаров на остатке,
         'stock_value': себестоимость товаров на остатке},
          default: "stock_qty"   
```
поле или поля, по которым хотим получить результат выборки.   
`show: str,`
```
                    {"name": <product_name> для названий колонок,
                     "id": <product_id> для названий колонок,
                     "both": <product_id>_
                     <product_name> для названий колонок,
                     default: "id" }
````
<p>тип имени колонок.</p></li>

<p><li><code>view_type: raw, represent</code></li></p>
формат представления таблицы.

**Returns:**

если `view_type: raw`, тогда формируется следующая таблица:
<table>
    <tr>
        <td></td>
        <td>date</td>
        <td>product</td>
        <td>stock_qty</td>
        <td>...N</td>
    </tr>
    <tr>
        <td>1</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
    <tr>
        <td>2</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
    <tr>
        <td>...N</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
 </tr>
</table>

если `view_type: represent`, тогда формируется такая таблица:

<table>
<tr><td></td><td>product1</td><td>product2</td><td>...productN</td></tr>
<tr><td>date1</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>date2</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>...</td></tr>
<tr><td>dateN</td><td>by</td><td>by</td><td>by</td></tr>



</table>


<p><b>Examples</b></p>   

```
dw = datawiz.DW()
            dw.get_products_stock(categories = [68805, 69607], by='stock_value',
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Вернуть данные стоимости товаров на остатке для товаров категорий  
с id `[68805, 69607]`, от `9-8-2015` до `9-9-2015` по магазинам  `[601, 641]`.
