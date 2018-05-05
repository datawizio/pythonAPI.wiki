<h2 id="15-receipts">15. Ресурс <code>/receipts/</code> (Список чеков, Коллекция)</h2>
<ul>
<li>Список чеков * (<code>receipts</code>) - это список кассовых чеков. Каждый чек включает в себя список товарных позиций. С помощью ресурса <code>/receipts/</code> можно получить доступ к списку чеков, а также добавлять новые чеки. </li>
</ul>
<h3 id="151">15.1. Структура чека</h3>
<h4 id="1511-receipts">15.1.1. Структура объекта <em>ЧЕК</em> (<code>RECEIPTS</code>):</h4>
<table>
<thead>
<tr>
<th align="left">Название поля</th>
<th align="left">Тип поля</th>
<th>размер</th>
<th>Обязательное</th>
<th>Только чтение</th>
<th>Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>url этого объекта</td>
</tr>
<tr>
<td align="left"><code>date</code></td>
<td align="left">datetime</td>
<td>200</td>
<td>да</td>
<td>нет</td>
<td>дата и время регистрации чека кассовым аппаратом</td>
</tr>
<tr>
<td align="left"><code>order_id</code></td>
<td align="left">строка</td>
<td>200</td>
<td>да</td>
<td>нет</td>
<td>произвольный идентификатор чека (уникальный в пределах дня и кассового терминала, где был оплачен)</td>
</tr>
<tr>
<td align="left"><code>shop_id</code></td>
<td align="left">строка</td>
<td>50</td>
<td>нет</td>
<td>да</td>
<td>идентификатор магазина (должен соответствовать <code>id</code> магазина с клиентской бухгалтерской программы)</td>
</tr>
<tr>
<td align="left"><code>shop_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>url идентификатора магазина</td>
</tr>
<tr>
<td align="left"><code>terminal_id</code></td>
<td align="left">строка</td>
<td>50</td>
<td>да</td>
<td>нет</td>
<td>идентификатор кассового терминала</td>
</tr>
<tr>
<td align="left"><code>terminal_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>url идентификатора кассового терминала</td>
</tr>
<tr>
<td align="left"><code>loyalty_id</code></td>
<td align="left">строка</td>
<td>50</td>
<td>нет</td>
<td>нет</td>
<td>идентификатор программы лояльности</td>
</tr>
<tr>
<td align="left"><code>loyalty_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>url идентификатора программы лояльности</td>
</tr>
<tr>
<td align="left"><code>contractor_id</code></td>
<td align="left">строка</td>
<td>50</td>
<td>нет</td>
<td>нет</td>
<td>идентификатор контрагента</td>
</tr>
<tr>
<td align="left"><code>contractor_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>url идентификатора контрагента</td>
</tr>
<tr>
<td align="left"><code>cashier_id</code></td>
<td align="left">строка</td>
<td>50</td>
<td>нет</td>
<td>нет</td>
<td>идентификатор кассира</td>
</tr>
<tr>
<td align="left"><code>cashier_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>url идентификатора кассира</td>
</tr>
<tr>
<td align="left"><code>cartitems</code></td>
<td align="left">список</td>
<td></td>
<td>нет</td>
<td>нет</td>
<td>массив объектов типа <em>список позиций</em> (<code>cartitems</code>)</td>
</tr>
</tbody>
</table>
<h4 id="1512-cartitems">15.1.2. Структура объекта <em>ПОЗИЦИЯ В ЧЕКЕ</em> (<code>CARTITEMS</code>):</h4>
<p>В каждом чеке содержится список с 0 и более товарных позиций такой структуры:</p>
<table>
<thead>
<tr>
<th>Название поля</th>
<th align="left">Тип поля</th>
<th>размер</th>
<th>Обязательное</th>
<th align="left">Только чтение</th>
<th>Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td align="left">да</td>
<td>url этого объекта</td>
</tr>
<tr>
<td><code>order_no</code></td>
<td align="left">целое</td>
<td></td>
<td>да</td>
<td align="left">нет</td>
<td>произвольный номер товарной позиции в чеке (уникальное целое число в пределах данного чека)</td>
</tr>
<tr>
<td><code>product_id</code></td>
<td align="left">строка</td>
<td>200</td>
<td>да</td>
<td align="left">нет</td>
<td>идентификатор товара с <em>Справочника по товарам</em> (см.[<code>/products/</code>])</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td align="left">да</td>
<td>url идентификатора товара</td>
</tr>
<tr>
<td><code>base_price</code></td>
<td align="left">число</td>
<td></td>
<td>нет</td>
<td align="left">нет</td>
<td>цена товара без предоставления скидок</td>
</tr>
<tr>
<td><code>price</code></td>
<td align="left">число</td>
<td></td>
<td>нет</td>
<td align="left">нет</td>
<td>реальная цена позиции (если это поле отсутствует, или <code>price</code>*<code>qty</code> &lt;&gt; <code>total_price</code>, то вычисляется, как <code>total_price</code>/<code>qty</code>)</td>
</tr>
<tr>
<td><code>original_price</code></td>
<td align="left">число</td>
<td></td>
<td>нет</td>
<td align="left">нет</td>
<td>себестоимость позиции</td>
</tr>
<tr>
<td><code>qty</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td align="left">нет</td>
<td>количество</td>
</tr>
<tr>
<td><code>total_price</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td align="left">нет</td>
<td>общая стоимость позиции (= цена * количество)</td>
</tr>
</tbody>
</table>
<h3 id="152">15.2. Доступные команды</h3>
<p>С ресурсом <code>/receipts/</code> поддерживаются следующие команды: 
- <code>GET</code> - получить одну страницу коллекции 
- <code>POST</code> - добавить новый чек либо список чеков
- <code>OPTIONS</code> - мета-информация по структуре объекта 
- <code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </p>
<h4 id="1521-get-receipts-">15.2.1. <code>GET /receipts/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/receipts/</code> </p>
<h5 id="">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая площадка) 
&nbsp;&nbsp;</li>
</ul>
<h5 id="_1">Параметры:</h5>
<ul>
<li><code>Format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>Page_size = nn</code> - установить размер страницы равен <code>nn</code> объектов </li>
<li><code>Page = n</code> - скачать страницу <code>n</code> </li>
<li><code>Min_date = YYYY-MM-DD</code> - возвращать только чеки с датой большей-ровной YYYY-MM-DD </li>
<li><code>Max_date = YYYY-MM-DD</code> - возвращать только чеки с датой меньше YYYY-MM-DD </li>
<li><code>Ordering = url | date | order_id</code> - сортировать по полю в сторону роста </li>
<li><code>Ordering = -url | -date | order_id</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="_2">Ответ с сервера:</h5>
<p>Объект "коллекция" из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/receipts/?max_date=0000-00-00</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 0, 
&nbsp;&nbsp;&nbsp;&nbsp; "next": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "results": [] 
} 
</code></pre>

