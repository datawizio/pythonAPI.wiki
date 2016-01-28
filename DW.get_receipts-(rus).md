<h3>get_receipts &#8211; возвращает информацию по чекам.</h3>
<p><i>Показывает список товаров в каждом чеке, наименование и стоимость товара в каждом чеке, стоимость чеков и дату его выдачи.</i></p>
<p><b>Parameters:</b></p>
<ul>
<li><code>products: int,list</code><p>id товара или с id, по которым будет делаться выборка.</li></p>
<li><code>shops: int,list</code><p>id магазина или список с id, по которым будет делаться выборка.</li></p>
<li><code>weekday:  int {понедельник - 0, воскресенье - 6}</code><p>день недели по которому будет делаться выборка.</li></p>
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p>начальная дата выборки.</li></p>
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>конечная дата выборки.</li></p>
</ul>
<p>Если промежуток <code>[date_from, date_to]</code> не задан, выборка будет за весь час существования магазина.</p>
<p>Если же задан только один из параметров, то вместо него будет использовано первый или последний день существования магазина.</p>
<p><code>type: str, {'full', 'short', 'info'}</code> Тип вывода товаров в чеке <code>default: 'full'</code>
<p><code>loyalty: int, list</code>id клиента или список іd клиентов программы лояльности</p>
<p><code>only_loyalty: bool, default: False</code><br/>Если <code>True</code>, возвращает только чеки клиентов программы лояльности<code></code></p>
<p><b>Returns:</b></p>
<p>Возвращает список с чеками.</p>
           [
               {
               "receipt_id": <receipt_id>,
                "date": <receipt_datetime>,
               "cartitems": <cartitems>
               "total_price": <total_price>
               },
               ....
           ],
           де cartitems зависит от аргумента type.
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

<p>для <code>type = "info"</code> функция возвращает объект DataFrame в выгляде</p>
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
<p>В результате получили все чеки , которые включают продукты, принадлежащие категориям [50599, 50600], по магазинам [305, 306, 318, 321],за период с 2015.8.9 по 2015.9.9 в сокращенном виде.
   