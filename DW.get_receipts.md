<h3>get_receipts &#8211; Повертає інформацію по чеках.</h3>
<p><i>Показує список товарів у кожному чеку,найменування та вартість товару в кожному окремому чеку,загальну суму покупки та час її здійснення зафіксовану на кожному чеку із масиву вибраного для аналізу.</i></p>
<p><b>Parameters:</b></p>
<p><li><code>products: int,list</code> id товару, або список з id по яких буде робитися вибірка.</li></p>
<p><li><code>shops: int,list</code> id магазину, або список з id по яких буде робитися вибірка.
<p><li><code>weekday:  int {понеділок - 0, неділя - 6}</code> день тижня по якому буде робитися вибірка.</li></p>
<p><li><code>date_from: datetime</code> початкова дата вибірки.</li></p>
<p><li><code>date_to: datetime</code> кінцева дата вибірки.</li></p>
<p>Якщо проміжок <code>[date_from, date_to]</code> не заданий, вибірка буде за весь час існування магазину.</p>
<p>Якщо ж заданий тільки один з параметрів то замість іншого буде використанно перший або останій день відповідно існування магазину.</p>
<p><code>type: str, {'full', 'short'}</code> Тип виводу продуктів в чеку <code>default: 'full'</code>
<p><b>Returns:</b></p>
<p>Повертає список з чеками</p>
           [
               {
               "receipt_id": <receipt_id>,
                "date": <receipt_datetime>,
               "cartitems": <cartitems>
               "total_price": <total_price>
               },
               ....
           ],
           де cartitems залежить від аргумента type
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
               [<product1_id>, <product2_id>, ... , <productN_id>]
<p><b>Examples:</b></p>
       -------------------
       dw = datawiz.DW()
       dw.get_receipts(categories = [50599, 50600],
               shops = [305, 306, 318, 321],
               date_from = datetime.date(2015, 8, 9),
               date_to = datetime.date(2015, 9, 9),
               type = "short")
           Отримати всі чеки які включають продукти, що належать категоріям [50599, 50600],
           по магазинах [305, 306, 318, 321]
           за період з 2015, 8, 9  - 2015, 9, 9 в скороченому вигляді
   