<h3>DW.get_lost_sales - returns information about lost sales </h3>

<p><b>Parameters</b></p>
<li><code>category: int</code>
<p>id of the category that will be used for getting results,   </p></li>
<li><code>shops: int, list</code>
<p>id of the shop or a list of ids that will be used for selection   </p></li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code>
<p>starting date of selection</p></li>
<li><code>date_to: datetime, str {%Y-%m-%d}</code>
<p>ending date of selection.</p></li>

<p> If the interval <code> [date_from, date_to]</code> has not been set, last 30 client's days will be used for selection.</p>
<p> If only one parameter has been set, then 30 client's days from selected parameter will be used for selection.</p>


<p><b>Returns</b></p>
Returns object 'DataFrame' in the format
<table>
<tr><td></td><td>Avg sales</td><td>Losing days</td><td>Losing turnover</td><td>Lost sales quantity</td><td>Product name</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>
<tr><td>...</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>



</table>


<p><b>Examples</b></p>   

```
dw = datawiz.DW()
            dw.get_lost_sales(category = 68805,
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Returns data about lost sales for category `68805` from`9-8-2015` till `9-9-2015` for shops `[601, 641]`.