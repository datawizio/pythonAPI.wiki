<h3>DW.get_sales_dynamics - возвращает информацию динамики товарных акций</h3>

<p><b>Parameters</b></p>   
<li><code>sale_id: int, list</code>
<p>id акции или список id</p></li>
<li><code>shops: int, list</code>
<p>id магазина или список с id, по которым будет делаться выборка</p></li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code>
<p>начальная дата выборки</p></li> 
<li><code>date_to: datetime, str {%Y-%m-%d}</code>
<p>конечная дата выборки</p></li>

<p>Если промежуток<code> [date_from, date_to]</code> не задан, тогда выборка будет за последние 30 дней клиента.</p>
<p>Если же задан только один с параметров, тогда выборка будет за 30 дней клиента от выбранного параметра.</p>


`show: str, {"id", "name", "both", default="name"}`   
Тип названий колонок   
`by: str`   
```        
          {'turnover': оборот,
           'receipts_qty': количество чеков,  
            default="turnover"}
```   
Поле, по которому хотим получить результат выборки


<p><b>Returns</b></p>
Возвращает объект DataFrame в формат
<table>
<tr><td></td><td>Sale1</td><td>Sale2</td><td>Sale3</td><td>...</td><td>SaleN</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>




</table>

<p><b>Examples</b></p>   

```
dw = datawiz.DW()
            dw.get_sales_dynamics(
                                date_from='2015-5-1',
                                date_to='2015-11-1',
                                by='receipts_qty', 
                                show='both'
				)
```
Вернуть данные по количеству чеков для акций, проходивших в период с `1-5-2015` по `1-11-2015`, для названий колонок использовать идентификатор и имя акции