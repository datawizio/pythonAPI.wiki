<h3>get_receipts &#8211; returns information about receipts.</h3>
<p><i>Shows list of products in every receipt, name and cost of a product in every receipt, cost of receipts and their issuing time.</i></p>
<p><b>Parameters:</b></p>
<ul>
<li><code>products: int,list</code><p>id of the product or a list of ids that will be used for selection.</li></p>
<li><code>shops: int,list</code><p>id of the shop or a list of ids that will be used for selection.</li></p>
<li><code>weekday:  int {понеділок - 0, неділя - 6}</code><p>day of the week that will be used for selection.</li></p>
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p>starting date of selection.</li></p>
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>ending date of selection.</li></p>
</ul>
<p>If the interval <code>[date_from, date_to]</code> has not been set, all the time of the shop existence will be used for selection.</p>
<p>If only one parameter has been set, then the first or the last day of shop existence will be used correspondingly.</p>
<p><code>type: str, {'full', 'short', 'info'}</code> Type of products output in a receipt <code>default: 'full'</code>
<p><code>loyalty: int, list</code>id of the client or a list of ids of loyalty program clients</p>
<p><code>only_loyalty: bool, default: False</code><br/>If it is <code>True</code>, receipts of loyalty program clients are returned only <code></code></p>
<p><b>Returns:</b></p>
<p>Returns a list of receipts.</p>
           [
               {
               "receipt_id": <receipt_id>,
                "date": <receipt_datetime>,
               "cartitems": <cartitems>
               "total_price": <total_price>
               },
               ....
           ],
           where 'cartitems' depends on the argument 'type'.
           For type = "full" :
     
           [
               {
                   "product_id": <product_id>,
                   "product_name": <product_name>,
                   "category_id": <category_id>,
                   "category_name": <category_name>,
                   "qty": <qty>,
                   "price": <price>
               },
               {
                   "product_id": <product_id>,
                   "product_name": <product_name>,
                   "category_id": <category_id>,
                   "category_name": <category_name>,
                   "qty": <qty>,
                   "price": <price>
               }
               .....
           ]
       
           for type = "short"
               [<product1_id>, <product2_id>, ... , <productN_id>]</code>   

<p>для <code>type = "info"</code> the function returns object 'DataFrame' organized as</p>
<table>
<tr><td>date</td><td>loyalty_id</td><td>receipt_id</td><td>turnover</td></tr>
<tr><td>&lt;date&gt;</td><td>&lt;loyalty_id&gt;</td><td>&lt;receipt_id&gt;</td><td>&lt;turnover&gt;</td></tr>
</table>

<p><b>Examples:</b></p>
       dw = datawiz.DW()
       dw.get_receipts(categories = [50599, 50600],
               shops = [305, 306, 318, 321],
               date_from = datetime.date(2015, 8, 9),
               date_to = datetime.date(2015, 9, 9),
               type = "short")
<p>Consequently, we have received all receipts including products that belong to the categories [50599, 50600], for shops [305, 306, 318, 321], for the period from 2015.8.9 till 2015.9.9 in concise form.
   