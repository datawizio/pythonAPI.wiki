##DW.get_sales - returns information about product sales 

####<b>Parameters</b>   
`sale_id: int, list`   
 id of sales or a list of ids   
`shops: int, list`   
id of the shop or a list of ids that will be used for selection    
`date_from: datetime, str {%Y-%m-%d}`   
starting date of selection    
`date_to: datetime, str {%Y-%m-%d}`   
ending date of selection




####<b>Returns</b>   
Returns object 'DataFrame' in the format
<table>
<tr><td>date_from</td><td>date_to</td><td>profit</td><td>qty</td><td>receipts_qty</td><td>sale_id</td><td>turnover</td></tr>
<tr><td>&lt;date_from&gt;</td><td>&lt;date_to&gt;</td><td>&lt;profit&gt;</td><td>&lt;qty&gt;</td><td>&lt;receipts_qty&gt;</td><td>&lt;sale_id&gt;</td><td>&lt;turnover&gt;</td></tr>
<tr><td>&lt;date_from&gt;</td><td>&lt;date_to&gt;</td><td>&lt;profit&gt;</td><td>&lt;qty&gt;</td><td>&lt;receipts_qty&gt;</td><td>&lt;sale_id&gt;</td><td>&lt;turnover&gt;</td></tr>
<tr><td>&lt;date_from&gt;</td><td>&lt;date_to&gt;</td><td>&lt;profit&gt;</td><td>&lt;qty&gt;</td><td>&lt;receipts_qty&gt;</td><td>&lt;sale_id&gt;</td><td>&lt;turnover&gt;</td></tr>



</table>


####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_sales(
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
To return data about sales that were held in the period from `9-8-2015` till `9-9-2015`