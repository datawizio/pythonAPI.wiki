<h3>get_pairs &#8211; returns pairs of category or goods.</h3>
<p><i>Returns pairs of category and goods, credibility and support of every pair.</i></p>
<p><b>Parameters:</b></p>
<ul>
<li><code>date_from: datetime</code><p>the start date of period building pairs.</li></p>
<li><code>date_to: datetime</code><p>the end date of period building pairs.</li></p>
<li><code>shops: int, list</code></li><p>id shops or list of shops.</li></p>
<li><code>hours: list [&#60;0...23&#62;, &#60;0...23&#62;, ...]</code><p>hours.</li></p>
<li><code>week_day:  int&#60;0...6&#62;, default: "all"</code><p>week day.</li></p>
<li><code>product_id: int</code><p>id product.</li></p>
<li><code>category_id: int </code><p>id category.</li></p>
<li><code> price_from: int, defaul:0</code><p>price from.</li></p>
<li><code> price_to: int, default:10000 </code><p>price to.</li></p>
<li><code> pair_by: str, ["category", "product"], default: "category"</code><p> building pairs for category or goods.</li></p>
<li><code>map: int, default: 1 </code><p>at which level to count related product.</li></p>
<li><code>show: str, ['id', 'name', 'both'], default: 'id'</code><p> show id, name or both parameters</li></p>
</ul>

<p><b>Returns:</b></p>
<p>Returns object DataFrame with the samples results.</p>
<p>For parameter show = "id".</p>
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
<p>For parameter show = "both".</p>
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
<p>When pair_by = "category", the function builds pair for categories (or categories specified in category_id), pair_by = "product" - for goods (or good specified in product_id).</p>
<p><b>Examples:</p></b>
<pre><code>dw = datawiz.DW()
dw.get_pairs(date_from = datetime.date(2015, 10, 1),
<ul>date_to = datetime.date(2015, 10, 3),
category_id = 50601,
show = 'both')</ul></pre></code>
<p>In the result we get the pairs for period from 2015.10.1 to 2015.10.3 for category 50601, showed id and category name.</p>