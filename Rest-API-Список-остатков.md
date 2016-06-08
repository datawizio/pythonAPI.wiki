</code></pre><h2 id="18-product-inventory-">18. Ресурс <code>/product-inventory/</code> (<em>Список остатков</em>, Коллекция, Только для чтения)</h2>
<p><em>Список остатков</em> - это перечень остатков товаров магазинов сети клиента. С помощью ресурса <code>/product-inventory/</code> можно получить доступ к списку остатков товаров. А также добавлять информацию об остатках</p>
<h3 id="18-1-product-inventory-">18.1. Структура объекта Inventory:</h3>
<table>
<thead>
<tr>
<td><code>date</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">да</td>
<td style="text-align:left">дата</td>
</tr>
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
<td style="text-align:center">да</td>
<td style="text-align:left">должен соответствовать <code>id</code> товара с клиентской бухгалтерской программы</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">да</td>
<td style="text-align:left">количество</td>
</tr>
<tr>
<td><code>original_price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">цена за единицу товара</td>
</tr>
<tr>
<td><code>stock_total_price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">стоимость товаров на остатке, рассчитывается как <code>qty*original_price</code></td>
</tr>
</tbody>
</table>
<h3 id="18-2-">18.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/product-inventory/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - загрузить информацию по остатках</li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа</li>
</ul>
<h4 id="18-2-1-get-product-inventory-">18.2.1. <code>GET /product-inventory/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/product-inventory</code></p>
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
<p><code>GET http://api.datawiz.io/api/v1/product-inventory/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/product-inventory/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 11, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/product-inventory/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;date&quot;: &quot;2016-06-07&quot;
            &quot;shop_id&quot;: &quot;3&quot;, 
            &quot;product_id&quot;: &quot;6313&quot;
            &quot;qty&quot;: &quot;1.0000&quot;             
            &quot;original_price&quot;: &quot;45.6600&quot;         
            &quot;stock_total_price&quot;: &quot;0.00&quot;
        }, 
        {
            &quot;date&quot;: &quot;2016-06-07&quot;
            &quot;shop_id&quot;: &quot;3&quot;, 
            &quot;product_id&quot;: &quot;6343&quot;
            &quot;qty&quot;: &quot;2.0000&quot;             
            &quot;original_price&quot;: &quot;46.6700&quot;         
            &quot;stock_total_price&quot;: &quot;0.00&quot;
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
<h4 id="18-2-2">18.2.2 <code>POST /product-inventory/</code> - добавить информацию об остатках для одного, или нескольких товаров</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/product-inventory/?format=json</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>


<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает остаток товара. Важны поля: <code>date</code>, <code>product_id</code>, <code>shop_id</code>, <code>qty</code>. Порядок следования полей не принципиален.</p>
<p>Пример запроса на добавление информации об остатках товаров: 
<code>POST http://api.datawiz.io/api/v1/product-inventory/.json</code> </p>
<pre><code>{
    &quot;date&quot;: &quot;2016-06-07&quot;
    &quot;shop_id&quot;: &quot;3&quot;, 
    &quot;product_id&quot;: &quot;6343&quot;
    &quot;qty&quot;: &quot;2.0000&quot;             
    &quot;original_price&quot;: &quot;46.6700&quot;         
    &quot;stock_total_price&quot;: &quot;0.00&quot;
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания обьекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/product-inventory/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>product_id, shop_id, date</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li><code>stock_total_price</code> должен быть равным <code>original_price</code>*<code>qty</code>.
<li>Нельзя добавить на сервер объект, если не существует магазина с указанным идентификатором <code>shop_id</code> </li>
<li>Нельзя добавить на сервер объект, если не существует товара с указанным идентификатором <code>product_id</code> </li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки  (поле <code>price</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;qty&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre>

</code></pre><h4 id="18-2-3-options-product-inventory-">18.2.3. <code>OPTIONS /product-inventory/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/product-inventory/</code> </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Product Inventory List",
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
            "date": {
                "type": "datetime",
                "required": true,
                "read_only": false,
                "label": "Date"
            },
            "shop_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Shop id"
            },
            "product_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Product id"
            },
            "qty": {
                "type": "decimal",
                "required": true,
                "read_only": false,
                "label": "Qty"
            },
            "original_price": {
                "type": "decimal",
                "required": false,
                "read_only": false,
                "label": "Price"
            },
            "stock_total_price": {
                "type": "decimal",
                "required": false,
                "read_only": false,
                "label": "Total price"
            }
        }
    }
}