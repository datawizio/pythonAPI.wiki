<h2 id="15-receipts">15. Ресурс <code>/receipts/</code> (Список чеків, Колекція)</h2>
<ul>
<li>Список чеків* (<code>receipts</code>) - це список касових чеків. Кожний чек включає в себе список товарних позицій. З допомогою ресурсу <code>/receipts/</code> можна отримати доступ до списку чеків, а також додавати нові чеки. </li>
</ul>
<h3 id="151">15.1. Структура чека</h3>
<h4 id="1511-receipts">15.1.1. Структура об'єкта <em>ЧЕК</em> (<code>RECEIPTS</code>):</h4>
<table>
<thead>
<tr>
<th align="left">Назва поля</th>
<th align="left">Тип поля</th>
<th>розмір</th>
<th>Обов'язково</th>
<th>Тільки читання</th>
<th>Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url цього об'єкта</td>
</tr>
<tr>
<td align="left"><code>date</code></td>
<td align="left">datetime</td>
<td>200</td>
<td>так</td>
<td>ні</td>
<td>дата і час реєстрації чека касовим апаратом</td>
</tr>
<tr>
<td align="left"><code>order_id</code></td>
<td align="left">рядок</td>
<td>200</td>
<td>так</td>
<td>ні</td>
<td>довільний ідентифікатор чека (унікальний у межах дня і касового терміналу, де був оплачений)</td>
</tr>
<tr>
<td align="left"><code>shop_id</code></td>
<td align="left">рядок</td>
<td>50</td>
<td>ні</td>
<td>так</td>
<td>ідентифікатор магазину (повинен відповідати <code>id</code> магазину з клієнтської  бухгалтерської програми)</td>
</tr>
<tr>
<td align="left"><code>shop_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url ідентифікатора магазину</td>
</tr>
<tr>
<td align="left"><code>terminal_id</code></td>
<td align="left">рядок</td>
<td>50</td>
<td>так</td>
<td>ні</td>
<td>ідентифікатор касового терміналу</td>
</tr>
<tr>
<td align="left"><code>terminal_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url ідентифікатора касового терміналу</td>
</tr>
<tr>
<td align="left"><code>loyalty_id</code></td>
<td align="left">рядок</td>
<td>50</td>
<td>ні</td>
<td>ні</td>
<td>ідентифікатор програми лояльності</td>
</tr>
<tr>
<td align="left"><code>loyalty_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url ідентифікатора програми лояльності</td>
</tr>
<tr>
<td align="left"><code>contractor_id</code></td>
<td align="left">рядок</td>
<td>50</td>
<td>ні</td>
<td>ні</td>
<td>ідентифікатор контрагента</td>
</tr>
<tr>
<td align="left"><code>contractor_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url ідентифікатора контрагента</td>
</tr>
<tr>
<td align="left"><code>cashier_id</code></td>
<td align="left">рядок</td>
<td>50</td>
<td>ні</td>
<td>ні</td>
<td>ідентифікатор касира</td>
</tr>
<tr>
<td align="left"><code>cashier_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url ідентифікатора касира</td>
</tr>
<tr>
<td align="left"><code>cartitems</code></td>
<td align="left">список</td>
<td></td>
<td>ні</td>
<td>ні</td>
<td>масив об'єктів типу <em>список позицій</em> (<code>cartitems</code>)</td>
</tr>
<tr>
<td align="left"><code>marker</code></td>
<td align="left">список</td>
<td></td>
<td>ні</td>
<td>ні</td>
<td>список міток чека</td>
</tr>
</tbody>
</table>
<h4 id="1512-cartitems">15.1.2. Структура об'єкта <em>ПОЗИЦІЯ В ЧЕКУ</em> (<code>CARTITEMS</code>):</h4>
<p>В кожному чеку міститься список з 0 і більше товарних позицій такої структури:</p>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th align="left">Тип поля</th>
<th>розмір</th>
<th>Обов'язково</th>
<th align="left">Тільки читання</th>
<th>Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td align="left">так</td>
<td>url цього об'єкта</td>
</tr>
<tr>
<td><code>order_no</code></td>
<td align="left">ціле</td>
<td></td>
<td>так</td>
<td align="left">ні</td>
<td>довільний номер товарної позиції в чеку (унікальне ціле число в межах даного чека)</td>
</tr>
<tr>
<td><code>product_id</code></td>
<td align="left">рядок</td>
<td>200</td>
<td>так</td>
<td align="left">ні</td>
<td>ідентифікатор товару з <em>Довідника по товарах</em> (див.[<code>/products/</code>])</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td align="left">так</td>
<td>url ідентифікатора товару</td>
</tr>
<tr>
<td><code>base_price</code></td>
<td align="left">число</td>
<td></td>
<td>ні</td>
<td align="left">ні</td>
<td>ціна товару без надання знижок</td>
</tr>
<tr>
<td><code>price</code></td>
<td align="left">число</td>
<td></td>
<td>ні</td>
<td align="left">ні</td>
<td>реальна ціна позиції (якщо це поле відсутнє, чи <code>price</code>*<code>qty</code> &lt;&gt; <code>total_price</code>, то вираховується, як <code>total_price</code>/<code>qty</code>)</td>
</tr>
<tr>
<td><code>qty</code></td>
<td align="left">число</td>
<td></td>
<td>так</td>
<td align="left">ні</td>
<td>кількість</td>
</tr>
<tr>
<td><code>total_price</code></td>
<td align="left">число</td>
<td></td>
<td>так</td>
<td align="left">ні</td>
<td>загальна вартість позиції (= ціна * кількість)</td>
</tr>
</tbody>
</table>
<h3 id="152">15.2. Доступні команди</h3>
<p>З ресурсом <code>/receipts/</code> підтримуються наступні команди: 
- <code>GET</code> - отримати одну сторінку колекції 
- <code>POST</code> - додати новий чек або список чеків
- <code>OPTIONS</code> - мета-інформація по структурі об'єкта 
- <code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді </p>
<h4 id="1521-get-receipts-">15.2.1. <code>GET /receipts/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/receipts/</code> </p>
<h5 id="">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) 
&nbsp;&nbsp;</li>
</ul>
<h5 id="_1">Параметри:</h5>
<ul>
<li><code>Format = json | api</code> - аналог вищевказаних суфіксів </li>
<li><code>Page_size = nn</code> - встановити розмір сторінки рівний <code>nn</code> об'єктів </li>
<li><code>Page = n</code> - завантажити сторінку <code>n</code> </li>
<li><code>Min_date = YYYY-MM-DD</code> - повертати тільки чеки з датою більше-рівне YYYY-MM-DD </li>
<li><code>Max_date = YYYY-MM-DD</code> - повертати тільки чеки з датою менше YYYY-MM-DD </li>
<li><code>Ordering = url | date | order_id</code> - сортувати по полю в сторону зростання</li>
<li><code>Ordering = -url | -date | order_id</code> - сортувати по полю в зворотному порядку </li>
</ul>
<h5 id="_2">Відповідь з сервера:</h5>
<p>Об'єкт "колекція" із чотирьох полів (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Приклад порожньої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/receipts/?max_date=0000-00-00</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 0, 
&nbsp;&nbsp;&nbsp;&nbsp; "next": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "results": [] 
} 
</code></pre>

