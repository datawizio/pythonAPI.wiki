<h3>DW.get_lost_sales - возвращает информацию по товарным дырам</h3>

<p><b>Parameters</b></p>   
<li><code>category: int</code>
<p>id категории, для которой хотим получить результат<p></li>
<li><code>shops: int, list</code>
<p>id магазина или список с id, по которым будет делаться выборка<p></li>   
<li><code>date_from: datetime, str {%Y-%m-%d}</code>
<p>начальная дата выборки<p></li>   
<li><code>date_to: datetime, str {%Y-%m-%d}</code>
<p>конечная дата выборки.<p></li>

<p>Если промежуток<code> [date_from, date_to]</code> не задан, тогда выборка будет за последние 30 дней клиента.</p>
<p>Если же задан только один с параметров, тогда выборка будет за 30 дней клиента от выбранного параметра.</p>


<p><b>Returns</b></p>  
Возвращает объект DataFrame в формате
<table>
<tr><td></td><td>Avg sales</td><td>Losing days</td><td>Losing turnover</td><td>Lost sales quantity</td><td>Product name</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>
<tr><td>...</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>



</table>


<p><b>Examples</b></p>   

```
dw = datawiz.DW()
            dw.get_lost_sales(category = 68805,
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Возвратить данные товарных дыр для категории `68805` от `9-8-2015` до `9-9-2015` по магазинам  `[601, 641]`.