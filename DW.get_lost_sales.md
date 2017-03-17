<h3>DW.get_lost_sales - повертає інформацію по товарних дірах.</h3>

<p><b>Parameters</b></p>
<ul>
<li><code>category: int</code><p> id категорії, для якої хочемо отримати результат</p></li>
<li><code>shops: int, list</code><p>id магазина або список id, по яким буде робитися вибірка</p></li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p>початкова дата вибірки</p></li>  
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>кінцева дата вибірки</p></li>
</ul>

<p>Якщо проміжок<code> [date_from, date_to]</code> не заданий, то вибірка буде за останні 30 днів клієнта.</p>
<p>Якщо ж заданий тільки один з параметрів, то вибірка буде за 30 днів клієнта від вибраного параметра.</p>

<p><b>Returns</b></p>
Повертає об`єкт DataFrame в форматі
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
Повернути дані товарних дір для категорій `68805` від `9-8-2015` до `9-9-2015` по магазинам  `[601, 641]`.