
<h3>get_categories_sale &ndash;Повертає дані обороту по категоріях.</h3>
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
<p><li> <code>interval: str,{"days","months","weeks","years", default: "days" }</code></br></li>
<p>     залежно від параметра, результат буде згруповано по днях, тижях, місяцях, або роках.
<div><li><code> by: str,</div></li></code>
 <ul>
<p><code>{"turnover"</code>: Оборот,</p>
<p><code> "qty"</code>: Кількість проданих товарів,</p>
<code>"stock_qty"</code>: Кількість товарів на залишку,
<p><code> "profit"</code>: прибуток,</p>
<p><code>"stock_value"</code>: собівартість товарів на залишку,</p>
<p><code> "sold_product_value"</code>: собівартість проданих товарів,</p>
<code> default: "turnover"}</code>: поле, по якому хочемо отримати результат вибірки.
</ul>
<ul>
<div><li><code>show: str,</div></li></code>
<ul>
<p><code>{"name": &#60;category_name&#62;</code>для назв колонок,</p>
<p><code> "id"&#60;:category_id&#62;</code> для назв колонок,</p>
<p><code> "both": &#60;category_id&#62;_&#60;category_name&#62;</code>для назв колонок,</p>
<p><code> default:</code> "name"</p></ul>
<p><b> Returns:</b>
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
<p><code>dw = datawiz.DW()</p></code>
<p><code> dw.get_categories_sale(categories = [50599, 50600, "sum"],by='turnover',</p></code>
<p><code>shops = [305, 306, 318, 321],</p></code>
<p><code>date_from = datetime.date(2015, 8, 9),</p></code>
<p><code>date_to = datetime.date(2015, 9, 9),</p></code>
<p><code>interval = datawiz.WEEKS)</p></code>
<p>
     Повернути дані обороту по категоріях з id [50599, 50600], від 9-8-2015 до 9-9-2015 по магазинах [305, 306, 318, 321], згрупованні по тижнях.</p>
<p>
     Передавши параметр "sum" останнім елементом списку, отримаємо додаткову колонку з сумою відповідного показника.</p>