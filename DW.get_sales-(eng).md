<h3>DW.get_sales - returns information about product sales</h3>

<p><b>Parameters</b></p>   
<li><code>sale_id: int, list</code>
<p>id of sales or a list of ids</p></li>
<li><code>shops: int, list</code>
<p>id of the shop or a list of ids that will be used for selection</p></li>   
<li><code>date_from: datetime, str {%Y-%m-%d}</code>
<p>starting date of selection</p></li>
<li><code>date_to: datetime, str {%Y-%m-%d}</code>
<p>ending date of selection</p></li>

<p> If the interval <code> [date_from, date_to]</code> has not been set, last 30 client's days will be used for selection.</p>
<p> If only one parameter has been set, then 30 client's days from selected parameter will be used for selection.</p>


<p><b>Returns</b></p>
Returns object 'DataFrame' in the format
<table>
<tr><td>date_from</td><td>date_to</td><td>profit</td><td>qty</td><td>receipts_qty</td><td>sale_id</td><td>turnover</td></tr>
<tr><td>&lt;date_from&gt;</td><td>&lt;date_to&gt;</td><td>&lt;profit&gt;</td><td>&lt;qty&gt;</td><td>&lt;receipts_qty&gt;</td><td>&lt;sale_id&gt;</td><td>&lt;turnover&gt;</td></tr>
<tr><td>&lt;date_from&gt;</td><td>&lt;date_to&gt;</td><td>&lt;profit&gt;</td><td>&lt;qty&gt;</td><td>&lt;receipts_qty&gt;</td><td>&lt;sale_id&gt;</td><td>&lt;turnover&gt;</td></tr>
<tr><td>&lt;date_from&gt;</td><td>&lt;date_to&gt;</td><td>&lt;profit&gt;</td><td>&lt;qty&gt;</td><td>&lt;receipts_qty&gt;</td><td>&lt;sale_id&gt;</td><td>&lt;turnover&gt;</td></tr>



</table>


<p><b>Examples</b></p>   

```
dw = datawiz.DW()
            dw.get_sales(
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Returns data about sales that were held in the period from `9-8-2015` till `9-9-2015`