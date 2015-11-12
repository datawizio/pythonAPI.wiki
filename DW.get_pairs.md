<h3>get_pairs &#8211; повертає пари для категорій або продуктів.</h3>
<p><i>Повертає пари категорій та товарів, достовірність і підтримку кожної пари.</i></p>
<p><b>Parameters:</b></p>
<li><code>date_from: datetime</code></li> початкова дата періоду побудови пар.
<li><code>date_to: datetime</code></li> кінцева дата періоду побудови пар.
<li><code>shops: int, list</code></li> id магазину або список магазинів.
<li><code>hours: list [&#60;0...23&#62;, &#60;0...23&#62;, ...]</code></li>години.
<li><code>week_day:  int&#60;0...6&#62;, default: "all"</code></li>день тижня.
<li><code>product_id: int</code>,</li> id продукта.
<li><code>category_id: int </code></li.id категорії.
<li><code> price_from: int, defaul:</code></li> 0 ціна від.
<li><code> price_to: int, default: </code></li>10000 ціна до.
<li><code> pair_by: str, ["category", "product"], default: "category"</code></li> побудова пар для категорій чи продуктів.
<li><code>map: int, default: 1 </code></li>на якому рівні рахувати супутні товари.
<li><code>show: str, ['id', 'name', 'both'], default: 'id'</code></li> показувати id, ім’я, або обидва параметри.

<p><b>Returns:</b></p>
<p>Повертає об’єкт DataFrame з результатами вибірки.</p>
<p>Для параметра show = "id".</p>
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
<p>Для параметра show = "both"</p>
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
<p>При pair_by = "category", функція будує пари для категорій (або категорії, указаної в category_id),pair_by = "product" - для продуктів (або продукта, указаного в product_id).</p>
<p><b>Examples:</p></b>
<pre><code>dw = datawiz.DW()
dw.get_pairs(date_from = datetime.date(2015, 10, 1),
<ul>date_to = datetime.date(2015, 10, 3),
category_id = 50601,
show = 'both')</ul></pre></code>
<p>Побудувати пари за період 2015, 10, 1 - 2015, 10, 3 для категорії 50601,показати id та ім’я категорій.</p>