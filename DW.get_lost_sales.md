##DW.get_lost_sales - повертає інформацію по товарних дірках

####<b>Parameters</b>   
`category: int`   
 id категорії, для якої хочемо отримати результат
`shops: int, list`   
id магазину або список з id, по яких буде робитися вибірка   
`date_from: datetime, str {%Y-%m-%d}`   
початкова дата вибірки   
`date_to: datetime, str {%Y-%m-%d}`   
кінцева дата вибірки.




####<b>Returns</b>   
Повертає об’єкт DataFrame в форматі
<table>
<tr><td></td><td>Avg sales</td><td>Losing days</td><td>Losing turnover</td><td>Lost sales quantity</td><td>Product name</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>
<tr><td>...</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>



</table>


####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_lost_sales(category = 68805,
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Повернути дані товарних дірок для категорії `68805` від `9-8-2015` до `9-9-2015` по магазинах  `[601, 641]`.