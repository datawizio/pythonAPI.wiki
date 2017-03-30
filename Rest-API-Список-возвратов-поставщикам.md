<h2 id="27-supplier-refunds">27. Ресурс <code>/supplier-refunds/</code> (Список  возвратов поставщикам, Коллекция)</h2>
<ul>
<li>С помощью ресурса <code>/supplier-refunds/</code> можно получить доступ к списку  возвратов поставщикам, а также добавлять новые возвраты.</li>
</ul>
<h3 id="271">27.1. Структура возврата</h3>
<h4 id="2711-brands">27.1.1. Структура объекта <em>возврат</em> (<code>supplier-refunds</code>):</h4>
<table>
<thead>
<tr>
<th align="left">Название поля</th>
<th align="left">Тип поля</th>
<th>розмір</th>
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
<td>ні</td>
<td>так</td>
<td>url этого объекта</td>
</tr>
<tr>
<td align="left"><code>document_id</code></td>
<td align="left">строка</td>
<td></td>
<td>так</td>
<td>ні</td>
<td>идентификатор повернення</td>
</tr>
<tr>
<td align="left"><code>supplier_id</code></td>
<td align="left">рядок</td>
<td></td>
<td>так</td>
<td>ні</td>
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
<td align="left">строка</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>дата возврата</td>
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
<td align="left"><code>products</code></td>
<td align="left">список</td>
<td></td>
<td>де</td>
<td>нет</td>
<td>список возвращенных продуктов</td>
</tr>
</tbody>
</table>
<h4 id="2711-brands">27.1.2. Структура объекта <em>products</em>:</h4>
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
<td>ссылка на возвращенный продукт</td>
</tr>
<tr>
<td align="left"><code>product_id</code></td>
<td align="left">строка</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>идентификатор товара</td>
</tr>
<tr>
<td align="left"><code>product_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td>да</td>
<td>ссылка на товар</td>
</tr>
<tr>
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
<td align="left"><code>qty</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>число единиц товара</td>
</tr>
<tr>
<td align="left"><code>price</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>цена товара</td>
</tr>
<tr>
<td align="left"><code>total_price</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>общая стоимость товара</td>
</tr>
</tbody>
</table>
<h3 id="272">27.2. Доступные команды</h3>
<p>С ресурсом <code>/supplier-refunds/</code> поддерживаются следующие команды: 
- <code>GET</code> - получить одну страницу коллекции 
- <code>POST</code> - добавить новый документ возврата или список документов
- <code>OPTIONS</code> - мета-информация по структуре объекта
- <code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </p>

<h4 id="2721-get-brands-">27.2.1. <code>GET /supplier-refunds/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/supplier-refunds/</code> </p>
<h5 id="">Суфікси:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая платформа) 
&nbsp;&nbsp;</li>
</ul>
<h5 id="_1">Параметры:</h5>
<ul>
<li><code>Format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>Page_size = nn</code> - установить размер страницы равен <code>nn</code> объектов </li>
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

<p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/supplier-refunds/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 2,
    "next": null,
    "previous": null,
    "results": [
        {
            "url": "http://api.datawiz.io/api/v1/supplier-refunds/test-document_1147/",
            "supplier_id": "supplier-1",
            "supplier_url": "http://api.datawiz.io/api/v1/suppliers/supplier-1/",
            "shop_id": "37a9969a-1ce0-11e6-b15d-00505600b73b",
            "shop_url": "http://api.datawiz.io/api/v1/shops/37a9969a-1ce0-11e6-b15d-00505600b73b/",
            "date": "2017-01-01T15:39:00",
            "identifier": "test-document",
            "responsible": null,
            "description": null,
            "products": [
                {
                    "url": "http://api.datawiz.io/api/v1/supplier-refunds/test-document_1147/products/4/",
                    "product_id": "43b9900b-78b0-11e5-ab16-000c29883704",
                    "product_url": "http://api.datawiz.io/api/v1/products/43b9900b-78b0-11e5-ab16-000c29883704/",
                    "receive_document_url": "http://api.datawiz.io/api/v1/receive-documents/9856d0f5-0929-11e5-80d8-7054d2c57800_1111/",
                    "qty": "1.0000",
                    "price": "5.0000",
                    "total_price": "5.0000"
                }
            ]
        },
        {
            "url": "http://api.datawiz.io/api/v1/supplier-refunds/test-document2_1147/",
            "supplier_id": "supplier-1",
            "supplier_url": "http://api.datawiz.io/api/v1/suppliers/supplier-1/",
            "shop_id": "37a9969a-1ce0-11e6-b15d-00505600b73b",
            "shop_url": "http://api.datawiz.io/api/v1/shops/37a9969a-1ce0-11e6-b15d-00505600b73b/",
            "date": "2017-01-01T15:39:00",
            "identifier": "test-document2",
            "responsible": null,
            "description": null,
            "products": [
                {
                    "url": "http://api.datawiz.io/api/v1/supplier-refunds/test-document2_1147/products/5/",
                    "product_id": "43b9900b-78b0-11e5-ab16-000c29883704",
                    "product_url": "http://api.datawiz.io/api/v1/products/43b9900b-78b0-11e5-ab16-000c29883704/",
                    "receive_document_url": "http://api.datawiz.io/api/v1/receive-documents/9856d0f5-0929-11e5-80d8-7054d2c57800_1111/",
                    "qty": "1.0000",
                    "price": "5.0000",
                    "total_price": "5.0000"
                }
            ]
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

<h4 id="2622-post-supplier-refunds">27.2.2. <code>POST /supplier-refunds/</code> - добавить новый документ возврата</h4>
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
<code>POST http://api.datawiz.io/api/v1/supplier-refunds/.json</code>
<pre><code>
{
    "supplier_id": "supplier-1",
    "shop_id": "37a9969a-1ce0-11e6-b15d-00505600b73b",
    "date": "2017-1-1 15:39:00",
    "document_id": "test-document",
    "products": [{"product_id": "43b9900b-78b0-11e5-ab16-000c29883704", "qty": 1, "price": 5, "total_price": 5, "receive_document_id": "9856d0f5-0929-11e5-80d8-7054d2c57800_1111"}]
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
<p>ПРИМІТКА. ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой * коллекцию * (<em> массив </em>) символьных строк. </p>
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
<p><code>OPTIONS /api/v1/supplier-refunds/</code> </p>

````
HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Supplier Refund List",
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
            "date": {
                "type": "datetime",
                "required": true,
                "read_only": false,
                "label": "Date"
            },
            "identifier": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Identifier",
                "max_length": 150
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
            "products": {
                "type": "field",
                "required": true,
                "read_only": false,
                "label": "Products",
                "child": {
                    "type": "nested object",
                    "required": true,
                    "read_only": false,
                    "children": {
                        "url": {
                            "type": "field",
                            "required": false,
                            "read_only": true,
                            "label": "Url"
                        },
                        "product_id": {
                            "type": "integer",
                            "required": true,
                            "read_only": false,
                            "label": "Product id"
                        },
                        "product_url": {
                            "type": "integer",
                            "required": false,
                            "read_only": true,
                            "label": "Product url"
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
                        "qty": {
                            "type": "decimal",
                            "required": true,
                            "read_only": false,
                            "label": "Qty"
                        },
                        "price": {
                            "type": "decimal",
                            "required": true,
                            "read_only": false,
                            "label": "Price"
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
        }
    }
}