
<h3>get_categories_sale &ndash; returns sale data by category.</h3>
<p><i>Returns category sale data such as the sold goods quantity, the quantity of products left in the stock, the self price. The result can be grouped by days, weeks, months, years.</i></p>
<p><b>Parameters:</b>

<ul>
<li><code>categories: int,list</code><p>id category or a list with id, by which we do request get data.</li>
<p>Given parameter "sum" at the last element in list we will get additional column with the sum of chosen metric.</p>
<li><code>shops: int,list</code> <p>id shop or list with id, by which we do request get data.</li>
<li><code>weekday: int {Monday - 0, Sunday - 6}</code> <p>day of week, by which we do request get data.</li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code> <p> From which day we select the data.</li>
<li><code>date_to: datetime, str {%Y-%m-%d}</code> <p> To which day we select the data.</li>

<p><i>If the interval <code>[date_from, date_to]</code> is not set, so by default server gonna return all existing data for choosen shop.
If set only one of parameters, instead of the other will to use the first or the last day of existence store.</p></i>
<li> <code>interval: str,{"days","months","weeks","years", default: "days" }</code></br></li>
<p>     depends of the parameters, the results we can grouped by days, weeks, months, or years.
<li><code>by: str,</li></code>
<ul><p><code>{"turnover"</code>: turnover,</p>
<p><code>"qty"</code>: quantity sold goods,</p>
<p><code>"profit"</code>: profit,</p>
<p><code>"sold_product_value"</code>: sold product value,</p>
<p><code>"receipts_qty"</code>: quantity receipts</p>,
<code>default:"turnover"}</code>: 
<p>which metric will be returned. For ex. if we choose turnover, on returned dataframe we will get turnover by each category, if we set quantity, we will get qty of sold products.</p>
</ul>

<li><code>show:str,</li></code>
<ul><code>{"name": &#60;category_name&#62;</code> for columns names,
<p><code> "id"&#60;:category_id&#62;</code> for columns names,</p>
<p><code> "both": &#60;category_id&#62;_&#60;category_name&#62;</code> for columns names,</p>
<p><code> default:"name"</code></p></ul>
<p><b> Returns:</b>
<p>Returns the object DataFrame with the result of the returned data.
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