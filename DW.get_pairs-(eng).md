<h3>get_pairs &#8211; returns pairs for categories or products.</h3>
<p><i>Returns pairs for categories and products, credibility and support for every pair.</i></p>
<p><b>Parameters:</b></p>
<ul>
<li><code>date_from: datetime</code><p>starting date of period of pairs forming.</li></p>
<li><code>date_to: datetime</code><p>ending date of period of pairs forming.</li></p>
<p> If the interval <code> [date_from, date_to]</code> has not been set, last 30 client's days will be used for selection.</p>
<p> If only one parameter has been set, then 30 client's days from selected parameter will be used for selection.</p>
<li><code>shops: int, list</code></li><p>id of the shop or a list of shops.</li></p>
<li><code>hours: list [&#60;0...23&#62;, &#60;0...23&#62;, ...]</code><p>hours.</li></p>
<li><code>week_day:  int&#60;0...6&#62;, default: "all"</code><p>day of the week.</li></p>
<li><code>product_id: int</code><p>id of the product.</li></p>
<li><code>category_id: int </code><p>id of the category.</li></p>
<li><code> price_from: int, defaul:0</code><p>price from.</li></p>
<li><code> price_to: int, default:10000 </code><p>price to.</li></p>
<li><code> pair_by: str, ["category", "product"], default: "category"</code><p> forming of pairs for categories or products.</li></p>
<li><code>map: int, default: 1 </code><p>level that will be used for counting of accompanying products.</li></p>
<li><code>show: str, ['id', 'name', 'both'], default: 'id'</code><p> returns id, name or both parameters</li></p>
</ul>

<p><b>Returns:</b></p>
<p>Returns object 'DataFrame' with selection results.</p>
<p>For a parameter show = "id".</p>
<table>
    <tr>
        <td> 0 name</td>
        <td>1 name</td>
        <td>...</td>
        <td>N name</td>
        <td>&#60;data columns&#62;</td>
    </tr>
    <tr>
        <td>&#60;id&#62;</td>
        <td>&#60;id&#62;</td>
        <td>...</td>
        <td>&#60;id&#62;</td>
        <td>&#60;data&#62;</td>
    </tr>
</table>
 <p> ... </p>
<p>For a parameter show = "both".</p>
<table>
    <tr>
        <td>0 name</td>
        <td>0 name_name</td>
        <td>...</td>
        <td> N name</td>
        <td>N name_name</td>
        <td>&#60;data columns&#62;</td>
    </tr>
    <tr>
        <td>&#60;id&#62;</td>
        <td>&#60;name&#62;</td>
        <td>...</td>
        <td>&#60;id&#62;</td>
        <td>&#60;name&#62;</td>
        <td>&#60;data&#62;</td>
    </tr>
</table>
<p>In case pair_by = "category", the function forms pairs for categories (or category defined in  category_id), pair_by = "product" - for products (or a product defined in product_id).</p>
<p><b>Examples:</p></b>
<pre><code>dw = datawiz.DW()
dw.get_pairs(date_from = datetime.date(2015, 10, 1),
<ul>date_to = datetime.date(2015, 10, 3),
category_id = 50601,
show = 'both')</ul></pre></code>
<p>As a result we have received pairs for the period from 2015.10.1 till 2015.10.3 for the category 50601, id and name of categories were shown.</p>