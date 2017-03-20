<h3>DW.get_sales - возвращает информацию по товарным акциям</h3>

<p><b>Parameters</b></p>
<li><code>sale_id: int, list</code>
<p>id акции или список id</p></li>
<li><code>shops: int, list</code>
<p>id магазина или список с id, по которым будет делаться выборка</p></li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code>
<p>начальная дата виборки</p></li>   
<li><code>date_to: datetime, str {%Y-%m-%d}</code>
<p>конечная дата виборки</p></li>

<p>Если промежуток<code> [date_from, date_to]</code> не задан, тогда выборка будет за последние 30 дней клиента.</p>
<p>Если же задан только один с параметров, тогда выборка будет за 30 дней клиента от выбранного параметра.</p>


<p><b>Returns</b></p>
Возвращает объект DataFrame в формат
<table>
<tr><td>date_from</td><td>date_to</td><td>profit</td><td>qty</td><td>receipts_qty</td><td>sale_id</td><td>turnover</td></tr>
<tr><td>&lt;date_from&gt;</td><td>&lt;date_to&gt;</td><td>&lt;profit&gt;</td><td>&lt;qty&gt;</td><td>&lt;receipts_qty&gt;</td><td>&lt;sale_id&gt;</td><td>&lt;turnover&gt;</td></tr>
<tr><td>&lt;date_from&gt;</td><td>&lt;date_to&gt;</td><td>&lt;profit&gt;</td><td>&lt;qty&gt;</td><td>&lt;receipts_qty&gt;</td><td>&lt;sale_id&gt;</td><td>&lt;turnover&gt;</td></tr>
<tr><td>&lt;date_from&gt;</td><td>&lt;date_to&gt;</td><td>&lt;profit&gt;</td><td>&lt;qty&gt;</td><td>&lt;receipts_qty&gt;</td><td>&lt;sale_id&gt;</td><td>&lt;turnover&gt;</td></tr>



</table>


<p><b>Examples</b></p>

```
dw = datawiz.DW()
            dw.get_sales(
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Вернуть данные акций, проходивших в период с `9-8-2015` до `9-9-2015`