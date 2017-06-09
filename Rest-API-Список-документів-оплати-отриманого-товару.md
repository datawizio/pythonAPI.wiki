<h2 id="28-order-pay">28. Ресурс <code>/order-pay-documents/</code> (Список документів оплати отриманого товару, Колекція)</h2>
<ul>
<li>З допомогою ресурсу <code>/order-pay-documents/</code> можна отримати доступ до списку оплат за отриманий товар, а також додавати нові оплати.</li>
</ul>
<h3 id="281">28.1. Структура документа оплати</h3>
<h4 id="2811-pay-doc">28.1.1. Структура об'єкта <em>оплати</em> (<code>order-pay-document</code>):</h4>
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
<td>посилання на об'єкт</td>
</tr>
<tr>
<td align="left"><code>document_id</code></td>
<td align="left">рядок</td>
<td></td>
<td>так</td>
<td>ні</td>
<td>ідентифікатор документа оплати</td>
</tr>
<tr>
<td align="left"><code>supplier_id</code></td>
<td align="left">рядок</td>
<td></td>
<td>так</td>
<td>ні</td>
<td>ідентифікатор постачальника</td>
</tr>
<tr>
<td align="left"><code>supplier_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>посилання на постачальника</td>
</tr>
<tr>
<td align="left"><code>shop_id</code></td>
<td align="left">рядок</td>
<td></td>
<td>так</td>
<td>ні</td>
<td>ідентифікатор магазину</td>
</tr>
<tr>
<td align="left"><code>shop_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>посилання на магазин</td>
</tr>
<tr>
<td align="left"><code>date</code></td>
<td align="left">рядок</td>
<td></td>
<td>так</td>
<td>ні</td>
<td>дата і час документа</td>
</tr>
<td align="left"><code>receive_document_id</code></td>
<td align="left">рядок</td>
<td></td>
<td>так</td>
<td>ні</td>
<td>Комплексний ідентифікатор документа отримання (<code>&lt;ідентифікатор-магазину&gt;_&lt;ідентифікатор-документа&gt;</code>)</td>
</tr>
<tr>
<td align="left"><code>receive_document_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>посилання на документ отримання</td>
</tr>
<tr>
<td align="left"><code>responsible</code></td>
<td align="left">рядок</td>
<td></td>
<td>ні</td>
<td>ні</td>
<td>особа, відповідальна за оформлення повернення</td>
</tr>
<tr>
<td align="left"><code>description</code></td>
<td align="left">рядок</td>
<td></td>
<td>ні</td>
<td>ні</td>
<td>Додаткові нотатки</td>
</tr>
<tr>
<td align="left"><code>total_price</code></td>
<td align="left">число</td>
<td></td>
<td>так</td>
<td>ні</td>
<td>сума оплати</td>
</tr>
</tbody>
</table>
<h3 id="282">28.2. Доступні команди</h3>
<p>З ресурсом <code>/order-pay-documents/</code> підтримуються наступні команди: 
- <code>GET</code> - отримати одну сторінку колекції 
- <code>POST</code> - додати новий документ оплати або список документів
- <code>OPTIONS</code> - мета-інформація по структурі об'єкта 
- <code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді </p>

<h4 id="2821-get-brands-">28.2.1. <code>GET /order-pay-documents/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/order-pay-documents/</code> </p>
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
<li><code>Ordering = url | date | order_id</code> - сортувати по полю в сторону зростання</li>
<li><code>Ordering = -url | -date | order_id</code> - сортувати по полю в зворотному порядку </li>
</ul>
<h5 id="_2">Відповідь з сервера:</h5>
<p>Об'єкт "колекція" із чотирьох полів (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Приклад порожньої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/supplier-refunds/</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 0, 
&nbsp;&nbsp;&nbsp;&nbsp; "next": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "results": [] 
} 
</code></pre>

<p>Приклад колекції із 1 елемента: 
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

<h4 id="2622-post-supplier-refunds">27.2.2. <code>POST /order-pay-documents/</code> - додати новий документ повернення</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/supplier-refunds/?format=json</code> </p>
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
<p>В запиті передається JSON-об'єкт, який описує повернення. </p>
<p>Приклад коректних запитів на додавання нового документа: 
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


<h5 id="_7">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201  статус створення об'єкта.</p>
<p>Приклад відповіді сервера:</p>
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

<h5 id="_8">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не визначеного поля, а всього об'єкту, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою * колекцію * (<em> масив </em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>brand_id</code> передано порожнім): </p>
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

<h4 id="2623-options-reseipts-">27.2.3. <code>OPTIONS /supplier-refunds/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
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