<p>Приклад колекції із 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/receipts/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 362203, 
&nbsp;&nbsp;&nbsp;&nbsp; "next": "http://api.datawiz.io/api/v1/receipts/?page=2&amp;page_size=2", 
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "results": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810894/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "date": "2013-04-04T00: 00: 00", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "5281KASSA3",
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "markers": [], 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810894/cartitems/9873504/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "6316", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/6316/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "30.5625", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "0.1600", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "4.8900" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810894/cartitems/9875943/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "7561", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/7561/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "27.2619", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "0.3360", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "9.1600" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ] 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810895/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "date": "2013-04-04T00: 00: 00", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "5282KASSA3", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "markers": ["оптовий"],
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810895/cartitems/9445051/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "1292", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/1292/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "3.5400", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "1.0000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "3.5400" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810895/cartitems/9611714/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "11495", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/11495/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "12.5000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "1.0000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "12.5000" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810895/cartitems/10043536/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "10965", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/10965/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "3.8900", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "1.0000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "3.8900" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ] 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h5 id="_3">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записану в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "detail": "Not found" 
} 
</code></pre>

<h4 id="1522-post-receipts-">15.2.2. <code>POST /receipts/</code> - додати новий чек</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/receipts/?format=json</code> </p>
<h5 id="_4">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_5">Параметри:</h5>
<ul>
<li><code>Format = json</code> - взаємодіяти з сервером в форматі JSON </li>
<li><code>Format = api</code> - взаємодіяти з сервером в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="_6">Дані запиту:</h5>
<p>В запиті передається JSON-об'єкт, який описує чек. Важливі два поля: <code>date</code> i <code>order_id</code>. Поле <code>cartitems</code>, надає масив позицій не обов'язковий до заповнення (порожній чек). </p>
<p>Одночасно, в чеку можуть бути присутніми одна чи більше позицій (<code>cartitems</code>), в цьому випадку в кожній позиції повинні бути заповнені обов'язкові поля: ідентифікатор товару (<code>product_id</code>) з <em>Довідника по товарах</em> (див.ресурс /products /), кількість (<code>qty</code>) та загальна вартість позиції (<code>total_price</code>). Поле "Ціна товару" - опційна та вираховується як <code>total_price</code>/<code>qty</code>. 
Також, при неохідності, в чек можна додати одну або кілька міток (поле <code>marker</code>), які будуть використовуватися при аналітиці. Мітки створюються за допомогою ресурсу <a href="https://github.com/datawizio/pythonAPI/wiki/REST-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BC%D1%96%D1%82%D0%BE%D0%BA-%D1%87%D0%B5%D0%BA%D0%B0--receipt-markers-">Мітки чека</a>
</p>
<p>Приклад коректних запитів на додавання нового чека: 
<code>POST http://api.datawiz.io/api/v1/receipts/.json</code> - порожній чек (поле <code>cartitems</code> відсутнє) </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2014-06-06T00:00:00", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "1000" 
} 
</code></pre>