<p>Пример коллекции из 2-х элементов: 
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

<h5 id="_3">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанную в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "detail": "Not found" 
} 
</code></pre>

<h4 id="1522-post-receipts-">15.2.2. <code>POST /receipts/</code> - добавить новый чек</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/receipts/?format=json</code> </p>
<h5 id="_4">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_5">Параметры:</h5>
<ul>
<li><code>Format = json</code> - взаимодействовать с сервером в формате JSON </li>
<li><code>Format = api</code> - взаимодействовать с сервером в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="_6">Данные запроса:</h5>
<p>В запросе передается JSON-объект, который описывает чек. Важны два поля: <code>date</code> i <code>order_id</code>. Поле <code>cartitems</code>, представляющее собой массив позиций не обязательно к заполнению (пустой чек). </p>
<p>Одновременно, в чеке могут присутствовать одна или более позиций (<code>cartitems</code>), в этом случае в каждой позиции должны быть заполнены обязательные поля: идентификатор товара (<code>product_id</code>) с <em>Справочника по товарам</em> (см.ресурс /products /), количество (<code>qty</code>) и общая стоимость позиции (<code>total_price</code>). Поле "Цена товара" - опционное и исчисляется как <code>total_price</code>/<code>qty</code>. </p>
<p>Пример корректных запросов на добавление нового чека: 
<code>POST http://api.datawiz.io/api/v1/receipts/.json</code> - пустой чек (поле <code>cartitems</code> отсутствует) </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2014-06-06T00:00:00", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "1000" 
} 
</code></pre>

