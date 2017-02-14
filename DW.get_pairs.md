<h3>get_pairs &#8211; повертає пари категорій або товарів.</h3>
<p><i>Повертає пари категорій та товарів, достовірність і підтримку кожної пари.</i></p>
<p><b>Parameters:</b></p>
<ul>
<li><code>date_from: datetime</code><p>початкова дата періоду побудови пар.</li></p>
<li><code>date_to: datetime</code><p>кінцева дата періоду побудови пар.</li></p>
<p>Якщо проміжок<code> [date_from, date_to]</code> не заданий, то вибірка буде за останні 30 днів клієнта.</p>
<p>Якщо ж заданий тільки один з параметрів, то вибірка буде за 30 днів клієнта від вибраного параметра.</p>
<li><code>shops: int, list</code></li><p>id магазину або список магазинів.</li></p>
<li><code>hours: list [&#60;0...23&#62;, &#60;0...23&#62;, ...]</code><p>години.</li></p>
<li><code>week_day:  int&#60;0...6&#62;, default: "all"</code><p>день тижня.</li></p>
<li><code>product_id: int</code><p>id продукта.</li></p>
<li><code>category_id: int </code><p>id категорії.</li></p>
<li><code> price_from: int, defaul:0</code><p>ціна від.</li></p>
<li><code> price_to: int, default:10000 </code><p>ціна до.</li></p>
<li><code> pair_by: str, ["category", "product"], default: "category"</code><p> побудова пар для категорій чи продуктів.</li></p>
<li><code>map: int, default: 1 </code><p>на якому рівні рахувати супутні товари.</li></p>
<li><code>show: str, ['id', 'name', 'both'], default: 'id'</code><p> показувати id, ім’я або обидва параметри</li></p>
</ul>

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
<p>Для параметра show = "both".</p>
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
<p>При pair_by = "category", функція будує пари для категорій (або категорії, указаної в category_id), pair_by = "product" - для товарів (або товару, вказаного в product_id).</p>
<p><b>Examples:</p></b>
<pre><code>dw = datawiz.DW()
dw.get_pairs(date_from = datetime.date(2015, 10, 1),
<ul>date_to = datetime.date(2015, 10, 3),
category_id = 50601,
show = 'both')</ul></pre></code>
<p>В результаті отримали пари за період з 2015.10.1 по 2015.10.3 для категорії 50601, показали id та ім’я категорій.</p>