<h3>get_pairs &#8211; возвращает пары для категорий или товаров.</h3>
<p><i>Возвращает пары категорий и товаров, достоверность и поддержку каждой пары.</i></p>
<p><b>Parameters:</b></p>
<ul>
<li><code>date_from: datetime</code><p>начальная дата периода построения пар.</li></p>
<li><code>date_to: datetime</code><p>конечная дата периода построения пар.</li></p>
<p>Если промежуток <code>[date_from, date_to]</code> не задан, тогда выборка будет за последние 30 дней клиента.</p>
<p>Если же задан только один с параметров, тогда выборка будет за 30 дней клиента от выбранного параметра.</p>
<li><code>shops: int, list</code></li><p>id магазина или список магазинов.</li></p>
<li><code>hours: list [&#60;0...23&#62;, &#60;0...23&#62;, ...]</code><p>часы.</li></p>
<li><code>week_day:  int&#60;0...6&#62;, default: "all"</code><p>день недели.</li></p>
<li><code>product_id: int</code><p>id продукта.</li></p>
<li><code>category_id: int </code><p>id категории.</li></p>
<li><code> price_from: int, defaul:0</code><p>цена от.</li></p>
<li><code> price_to: int, default:10000 </code><p>цена до.</li></p>
<li><code> pair_by: str, ["category", "product"], default: "category"</code><p> построение пар для категорий или продуктов.</li></p>
<li><code>map: int, default: 1 </code><p>на каком уровне считать сопутствующие товары.</li></p>
<li><code>show: str, ['id', 'name', 'both'], default: 'id'</code><p> показывать id, имя или оба параметра.</li></p>
</ul>

<p><b>Returns:</b></p>
<p>Возвращает объект DataFrame с результатами выборки.</p>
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
<p>При pair_by = "category", функция строит пары для категорий (или категории, указанной в category_id), pair_by = "product" - для товаров (или товара, указанного в product_id).</p>
<p><b>Examples:</p></b>
<pre><code>dw = datawiz.DW()
dw.get_pairs(date_from = datetime.date(2015, 10, 1),
<ul>date_to = datetime.date(2015, 10, 3),
category_id = 50601,
show = 'both')</ul></pre></code>
<p>В результаты получили пари за период с 2015.10.1 по 2015.10.3 для категории 50601, показали id и имя категорий.</p>