<p><code>POST http://api.datawiz.io/api/v1/receipts/.json</code> - пустой чек (поле <code>cartitems</code> присутствует - пустой массив) </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2014-06-06T00:00:00", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "1000", 
&nbsp;&nbsp;&nbsp;&nbsp; "cartitems": [] 
} 
</code></pre>

<p><code>POST http://api.datawiz.io/api/v1/receipts/.json</code> - чек с двумя позициями </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2014-04-04T12:30:45", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "KASSA3-2222", 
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

<h5 id="_7">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и вновь созданный объект с заполненным полем <code>url</code>. </p>
<p>Пример ответа сервера: 
Создан пустой чек: </p>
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

<p>Создан чек с 2 позициями: </p>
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

<h5 id="constraints">Ограничение (Constraints):</h5>
<ul>
<li>Нельзя добавить на сервер чек, если уже существует чек с таким же самым <code>date</code>+<code>order_id</code> </li>
<li><code>total_price</code> должен равняться <code>price</code>*<code>qty</code>. Если это не так, то поле <code>price</code> фиксируется как <code>total_price</code>/<code>qty</code> </li>
</ul>
<h5 id="_8">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой * коллекцию * (<em> массив </em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>order_id</code> передано пустым): </p>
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

<h4 id="1523-options-reseipts-">15.2.3. <code>OPTIONS /reseipts/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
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

