##DW.get_loyalty_sales - returns information about sales to loyalty program clients 

####<b>Parameters</b>   
`shops: int, list`   
id of the shop or a list of ids that will be used for the selection 
`date_from: datetime, str {%Y-%m-%d}`   
starting date of the selection    
`date_to: datetime, str {%Y-%m-%d}`   
ending date of the selection.




####<b>Returns</b>   
Returns object 'DataFrame' in the format 
<table>
<tr><td>conversion</td><td>dt</td><td>male_percent</td><td>new_clients</td><td>profit</td><td>receipts_qty</td><td>turnover</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
</table>


####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_loyalty_sales(
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
To return data about sales for loyalty program clients for the period from  `9-8-2015` till `9-9-2015`