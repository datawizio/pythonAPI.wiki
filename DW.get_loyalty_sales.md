##DW.get_loyalty_sales - повертає інформацію продажів по клієнтах програми лояльності

####<b>Parameters</b>   
`shops: int, list`   
id магазину або список з id, по яких буде робитися вибірка   
`date_from: datetime, str {%Y-%m-%d}`   
початкова дата вибірки   
`date_to: datetime, str {%Y-%m-%d}`   
кінцева дата вибірки.




####<b>Returns</b>   
Повертає об’єкт DataFrame в форматі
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
Повернути дані продажів для клієнтів програми лояльності за період з `9-8-2015` по `9-9-2015`