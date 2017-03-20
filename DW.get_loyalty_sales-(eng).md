<h3>DW.get_loyalty_sales - returns information about sales to loyalty program clients</h3>

<p><b>Parameters</b></p>
<li><code>shops: int, list</code></code>
<p>id of the shop or a list of ids that will be used for selection</p></li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code>
<p>starting date of selection</p>
<li><code>date_to: datetime, str {%Y-%m-%d}</code>
<p>ending date of selection.</p></li>

<p> If the interval <code> [date_from, date_to]</code> has not been set, last 30 client's days will be used for selection.</p>
<p> If only one parameter has been set, then 30 client's days from selected parameter will be used for selection.</p>

<p><b>Returns</b></p>  
Returns object 'DataFrame' in the format 
<table>
<tr><td>conversion</td><td>dt</td><td>male_percent</td><td>new_clients</td><td>profit</td><td>receipts_qty</td><td>turnover</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
</table>


<p><b>Examples</b></p>   

```
dw = datawiz.DW()
            dw.get_loyalty_sales(
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Returns data about sales to loyalty program clients for the period from  `9-8-2015` till `9-9-2015`