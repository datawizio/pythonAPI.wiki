##DW.get_products_stock - returns the information about stock of goods.

####<b>Parameters</b>   
`categories: int, list`   
 id categoriy or list with id that will be doing the sample
    `products: int, list`   
id good or list with id that will be doing the sample 
    `shops: int, list`   
id shop or list with id that will be doing the sample   
`date_from: datetime, str {%Y-%m-%d}`   
the start date of the sample  
`date_to: datetime, str {%Y-%m-%d}`   
the end date of the sample.   

If set only `date_to`, the sample will be doing only for `date_to`.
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
                    {"name": <product_name> for columns name,
                     "id": <product_id> for columns name,
                     "both": <product_id>_
                     <product_name> for columns name,
                     default: "id" }
```
Type of the columns name.




####<b>Returns</b>   
Returns object DataFrame in the format:
<table>
<tr><td></td><td>product1</td><td>product2</td><td>...productN</td></tr>
<tr><td>date1</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>date2</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>...</td></tr>
<tr><td>dateN</td><td>by</td><td>by</td><td>by</td></tr>



</table>


####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_products_stock(categories = [68805, 69607], by='stock_value',
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Returns the data value of goods by category in stock  
with id `[68805, 69607]`, from `9-8-2015` to `9-9-2015` by shops `[601, 641]`.
