</code></pre><h2 id="21-receive-documents">21. Ресурс <code>/receive-documents/</code> (<em>Документ на получение товара</em>, Коллекция, только для чтения)</h2>
<p><em>Документ на получение товара</em> - это накладная, в которой указаны данные на поставленный поставщиком товар в магазин. В накладной указывается название товара, штрих-код, цена, количество. С помощью ресурса <code>/receive-documents/</code> можно получить доступ к списку документов на получение товаров. А также добавлять в справочник новые документы на получение.</p>
<h3 id="21-1-receive-documents-">21.1. Структура объекта Receive documents:</h3>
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
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор документа, должен соответствовать <code>id</code> с клиентской бухгалтерской программы</td>
</tr>
<tr>
<td><code>url</code></td>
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
<td style="text-align:left">идентификатор поставщика</td>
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
<td><code>document_number</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">номер документа</td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор магазина</td>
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
<td><code>order_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор заказа</td>
</tr>
<tr>
<td><code>order_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта</td>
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
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">ответственный за получение</code></td>
</tr>
<tr>
<td><code>products</code></td>
<td>список</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">массив товаров</td>
</tr>
<tr>
<td><code>items_qty</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">количество товаров</td>
</tr>
<tr>
<td><code>price_total</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td align="left">нет</td>
<td>общая стоимость товаров в документе</td>
</tr>
</tbody>
</table>
<h4 id="2112-products">21.1.2. Структура обьекта <em>ТОВАРЫ</em> (<code>PRODUCTS</code>):</h4>
<p>Каждый содержит в себе некие характеристики, которые можно представить в следующей структуре:</p>
<table>
<thead>
<tr>
<th>Название поля</th>
<th align="left">Тип поля</th>
<th>размер</th>
<th>Обязательно</th>
<th align="left">Только чтение</th>
<th>Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>product_id</code></td>
<td align="left">строка</td>
<td>200</td>
<td>да</td>
<td align="left">нет</td>
<td>идентификатор товара с <em>Справочника по товарам</em> (смотр.[<code>/products/</code>])</td>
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
<td><code>qty</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">количество</td>
</tr>
<tr>
<td><code>price</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td align="left">нет</td>
<td>реальная цена позиции (если это поле отсутствует, или <code>price</code>*<code>qty</code> &lt;&gt; <code>price_total</code>, то вычисляется, как <code>price_total</code>/<code>qty</code>)</td>
</tr>
<tr>
<td><code>price_total</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td align="left">нет</td>
<td>общая стоимость позиции (= цена * количество)</td>
</tr>
</tbody>
</table>

<h3 id="21-2-">21.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/receive-documents/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - загрузить документы на получение продукта</li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа</li>
</ul>
<h4 id="21-2-1-get-receive-documents">21.2.1. <code>GET /receive-documents/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/receive-documents</code></p>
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
<p><code>GET http://api.datawiz.io/api/v1/receive-documents/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов:
<code>GET http://api.datawiz.io/api/v1/receive-documents/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 11, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/receive-documents/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
           "document_id": "r-document-1",
            "url": "http://api.datawiz.io/api/v1/receive-documents/r-document-1/",
            "supplier_id": "2",
            "supplier_url": "http://api.datawiz.io/api/v1/suppliers/supplier-1/",
            "document_number": "11221",
            "shop_id": "863",
            "shop_url": "http://api.datawiz.io/api/v1/shops/9856d0f5-0929-11e5-80d8-7054d2c57800/",
            "order_id": "1414274",
            "order_url": "http://api.datawiz.io/api/v1/purchase-documents/p-document-1/",
            "document_date": "2016-01-01T00:00:00",
            "responsible": "Petya",
            "items_qty": "3.0000",
            "price_total": "20.0000",
            "products": [
                {
                  "product_id": "a26f866b-1465-11e5-80cb-a01d4897e530",
                    "product_url": "http://api.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "3.0000",
                    "price": "10.0000",
                    "price_total": "20.0000"
                } 
                         ]
            
       },        
       {
           "document_id": "r-document-1",
            "url": "http://api.datawiz.io/api/v1/receive-documents/r-document-1/",
            "supplier_id": "2",
            "supplier_url": "http://api.datawiz.io/api/v1/suppliers/supplier-1/",
            "document_number": "11221",
            "shop_id": "863",
            "shop_url": "http://api.datawiz.io/api/v1/shops/9856d0f5-0929-11e5-80d8-7054d2c57800/",
            "order_id": "1414274",
            "order_url": "http://api.datawiz.io/api/v1/purchase-documents/p-document-1/",
            "document_date": "2016-01-01T00:00:00",
            "responsible": "Petya",
            "items_qty": "3.0000",
            "price_total": "20.0000",
            "products": [
                {
                  "product_id": "a26f866b-1465-11e5-80cb-a01d4897e530",
                    "product_url": "http://api.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "3.0000",
                    "price": "10.0000",
                    "price_total": "20.0000"
                } 
                         ]
       }, 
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
<h4 id="21-2-2">21.2.2 <code>POST /receive-documents/</code> - добавить информацию по документу на получение продукта</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/receive-documents/?format=json</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>

<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает документ на получение продукта. Важные поля: <code>document_id</code>, <code>supplier_id</code>, <code>shop_id</code>, <code>document_date</code>, <code>responsible</code>, <code>product_id</code>, <code>qty</code>, <code>price_total</code>, <code>price></code> . Последовательность полей не принципиальна.</p>
<p>Пример запроса на загрузку документа на заказ продукта: 
<code>POST http://api.datawiz.io/api/v1/receive-documents/.json</code> </p>
<pre><code>{
    "document_id": "r-document-1",
    "supplier_id": "2",
    "document_number": "11221",
    "shop_id": "863",
    "order_id": "1414274",
    "document_date": "2016-01-01T00:00:00",
    "responsible": "Petya",
    "items_qty": "3.0000",
    "price_total": "20.0000"
    "products": [
                {
                  "product_id": "3276889",
                  "qty": "10.0000",
                  "price": "20.0000",
                  "price_total": "200.0000"
                }
                ]
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания объекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/receive-documents/124/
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
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) строчных символов. </p>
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

</code></pre><h4 id="21-2-3-options-receive-documents">21.2.3. <code>OPTIONS /receive-documents/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/receive-documents/</code> </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Receive Document List",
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
        "POST": {
            "document_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Document id",
                "max_length": 50
            },
            "url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "supplier_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Supplier id",
                "max_length": 50
            },
            "supplier_url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Supplier url"
            },
            "document_number": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Document number",
                "max_length": 50
            },
            "shop_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Shop id",
                "max_length": 50
            },
            "shop_url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Shop url"
            },
            "order_id": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Order id",
                "max_length": 50
            },
            "order_url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Order url"
            },
            "document_date": {
                "type": "datetime",
                "required": true,
                "read_only": false,
                "label": "Document date"
            },
            "responsible": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Responsible",
                "max_length": 100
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
                        "product_id": {
                            "type": "string",
                            "required": true,
                            "read_only": false,
                            "label": "Product id"
                        },
                        "product_url": {
                            "type": "field",
                            "required": false,
                            "read_only": true,
                            "label": "Product url"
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
                        "price_total": {
                            "type": "decimal",
                            "required": true,
                            "read_only": false,
                            "label": "Price total"
                        }
                    }
                }
            },
            "items_qty": {
                "type": "decimal",
                "required": true,
                "read_only": false,
                "label": "Items qty"
            },
            "price_total": {
                "type": "decimal",
                "required": true,
                "read_only": false,
                "label": "Price total"
            }
        }
    }
}