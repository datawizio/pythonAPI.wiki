<h3>DW.get_sales_plan - returns information about sales plans </h3>

<p><b>Parameters</b></p>
<li><code>date: datetime, str {"%Y-%m"}</code></li>
<li><code>category: int</code> 
<p>id of the category used for receiving results</p></li>
<li><code>shops: int, list</code>
<p>id of the shop or a list of ids that will be used for selection</p></li>
`by: str`    

```
               {'qty': quantity of sales,
                'turnover': turnover,
                'receipts_qty': quantity of receipts 
                }
```
type of table   
`show: str, {'id', 'name', 'both'}`   
type of results output for named columns   
`on: str {'category', 'shops'}`   
the parameter determines the character of results grouping (by categories or by shops)



<p><b>Returns</b></p>   
Returns object 'DataFrame' in the format

for `on="shops"`   

<table>
<tr><td>diff</td><td>diff_percent</td><td>estimate</td><td>predicted</td><td>real</td><td>shop</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>...</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>



</table>

 
for `on="category"`   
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
Returns data about sales plans for the category `68805` in the period of  `August 2015` for shops  `[601, 641]`,