<h2 id="16-receiptsreceipt_id-">16. Ресурс <code>/receipts/{receipt_id}</code> - отдельный чек *</h2>
<p>Воспользовавшись ресурсом <code>/receipts/{receipt_id}</code> можно загружать с сервера, модифицировать полностью и частично, а также изъять выбранный чек. Для выбора нужного чека необходимо сделать запрос по адресу из поля <code>url</code> избранное чека. Перечень существующих чеков и их идентификаторов можно получить, воспользовавшись командой 'GET /receipts/' (подробнее см.раздел <em>"[2. Ресурс <code>/receipts/</code>(Список чеков, Коллекция)]"</em>) </p>
<h3 id="161">16.1. Структура чека:</h3>
<h4 id="1611-receipts">16.1.1. Структура объекта <em>ЧЕК</em> (<code>RECEIPTS</code>):</h4>
<table>
<thead>
<tr>
<th align="left">Название поля</th>
<th align="left">Тип поля</th>
<th>размер</th>
<th>Обязательное</th>
<th>Только чтение</th>
<th>Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>url этого объекта</td>
</tr>
<tr>
<td align="left"><code>date</code></td>
<td align="left">datetime</td>
<td>200</td>
<td>да</td>
<td>нет</td>
<td>дата и время регистрации чека кассовым аппаратом</td>
</tr>
<tr>
<td align="left"><code>order_id</code></td>
<td align="left">строка</td>
<td>200</td>
<td>да</td>
<td>нет</td>
<td>произвольный идентификатор чека (уникальный в пределах дня и кассового терминала, где был оплачен)</td>
</tr>
<tr>
<td align="left"><code>shop_id</code></td>
<td align="left">строка</td>
<td>50</td>
<td>нет</td>
<td>да</td>
<td>идентификатор магазина (должен соответствовать <code>id</code> магазина с клиентской бухгалтерской программы)</td>
</tr>
<tr>
<td align="left"><code>shop_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>url идентификатора магазина</td>
</tr>
<tr>
<td align="left"><code>terminal_id</code></td>
<td align="left">строка</td>
<td>50</td>
<td>да</td>
<td>нет</td>
<td>идентификатор кассового терминала</td>
</tr>
<tr>
<td align="left"><code>terminal_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>url идентификатора кассового терминала</td>
</tr>
<tr>
<td align="left"><code>loyalty_id</code></td>
<td align="left">строка</td>
<td>50</td>
<td>нет</td>
<td>нет</td>
<td>идентификатор программы лояльности</td>
</tr>
<tr>
<td align="left"><code>loyalty_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>url идентификатора программы лояльности</td>
</tr>
<tr>
<td align="left"><code>cashier_id</code></td>
<td align="left">строка</td>
<td>50</td>
<td>нет</td>
<td>нет</td>
<td>идентификатор кассира</td>
</tr>
<tr>
<td align="left"><code>cashier_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>url идентификатора кассира</td>
</tr>
<tr>
<td align="left"><code>cartitems</code></td>
<td align="left">список</td>
<td></td>
<td>нет</td>
<td>нет</td>
<td>массив объектов типа <em>список позиций</em> (<code>cartitems</code>)</td>
</tr>
</tbody>
</table>
<h4 id="1612-cartitems">16.1.2. Структура объекта * ПОЗИЦИЯ В ЧЕКЕ * (<code>CARTITEMS</code>):</h4>
<table>
<thead>
<tr>
<th>Название поля</th>
<th align="left">Тип поля</th>
<th>размер</th>
<th>Обязательное</th>
<th align="left">Только чтение</th>
<th>Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td align="left">да</td>
<td>url этого объекта</td>
</tr>
<tr>
<td><code>order_no</code></td>
<td align="left">целое</td>
<td></td>
<td>да</td>
<td align="left">нет</td>
<td>произвольный номер товарной позиции в чеке (уникальное целое число в пределах данного чека)</td>
</tr>
<tr>
<td><code>product_id</code></td>
<td align="left">строка</td>
<td>200</td>
<td>да</td>
<td align="left">нет</td>
<td>идентификатор товара с <em>Справочника по товарам</em> (см.[<code>/products/</code>])</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td align="left">да</td>
<td>url идентификатора товара</td>
</tr>
<tr>
<td><code>base_price</code></td>
<td align="left">число</td>
<td></td>
<td>нет</td>
<td align="left">нет</td>
<td>цена товара без предоставления скидок</td>
</tr>
<tr>
<td><code>price</code></td>
<td align="left">число</td>
<td></td>
<td>нет</td>
<td align="left">нет</td>
<td>реальная цена позиции (если это поле отсутствует, или <code>price</code>*<code>qty</code> &lt;&gt; <code>total_price</code>, то вычисляется, как <code>total_price</code>/<code>qty</code>)</td>
</tr>
<tr>
<td><code>qty</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td align="left">нет</td>
<td>количество</td>
</tr>
<tr>
<td><code>total_price</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td align="left">нет</td>
<td>общая стоимость позиции (= цена * количество)</td>
</tr>
</tbody>
</table>
<h3 id="162">16.2. Доступные команды:</h3>
<p>С ресурсом <code>/receipts/{receipt_id}</code> поддерживаются следующие команды: 
- <code>GET</code> - получить чек, определенный с помощью идентификатора {receipt_id} 
- <code>PUT</code> - * полностью * заменить чек на сервере новым 
- <code>PATCH</code> - изменить значение * отдельных * полей объекта 
- <code>DELETE</code> - изъять чек 
- <code>OPTIONS</code> - мета-информация по структуре объекта 
- <code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </p>
<h4 id="1621-get-receiptsreceipt_id-receipt_id">16.2.1. <code>GET /receipts/{receipt_id}/</code> - получить чек, определенный с помощью идентификатора <code>{receipt_id}</code></h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/receipts/12345</code> - получить чек с идентификатором <code>{receipt_id} = 12345</code> </p>
<h5 id="_9">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая площадка) 
&nbsp;&nbsp;</li>
</ul>
<h5 id="_10">Параметры:</h5>
<ul>
<li><code>format=json|api</code> - установить формат данных. Аналог вышеуказанных суффиксов </li>
</ul>
<h5 id="_11">Ответ с сервера:</h5>
<p>При отправке на сервер команды <code>GET /receipts/{receipt_id}</code> с пустым телом запроса сервер возвращает объект заданной структуры в формате JSON или сообщение об ошибке. </p>
<p>Например, <code>GET http://api.datawiz.io/api/v1/receipts/1710900/.json</code>: </p>
<pre><code>HTTP 200 OK 
Content-Type: application / json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810900/", 
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2013-04-04T00: 00: 00", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "5287KASSA3", 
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