<p><code>POST http://api.datawiz.io/api/v1/receipts/.json</code> - порожній чек (поле <code>cartitems</code> присутній - порожній масив) </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2014-06-06T00:00:00", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "1000",
&nbsp;&nbsp;&nbsp;&nbsp; "marker": [], 
&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [] 
} 
</code></pre>

<p><code>POST http://api.datawiz.io/api/v1/receipts/.json</code> - чек з двома позиціями, помічений як оптовий </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2014-04-04T12:30:45", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "KASSA3-2222", 
&nbsp;&nbsp;&nbsp;&nbsp; "marker": ["bulk_marker_id"],
&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "6316", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "30.5625", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "0.1600", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "4.8900" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "7561", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "27.2619", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "0.3360", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "9.1600" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h5 id="_7">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 та знову створений об'єкт із заповненим полем <code>url</code>. </p>
<p>Приклад відповіді сервера: 
Створений порожній чек: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application / json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/receipts/2173120/ 
Allow: GET, POST, HEAD, OPTIONS 

{
&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/2173120/", 
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2014-07-03T10: 06: 30", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "TEST-RECEIPT-777", 
&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [] 
} 
</code></pre>

<p>Створений чек з 2 позиціями: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/receipts/2173121/ 
Allow: GET, POST, HEAD, OPTIONS 

{
&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/2173121/", 
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2014-07-03T10: 06: 30", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "TEST-RECEIPT-7777", 
&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/2173121/cartitems/10488145/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "6316", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/6316/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "30.5625", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "0.1600", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "4.8900" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/2173121/cartitems/10488144/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "7561", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/7561/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "27.2619", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "0.3360", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "9.1600" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h5 id="constraints">Обмеження (Constraints):</h5>
<ul>
<li>Не можна додати на сервер чек, якщо вже існує чек з таким самим <code>date</code>+<code>order_id</code> </li>
<li><code>total_price</code> повинен бути рівним <code>price</code>*<code>qty</code>. Якщо це не так, то поле <code>price</code> фіксується як <code>total_price</code>/<code>qty</code> </li>
</ul>
<h5 id="_8">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не визначеного поля, а всього об'єкту, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою * колекцію * (<em> масив </em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>order_id</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "This field is required." 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h4 id="1523-options-reseipts-">15.2.3. <code>OPTIONS /reseipts/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/receipts/</code> </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
&nbsp;&nbsp;&nbsp;&nbsp; "name": "Receipt List", 
&nbsp;&nbsp;&nbsp;&nbsp; "description": "", 
&nbsp;&nbsp;&nbsp;&nbsp; "renders": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "application/json", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "text/html" 
&nbsp;&nbsp;&nbsp;&nbsp; ], 
&nbsp;&nbsp;&nbsp;&nbsp; "parses": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "application / json", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "application / x-www-form-urlencoded", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "multipart / form-data" 
&nbsp;&nbsp;&nbsp;&nbsp; ], 
&nbsp;&nbsp;&nbsp;&nbsp; "actions": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "POST": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "field", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": true 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "date": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "datetime", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "order_id": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "string", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "max_length": 200 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; }
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "field", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "Url" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "string", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "Product id", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "max_length": 200 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "field", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "Product url" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "decimal", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "price" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "decimal", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "qty" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "decimal", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "total price" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp; } 
} 
</code></pre>

