##DW.get_sales_dynamics - returns the information about the dynamics of trade actions

####<b>Parameters</b>   
`sale_id: int, list`   
 id action or list  id   
`shops: int, list`   
id shop or list with id that the sample will be done  
`date_from: datetime, str {%Y-%m-%d}`   
the start date of the sample   
`date_to: datetime, str {%Y-%m-%d}`   
the end date of the sample    
`show: str, {"id", "name", "both", default="name"}`   
The type of columns names  
`by: str`   
```        
          {'turnover': turnover,
           'receipts_qty': quantity of checks, 
            default="turnover"}
```   
field that we want to get the result of the sample


####<b>Returns</b>   
Returns object DataFrame in the format
<table>
<tr><td></td><td>Sale1</td><td>Sale2</td><td>Sale3</td><td>...</td><td>SaleN</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>




</table>


####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_sales_dynamics(
                                date_from='2015-5-1',
                                date_to='2015-11-1',
                                by='receipts_qty', 
                                show='both'
				)
```
Returns data for quantity of checks that were in the period from `1-5-2015` to `1-11-2015`, for columns names to use the identifier and action name 