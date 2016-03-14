<h3>get_receipts &#8211; returns the information about checks.</h3>
<p><i>Show the list of goods in every check, the name and value of good in every check, the total value of checks and the time of issue.
</i></p>
<p><b>Parameters:</b></p>
<ul>
<li><code>products: int,list</code><p>id good or list with id that will be doing the sample.</li></p>
<li><code>shops: int,list</code><p>id shops or list with id that will be doing the sample.</li></p>
<li><code>weekday:  int {Monday - 0, Sunday - 6}</code><p> week day that will be doing the sample.</li></p>
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p>the start date of the sample.</li></p>
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>the end date of the sample.</li></p>
</ul>
<p>If the period <code>[date_from, date_to]</code> is unknown the sample will be for all time exist store.</p>
<p>If set only one parameter that instead it will be used the first or tha last day of existence the shop.</p>
<p><code>type: str, {'full', 'short', 'info'}</code> The type of output goods in check <code>default: 'full'</code>
<p><code>loyalty: int, list</code>id client or list іd client loyalty programs</p>
<p><code>only_loyalty: bool, default: False</code><br/>If <code>True</code>, returns only checks clients loyalty programs <code></code></p>
<p><b>Returns:</b></p>
<p>Returns list with checks.</p>
           [
               {
               "receipt_id": <receipt_id>,
                "date": <receipt_datetime>,
               "cartitems": <cartitems>
               "total_price": <total_price>
               },
               ....
           ],
           where cartitems depend on argument type.
           Для type = "full" :
     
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

<p>for <code>type = "info"</code> the function returns object  DataFrame as </p>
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
<p>At the result we get all the checks that include goods for categories [50599, 50600], by shops [305, 306, 318, 321],for period from 2015.8.9 to 2015.9.9 be shortened form.
   