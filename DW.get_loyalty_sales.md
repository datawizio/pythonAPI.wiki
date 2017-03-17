<h3>DW.get_loyalty_sales - повертає інформацію продажів по клієнтах програми лояльності.</h3>

<p><b>Parameters</b></p>   
<ul>
<li><code>shops: int, list</code><p>id магазину або список з id, по яких буде робитися вибірка</p></li>   
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p>початкова дата вибірки</p></li>    
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>кінцева дата вибірки.</p></li> 
</ul>

<p>Якщо проміжок<code> [date_from, date_to]</code> не заданий, то вибірка буде за останні 30 днів клієнта.</p>
<p>Якщо ж заданий тільки один з параметрів, то вибірка буде за 30 днів клієнта від вибраного параметра.</p>


<p><b>Returns</b></p>
Повертає об’єкт DataFrame в форматі
<table>
<tr><td>conversion</td><td>dt</td><td>male_percent</td><td>new_clients</td><td>profit</td><td>receipts_qty</td><td>turnover</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
</table>


<p><b>Examples</b></p>  

```
dw = datawiz.DW()
            dw.get_loyalty_sales(
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Повернути дані продажів для клієнтів програми лояльності за період з `9-8-2015` по `9-9-2015`