</code></pre><h2 id="20-purchase-documents">20. Ресурс <code>/purchase-documents/</code> (<em>Документ на заказ продукта</em>, Коллекция, только для чтения)</h2>
<p><em>Документ на заказ продукта</em> - это документ, который составляется магазином во время заказа товаров в поставщиков или производителя. Он включает название товара, артикул, штрих-код, единицы измерения, цену и количество  товара. С помощью ресурса <code>/purchase-documents/</code> можно получить доступ к списку документов на заказ товаров. А также добавлять в справочник новые документы на заказ</p>
<h3 id="20-1-purchase-documents-">20.1. Структура объекта Purchase documents:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th style="text-align:center">размер</th>
<th style="text-align:center">Обязательно</th>
<th>Только чтение</th>
<th style="text-align:left">Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>document_id</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор документа, должен соответствовать <code>id</code> с клиентской бухгалтерской программы</td>
</tr>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта</td>
</tr>
<tr>
<td><code>document_number</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td style="text-align:center">да</td>
<td style="text-align:left">порядковый номер документа </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">должен соответствовать <code>id</code> магазина с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>shop_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта</td>
</tr>
<tr>
<td><code>supplier_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">должен соответствовать <code>id</code> поставщика товара</td>
</tr>
<tr>
<td><code>supplier_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта</td>
</tr>
<tr>
<td><code>product_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">должен соответствовать <code>id</code> товара с клиентской бухгалтерской программы</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">количество</td>
</tr>
<tr>
<td><code>document_date</code></td>
<td>дата, время</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">дата и время создания документа</td>
</tr>
<tr>
<td><code>responsible</code></td>
<td>строка</td>
<td style="text-align:center">200</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">ответственный за заказ</code></td>
</tr>
<tr>
<td><code>order_date</code></td>
<td>дата, время</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">дата заказа</td>
</tr>
<tr>
<td><code>price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">цена за единицу товара</td>
</tr>
<tr>
<td><code>price_total</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">суммарная цена, рассчитывается как <code>qty*price</code></td>
</tr>
</tbody>
</table>
<h3 id="20-2-">20.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/purchase-documents/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - загрузить документы на заказ продукта</li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта</li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа</li>
</ul>
<h4 id="20-2-1-get-purchase-documents-">20.2.1. <code>GET /purchase-documents/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/purchase-documents</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>page_size = nn</code> - установить размер страницы равен <code>nn</code> объектов </li>
<li><code>page = n</code> - загрузить страницу <code>n</code> </li>
<li><code>search = text</code> - отображать только объекты, в поле <code>name</code> где найдено &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering = -name | -identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ сервера:</h5>
<p>Объект &quot;коллекция&quot; состоит из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/purchase-documents/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/purchase-documents/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 11, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/purchase-documents/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;document_id&quot;: &quot;p-document-1&quot;
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/purchase-documents/p-document-1/&quot;, 
            &quot;document_number&quot;: &quot;111222&quot;
            &quot;shop_id&quot;: &quot;863&quot;             
            &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/9856d0f5-0929-11e5-80d8-7054d2c57800/&quot;         
            &quot;supplier_id&quot;: &quot;2&quot;
            &quot;supplier_url&quot;: &quot;http://api.datawiz.io/api/v1/suppliers/supplier-1/&quot;
            &quot;product_id&quot;: &quot;3276889&quot;
            &quot;product_url&quot;: &quot;http://api.datawiz.io/api/v1/products/0d02db66-a273-11e5-825c-000c29883704/&quot;
            &quot;qty&quot;: &quot;2.0000&quot;    
            &quot;document_date&quot;: &quot;2016-02-10T00:00:00&quot;         
            &quot;responsible&quot;: &quot;Petro&quot;        
            &quot;order_date&quot;: &quot;2016-02-10T00:00:00&quot;   
            &quot;price&quot;: &quot;10.0000&quot;         
            &quot;price_total&quot;: &quot;20.0000&quot;
        }, 
        {
            &quot;document_id&quot;: &quot;p-document-2&quot;
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/purchase-documents/p-document-2/&quot;, 
            &quot;document_number&quot;: &quot;111333&quot;
            &quot;shop_id&quot;: &quot;863&quot;             
            &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/9856d0f5-0929-11e5-80d8-7054d2c57800/&quot;         
            &quot;supplier_id&quot;: &quot;2&quot;
            &quot;supplier_url&quot;: &quot;http://api.datawiz.io/api/v1/suppliers/supplier-1/&quot;
            &quot;product_id&quot;: &quot;3276889&quot;
            &quot;product_url&quot;: &quot;http://api.datawiz.io/api/v1/products/0d02db66-a273-11e5-825c-000c29883704/&quot;
            &quot;qty&quot;: &quot;2.0000&quot;    
            &quot;document_date&quot;: &quot;2016-02-10T00:00:00&quot;         
            &quot;responsible&quot;: &quot;Petro&quot;        
            &quot;order_date&quot;: &quot;2016-02-10T00:00:00&quot;   
            &quot;price&quot;: &quot;20.0000&quot;         
            &quot;price_total&quot;: &quot;40.0000&quot;
        }
    ]
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным в ключе <code>detail</code> и / или в поле <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre>
<h4 id="20-2-2">20.2.2 <code>POST /purchase-documents/</code> - добавить информацию по документу на заказ продукта</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/purchase-documents/?format=json</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>

