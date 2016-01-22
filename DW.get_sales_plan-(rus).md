##DW.get_sales_plan - возвращает информацию по планам продаж

####<b>Parameters</b>   
`date: datetime, str {"%Y-%m"}`
`category: int`   
 id категории, для которой хотим получить результат
`shops: int, list`   
id магазина, или список с id по которым будет делаться выборка
`by: str`   
```
               {'qty': количество продаж,
                'turnover': оборот,
                'receipts_qty':количество чеков,
                }
```
тип таблицы   
`show: str, {'id', 'name', 'both'}`   
тип вывода результатов для именуемых колонок  
`on: str {'category', 'shops'}`   

параметр определяет, как группировать результаты ( по категориям или магазинах)


####<b>Returns</b>   
Возвращает объект DataFrame в формате

для `on="shops"`   

<table>
<tr><td>diff</td><td>diff_percent</td><td>estimate</td><td>predicted</td><td>real</td><td>shop</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>...</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>



</table>

 
для `on="category"`   
<table>
<tr><td>category</td><td>diff</td><td>diff_percent</td><td>estimate</td><td>predicted</td><td>real</td><td>shop</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>...</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>



</table>

####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_lost_sales(category = 68805,
				shops = [601, 641],
				date = datetime.date(2015, 8, 1),
				)
```
Вернуть данные планов продаж для категории `68805` по периоду  `август 2015` для магазинов  `[601, 641]`,