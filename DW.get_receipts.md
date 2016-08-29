<h3>get_receipts &#8211; повертає інформацію по чеках.</h3>
<p><i>Показує список товарів у кожному чеку, найменування та вартість товару в кожному чеку, вартість чеків та час їх видачі.</i></p>
<p><b>Parameters:</b></p>
<ul>
<p><li><code>products: int,list</code><p>id товару або список з id, по яких буде робитися вибірка.</li></p>
<p><li><code>shops: int,list</code><p>id магазину або список з id, по яких буде робитися вибірка.</li></p>
<p><li><code>weekday:  int {понеділок - 0, неділя - 6}</code><p>день тижня по якому буде робитися вибірка.</li></p>
<p><li><code>date_from: datetime, str {%Y-%m-%d}</code><p>початкова дата вибірки.</li></p>
<p><li><code>date_to: datetime, str {%Y-%m-%d}</code><p>кінцева дата вибірки.</li></p>
</ul>
<p>Якщо проміжок <code>[date_from, date_to]</code> не заданий, вибірка буде за весь час існування магазину.</p>
<p>Якщо ж заданий тільки один з параметрів, то замість нього буде використанно перший або останій день існування магазину.</p>
<p><code>type: str, {'full', 'short', 'info'}</code> Тип виводу товарів в чеку <code>default: 'full'</code>
<p><code>loyalty: int, list</code>id клієнта або список іd клієнтів програми лояльності</p>
<p><code>only_loyalty: bool, default: False</code><br/>Якщо <code>True</code>, повертає тільки чеки клієнтів програми лояльності<code></code></p>
<p><b>Returns:</b></p>
<p>Повертає список з чеками.</p>
           [
               {
               "receipt_id": <receipt_id>,
                "date": <receipt_datetime>,
               "cartitems": <cartitems>
               "total_price": <total_price>
               },
               ....
           ],
           де cartitems залежить від аргумента type.
           Для type = "full" :
     
           [
               {
                   "product_id": <product_id>,
                   "product_name": <product_name>,
                   "category_id": <category_id>,
                   "category_name": <category_name>,
                   "qty": <qty>,
                   "price": <price>
               },
               {
                   "product_id": <product_id>,
                   "product_name": <product_name>,
                   "category_id": <category_id>,
                   "category_name": <category_name>,
                   "qty": <qty>,
                   "price": <price>
               }
               .....
           ]
       
           для type = "short"
               [<product1_id>, <product2_id>, ... , <productN_id>]</code>   

<p>для <code>type = "info"</code> функція повертає об’єкт DataFrame у вигляді</p>
<table>
<tr><td>date</td><td>loyalty_id</td><td>receipt_id</td><td>turnover</td></tr>
<tr><td>&lt;date&gt;</td><td>&lt;loyalty_id&gt;</td><td>&lt;receipt_id&gt;</td><td>&lt;turnover&gt;</td></tr>
</table>

<p><b>Examples:</b></p>
       dw = datawiz.DW()
       dw.get_receipts(categories = [50599, 50600],
               shops = [305, 306, 318, 321],
               date_from = datetime.date(2015, 8, 9),
               date_to = datetime.date(2015, 9, 9),
               type = "short")
<p>В результаті отримали всі чеки, які включають продукти, що належать категоріям [50599, 50600], по магазинах [305, 306, 318, 321],за період з 2015.8.9 по 2015.9.9 в скороченому вигляді.
   