<h5 id="_12">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application / json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "detail": "Not found" 
} 
</code></pre>

<h4 id="1622-put-receiptsreceipts_id-">16.2.2. <code>PUT /receipts/{receipts_id}/</code> - * полностью * заменить объект на сервере новым</h4>
<p>Вид команды: <code>PUT http://api.datawiz.io/api/v1/receipts/12345/.json</code> - заменить объект с <code>{receipt_id}=12345</code> на другой </p>
<h5 id="_13">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_14">Параметры:</h5>
<ul>
<li><code>format=json</code> - взаимодействовать с сервером в формате JSON</li>
<li><code>format=api</code> - взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="_15">Данные запроса</h5>
<p>В запросе передается JSON-объект с новыми значениями чека. </p>
<p>Важны два поля: <code>date</code> и <code>order_id</code>. Поле <code>cartitems</code>, представляющее собой массив позиций, не обязательно к заполнению (пустой чек). </p>
<p>Одновременно, в чеке могут присутствовать одна или более позиций (<code>cartitems</code>), в этом случае в каждой позиции должны быть заполнены обязательные поля: идентификатор товара (<code>product_id</code>) с * Справочника по товарам * (см. ресурс <code>/products/</code>), количество (<code>qty</code>) и общая стоимость позиции (<code>total_price</code>). Поле "Цена товара" - опционное и исчисляется как <code>total_price</code>/<code>qty</code>. </p>
<p>Пример запроса на замену объекта в <em>Справочник по товарам</em>: </p>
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

<h5 id="_16">Ответ сервера</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и изменен объект с заполненными полем <code>url</code>. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "url": "http://api.datawiz.io/api/v1/receipts/1810900/", 
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2013-04-04T12: 30: 00", 
&nbsp;&nbsp;&nbsp;&nbsp; "order_id": "KASSA3-12345", 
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

<h5 id="constraints_1">Ограничение (Constraints)</h5>
<ul>
<li>Нельзя добавить на сервер чек, если уже существует чек с таким же самым <code>date</code>+<code>order_id</code> </li>
<li><code>Total_price</code> должен равняться <code>price</code>*<code>qty</code>. Если это не так, то поле <code>price</code> фиксируется как <code>total_price</code>/<code>qty</code> </li>
</ul>
<h5 id="_17">Сообщение об ошибке</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ: Каждое сообщение об ошибке представляет собой * коллекцию * (<em> массив </em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>order_id</code> передано пустым): </p>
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

