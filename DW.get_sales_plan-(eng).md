##DW.get_sales_plan - returns the information about sales plan

####<b>Parameters</b>   
`date: datetime, str {"%Y-%m"}`
`category: int`   
 id category which we want to get the result
`shops: int, list`   
id shop or list with id that the sample will be done
`by: str`   
```
               {'qty': sales quantity,
                'turnover': turnover,
                'receipts_qty': quantity of checks
                }
```
table type   
`show: str, {'id', 'name', 'both'}`   
type output results for named columns
`on: str {'category', 'shops'}`   
Parameter determine how to group the results (by categories or shops)



####<b>Returns</b>   
Returns object DataFrame in the format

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

####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_lost_sales(category = 68805,
				shops = [601, 641],
				date = datetime.date(2015, 8, 1),
				)
```
Returns data about sales plan for category `68805` by period  `August 2015` for shops  `[601, 641]`,