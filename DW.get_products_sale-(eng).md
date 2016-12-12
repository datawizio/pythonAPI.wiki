<h3>get_products_sale &#8211; returns sales by products.</h3> 
<p><i>Returns data about sales of chosen products during a given period. Shows the turnover of products during the given period, quantity of sold products, stock, self-cost. The results are grouped by days, weeks, months, and years.</i></p>
<p><b>Parameters:</b></p>
<ul>
<li><code>products: int,list</code><p>id of the product or a list of ids that will be used for selection.</li></p>
<p>Passing the parameter "sum" as the last element of the list, you'll get an additional column with a sum of the corresponding indicator.</p>
<li><code>categories: int,list</code> <p>id of the category or a list of ids that will be used for selection.</li></p>
<li><code>shops: int,list</code><p>id of the shop or a list of ids that will be used for selection.</li></p>
<li><code>weekday:  int {monday - 0, sunday - 6}</code><p>day of week that will be used for selection.</li></p>
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p>starting date of selection.</li></p>
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>ending date of selection.</li></p>
</ul>
<p>If the interval <code> [date_from, date_to]</code> has not been set, all the time of the shop existence will be used for selection.</p>
<p>If only one parameter has been set, then the first or the last day of shop existence will be used correspondingly.</p>
<p><code>interval: str,{"days","months","weeks","years", default: "days" }</code> depending on the parameter, the results will be grouped by days, weeks, months or years.</p>
<p><li><code>by: str, list</li></code></p>
<pre>                     <code>{"turnover":</code> turnover,
                     <code>"qty":</code> quantity of sold products,
                     <code>"receipts_qty":</code> quantity of receipts,
                     <code>"profit":</code> profit,
                     <code>"sold_product_value":</code> self cost of sold products,
                     <code>"self_price_per_product":</code>price without extra charge per one unit of product,
                     <code>"price":</code> average price per one unit of product,
                     <code>default:"turnover"}</code>

</pre>
characteristics that will be used for receiving selection results.

<p><li><code>show: str,</code></li></p>

<pre>
            <code>{"name": &#60;category_name&#62; for names of columns,
            "id": &#60;category_id&#62; for names of columns,
            "both": &#60;category_id&#62;_&#60;category_name&#62; for names of columns,
            default: "name".</code></pre>
<p><li><code>view_type: raw, represent</code></li></p>
format of table representation.


**Returns:**

if `view_type: raw`, than formed table:

<table>
    <tr>
        <td></td>
        <td>date</td>
        <td>product</td>
        <td>qty</td>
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
    <tr>
        <td></td>
        <td>product 1</td>
        <td>product 2</td>
        <td>...product N</td>
    </tr>
    <tr>
        <td>date 1</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
    <tr>
        <td>date 2</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
    <tr>
        <td>...date N</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
 </tr>
</table>

**Examples:**

<pre><code>dw = datawiz.DW()</code>
dw.get_products_sale(products = [2833024, 2286946, 'sum'],by='turnover',</code>
                              shops = [305, 306, 318, 321], 
                              date_from = datetime.date(2015, 8, 9), 
                              date_to = datetime.date(2015, 9, 9),
                              interval = datawiz.WEEKS)</pre>
<p>Returns turnover data for categories with id [2833024, 2286946], from 9.8.2015 till 9.9.2015 for shops [305, 306, 318, 321], grouped by weeks.</p>