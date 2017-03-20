<h3>DW.get_sales_dynamics - returns data about dynamics of product sales</h3>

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

<li><code>show: str, {"id", "name", "both", default="name"}</code>
<p>Type of column names</p></li>

`by: str`   

```        
          {'turnover': turnover,
           'receipts_qty': quantity of receipts, 
            default="turnover"}
```   
Characteristics that will be used for receiving selection results   


<p><b>Returns</b></p>   
Returns object 'DataFrame' in the format
<table>
<tr><td></td><td>Sale1</td><td>Sale2</td><td>Sale3</td><td>...</td><td>SaleN</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>




</table>


<p><b>Examples</b></p>   

```
dw = datawiz.DW()
            dw.get_sales_dynamics(
                                date_from='2015-5-1',
                                date_to='2015-11-1',
                                by='receipts_qty', 
                                show='both'
				)
```
Returns data about quantity of receipts for sales that were held in the period from `1-5-2015` till`1-11-2015`, identifier and name of sales are to be used as names of columns 