<h2 id="16-receiptsreceipt_id-">16. Ресурс <code>/receipts/{receipt_id}</code> - окремий чек *</h2>
<p>Скориставшись ресурсом <code>/receipts/{receipt_id}</code> можна отримати з сервера, модифікувати повністю чи частково, а також видалити вибраний чек. Для вибору потрібного чека необхідно зробити запит по адресу із поля <code>url</code> вибраного чека. Перелік існуючих чеків і їх ідентифікаторів можна отримати, скориставшись командою 'GET /receipts/' (детальніше див.розділ <em>"[2. Ресурс <code>/receipts/</code>(Список чеків, Колекція)]"</em>) </p>
<h3 id="161">16.1. Структура чека:</h3>
<h4 id="1611-receipts">16.1.1. Структура об'єкта <em>ЧЕК</em> (<code>RECEIPTS</code>):</h4>
<table>
<thead>
<tr>
<th align="left">Назва поля</th>
<th align="left">Тип поля</th>
<th>розмір</th>
<th>Обов'язково</th>
<th>Тільки читання</th>
<th>Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url цього об'єкта</td>
</tr>
<tr>
<td align="left"><code>date</code></td>
<td align="left">datetime</td>
<td>200</td>
<td>так</td>
<td>ні</td>
<td>дата і час реєстрації чека касовим апаратом</td>
</tr>
<tr>
<td align="left"><code>order_id</code></td>
<td align="left">рядок</td>
<td>200</td>
<td>так</td>
<td>ні</td>
<td>довільний ідентифікатор чека (унікальний у межах дня і касового терміналу, де був оплачений)</td>
</tr>
<tr>
<td align="left"><code>shop_id</code></td>
<td align="left">рядок</td>
<td>50</td>
<td>ні</td>
<td>так</td>
<td>ідентифікатор магазину (повинен відповідати <code>id</code> магазина із клієнтської  бухгалтерської програми)</td>
</tr>
<tr>
<td align="left"><code>shop_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url ідентифікатора магазину</td>
</tr>
<tr>
<td align="left"><code>terminal_id</code></td>
<td align="left">рядок</td>
<td>50</td>
<td>так</td>
<td>ні</td>
<td>ідентифікатор касового терміналу</td>
</tr>
<tr>
<td align="left"><code>terminal_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url ідентифікатора касового терміналу</td>
</tr>
<tr>
<td align="left"><code>loyalty_id</code></td>
<td align="left">рядок</td>
<td>50</td>
<td>ні</td>
<td>ні</td>
<td>ідентифікатор програми лояльності</td>
</tr>
<tr>
<td align="left"><code>loyalty_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url ідентифікатора програми лояльності</td>
</tr>
<tr>
<td align="left"><code>cashier_id</code></td>
<td align="left">рядок</td>
<td>50</td>
<td>ні</td>
<td>ні</td>
<td>ідентифікатор касира</td>
</tr>
<tr>
<td align="left"><code>cashier_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url ідентифікатора касира</td>
</tr>
<tr>
<td align="left"><code>marker</code></td>
<td align="left">список</td>
<td></td>
<td>ні</td>
<td>ні</td>
<td>список міток чека</td>
</tr>
<tr>
<td align="left"><code>cartitems</code></td>
<td align="left">список</td>
<td></td>
<td>ні</td>
<td>ні</td>
<td>масив об'єктів типу <em>список позицій</em> (<code>cartitems</code>)</td>
</tr>
</tbody>
</table>
<h4 id="1612-cartitems">16.1.2. Структура об'єкта * ПОЗИЦІЯ В ЧЕКУ * (<code>CARTITEMS</code>):</h4>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th align="left">Тип поля</th>
<th>розмір</th>
<th>Обов'язково</th>
<th align="left">Тільки читання</th>
<th>Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td align="left">так</td>
<td>url цього об'єкта</td>
</tr>
<tr>
<td><code>order_no</code></td>
<td align="left">ціле</td>
<td></td>
<td>так</td>
<td align="left">ні</td>
<td>довільний номер товарної позиції в чеку (унікальне ціле число в межах даного чека)</td>
</tr>
<tr>
<td><code>product_id</code></td>
<td align="left">рядок</td>
<td>200</td>
<td>так</td>
<td align="left">ні</td>
<td>ідентифікатор товару з <em>Довідника по товарах</em> (див.[<code>/products/</code>])</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td align="left">так</td>
<td>url ідентифікатора товару</td>
</tr>
<tr>
<td><code>base_price</code></td>
<td align="left">число</td>
<td></td>
<td>ні</td>
<td align="left">ні</td>
<td>ціна товару без надання знижок</td>
</tr>
<tr>
<td><code>price</code></td>
<td align="left">число</td>
<td></td>
<td>ні</td>
<td align="left">ні</td>
<td>реальна ціна позиції (якщо це поле відсутнє, чи <code>price</code>*<code>qty</code> &lt;&gt; <code>total_price</code>, то вираховується, як <code>total_price</code>/<code>qty</code>)</td>
</tr>
<tr>
<td><code>qty</code></td>
<td align="left">число</td>
<td></td>
<td>так</td>
<td align="left">ні</td>
<td>кількість</td>
</tr>
<tr>
<td><code>total_price</code></td>
<td align="left">число</td>
<td></td>
<td>так</td>
<td align="left">ні</td>
<td>загальна вартість позиції (= ціна * кількість)</td>
</tr>
</tbody>
</table>
<h3 id="162">16.2. Доступні команди:</h3>
<p>З ресурсом <code>/receipts/{receipt_id}</code> підтримують наступні команди: 
- <code>GET</code> - отримати чек, визначений з допомогою ідентифікатора {receipt_id} 
- <code>PUT</code> - * повністю * замінити чек на сервері новим 
- <code>PATCH</code> - змінити значення * окремих * полів об'єкта 
- <code>DELETE</code> - вилучити чек 
- <code>OPTIONS</code> - мета-інформація по структурі об'єкта
- <code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді </p>
<h4 id="1621-get-receiptsreceipt_id-receipt_id">16.2.1. <code>GET /receipts/{receipt_id}/</code> - отримати чек, визначений з допомогою ідентифікатора <code>{receipt_id}</code></h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/receipts/12345</code> - отримати чек з ідентифікатором <code>{receipt_id} = 12345</code> </p>
<h5 id="_9">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) 
&nbsp;&nbsp;</li>
</ul>
<h5 id="_10">Параметри:</h5>
<ul>
<li><code>format=json|api</code> - встановити формат даних. Аналог  вищевказаних суфіксів </li>
</ul>
<h5 id="_11">Відповідь з сервера:</h5>
<p>При відправлені на сервер команди <code>GET /receipts/{receipt_id}</code> з порожнім тілом запиту сервер повертає об'єкт заданої структури в форматі JSON чи повідомлення про помилку. </p>
<p>Наприклад, <code>GET http://api.datawiz.io/api/v1/receipts/1710900/.json</code>: </p>
<pre><code>HTTP 200 OK 
Content-Type: application / json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810900/", 
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2013-04-04T00: 00: 00", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "5287KASSA3", 
&nbsp;&nbsp;&nbsp;&nbsp; "markers": [],
&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810900/cartitems/10209184/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "8277", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/8277/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "2.9300", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "1.0000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "2.9300" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810900/cartitems/10318560/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "6212", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/6212/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "8.5000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "1.0000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "8.5000" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810900/cartitems/10374429/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "2966", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/2966/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "1.9800", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "1.0000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "1.9800" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h5 id="_12">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки серверу повертає відповідь з відповідним статусом, а також повідомленням про помилку, записану в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application / json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "detail": "Not found" 
} 
</code></pre>

