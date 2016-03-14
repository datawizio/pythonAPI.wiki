<h3>get_products_sale &#8211; returns goods sale.</h3> 
<p><i>Returns data about sales of goods for the period. Shows turnover for the period, quantity of sold goods, the balance of goods in stock, its cost. The result is grouped by days, weeks, months, years.</i></p>
<p><b>Parameters:</b></p>
<ul>
<li><code>products: int,list</code><p>id good or list with id that the sample will be done.</li></p>
<p>Sent parameter "sum" like the last element in list we get an additional column with the sum corresponding unit.</p>
<li><code>categories: int,list</code> <p>id category or list with id that the sample will be done.</li></p>
<li><code>shops: int,list</code><p>id shop or list with id that the sample will be done.</li></p>
<li><code>weekday:  int {Monday - 0, Sunday - 6}</code><p>day week that the sample will be done.</li></p>
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p> the start samples date.</li></p>
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>the end samples date.</li></p>
</ul>
<p>If the period<code> [date_from, date_to]</code> is unknown  the sample will be for all time exist store.</p>
<p>If set only one parameter that instead it will be used the first or tha last day of existence the shop.</p>
<p><code>interval: str,{"days","months","weeks","years", default: "days" }</code> Depends on the settings, the results will be grouped by days, weeks, months or years.</p>
<p><li><code>by: str,</li></code></p>
<pre>                     <code>{"turnover":</code> turnover,
                     <code>"qty":</code> quantity of sold goods,
                     <code>"receipts_qty":</code> quantity of checks,
                     <code>"profit":</code> profit,
                     <code>"sold_product_value":</code> sold product value,
                     <code>"self_price_per_product":</code>self price per product,
                     <code>"price":</code> average price per unit,
                     <code>default:"turnover"}</code>

</pre>
field that we want to get the result of the sample.

<p><li><code>show: str,</code></li></p>

<pre>
            <code>{"name": &#60;category_name&#62; for categories names,
            "id": &#60;category_id&#62; for categories names,
            "both": &#60;category_id&#62;_&#60;category_name&#62; for categories names,
            default: "name".</code></pre>
<p><b>Returns:</b></p>
<p>returns object DataFrame with the sample results</p>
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
<p><b>Examples:</b></p>
<pre><code>dw = datawiz.DW()</code>
dw.get_products_sale(products = [2833024, 2286946, 'sum'],by='turnover',</code>
                              shops = [305, 306, 318, 321], 
                              date_from = datetime.date(2015, 8, 9), 
                              date_to = datetime.date(2015, 9, 9),
                              interval = datawiz.WEEKS)</pre>
<p>Returns data turnover with id [2833024, 2286946], from 9.8.2015 to 9.9.2015 by shops  [305, 306, 318, 321], grouped by weeks.</p>