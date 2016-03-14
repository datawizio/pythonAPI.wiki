##DW.get_categories_stock - returns the information by the balance of product categories

####<b>Parameters</b>   
`categories: int, list`   
 id categories or a list with id, which will be doing the sample.  
`shops: int, list`   
id shop or list with id, which will be doing the sample   
`date_from: datetime, str {%Y-%m-%d}`   
the start date of the sample  
`date_to: datetime, str {%Y-%m-%d}`   
the final date of the sample.   

If set only `date_to`, the sample will be doing only for `date_to`   
If set only `date_from`, the sample will be doing from `date_from`   
`by: str,`
```
        {'qty': quantity goods in stock,
         'stock_value': goods value in the stock},
          default: "qty"   
```
field on which we want to get the result of the sample.   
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
Returns the data value of goods by category ends  
з id `[68805, 69607]`, from `9-8-2015` to `9-9-2015` to the shops  `[601, 641]`.