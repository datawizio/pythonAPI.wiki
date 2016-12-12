<h3>get_products_sale &#8211; возвращает продажи по товарам.</h3> 
<p><i>Возвращает данные по продажам заданных товаров за указанный период. Показывает оборот товара за указанный период, количество проданного товара, остаток товара на складе, его себестоимость. Результат группируется по дням, неделям, месяцам, годам.</i></p>
<p><b>Parameters:</b></p>
<ul>
<li><code>products: int,list</code><p>id товара или список с id по которым будет делаться выборка.</li></p>
<p>Передав параметр"sum" последним элементом списка, получаем дополнительную колонку с суммой соответствующего показателя.</p>
<li><code>categories: int,list</code> <p>id категории или список с id, по которым будет делаться выборка.</li></p>
<li><code>shops: int,list</code><p>id магазина или список с id, по которым будет делаться выборка.</li></p>
<li><code>weekday:  int {понедельник - 0, воскресенье - 6}</code><p>день недели, по которому будет делаться выборка.</li></p>
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p> начальная дата выборки.</li></p>
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>конечная дата выборки.</li></p>
</ul>
<p>Если промежуток<code> [date_from, date_to]</code> не задан, выборка будет за все время существования магазина.</p>
<p>Если же задан только один из параметров, то вместо него будет использовано первый или последний день существования магазина.</p>
<p><code>interval: str,{"days","months","weeks","years", default: "days" }</code> в зависимости от параметра, результат будет сгруппированный по дням, неделям, месяцам или годам.</p>
<p><li><code>by: str, list</li></code></p>
<pre>                     <code>{"turnover":</code> оборот,
                     <code>"qty":</code> количество проданных товаров,
                     <code>"receipts_qty":</code> количество чеков,
                     <code>"profit":</code> прибыль,
                     <code>"sold_product_value":</code> себестоимость проданных товаров,
                     <code>"self_price_per_product":</code>цена без наценки за единицу товара,
                     <code>"price":</code> средняя цена за единицу товара,
                     <code>default:"turnover"}</code>

</pre>
поле или поля, по которым хотим получить результат выборки.

<p><li><code>show: str,</code></li></p>

<pre>
            <code>{"name": &#60;category_name&#62; для названий колонок,
            "id": &#60;category_id&#62; для названий колонок,
            "both": &#60;category_id&#62;_&#60;category_name&#62; для названий колонок,
            default: "name".</code></pre>
<p><li><code>view_type: raw, represent</code></li></p>
формат представления таблицы.


**Returns:**

если `view_type: raw`, тогда формируется следующая таблица:
<table>
    <tr>
        <td></td>
        <td>date</td>
        <td>product</td>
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

если `view_type: represent`, тогда формируется такая таблица:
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
<p>Возвращает данные по обороту товаров с id [2833024, 2286946], с 9.8.2015 по 9.9.2015 по магазинам  [305, 306, 318, 321], сгруппированными по неделям.</p>