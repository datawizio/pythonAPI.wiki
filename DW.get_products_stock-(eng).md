<h3>DW.get_products_stock - returns data about stock.</h3>

**Parameters**  
* `categories: int, list`
id of the category or a list of ids that will be used for selection.
 
* `products: int, list`
id of the product or a list of ids that will be used for selection.

* `shops: int, list`
id of the shop or a list of ids that will be used for selection.

* `date_from: datetime, str {%Y-%m-%d}`
starting date of selection.

* `date_to: datetime, str {%Y-%m-%d}`
ending date of selection.


If only `date_to` has been set, then `date_to` - 30 : `date_to` will be used for selection.
If only `date_from`, has been set, then `date_from`: `date_from` + 30 will be used for selection.
If the interval <code> [date_from, date_to]</code> has not been set, last 30 days will be used for selection.


`by: str, list`
```
        {'stock_qty': Quantity of products on the balance,
         'stock_value': self-cost  products on the balance},
          default: "stock_qty"   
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

`view_type: raw, represent`
format of table representation.


**Returns:**

if `view_type: raw`, than formed table:

<table>
    <tr>
        <td></td>
        <td>date</td>
        <td>product</td>
        <td>stock_qty</td>
        <td>...N</td>
    </tr>
    <tr>
        <td>1</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
    <tr>
        <td>2</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
    <tr>
        <td>...N</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
 </tr>
</table>

if `view_type: represent`, than formed table:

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