<h4 id="1622-put-receiptsreceipts_id-">16.2.2. <code>PUT /receipts/{receipts_id}/</code> - * повністю * замінити об'єкт на сервері новим</h4>
<p>Вид команди: <code>PUT http://api.datawiz.io/api/v1/receipts/12345/.json</code> - замінити об'єкт з <code>{receipt_id}=12345</code> на інший</p>
<h5 id="_13">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_14">Параметри:</h5>
<ul>
<li><code>format=json</code> - взаємодіяти з сервером в форматі JSON</li>
<li><code>format=api</code> - взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="_15">Дані запиту</h5>
<p>В запиті передається JSON-об'єкт з новими значеннями чека. </p>
<p>Важливі два поля: <code>date</code> і <code>order_id</code>. Поле <code>cartitems</code>, являє собою масив позицій, не обов'язково для заповнення (порожній чек). </p>
<p>Одночасно, в чеку можуть бути присутніми одна чи більше позицій (<code>cartitems</code>), в цьому випадку у кожній позиції повинні бути заповненими обов'язкові поля: ідентифікатор товару (<code>product_id</code>) з * Довідника по товарах * (див. ресурс <code>/products/</code>), кількість (<code>qty</code>) і загальна вартість позиції (<code>total_price</code>). Поле "Ціна товару" - опційна та вираховується як <code>total_price</code>/<code>qty</code>. </p>
<p>Приклад запиту на заміну об'єкта в <em>Довідник по товарах</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/receipts/123456-TEST/.json</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2013-04-04T12: 30: 00", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "KASSA3-12345", 
&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "8277", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": 1.0000, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": 2.9300 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "6212", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": 1.0000, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": 8.5000 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "2966", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": 1.0000, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": 1.9800 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h5 id="_16">Відповідь сервера</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 і змінений об'єкт із заповненим полем <code>url</code>. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810900/", 
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2013-04-04T12: 30: 00", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "KASSA3-12345",
&nbsp;&nbsp;&nbsp;&nbsp; "markers": [],
&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810900/cartitems/10209184/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "8277", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/8277/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "2.9300", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "1.0000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "2.9300" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810900/cartitems/10318560/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "6212", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/6212/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "8.5000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "1.0000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "8.5000" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810900/cartitems/10374429/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": "2966", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": "http://api.datawiz.io/api/v1/products/2966/", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": "1.9800", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": "1.0000", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": "1.9800" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h5 id="constraints_1">Обмеження (Constraints)</h5>
<ul>
<li>Не можна додати на сервер чек, якщо вже існує чек з таким самим <code>date</code>+<code>order_id</code> </li>
<li><code>Total_price</code> повинен бути рівним <code>price</code>*<code>qty</code>. Якщо це не так, то поле <code>price</code> фіксується як <code>total_price</code>/<code>qty</code> </li>
</ul>
<h5 id="_17">Повідомлення про помилку</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА: Кожне повідомлення про помилку являє собою * колекцію * (<em> масив </em>) рядкових символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>order_id</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "This field is required." 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h4 id="1623-patchreseiptsreseipts_id-">16.2.3. <code>PATCH/reseipts/{reseipts_id}/</code> - змінити значення *окремих* полів об'єкта</h4>
<p>Команда <code>PATCH</code> використовується, якщо потрібно змінити окремі поля об'єкта. Команда <code>PATCH</code> у всьому схожа на команду <code>PUT</code>, тільки в ній можна вказувати не всі об'єкти, а тільки ті поля, які необхідно змінити. </p>
<p>Вид команди: <code>PATCH http://api.datawiz.io/api/v1/receipts/12345/.json</code> - замінити окремі поля об'єкта з <code>receipt_id = 12345</code> на інші</p>
<h5 id="_18">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_19">Параметри:</h5>
<ul>
<li><code>format=json</code> - взаємодіяти з сервером в форматі JSON</li>
<li><code>format=api</code> - взаємодіяти з сервером в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="_20">Дані запиту</h5>
<p>В запиті передається JSON-об'єкт з новим значенням <em>окремих</em> полів об'єкта </p>
<p>Важливі два поля: <code>date</code> i <code>order_id</code>. Поле <code>cartitems</code>, яке являє собою масив позицій, не обов'язкових до заповнення (порожній чек). 
Одночасно, в чеку можуть бути присутніми одна чи більше позицій (<code>cartitems</code>), в цьому випадку в кожній позиції повинні бути заповнені обов'язкові поля: ідентифікатор товару(<code>product_id</code>) з * Довідника по товарах *(див.ресурс /products/), кількість (<code>qty</code>) і загальна вартість позиції (<code>total_price</code>). Поле "Ціна товару" - опційна та вираховується як <code>total_price</code>/<code>qty</code>. </p>
<p>ПРИМІТКА! Поле <code>cartitems</code> сприймається як єдиний нероздільний об'єкт. Таким чином дана команда не має можливості змінити окрему позицію, додати одну чи видалити, а тільки повністю видалити всі існуючі позиції по чеку і додати всі нові. Якщо виникає необхідність модифікувати позиції в чеку (додавати, модифікувати, видаляти), - скористайтесь ресурсом <code>/receipt/{receipt_id}/cartitems/</code> </p>
<p>Приклад запиту на заміну значення поля <code>date</code> для чека з <code>{receipt_id}=123456</code>: </p>
<p><code>PUT http: //api.datawiz.io/api/v1/receipts/123456/.json</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2013-04-04T12: 30: 00" 
} 
</code></pre>

