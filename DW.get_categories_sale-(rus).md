<h3>get_categories_sale &ndash; возвращает данные оборота по категориям.</h3>
<p><i>Возвращает данные по продажам заданных категорий за указанный период. Показывает оборот товара за указанный период, количество проданного товара, остаток товара на складе, его себестоимость. Результат группируется по дням, неделям, месяцам, годам .</i></p>
<p><b>Parameters:</b>

<ul>
<li><code>categories: int,list</code><p>id категории или список с id, по которым будет делаться выборка.</li>
<p>Передав параметр "sum" последним элементом списка, получим дополнительную колонку "sum" с суммой соответствующего показателя.</p>
<li><code>shops: int,list</code> <p>id магазин или список с id, по которых будет делаться выборка.</li>
<li><code>weekday: int {понедельник - 0, воскресенье - 6}</code> <p>день недели, по которому будет делаться выборка.</li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code> <p> начальная дата выборки.</li>
<li><code>date_to: datetime, str {%Y-%m-%d}</code> <p> конечная дата выборки.</li>

<p>Если промежуток<code> [date_from, date_to]</code> не задан, тогда выборка будет за последние 30 дней клиента.</p>
<p>Если же задан только один с параметров, тогда выборка будет за 30 дней клиента от выбранного параметра.</p>

<li> <code>interval: str,{"days","months","weeks","years", default: "days" }</code></br></li>
<p>     в зависимости от параметра, результат будет сгруппированный по дням, неделям, месяцам или годам.</p>
<li> <code>window:</code></br></li>
<p>кол-во дней, когда нужно считать показатели оборачиваемости и доступности.  {default: date_to - date_from (но не менше 30)}</p>
<li><code>by: str, list</li></code>
<ul><p><code>{"turnover"</code>: оборот,</p>
<p><code>"qty"</code>: количество проданных товаров,</p>
<p><code>"profit"</code>: прибыль,</p>
<p><code>"sold_product_value"</code>: себестоимость проданных товаров,</p>
<p><code>"receipts_qty"</code>: количество чеков,</p>
<p><code>"turnover_rate"</code>: оборотність грошових одиниць,</p>
<p><code>"availability_stock"</code>: доступність залишків,</p>
<p><code>"availability_sale"</code>: доступність продажів,</p>
<code>default:"turnover"}</code>: 
<p>поле или поля, по которым хотим получить результат выборки.</p>
</ul>

<li><code>show:str,</li></code>
<ul><code>{"name": &#60;category_name&#62;</code> для названий колонок,
<p><code> "id"&#60;:category_id&#62;</code> для названий колонок,</p>
<p><code> "both": &#60;category_id&#62;_&#60;category_name&#62;</code> для названий колонок,</p>
<p><code> default:"name"</code></p></ul>
<p><li><code>view_type: raw, represent</code></li></p>
формат представления таблицы.

**Returns:**

если `view_type: raw`, тогда формируется следующая таблица:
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

если `view_type: represent`, тогда формируется такая таблица:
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
    <p><b>Examples:</b></p>
<pre><code>dw = datawiz.DW()
dw.get_categories_sale(categories = [50599, 50600, "sum"],
						by='turnover',
						shops = [305, 306, 318, 321],
						date_from = datetime.date(2015, 8, 9),
						date_to = datetime.date(2015, 9, 9)
						interval = datawiz.WEEKS)
</code></pre>
<p>Возвращает данные оборота по категориям с id [50599, 50600], с 9-8-2015 по 9-9-2015 по магазинам [305, 306, 318, 321], сгруппированные по неделям.</p>
