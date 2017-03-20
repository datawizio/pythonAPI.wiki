<h3>DW.get_sale_info - returns information about particular sales </h3>

<p><b>Parameters</b></p>
<li><code>sale_id: int</code>
<p>id of sales</p></li>
<li><code>shops: int, list</code>
<p>id of the shop or a list of ids that will be used for selection</p></li>



<p><b>Returns</b></p>
Returns object 'DataFrame' in the format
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
To return data for sales with`id=40`