<h4 id="1623-patchreseiptsreseipts_id-">16.2.3. <code>PATCH/reseipts/{reseipts_id}/</code> - изменить значение * отдельных * полей объекта</h4>
<p>Команда <code>PATCH</code> используется, если нужно изменить отдельные поля объекта. Команда <code>PATCH</code> во всем похожа на команду <code>PUT</code>, только в ней можно указывать не все объекты, а только те поля, которые необходимо изменить. </p>
<p>Вид команды: <code>PATCH http://api.datawiz.io/api/v1/receipts/12345/.json</code> - заменить отдельные поля объекта с <code>receipt_id = 12345</code> на другие </p>
<h5 id="_18">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_19">Параметры:</h5>
<ul>
<li><code>format=json</code> - взаимодействовать с сервером в формате JSON</li>
<li><code>format=api</code> - взаимодействовать с сервером в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="_20">Данные запроса</h5>
<p>В запросе передается JSON-объект с новым значением <em>отдельных</em> полей объекта </p>
<p>Важны два поля: <code>date</code> i <code>order_id</code>. Поле <code>cartitems</code>, представляющее собой массив позиций, не обязательно к заполнению (пустой чек). 
Одновременно, в чеке могут присутствовать одна или более позиций (<code>cartitems</code>), в этом случае в каждой позиции должны быть заполнены обязательные поля: идентификатор товара (<code>product_id</code>) с * Справочника по товарам *(див.ресурс /products/), количество (<code>qty</code>) и общая стоимость позиции (<code>total_price</code>). Поле "Цена товара" - опционное и исчисляется как <code>total_price</code>/<code>qty</code>. </p>
<p>ПРИМЕЧАНИЕ! Поле <code>cartitems</code> воспринимается как единый нераздельный объект. Таким образом данной командой нет возможности изменить отдельную позицию, добавить одну или удалить, а только полностью удалить все существующие позиции по чеку и добавить все новые. Если возникает необходимость модифицировать позиции в чеке (добавлять, модифицировать, удалять), - воспользуйтесь ресурсом <code>/receipt/{receipt_id}/cartitems/</code> </p>
<p>Пример запроса на замену значения поля <code>date</code> для чека с <code>{receipt_id}=123456</code>: </p>
<p><code>PUT http: //api.datawiz.io/api/v1/receipts/123456/.json</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "date": "2013-04-04T12: 30: 00" 
} 
</code></pre>

<h5 id="_21">Ответ сервера</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и изменен объект с заполненным полем <code>url</code>. </p>
<p>Пример ответа сервера: </p>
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

<h5 id="constraints_2">Ограничение (Constraints)</h5>
<p>При замене нельзя указывать другой <code>receipt_id</code>, если уже существует объект с таким же <code>receipt_id</code> </p>
<ul>
<li>При замене нельзя указывать другие <code>date</code> и <code>order_id</code>, если уже существует чек с такими же самым <code>date</code>+<code>order_id</code> </li>
<li><code>total_price</code> должен равняться <code>price</code>*<code>qty</code>. Если это не так, то поле <code>price</code> фиксируется как <code>total_price</code>/<code>qty</code> </li>
</ul>
<h5 id="_22">Сообщение об ошибке</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ: Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>qty</code> передано пустым): </p>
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

<h4 id="1624-delete-reseiptsreseipts_id-">16.2.4. <code>DELETE /reseipts/{reseipts_id}/</code> - изъять чек</h4>
<p>Команда <code>DELETE</code> используется для изъятия указанного чека </p>
<p>Вид команды: <code>DELETE http://api.datawiz.io/api/v1/receipts/12345/</code> - изъять чек с <code>receipt_id = 12345</code> </p>
<h5 id="_23">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_24">Параметры:</h5>
<ul>
<li><code>format = json</code> - взаимодействовать с сервером в формате JSON</li>
<li><code>format = api</code> - взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="_25">Данные запроса</h5>
<p>В запросе ничего передавать не нужно </p>
<h5 id="_26">Ответ сервера</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 204 NO CONTENT </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 204 NO CONTENT 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 
</code></pre>

<h5 id="constraints_3">Ограничение (Constraints)</h5>
<ul>
<li>Нет </li>
</ul>
<h5 id="_27">Сообщение об ошибке</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "detail": "Not found" 
} 
</code></pre>

<h4 id="1625options-reseiptsreseipts_id-">16.2.5.<code>OPTIONS /reseipts/{reseipts_id}/</code>- мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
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