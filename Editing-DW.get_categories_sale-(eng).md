
<h3>get_categories_sale &ndash; returns data on turnover classifying by categories.</h3>
<p><i>Returns data about sales of preset categories during a specified period. Shows the turnover of products during a specified period, quantity of sold products, commodity stock, its production cost. The results are classified by days, weeks, months, and years.</i></p>
<p><b>Parameters:</b>

<ul>
<li><code>categories: int,list</code><p>id of the category or a list of id whereof the selection will be made.</li>
<p>Passing the parameter "sum" as the last element of the list, you'll get an additional column with a sum of the corresponding indicator.</p>
<li><code>shops: int,list</code> <p>id of the shop or a list of id, whereof the selection will be made.</li>
<li><code>weekday: int {monday - 0, sunday - 6}</code> <p>day of the week whereof the selection will be made.</li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code> <p> starting date of the selection.</li>
<li><code>date_to: datetime, str {%Y-%m-%d}</code> <p> ending date of the selection.</li>

<p><i>If the interval <code>[date_from, date_to]</code> is not set, the selection will be made for all the time of existing of the shop.
If only one parameter has been set, then the first or the last day of existing of the shop will be used instead of it.</p></i>
<li> <code>interval: str,{"days","months","weeks","years", default: "days" }</code></br></li>
<p>     depending on the parameter, the results will be classified by days, weeks, months or years.
<li><code>by: str,</li></code>
<ul><p><code>{"turnover"</code>: turnover,</p>
<p><code>"qty"</code>: quantity of sold products,</p>
<p><code>"profit"</code>: profit,</p>
<p><code>"sold_product_value"</code>: production value of sold products,</p>
<p><code>"receipts_qty"</code>: quantity of receipts</p>,
<code>default:"turnover"}</code>: 
<p>field whereof you want to receive the results of the selection.</p>
</ul>

<li><code>show:str,</li></code>
<ul><code>{"name": &#60;category_name&#62;</code> for names of columns,
<p><code> "id"&#60;:category_id&#62;</code> for names of columns,</p>
<p><code> "both": &#60;category_id&#62;_&#60;category_name&#62;</code> for names of columns,</p>
<p><code> default:"name"</code></p></ul>
<p><b> Returns:</b>
<p>Returns the object 'DataFrame' with the results of the selection.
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
<p>Returns data on turnover by categories with id [50599, 50600], from 9-8-2015 till 9-9-2015 concerning shops [305, 306, 318, 321], classifying by weeks.</p>
