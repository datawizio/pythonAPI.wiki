##DW.get_sale_info - возвращает информацию для отдельной акции
####<b>Parameters</b>   
`sale_id: int`   
 id акции   
`shops: int, list`   
id магазина или список с id, по которым будет делаться выборка  




####<b>Returns</b>   
Возвращает объект DataFrame в формате
<table>
<tr><td></td><td>Product Name</td><td>Product price</td><td>Product price difference</td><td>...</td><td>turnover</td><td>turnover_diff</td><td>turnover_percent_diff</td></tr>
<tr><td>&lt;product_id&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td></td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;product_id&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td></td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;product_id&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td></td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>



</table>


####<b>Examples</b>   
```
dw = datawiz.DW()
dw.get_sale_info(40)
```
Вернуть данные для акции с `id=40`