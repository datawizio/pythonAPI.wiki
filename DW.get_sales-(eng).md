##DW.get_sales - returns the information for trade action

####<b>Parameters</b>   
`sale_id: int, list`   
 id action or list id   
`shops: int, list`   
id shop or list with id that the sample will be done   
`date_from: datetime, str {%Y-%m-%d}`   
the start date of sample   
`date_to: datetime, str {%Y-%m-%d}`   
the end date of sample  




####<b>Returns</b>   
Returns object DataFrame in the format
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
Повернути дані акцій, що проходили в період з `9-8-2015` до `9-9-2015`