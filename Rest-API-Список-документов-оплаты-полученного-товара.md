<h2 id="28-order-pay">28. Ресурс <code>/order-pay-documents/</code> (Список документов оплати полученного товара, Коллекция)</h2>
<ul>
<li>С ресурсом <code>/order-pay-documents/</code> можно получить доступ к списку оплат за полученный товар, а также добавлять новые оплаты.</li>
</ul>
<h3 id="281">28.1. Структура документа оплаты</h3>
<h4 id="2811-pay-doc">28.1.1. Структура объекта <em>оплаты</em> (<code>order-pay-document</code>):</h4>
<table>
<thead>
<tr>
<th align="left">Название поля</th>
<th align="left">Тип поля</th>
<th>размер</th>
<th>Обязательно</th>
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
<td>ссылка на объект</td>
</tr>
<tr>
<td align="left"><code>document_id</code></td>
<td align="left">строка</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>идентификатор документа оплаты</td>
</tr>
<tr>
<td align="left"><code>supplier_id</code></td>
<td align="left">строка</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>идентификатор поставщика</td>
</tr>
<tr>
<td align="left"><code>supplier_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>ссылка на поставщика</td>
</tr>
<tr>
<td align="left"><code>shop_id</code></td>
<td align="left">строка</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>идентификатор магазина</td>
</tr>
<tr>
<td align="left"><code>shop_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>ссылка на магазин</td>
</tr>
<tr>
<td align="left"><code>date</code></td>
<td align="left">рядок</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>дата и время документа</td>
</tr>
<td align="left"><code>receive_document_id</code></td>
<td align="left">строка</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>Комплексный идентификатор документа получения (<code>&lt;идентификатор-магазина&gt;_&lt;идентификатор-документа&gt;</code>)</td>
</tr>
<tr>
<td align="left"><code>receive_document_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>ссылка на документ получения</td>
</tr>
<tr>
<td align="left"><code>responsible</code></td>
<td align="left">строка</td>
<td></td>
<td>нет</td>
<td>нет</td>
<td>лицо, ответственное за оформление возврата</td>
</tr>
<tr>
<td align="left"><code>description</code></td>
<td align="left">строка</td>
<td></td>
<td>нет</td>
<td>нет</td>
<td>Дополнительные заметки</td>
</tr>
<tr>
<td align="left"><code>total_price</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>сума оплаты</td>
</tr>
</tbody>
</table>
<h3 id="272">27.2. Доступные команды</h3>
<p>С ресурсом <code>/order-pay-documents/</code> поддерживаются следующие команды: 
- <code>GET</code> - получить одну страницу коллекции 
- <code>POST</code> - добавить новый документ оплаты или список документов
- <code>OPTIONS</code> - мета-информация о структуре объекта 
- <code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </p>

<h4 id="2821-get-brands-">28.2.1. <code>GET /order-pay-documents/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/order-pay-documents/</code> </p>
<h5 id="">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая платформа) 
&nbsp;&nbsp;</li>
</ul>
<h5 id="_1">Параметры:</h5>
<ul>
<li><code>Format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>Page_size = nn</code> - установить размер страницы равен <code>nn</code> объектов</li>
<li><code>Page = n</code> - загрузить страницу <code>n</code> </li>
<li><code>Ordering = url | date | order_id</code> - сортировать по полю в сторону роста</li>
<li><code>Ordering = -url | -date | order_id</code> - сортировать по полю в обратном порядке</li>
</ul>
<h5 id="_2">Ответ с сервера:</h5>
<p>Объект "коллекция" из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/supplier-refunds/</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 0, 
&nbsp;&nbsp;&nbsp;&nbsp; "next": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "results": [] 
} 
</code></pre>

<p>Пример коллекции из 1 элемента: 
<code>GET http://api.datawiz.io/api/v1/supplier-refunds/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "url": "http://api.datawiz.io/api/v1/order-pay-documents/test-1_9856d0f5-0929-11e5-80d8-7054d2c57800/",
            "document_id": "test-1",
            "receive_document_url": "http://api.datawiz.io/api/v1/receive-documents/9856d0f5-0929-11e5-80d8-7054d2c57800_1111/",
            "shop_id": "9856d0f5-0929-11e5-80d8-7054d2c57800",
            "shop_url": "http://api.datawiz.io/api/v1/shops/9856d0f5-0929-11e5-80d8-7054d2c57800/",
            "supplier_id": "supplier-1",
            "supplier_ulr": "http://api.datawiz.io/api/v1/suppliers/supplier-1/",
            "date": "2017-01-01T00:00:00",
            "doc_number": "000",
            "responsible": "AAA",
            "description": "",
            "total_price": "100.0000"
        }
    ]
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

<h4 id="2622-post-supplier-refunds">27.2.2. <code>POST /order-pay-documents/</code> - добавить новый документ возврата</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/supplier-refunds/?format=json</code> </p>
<h5 id="_4">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая платформа)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_5">Параметры:</h5>
<ul>
<li><code>Format = json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>Format = api</code> - Взаимодействовать с сервером в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="_6">Данные запроса:</h5>
<p>В запросе передается JSON-объект, который описывает возврат. </p>
<p>Пример корректных запросов на добавление нового документа: 
<code>POST http://api.datawiz.io/api/v1/order-pay-documents/.json</code>
<pre><code>
{
    "document_id": "test-1",
    "receive_document_id": "9856d0f5-0929-11e5-80d8-7054d2c57800_1111",
    "shop_id": "9856d0f5-0929-11e5-80d8-7054d2c57800",
    "supplier_id": "supplier-1",
    "date": "2017-1-1",
    "doc_number": "000",
    "responsible": "Petro",
    "description": "",
    "total_price": 100
}
</code></pre>


<h5 id="_7">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 статус создания объекта.</p>
<p>Пример ответа сервера:</p>
<pre><code>HTTP 201 CREATED 
Content-Type: application / json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/supplier-refunds/
Allow: GET, POST, HEAD, OPTIONS 
{
            "created": 1,
            "updated": 0
} 
</code></pre>

<h5 id="_8">Сообщение о ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой * коллекцию * (<em> массив </em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>brand_id</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
&nbsp;&nbsp;&nbsp;&nbsp; "document_id": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "This field is required." 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h4 id="2623-options-reseipts-">27.2.3. <code>OPTIONS /supplier-refunds/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/order-pay-documents/</code> </p>

````
HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Order Pay Document List",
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
            "url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "document_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Document id",
                "max_length": 150
            },
            "receive_document_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Receive document id",
                "max_length": 300
            },
            "receive_document_url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Receive document url"
            },
            "shop_id": {
                "type": "integer",
                "required": true,
                "read_only": false,
                "label": "Shop id"
            },
            "shop_url": {
                "type": "integer",
                "required": false,
                "read_only": true,
                "label": "Shop url"
            },
            "supplier_id": {
                "type": "integer",
                "required": true,
                "read_only": false,
                "label": "Supplier id"
            },
            "supplier_url": {
                "type": "integer",
                "required": false,
                "read_only": true,
                "label": "Supplier url"
            },
            "date": {
                "type": "datetime",
                "required": true,
                "read_only": false,
                "label": "Date"
            },
            "doc_number": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Doc number",
                "max_length": 200
            },
            "responsible": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Responsible",
                "max_length": 150
            },
            "description": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Description",
                "max_length": 200
            },
            "total_price": {
                "type": "decimal",
                "required": true,
                "read_only": false,
                "label": "Total price"
            }
        }
    }
}