<h5 id="_21">Відповідь сервера</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 і змінений об'єкт із заповненим полем <code>url</code>. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application / json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/123456/", 
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2013-04-04T12:30:00", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "RECEIPT-777", 
&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [] 
} 
</code></pre>

<h5 id="constraints_2">Обмеження (Constraints)</h5>
<p>При заміні не можна вказувати інший <code>receipt_id</code>, якщо вже існує об'єкт з таким самим <code>receipt_id</code> </p>
<ul>
<li>При заміні не можна вказувати інші <code>date</code> та <code>order_id</code>, якщо вже існує чек з такими самими <code>date</code>+<code>order_id</code> </li>
<li><code>total_price</code> повинен бути рівним <code>price</code>*<code>qty</code>. Якщо це не так, то поле <code>price</code> фіксується як <code>total_price</code>/<code>qty</code> </li>
</ul>
<h5 id="_22">Повідомлення про помилку</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА: Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>qty</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {}, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {}, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "Quantity can not be empty or zero" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ] 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h4 id="1624-delete-reseiptsreseipts_id-">16.2.4. <code>DELETE /reseipts/{reseipts_id}/</code> - вилучити чек</h4>
<p>Команда <code>DELETE</code> використовується для вилучення вказаного чека </p>
<p>Вид команди: <code>DELETE http://api.datawiz.io/api/v1/receipts/12345/</code> - вилучити чек з <code>receipt_id = 12345</code> </p>
<h5 id="_23">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_24">Параметри:</h5>
<ul>
<li><code>format = json</code> - взаємодіяти з сервером в форматі JSON</li>
<li><code>format = api</code> - взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="_25">Дані запиту</h5>
<p>В запиті нічого передавати не потрібно </p>
<h5 id="_26">Відповідь сервера</h5>
<p>При коректній обробці запиту сервер повертає код статусу 204 NO CONTENT </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 204 NO CONTENT 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 
</code></pre>

