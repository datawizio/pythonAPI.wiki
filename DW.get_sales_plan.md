<h3>DW.get_sales_plan - повертає інформацію по планах продаж.</h3>

<p><b>Parameters</b></p>
<ul>
<li><code>date: datetime, str {"%Y-%m"}</code></li>
<li><code>category: int,</code><p>id категорії, для якої хочемо отримати результат</p></li>
<li><code>shops: int, list</code><p>id магазину, або список з id по яких буде робитися вибірка</p></li>
</ul>

`by: str`   

```

               {'qty': кількість продажів,
                'turnover': оборот,
                'receipts_qty': кількість чеків
                }
```
тип таблиці   
`show: str, {'id', 'name', 'both'}`   
тип виводу результатів для іменованих колонок   
`on: str {'category', 'shops'}`   
параметр визначає, як саме групувати результати (по категоріях чи магазинах)



<p><b>Returns</b></p>
Повертає об’єкт DataFrame в форматі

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
Повернути дані планів продаж  для категорії `68805` по періоду  `серпень 2015` для магазинів  `[601, 641]`,