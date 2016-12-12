<h3>get_products_sale &#8211; повертає продажі по товарах.</h3> 
<p><i>Повертає дані по продажах заданих товарів за вказаний період. Показує оборот товару за вказаний період, кількість проданого товару, залишок товару на складі, його собівартість. Результат групується по днях, тижнях, місяцях, роках.</i></p>
<p><b>Parameters:</b></p>
<ul>
<li><code>products: int,list</code><p>id товару, або список з id по яких буде робитися вибірка.</li></p>
<p>Передавши параметр "sum" останнім елементом списку, отримаємо додаткову колонку з сумою відповідного показника.</p>
<li><code>categories: int,list</code> <p>id категорії або список з id, по яких буде робитися вибірка.</li></p>
<li><code>shops: int,list</code><p>id магазину або список з id, по яких буде робитися вибірка.</li></p>
<li><code>weekday:  int {понеділок - 0, неділя - 6}</code><p>день тижня, по якому буде робитися вибірка.</li></p>
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p> початкова дата вибірки.</li></p>
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>кінцева дата вибірки.</li></p>
</ul>
<p>Якщо проміжок<code> [date_from, date_to]</code> не заданий, вибірка буде за весь час існування магазину.</p>
<p>Якщо ж заданий тільки один з параметрів, то замість нього буде використанно перший або останій день існування магазину.</p>
<p><code>interval: str,{"days","months","weeks","years", default: "days" }</code> залежно від параметра, результат буде згруповано по днях, тижях, місяцях, або роках.</p>
<p><li><code>by: str, list</li></code></p>
<pre>                     <code>{"turnover":</code> оборот,
                     <code>"qty":</code> кількість проданих товарів,
                     <code>"receipts_qty":</code> кількість чеків,
                     <code>"profit":</code> прибуток,
                     <code>"sold_product_value":</code> собівартість проданих товарів,
                     <code>"self_price_per_product":</code>ціна без націнки за одиницю товару,
                     <code>"price":</code> середня ціна за одиницю товару,
                     <code>default:"turnover"}</code>

</pre>
поле або поля, по яких хочемо отримати результат вибірки.

<p><li><code>show: str,</code></li></p>

<pre>
            <code>{"name": &#60;category_name&#62; для назв колонок,
            "id": &#60;category_id&#62; для назв колонок,
            "both": &#60;category_id&#62;_&#60;category_name&#62; для назв колонок,
            default: "name".</code></pre>

<p><li><code>view_type: raw, represent</code></li></p>

<pre><p>формує дані в таблицю</p></pre>


<p><b>Returns:</b></p>
<pre><p>якщо view_type: raw, то формує наступну таблицю</p>
<table>
    <tr>
        <td></td>
        <td>date</td>
        <td>product</td>
        <td>qty</td>
        <td>...N</td>
    </tr>
    <tr>
        <td>01.01</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
    <tr>
        <td>02.01</td>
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
            </pre>
<p>повертає об’єкт DataFrame з результатами вибірки</p>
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
<p>Повертає дані по обороту товарів з id [2833024, 2286946], з 9.8.2015 по 9.9.2015 по магазинах  [305, 306, 318, 321], згруповані по тижнях.</p>