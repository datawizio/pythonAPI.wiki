
<h1>get_categories_sale(self, **kwargs)</h1>
<p><b>Parameters:</b>

<ul>
<li><code>categories: int,list</code> - id категорії, або список з id по яких буде робитися вибірка</li>
<li><code>shops: int,list</code> - id магазину, або список з id по яких буде робитися вибірка</li>
<li><code>weekday: int {понеділок - 0, неділя - 6}</code> - день тижня по якому буде робитися вибірка</li>
<li><code>date_from: datetime</code> - початкова дата вибірки</li>
<li><code>date_to: datetime</code> - кінцева дата вибірки</li>
</ul>
<p>Якщо проміжок <code>[date_from, date_to]</code> не заданий, вибірка буде за весь час існування магазину.
<p>Якщо ж заданий тільки один з параметрів то замість іншого буде використанно перший або останій день відповідно існування магазину.
<p> <code>interval: str,{"days","months","weeks","years", default: "days" }</code></br>
<p>     залежно від параметра, результат буде згруповано по днях, тижях, місяцях, або роках.
<li><code> by: str,{"turnover"</code>: Оборот,
    <li><code> "qty"</code>: Кількість проданих товарів,
<li><code>"stock_qty"</code>: Кількість товарів на залишку,
<li><code> "profit"</code>: прибуток,
<li><code>"stock_value"</code>: собівартість товарів на залишку,
<li><code> "sold_product_value"</code>: собівартість проданих товарів,
<li><code> default</code>: "turnover"} поле, по якому хочемо отримати результат вибірки.
<li><i>show: str</i>,
        <div> {"name": &amp;lt;category_name&amp;gt; для назв колонок,
</div>
<div>
     "id": &amp;lt;category_id&amp;gt; для назв колонок,
</div>
<div>
     "both": &amp;lt;category_id&amp;gt;_&amp;lt;category_name&amp;gt; для назв колонок,
</div>
<div>
     default: "name"
</div>
<div>
     Returns:
</div>
<div>
     ------------
</div>
<div>
     повертає об’єкт DataFrame з результатами вибірки
</div>
<div>
     _______________________________________
</div>
<div>
     |category1|category2 |...categoryN|
</div>
<div>
     _______________________________________
</div>
<div>
     date1 | by | by | by |
</div>
<div>
     date2 | by | by | by |
</div>
<div>
     ...
</div>
<div>
     dateN | by | by | by |
</div>
<div>
    
</div>
<div>
     Examples
</div>
<div>
     ------------
</div>
<div>
     dw = datawiz.DW()
</div>
<div>
     dw.get_categories_sale(categories = [50599, 50600, "sum"],by='turnover',
</div>
<div>
     shops = [305, 306, 318, 321],
</div>
<div>
     date_from = datetime.date(2015, 8, 9),
</div>
<div>
     date_to = datetime.date(2015, 9, 9),
</div>
<div>
     interval = datawiz.WEEKS)
</div>
<div>
     Повернути дані обороту по категоріях з id [50599, 50600], від 9-8-2015 до 9-9-2015
</div>
<div>
     по магазинах [305, 306, 318, 321], згрупованні по тижнях
</div>
<div>
     Передавши параметр "sum" останнім елементом списку, отримаємо
</div>
<div>
     додаткову колонку з сумою відповідного показника&lt;/code&gt;&lt;/pre&gt;
</div>
<div>
    <br/>
</div>