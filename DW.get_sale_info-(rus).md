<h3>DW.get_sale_info - возвращает информацию для отдельной акции</h3>
<p><b>Parameters</b></p>
<li><code>sale_id: int</code>
<p>id акции</p></li>
<li><code>shops: int, list</code>
<p>id магазина или список с id, по которым будет делаться выборка </p></li> 




<p><b>Returns</b></p>   
Возвращает объект DataFrame в формате
<table>
<tr><td></td><td>Product Name</td><td>Product price</td><td>Product price difference</td><td>...</td><td>turnover</td><td>turnover_diff</td><td>turnover_percent_diff</td></tr>
<tr><td>&lt;product_id&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td></td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;product_id&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td></td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;product_id&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td></td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>



</table>


<p><b>Examples</b></p>

```
dw = datawiz.DW()
dw.get_sale_info(40)
```
Вернуть данные для акции с `id=40`