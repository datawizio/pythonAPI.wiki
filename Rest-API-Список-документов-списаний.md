</code></pre><h2 id="30-loss-documents">30. Ресурс <code>/loss-documents/</code> (<em>Документ списания</em>, Коллекция, только для чтения)</h2>
<p><em>Документ списания</em>. С помощью ресурса <code>/loss-documents/</code> можно получить доступ к списку документов списаний. А также добавлять в справочник новые документы.</p>
<h3 id="30-1-loss-documents-">30.1. Структура объекта Loss documents:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th style="text-align:center">Размер</th>
<th style="text-align:center">Обязательное</th>
<th>Только чтение</th>
<th style="text-align:left">Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта</td>
</tr>
<tr>
<td><code>document_id</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор документа</td>
</tr>
<tr>
<td><code>loss_type_id</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор типа списания</td>
</tr>
<tr>
<td><code>loss_type_url</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">url этого объекта</td>
</tr>
<tr>
<td><code>date</code></td>
<td>дата, время</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">дата и время инвентаризации</td>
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
<td><code>stuff_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор кассира</td>
</tr>
<tr>
<td><code>stuff_url</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого кассира</td>
</tr>
<tr>
<td><code>note</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">описание списания</td>
</tr>
<tr>
<td><code>products</code></td>
<td>список</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">массив товаров</td>
</tr>
</tbody>
</table>
<h4 id="3012-products">30.1.2. Структура объекта <em>ТОВАРЫ</em> (<code>PRODUCTS</code>):</h4>
<p>Каждый товар содержит в себе некие характеристики, которые можно представить в следующей структуре:</p>
<table>
<thead>
<tr>
<th>Название поля</th>
<th align="left">Тип поля</th>
<th>Размер</th>
<th>Обязательное</th>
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
<td>идентификатор товара со <em>Справочника по товарам</em> (див.[<code>/products/</code>])</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td align="left">URL</td>
<td></td>
<td>нет</td>
<td align="left">да</td>
<td>url товара</td>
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
<td><code>price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">да</td>
<td style="text-align:left">приходная цена</td>
</tr>
<tr>
<td><code>total_price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">да</td>
<td style="text-align:left">сумма (price * qty)</td>
</tr>
</tbody>
</table>

<h3 id="30-2-">30.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/loss-documents/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - загрузить документы на получение продукта</li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа</li>
</ul>
<h4 id="30-2-1-get-loss-documents">30.2.1. <code>GET /loss-documents/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/loss-documents</code></p>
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
<p><code>GET http://api.datawiz.io/api/v1/loss-documents/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции:
<code>GET http://api.datawiz.io/api/v1/loss-documents/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
[
       {
            "url": "http://api.datawiz.io/api/v1/loss-documents/cb2084aa-4644-11e5-80d8-a01d4897e530/",
            "loss_type_id": "18",
            "loss_type_url": "http://api.datawiz.io/api/v1/loss-types/18/"
            "document_id": "cb2084aa-4644-11e5-80d8-a01d4897e530",
            "date": "2015-01-01T00:00:00",
            "shop_id": "675",
            "shop_url": "http://api.datawiz.io/api/v1/shops/46e08f10-cbe3-11e4-80b9-a01d4897e530/",
            "stuff_id": null,
            "stuff_url": null,
            "note": "Example description"
            "products": [
                {
                    "product_id": null,
                    "product_url": "http://api.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "2.0000",
                    "price": "10.0000",
                    "total_price": "20.0000"
                }
            ]
        },
        . . .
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
<h4 id="30-2-2">30.2.2 <code>POST /loss-documents/</code> - добавить информацию по документу на получение продукта</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/loss-documents/?format=json</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>

<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает документ на получение продукта. Важные поля: <code>document_id</code>, <code>loss_type_id</code>, <code>shop_id</code>, <code>document_date</code>, <code>product_id</code>, <code>qty</code>, <code>total_price</code>, <code>price></code> . Последовательность полей не принципиальна.</p>
<p>Пример запроса на загрузку документа на заказ продукта: 
<code>POST http://api.datawiz.io/api/v1/loss-documents/.json</code> </p>
<pre><code>{
            "url": "http://api.datawiz.io/api/v1/loss-documents/cb2084aa-4644-11e5-80d8-a01d4897e530/",
            "document_id": "cb2084aa-4644-11e5-80d8-a01d4897e530",
            "loss_type_id": "18",
            "loss_type_url": "http://api.datawiz.io/api/v1/loss-types/18/",
            "date": "2015-01-01T00:00:00",
            "shop_id": "675",
            "shop_url": "http://api.datawiz.io/api/v1/shops/46e08f10-cbe3-11e4-80b9-a01d4897e530/",
            "stuff_id": null,
            "stuff_url": null,
            "note": "Example description",
            "products": [
                {
                    "product_id": null,
                    "product_url": "http://api.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "2.0000",
                    "price": "10.0000",
                    "total_price": "20.0000"
                }
            ]
        }
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания объекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/loss-documents/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничения (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>document_id</code>, <code>shop_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li><code>price_total</code> должен быть равным <code>price</code>*<code>qty</code>.
<li>Нельзя добавить на сервер объект, если не существует магазина с указанным идентификатором <code>shop_id</code> </li>
<li>Нельзя добавить на сервер объект, если не существует товара с указанным идентификатором <code>product_id</code> </li>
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

</code></pre><h4 id="30-2-3-options-loss-documents">30.2.3. <code>OPTIONS /loss-documents/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/loss-documents/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS
{
    "name": "Loss Document List",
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
                "max_length": 200
            },
            "stuff_id": {
                "type": "integer",
                "required": true,
                "read_only": false,
                "label": "Stuff id"
            },
            "stuff_url": {
                "type": "integer",
                "required": false,
                "read_only": true,
                "label": "Stuff url"
            },
            "loss_type_id": {
                "type": "integer",
                "required": true,
                "read_only": false,
                "label": "Loss type id"
            },
            "loss_type_url": {
                "type": "integer",
                "required": false,
                "read_only": true,
                "label": "Loss type url"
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
            "note": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Note",
                "max_length": 500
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