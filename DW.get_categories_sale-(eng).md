
<h3>get_categories_sale &ndash; returns turnover data grouped by categories.</h3>
<p><i>Returns data about sales of chosen categories during a given period. Shows the turnover of products during a given period, quantity of sold products, stock, its production cost. The results are grouped by days, weeks, months, and years.</i></p>
<p><b>Parameters:</b>

<ul>
<li><code>categories: int,list</code><p>id of the category or a list of ids that will be used for selection.</li>
<p>Passing the parameter “sum” as the last element of the list, you'll get an additional "sum" column with a sum of the corresponding indicator.</p>
<li><code>shops: int,list</code> <p>id of the shop or a list of ids that will be used for selection.</li>
<li><code>weekday: int {monday - 0, sunday - 6}</code> <p>day of the week that will be used for selection.</li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code> <p> starting date of selection.</li>
<li><code>date_to: datetime, str {%Y-%m-%d}</code> <p> ending date of selection.</li>
<p> If the interval <code> [date_from, date_to]</code> has not been set, last 30 client's days will be used for selection.</p>
<p> If only one parameter has been set, then 30 client's days from selected parameter will be used for selection.</p>
<li> <code>interval: str,{"days","months","weeks","years", default: "days" }</code></br></li>
<p>     depending on the parameter, the results will be grouped by days, weeks, months or years.</p>
<li> <code>window:</code> days qty that need to calculate turnover rate and availability.  {default: date_to - date_from (but not less than 30)}
<li><code>by: str, list</li></code>
<ul><p><code>{"turnover"</code>: turnover,</p>
<p><code>"qty"</code>: quantity of sold products,</p>
<p><code>"profit"</code>: profit,</p>
<p><code>"sold_product_value"</code>: self cost of sold products,</p>
<p><code>"receipts_qty"</code>: quantity of receipts,</p>
<p><code>"turnover_rate"</code>: оборотність грошових одиниць,</p>
<p><code>"availability_stock"</code>: доступність залишків,</p>
<p><code>"availability_sale"</code>: доступність продажів,</p>
<code>default:"turnover"}</code>: 
<p>characteristics that will be used for receiving results of selection.</p>
</ul>

<li><code>show:str,</li></code>
<ul><code>{"name": &#60;category_name&#62;</code> for names of columns,
<p><code> "id"&#60;:category_id&#62;</code> for names of columns,</p>
<p><code> "both": &#60;category_id&#62;_&#60;category_name&#62;</code> for names of columns,</p>
<p><code> default:"name"</code></p></ul>
<p><li><code>view_type: raw, represent</code></li></p>
format of table represantation.


**Returns:**

if `view_type: raw`, than formed table:

<table>
    <tr>
        <td></td>
        <td>date</td>
        <td>category</td>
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

Returns turnover data for categories with id [50599, 50600], from 9-8-2015 till 9-9-2015 for shops [305, 306, 318, 321], grouped by weeks.
