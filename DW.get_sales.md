<h3>DW.get_sales - повертає інформацію по товарних акціях.</h3>

<p><b>Parameters</b></p>   
<ul>
<li><code>sale_id: int, list</code><p>id акції, або список id</p></li>   
<li><code>shops: int, list</code><p>id магазину, або список з id по яких буде робитися вибірка</p></li>   
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p>початкова дата вибірки</p></li>   
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>кінцева дата вибірки</p></li>
</ul>

<p>Якщо проміжок<code> [date_from, date_to]</code> не заданий, то вибірка буде за останні 30 днів клієнта.</p>
<p>Якщо ж заданий тільки один з параметрів, то вибірка буде за 30 днів клієнта від вибраного параметра.</p>

<p><b>Returns</b></p> 
Повертає об’єкт DataFrame в форматі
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
Повернути дані акцій, що проходили в період з `9-8-2015` до `9-9-2015`