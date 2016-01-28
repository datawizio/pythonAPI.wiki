##DW.get_sale_info - повертає інформацію для окремої акції

####<b>Parameters</b>   
`sale_id: int`   
 id акції   
`shops: int, list`   
id магазину, або список з id, по яких буде робитися вибірка   




####<b>Returns</b>   
Повертає об’єкт DataFrame в форматі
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
Повернути дані для акції з `id=40`