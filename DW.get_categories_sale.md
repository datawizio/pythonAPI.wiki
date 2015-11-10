
<h3>get_categories_sale(self, **kwargs) &ndash;Повертає продажі по категоріях.</h3>
<p><b>Parameters:</b>

<ul>
<li><code>categories: int,list</code> <p> id категорії, або список з id по яких буде робитися вибірка</li>
<li><code>shops: int,list</code> <p>id магазину, або список з id по яких буде робитися вибірка</li>
<li><code>weekday: int {понеділок - 0, неділя - 6}</code> <p>день тижня по якому буде робитися вибірка</li>
<li><code>date_from: datetime</code> <p> початкова дата вибірки</li>
<li><code>date_to: datetime</code> <p> кінцева дата вибірки</li>
</ul>
<p>Якщо проміжок <code>[date_from, date_to]</code> не заданий, вибірка буде за весь час існування магазину.
<p>Якщо ж заданий тільки один з параметрів то замість іншого буде використанно перший або останій день відповідно існування магазину.
<p> <code>interval: str,{"days","months","weeks","years", default: "days" }</code></br>
<p>     залежно від параметра, результат буде згруповано по днях, тижях, місяцях, або роках.
<div><code> by: str,{"turnover"</code>: Оборот,
    <div><code> "qty"</code>: Кількість проданих товарів,
<div><code>"stock_qty"</code>: Кількість товарів на залишку,
<div><code> "profit"</code>: прибуток,
<div><code>"stock_value"</code>: собівартість товарів на залишку,
<div><code> "sold_product_value"</code>: собівартість проданих товарів,
<div><code> default: "turnover"}</code>: поле, по якому хочемо отримати результат вибірки.
<div><i><code>show: str,{"name": &amp;lt;category_name&amp;gt;</i></code> для назв колонок,</div align="center">
<div><code> "id": &amp;lt;category_id&amp;gt;</code> для назв колонок,
<div><code> "both": &amp;lt;category_id&amp;gt;_&amp;lt;category_name&amp;gt;</code> для назв колонок,
<div><code> default:</code> "name"
<p><b> Returns:<b>
</div>
<div>
     повертає об’єкт DataFrame з результатами вибірки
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
    <p><b>Examples</b>
<div><code>dw = datawiz.DW()</code>
<div><code> dw.get_categories_sale(categories = [50599, 50600, "sum"],by='turnover',</code>
<div><code>shops = [305, 306, 318, 321],</code>
<div><code>date_from = datetime.date(2015, 8, 9),</code>
<div><code>date_to = datetime.date(2015, 9, 9),</code>
<div><code>interval = datawiz.WEEKS)</code>
<div>
     Повернути дані обороту по категоріях з id [50599, 50600], від 9-8-2015 до 9-9-2015 по магазинах [305, 306, 318, 321], згрупованні по тижнях.
<div>
     Передавши параметр "sum" останнім елементом списку, отримаємо додаткову колонку з сумою відповідного показника.