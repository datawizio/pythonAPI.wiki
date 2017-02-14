##DW.get_loyalty_sales - возвращает информацию продаж по клиентам программы лояльности

####<b>Parameters</b>   
`shops: int, list`   
id магазина или список с id, по которым будет производиться выборка

`date_from: datetime, str {%Y-%m-%d}` 

начальная дата выборки 

`date_to: datetime, str {%Y-%m-%d}` 

конечная дата выборки.

<p>Если промежуток<code> [date_from, date_to]</code> не задан, тогда выборка будет за последние 30 дней клиента.</p>
<p>Если же задан только один с параметров, тогда выборка будет за 30 дней клиента от выбранного параметра.</p>


####<b>Returns</b>   
Возвращает объект DataFrame в формате
<table>
<tr><td>conversion</td><td>dt</td><td>male_percent</td><td>new_clients</td><td>profit</td><td>receipts_qty</td><td>turnover</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
</table>


####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_loyalty_sales(
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Вернуть данные продаж для клиентов программы лояльности за период с `9-8-2015` по `9-9-2015`

