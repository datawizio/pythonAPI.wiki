<h3>DW.get_sales_plan - возвращает информацию по планам продаж</h3>
<p><b>Parameters</b>   </p>
<li><code>date: datetime, str {"%Y-%m"}</code></li>
<li><code>category: int</code>
<p>id категории, для которой хотим получить результат</p></li>
<li><code>shops: int, list</code>   
<p>id магазина, или список с id, по которым будет делаться выборка</p></li>
<p></p>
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
параметр определяет, как группировать результаты (по категориям или магазинах)


<p><b>Returns</b></p>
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

<p><b>Examples</b></p>

```
dw = datawiz.DW()
            dw.get_lost_sales(category = 68805,
				shops = [601, 641],
				date = datetime.date(2015, 8, 1),
				)
```
Вернуть данные планов продаж для категории `68805` по периоду  `август 2015` для магазинов  `[601, 641]`,