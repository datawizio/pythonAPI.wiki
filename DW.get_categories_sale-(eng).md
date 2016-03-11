
<h3>get_categories_sale &ndash; повертає дані обороту по категоріях.</h3>
<p><i>Returns sales data by set categories for the period. Show the product turnover for the specified period, the quantity of sold goods, the balance of goods in stock, its cost. The result is grouped by days, weeks, months, years.</i></p>
<p><b>Parameters:</b>

<ul>
<li><code>categories: int,list</code><p>id category or a list with id, which will be doing the sample.</li>
<p>Having transferred parameter "sum" the last element in list we will getting additional column with the sum of appropriate indicator.</p>
<li><code>shops: int,list</code> <p>id shop or list with id, which will have been done the sample.</li>
<li><code>weekday: int {Monday - 0, Sunday - 6}</code> <p>day of week, which will have been done the sample.</li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code> <p> the start date of the sample.</li>
<li><code>date_to: datetime, str {%Y-%m-%d}</code> <p> the final date of sampling.</li>

<p><i>If the interval <code>[date_from, date_to]</code> is not set, the sample will be for all time of existence the shop.
If set only one of parameters, instead of the other will use the first or the last day of existence store.</p></i>
<li> <code>interval: str,{"days","months","weeks","years", default: "days" }</code></br></li>
<p>     depends on the parameters, the results will be grouped by days, weeks, months, or years.
<li><code>by: str,</li></code>
<ul><p><code>{"turnover"</code>: turnover,</p>
<p><code>"qty"</code>: quantity sold goods,</p>
<p><code>"profit"</code>: profit,</p>
<p><code>"sold_product_value"</code>: sold product value,</p>
<p><code>"receipts_qty"</code>: quantity receipts</p>,
<code>default:"turnover"}</code>: 
<p>field on which we want to get the result of the sample.</p>
</ul>

<li><code>show:str,</li></code>
<ul><code>{"name": &#60;category_name&#62;</code> for columns names,
<p><code> "id"&#60;:category_id&#62;</code> for columns names,</p>
<p><code> "both": &#60;category_id&#62;_&#60;category_name&#62;</code> for columns names,</p>
<p><code> default:"name"</code></p></ul>
<p><b> Returns:</b>
<p>Returns the object DataFrame with the result of the sample.
<div><table>
    <tr>
        <td></td>
        <td>category 1</td>
        <td>category 2</td>
        <td>category N</td>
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
        <td>date N</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
</table>
    <p><b>Examples:</b>
<pre><code>dw = datawiz.DW()
dw.get_categories_sale(categories = [50599, 50600, "sum"],
						by='turnover',
						shops = [305, 306, 318, 321],
						date_from = datetime.date(2015, 8, 9),
						date_to = datetime.date(2015, 9, 9)
						interval = datawiz.WEEKS)
</code></pre>
<p>Returns the turnovers data by category with id [50599, 50600], from 9-8-2015 to 9-9-2015 to the shops [305, 306, 318, 321], grouped by weeks.</p>
