##DW.get_categories_stock - returns information about products on the balance grouped by categories

####<b>Parameters</b>   
`categories: int, list`   
 id of the category or a list of ids that will be used for the selection   
`shops: int, list`   
id of the shop or a list of ids that will be used for the selection 
`date_from: datetime, str {%Y-%m-%d}`   
starting date of the selection   
`date_to: datetime, str {%Y-%m-%d}`   
ending date of the selection.   

If only `date_to` is set, then only `date_to` will be used for the selection 

If only `date_from` is set, then `date_from` will be used for starting of the selection   
`by: str,`
```
        {'qty': Quantity of products on the balance,
         'stock_value': self cost of products on the balance},
          default: "qty"   
```
characteristics that will be used for receiving results of the selection.   
`show: str,`
```
                    {"name": <category_name> for names of columns,
                     "id": <category_id> for names of columns,
                     "both": <category_id>_
                     <category_name> for names of columns,
                     default: "id" }
```
type of column name 




####<b>Returns</b>   
Returns object 'DataFrame' in the format 
<table>
<tr><td></td><td>category1</td><td>category2</td><td>...categoryN</td></tr>
<tr><td>date1</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>date2</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>...</td></tr>
<tr><td>dateN</td><td>by</td><td>by</td><td>by</td></tr>



</table>


####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_categories_stock(categories = [68805, 69607], by='stock_value',
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Returns data about cost of products on the balance for categories with id `[68805, 69607]`, from `9-8-2015` till `9-9-2015` for shops `[601, 641]`.