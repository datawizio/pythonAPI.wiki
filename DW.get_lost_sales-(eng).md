##DW.get_lost_sales - returns information about lost sales 

####<b>Parameters</b>   
`category: int`   
 id of the category that will be used for getting results, 
`shops: int, list`   
id of the shop or a list of ids that will be used for the selection 
`date_from: datetime, str {%Y-%m-%d}`   
starting date of the selection   
`date_to: datetime, str {%Y-%m-%d}`   
ending date of the selection.




####<b>Returns</b>   
Returns object 'DataFrame' in the format
<table>
<tr><td></td><td>Avg sales</td><td>Losing days</td><td>Losing turnover</td><td>Lost sales quantity</td><td>Product name</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>
<tr><td>...</td></tr>
<tr><td>&lt;product_id&gt;</td><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr>



</table>


####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_lost_sales(category = 68805,
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Returns data about lost sales for category `68805` from`9-8-2015` till `9-9-2015` for shops `[601, 641]`.