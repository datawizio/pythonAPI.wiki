<h3>DW.get_products_stock - повертає інформацію по залишках товарів.</h3>

<p><b>Parameters</b></p>
<ul>
<p><li><code>categories: int, list</code><p>    id категорії або список з id, по яких буде робитися вибірка   </li></p>
<p><li>     `products: int, list`   id товару або список з id, по яких буде робитися вибірка   </li></p>
<p><li>     `shops: int, list`   id магазину або список з id, по яких буде робитися вибірка   </li></p>
<p><li>`date_from: datetime, str {%Y-%m-%d}`   початкова дата вибірки   </li></p>
<p><li>`date_to: datetime, str {%Y-%m-%d}`   кінцева дата вибірки.   </li></p>

<p>Якщо заданий тільки `date_to`, вибірка буде проводитись тільки для `date_to`.</p>
<p>Якщо заданий тільки `date_from`, вибірка буде проводитися починаючи з `date_from`</p>
`by: str,`
```
        {'qty': Кількість товарів на залишку,
         'stock_value': собівартість товарів на залишку},
          default: "qty"   
```
поле, по якому хочемо отримати результат вибірки.   
`show: str,`
```
                    {"name": <product_name> для назв колонок,
                     "id": <product_id> для назв колонок,
                     "both": <product_id>_
                     <product_name> для назв колонок,
                     default: "id" }
```
тип імені колонок.




<p><b>Returns</b></p>
Повертає об’єкт DataFrame в форматі:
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
Повертає дані вартості товарів на залишку для товарів категорій  
з id `[68805, 69607]`, від `9-8-2015` до `9-9-2015` по магазинах  `[601, 641]`.