<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает документ на заказ продукта. Важные поля: <code>document_id</code>, <code>shop_id</code>, <code>supplier_id</code>, <code>product_id</code>, <code>qty</code>, <code>document_date</code>, <code>responsible</code>, <code>order_date</code>, <code>price_total</code>,      <code>price></code>. Последовательность полей не принципиальна.</p>
<p>Пример запроса на загрузку документа на заказ продукта: 
<code>POST http://api.datawiz.io/api/v1/purchase-documents/.json</code> </p>
<pre><code>{
    &quot;document_id&quot;: &quot;p-document-1&quot;
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/purchase-documents/p-document-1/&quot;, 
    &quot;document_number&quot;: &quot;111222&quot;
    &quot;shop_id&quot;: &quot;863&quot;             
    &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/9856d0f5-0929-11e5-80d8-7054d2c57800/&quot;         
    &quot;supplier_id&quot;: &quot;2&quot;
    &quot;supplier_url&quot;: &quot;http://api.datawiz.io/api/v1/suppliers/supplier-1/&quot;
    &quot;product_id&quot;: &quot;3276889&quot;
    &quot;product_url&quot;: &quot;http://api.datawiz.io/api/v1/products/0d02db66-a273-11e5-825c-000c29883704/&quot;
    &quot;qty&quot;: &quot;2.0000&quot;    
    &quot;document_date&quot;: &quot;2016-02-10T00:00:00&quot;         
    &quot;responsible&quot;: &quot;Petro&quot;        
    &quot;order_date&quot;: &quot;2016-02-10T00:00:00&quot;   
    &quot;price&quot;: &quot;10.0000&quot;         
    &quot;price_total&quot;: &quot;20.0000&quot;
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания объекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/purchase-documents/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничения (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>product_id, shop_id, date</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li><code>price_total</code> должен быть равным <code>price</code>*<code>qty</code>.
<li>Нельзя добавить на сервер объект, если не существует магазина с указанным идентификатором <code>shop_id</code> </li>
<li>Нельзя добавить на сервер объект, если не существует товара с указанным идентификатором <code>product_id</code> </li>
<li>Нельзя добавить на сервер объект, если не существует поставщика с указанным идентификатором <code>supplier_id</code> </li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию </em> (<em>массив</em>) строчных символов. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>qty</code> передано пустым): </p>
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

</code></pre><h4 id="20-2-3-options-purchase-documents">20.2.3. <code>OPTIONS /purchase-documents/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/purchase-documents/</code> </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Purchase Order Document Instance",
    "description": "this is my text. You can see this text on the REST-page",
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
        "PUT": {
            "document_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Document id"
            },
            "url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            &quot;document_number&quot;: {
                &quot;type&quot;: "string",
                &quot;required&quot;: false,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Document number&quot;,
                &quot;max_length&quot;: 50
            },
            &quot;shop_id&quot;: {
                &quot;type&quot;: &quot;string&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Shop id&quot;,
                &quot;max_length&quot;: 50
            },
            &quot;shop_url&quot;: {
                &quot;type&quot;: &quot;field&quot;,
                &quot;required&quot;: false,
                &quot;read_only&quot;: true,
                &quot;label&quot;: &quot;Shop url&quot;
            },
            &quot;supplier_id&quot;: {
                &quot;type&quot;: &quot;string&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Supplier id&quot;,
                &quot;max_length&quot;: 50
            },
            &quot;supplier_url&quot;: {
                &quot;type&quot;: "field",
                &quot;required&quot;: false,
                &quot;read_only&quot;: true,
                &quot;label&quot;: &quot;Supplier url&quot;
            },
            &quot;product_id&quot;: {
                &quot;type&quot;: &quot;string&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Product id&quot;,
                &quot;max_length&quot;: 50
            },
            &quot;product_url&quot;: {
                &quot;type&quot;: &quot;field&quot;,
                &quot;required&quot;: false,
                &quot;read_only&quot;: true,
                &quot;label&quot;: &quot;Product url&quot;
            },
            &quot;qty&quot;: {
                &quot;type&quot;: &quot;decimal&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Qty&quot;
            },
            &quot;document_date&quot;: {
                &quot;type&quot;: &quot;datetime&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Document date&quot;
            },
            &quot;responsible&quot;: {
                &quot;type&quot;: &quot;string&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Responsible&quot;,
                &quot;max_length&quot;: 200
            },
            &quot;order_date&quot;: {
                &quot;type&quot;: &quot;datetime&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Order date&quot;
            },
            &quot;price&quot;: {
                &quot;type&quot;: &quot;decimal&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Price&quot;
            },
            &quot;price_total&quot;: {
                &quot;type&quot;: &quot;decimal&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Price total&quot;
            }
        }
    }
}