<h5 id="constraints_3">Обмеження (Constraints)</h5>
<ul>
<li>Ні</li>
</ul>
<h5 id="_27">Повідомлення про помилку</h5>
<p>У випадку виникнення помилки серверу повертає відповідь з відповідним статусом, а також повідомленням про помилку, записану в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "detail": "Not found" 
} 
</code></pre>

<h4 id="1625options-reseiptsreseipts_id-">16.2.5.<code>OPTIONS /reseipts/{reseipts_id}/</code>- мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/receipts/123456-NEW-ID/</code> </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "name": "Receipt Instance", 
&nbsp;&nbsp;&nbsp;&nbsp; "description": "this is my second text \ naaaaa", 
&nbsp;&nbsp;&nbsp;&nbsp; "renders": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "application/json", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "text/html" 
&nbsp;&nbsp;&nbsp;&nbsp; ], 
&nbsp;&nbsp;&nbsp;&nbsp; "parses": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "application/json", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "application/x-www-form-urlencoded", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "multipart / form-data" 
&nbsp;&nbsp;&nbsp;&nbsp; ], 
&nbsp;&nbsp;&nbsp;&nbsp; "actions": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "PUT": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "field", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": true 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "date": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "datetime", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "order_id": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "string", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "max_length": 200 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "url": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "field", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "Url" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_id": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "string", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "Product id", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "max_length": 200 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "product_url": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "field", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "Product url" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "price": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "decimal", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "Price" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "qty": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "decimal", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "qty" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "total_price": {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "decimal", 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "required": true, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "read_only": false, 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "label": "total price" 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; } 
&nbsp;&nbsp;&nbsp;&nbsp; }
} 
</code></pre>