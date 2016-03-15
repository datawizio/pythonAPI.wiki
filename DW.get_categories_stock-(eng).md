##DW.get_categories_stock - returns the information by the quantity of categories products left

####<b>Parameters</b>   
`categories: int, list`   
 id categories or a list with id, by which we do request get data.  
`shops: int, list`   
id shop or list with id, by which we do request get data   
`date_from: datetime, str {%Y-%m-%d}`   
from which day we select the data. 
`date_to: datetime, str {%Y-%m-%d}`   
to which day we select the data.   

If set only `date_to`, on returned dataframe we will do only for `date_to`   
If set only `date_from`, on returned dataframe we will do from `date_from`   
`by: str,`
```
        {'qty': quantity of goods left ,
         'stock_value': self price goods left},
          default: "qty"   
```
which metric will be returned..   
`show: str,`
```
                    {"name": <category_name> for columns name,
                     "id": <category_id> for columns name,
                     "both": <category_id>_
                     <category_name> for columns name,
                     default: "id" }
```
Type of the columns name




####<b>Returns</b>   
Returns object DataFrame in the format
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
Returns the data price of goods left by categories
з id `[68805, 69607]`, from `9-8-2015` to `9-9-2015` to the shops  `[601, 641]`.