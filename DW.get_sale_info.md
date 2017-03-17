<h3>DW.get_sale_info - повертає інформацію для окремої акції</h3>

<p><b>Parameters</b></p>   
<ul>
<li><code>sale_id: int</code><p>id акції</p></li>
<li><code>shops: int, list</code><p>id магазину, або список з id, по яких буде робитися вибірка</p></li> 
</ul>




<p><b>Returns</b></p>   
Повертає об’єкт DataFrame в форматі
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
Повернути дані для акції з `id=40`