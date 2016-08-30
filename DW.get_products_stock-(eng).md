<h3>DW.get_products_stock - returns data about stock.</h3>

<p><b>Parameters</b></p>   
<li><code>categories: int, list</code>
<p>id of the category or a list of ids that will be used for selection.</p></li>   
<li><code>products: int, list</code>
<p>id of the product or a list of ids that will be used for selection.</p></li>  
<li><code>shops: int, list</code>
<p>id of the shop or a list of ids that will be used for selection.</p></li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code>
<p>starting date of selection.</p></li>
<li><code>date_to: datetime, str {%Y-%m-%d}</code>
<p>ending date of selection.</p></li>

If only `date_to` is set, then only  `date_to` will be used for selection.
If only `date_from` is set, then `date_from` will be used for starting of selection
`by: str,`
```
        {'qty': Quantity of products on the balance,
         'stock_value': self-cost  products on the balance},
          default: "qty"   
```
characteristics that will be used for receiving selection results.   
`show: str,`
```
                    {"name": <product_name> for names of columns,
                     "id": <product_id> for names of columns,
                     "both": <product_id>_
                     <product_name> for names of columns,
                     default: "id" }
```
type of column name.




<p><b>Returns</b></p>   
Returns object 'DataFrame' in the format:
<table>
<tr><td></td><td>product1</td><td>product2</td><td>...productN</td></tr>
<tr><td>date1</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>date2</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>...</td></tr>
<tr><td>dateN</td><td>by</td><td>by</td><td>by</td></tr>



</table>


<p><b>Examples</b></p>   
```
dw = datawiz.DW()
            dw.get_products_stock(categories = [68805, 69607], by='stock_value',
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Returns data about cost of stock for categories with id `[68805, 69607]`, from `9-8-2015` till `9-9-2015` for shops `[601, 641]`.
