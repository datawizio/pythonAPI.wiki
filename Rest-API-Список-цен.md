</code></pre><h2 id="17-prices-">17. Ресурс <code>/date-prices/</code> (<em>Список цен</em>, Коллекция, Только для чтения)</h2>
<p><em>Список цен</em> - это список цен товаров магазинов сети клиента. С помощью ресурса <code>/date-prices/</code> можно получить доступ к списку цен на товари магазинов. А также добавлять новые цены</p>
<h3 id="17-1-prices-">17.1. Структура объекта Prices:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th style="text-align:center">размер</th>
<th style="text-align:center">Обязательное</th>
<th style="text-align:center">Только чтение</th>
<th style="text-align:left">Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td style="text-align:center">да</td>
<td style="text-align:left">должен соответствовать <code>id</code> магазина с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>product_id</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">должен соответствовать <code>id</code> товара с клиентской бухгалтерской программы</td>
</tr>
<tr>
<td><code>date</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">да</td>
<td style="text-align:left">дата</td>
</tr>
<tr>
<td><code>original_price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">цена без наценки</td>
</tr>
<tr>
<td><code>price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">цена</td>
</tr>
</tbody>
</table>
<h3 id="17-2-">17.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/date-prices/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - загрузить информацию по ценах </li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="17-2-1-get-prices-">17.2.1. <code>GET /date-prices/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/date-prices</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>page_size = nn</code> - установить размер страницы равен <code>nn</code> объектов </li>
<li><code>page = n</code> - загрузить страницу <code>n</code> </li>
<li><code>search = text</code> - отображать только объекты, в поле <code>name</code> которых найдено &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering = -name | -identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>Объект &quot;коллекция&quot; состоит из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/date-prices/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/date-prices/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 11, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/date-prices/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;shop_id&quot;: &quot;3&quot;, 
            &quot;product_id&quot;: &quot;6313&quot;
            &quot;date&quot;: &quot;2016-06-07&quot; 
            &quot;original_price&quot;: &quot;49.6600&quot;         
            &quot;price&quot;: &quot;0.00&quot;
        }, 
        {
            &quot;shop_id&quot;: &quot;3&quot;, 
            &quot;product_id&quot;: &quot;6314&quot;
            &quot;date&quot;: &quot;2016-06-07&quot; 
            &quot;original_price&quot;: &quot;21.9000&quot;         
            &quot;price&quot;: &quot;0.00&quot;
        }
    ]
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанное в ключе <code>detail</code> и/или в поле <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre>
<h4 id="17-2-2">17.2.2 <code>POST /date-prices/</code> - добавить один или несколько цен</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/date-prices/?format=json</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>


<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает новую цену товара. Важны все поля: <code>product_id</code>, <code>shop_id</code>, <code>date</code>, <code>original_price</code> і <code>price</code>. Порядок следования полей не принципиален.</p>
<p>Пример запроса на добавление одной новой цены товара: 
<code>POST http://api.datawiz.io/api/v1/date-prices/.json</code> </p>
<pre><code>{
    &quot;shop_id&quot;: &quot;3&quot;, 
    &quot;product_id&quot;: &quot;631&quot;
    &quot;original_price&quot;: &quot;21.9000&quot;         
    &quot;price&quot;: &quot;0.00&quot;
    &quot;data&quot;: &quot;2016-06-07&quot;
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания обьекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/date-prices/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>product_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li><code>total_price</code> должен быть равным <code>price</code>*<code>qty</code>. Если это не так, то поле <code>price</code> фиксируется как <code>total_price</code>/<code>qty</code> </li>
<li>Нельзя добавить на сервер объект, если не существует магазина с указанным идентификатором <code>shop_id</code> </li>
<li>Все поля не могут быть пустым.</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>price</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;price&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre>

</code></pre><h4 id="17-2-3-options-prices-">17.2.3. <code>OPTIONS /date-prices/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/date-prices/</code> </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept


{
    "name": "Date Prices List",
    "description": "",
    "renders": [
        "application/json",
        "text/html"
    ],
    "parses": [
        "application/json",
        "application/x-www-form-urlencoded",
        "multipart/form-data"
    ],
    "actions": {
        "POST": {
            "product_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Product id"
            },
            "shop_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Shop id"
            },
            "date": {
                "type": "date",
                "required": true,
                "read_only": false,
                "label": "Date"
            },
            "original_price": {
                "type": "decimal",
                "required": true,
                "read_only": false,
                "label": "Original price"
            },
            "price": {
                "type": "decimal",
                "required": true,
                "read_only": false,
                "label": "Price"
            }
        }
    }
}