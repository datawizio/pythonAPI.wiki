<h3>get_products_sale &#8211; повертає продажі по товарах.</h3> 
<p><i>Повертає дані по продажах заданих товарів за вказаний період. Показує оборот товару за вказаний період, кількість проданого товару, залишок товару на складі, його собівартість. Результат групується по днях, тижнях, місяцях, роках.</i></p>
<p><b>Parameters:</b></p>
<p><li><code>products: int,list</code></li>id товару, або список з id по яких буде робитися вибірка.</p>
<p>Передавши параметр "sum" останнім елементом списку, отримаємо додаткову колонку з сумою відповідного показника.</p>
<p><li><code>categories: int,list</code></li>id категорії, або список з id по яких буде робитися вибірка.</p>
<p><li><code>shops: int,list</code></li>id магазину, або список з id по яких буде робитися вибірка.</p>
<p><li><code>weekday:  int {понеділок - 0, неділя - 6}</code></li> день тижня по якому буде робитися вибірка.</p>
<p><li><code>date_from: datetime</code></li> початкова дата вибірки.</p>
<p><li><code>date_to: datetime</code></li> кінцева дата вибірки.</p>
<p>Якщо проміжок<code> [date_from, date_to]</code> не заданий, вибірка буде за весь час існування магазину.</p>
<p>Якщо ж заданий тільки один з параметрів то замість іншого буде використанно перший або останій день відповідно існування магазину.</p>
<p><code>interval: str,{"days","months","weeks","years", default: "days" }</code> залежно від параметра, результат буде згруповано по днях, тижях, місяцях, або роках.</p>
<p><li><code>by: str,</li></code></p>
<pre>                     <code>{"turnover"</code>: Оборот,
                     <code>"qty":</code> кількість проданих товарів,
                     <code>"stock_qty"</code>: кількість товарів на залишку,
                     <code>"receipts_qty"</code>: кількість чеків,
                     <code>"profit"</code>: прибуток,
                     <code>"stock_value"</code>: собівартість товарів на залишку,
                     <code>"sold_product_value"</code>: собівартість проданих товарів,
                     <code>"self_price_per_product"</code>: ціна за одиницю товару,
                     <code>default: "turnover"}</code> поле, по якому хочемо отримати результат вибірки.
</pre>

<p><li><code>show: str,</code></li></p>

<pre>
            <code>{"name": &#60;category_name&#62; для назв колонок,
            "id": &#60;category_id&#62; для назв колонок,
            "both": &#60;category_id&#62;_&#60;category_name&#62; для назв колонок,
            default: "name".</code></pre>
<p><b>Returns:</b></p>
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
<p><code>dw = datawiz.DW()</code></p>
<pre><code>dw.get_products_sale(products = [2833024, 2286946, 'sum'],by='turnover',</code>
                              shops = [305, 306, 318, 321], 
                              date_from = datetime.date(2015, 8, 9), 
                              date_to = datetime.date(2015, 9, 9),
                              interval = datawiz.WEEKS)</pre>
<p>Повернути дані обороту по товарах з id [2833024, 2286946], з 9-8-2015 по 9-9-2015 по магазинах  [305, 306, 318, 321],згрупованні по тижнях.</p>
<p>Передавши параметр "sum" останнім елементом списку, отримаємо додаткову колонку з сумою відповідного показника.</p>