##DW.get_lost_sales - возвращает информацию по товарным дыркам

####<b>Parameters</b>   
`category: int`   
 id категории, для которой хотим получить результат
`shops: int, list`   
id магазина или список с id по которым будет делаться выборка   
`date_from: datetime, str {%Y-%m-%d}`   
начальная дата выборки   
`date_to: datetime, str {%Y-%m-%d}`   
конечная дата виборки




####<b>Returns</b>   
Возвращает объект DataFrame в формате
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
Возвратить данные товарных дырок для категории `68805` от `9-8-2015` до `9-9-2015` по магазинам  `[601, 641]`,