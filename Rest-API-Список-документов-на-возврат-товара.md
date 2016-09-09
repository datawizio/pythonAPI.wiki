</code></pre><h2 id="23-refund-documents">23. Ресурс <code>/refund-documents/</code> (<em>Документ на возврат товара </em>, Коллекция, только для чтения)</h2>
<p><em>Документ на возврат товара</em> - це документ іс указанными деталями по поводу возврата товара в магазин. С помощью ресурса <code>/refund-documents/</code> можно получить доступ к списку документов на товары, которые были возвращены. А также добавлять в справочник новые документы на возврат.</p>
<h3 id="23-1-refund-documents-">23.1. Структура объекта Refund documents:</h3>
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
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта</td>
</tr>
<tr>
<td><code>date</code></td>
<td>дата, время</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">дата и время возврата товара</td>
</tr>
<tr>
<td><code>order_id</code></td>
<td>строка</td>
<td style="text-align:center">200</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор заказа</td>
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
<td style="text-align:center">де</td>
<td style="text-align:left">url этого объекта</td>
</tr>
<tr>
<td><code>cashier_id</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор кассира</td>
</tr>
<tr>
<td><code>cashier_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта</td>
</tr>
<tr>
<td><code>loyalty_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> учасника программы лояльности с клиентской бухгалтерськой программы </td>
</tr>
<tr>
<td><code>loyalty_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта</td>
</tr>
<tr>
<td><code>price_total</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td align="left">нет</td>
<td>общая стоимость позиции (= цена * количество)</td>
</tr>
<tr>
<td><code>items_qty</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">не</td>
<td style="text-align:left">количество товаров</td>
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
<h4 id="2312-products">23.1.2. Структура объекта <em>ТОВАРЫ</em> (<code>PRODUCTS</code>):</h4>
<p>Каждый товар содержит в себе некие характеристики, которые можно представить в следующей структуре:</p>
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
<td style="text-align:center">да</td>
<td style="text-align:left">количество</td>
</tr>
<tr>
<td><code>price</code></td>
<td align="left">число</td>
<td></td>
<td>нет</td>
<td align="left">нет</td>
<td>реальная стоимость позиции (если это поле отсутствует, или <code>price</code>*<code>qty</code> &lt;&gt; <code>price_total</code>, вычисляется, как <code>price_total</code>/<code>qty</code>)</td>
</tr>
<tr>
<td><code>price_total</code></td>
<td align="left">число</td>
<td></td>
<td>да</td>
<td align="left">нет</td>
<td>общая стоимость позиции (= цена * количество)</td>
</tr>
<tr>
<td><code>discount</code></td>
<td align="left">число</td>
<td></td>
<td>нет</td>
<td align="left">нет</td>
<td>скидка</td>
</tr>
</tbody>
</table>
<h3 id="23-2-">23.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/refund-documents/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - загрузить документы на возврат товара</li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа</li>
</ul>
<h4 id="22-2-1-get-refund-documents">22.2.1. <code>GET /refund-documents/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/refund-documents</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>page_size = nn</code> -  установить размер страницы равен <code>nn</code> объектов </li>
<li><code>page = n</code> - загрузить страницу <code>n</code> </li>
<li><code>search = text</code> - отображать только объекты, в поле <code>name</code> где найдено "text"; </li>
<li><code>ordering = name | identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering = -name | -identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ сервера:</h5>
<p>Объект &quot;коллекция&quot; состоит из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/refund-documents/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции с 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/refund-documents/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
            "url": "http://api.datawiz.io/api/v1/refund-documents/cb2084aa-4644-11e5-80d8-a01d4897e530/",
            "date": "2015-01-01T00:00:00",
            "order_id": "cb2084aa-4644-11e5-80d8-a01d4897e530",
            "shop_id": "675",
            "shop_url": "http://api.datawiz.io/api/v1/shops/46e08f10-cbe3-11e4-80b9-a01d4897e530/",
            "cashier_id": null,
            "cashier_url": null,
            "loyalty_id": null,
            "loyalty_url": null,
            "price_total": "20.0000",
            "items_qty": "2.0000",
            "products": [
                {
                    "product_id": null,
                    "product_url": "http://api.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "2.0000",
                    "price": "10.0000",
                    "price_total": "20.0000",
                    "discount": "5.0000"
                }
            ]
        },
        {
            "url": "http://api.datawiz.io/api/v1/refund-documents/e2df0ccd-5489-11e6-a618-e03f4978a152/",
            "date": "2015-01-01T00:00:00",
            "order_id": "e2df0ccd-5489-11e6-a618-e03f4978a152",
            "shop_id": "675",
            "shop_url": "http://api.datawiz.io/api/v1/shops/46e08f10-cbe3-11e4-80b9-a01d4897e530/",
            "cashier_id": null,
            "cashier_url": null,
            "loyalty_id": null,
            "loyalty_url": null,
            "price_total": "20.0000",
            "items_qty": "2.0000",
            "products": [
                {
                    "product_id": null,
                    "product_url": "http://api.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "2.0000",
                    "price": "10.0000",
                    "price_total": "20.0000",
                    "discount": "5.0000"
                }
            ]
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
<h4 id="22-2-2">22.2.2 <code>POST /refund-documents/</code> - добавить информацию по документу на возврат товара</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/refund-documents/?format=json</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>

<h5 id="-">Данные запроса:</h5>
<pВ запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает документ на получение продукта. Важные поля: <code>date</code>, <code>order_id</code>, <code>shop_id</code>, <code>price_total</code>, <code>items_qty</code>, <code>products</code>, <code>product_id</code>, <code>qty</code>, <code>price</code>  <code>price_total</code>. Последовательность полей не принципиальна.</p>
<p>Пример запроса на загрузку документа на перемещение товара: 
<code>POST http://api.datawiz.io/api/v1/refund-documents/.json</code> </p>
<pre><code>{
            "url": "http://api.datawiz.io/api/v1/refund-documents/cb2084aa-4644-11e5-80d8-a01d4897e530/",
            "date": "2015-01-01T00:00:00",
            "order_id": "cb2084aa-4644-11e5-80d8-a01d4897e530",
            "shop_id": "675",
            "shop_url": "http://api.datawiz.io/api/v1/shops/46e08f10-cbe3-11e4-80b9-a01d4897e530/",
            "cashier_id": null,
            "cashier_url": null,
            "loyalty_id": null,
            "loyalty_url": null,
            "price_total": "20.0000",
            "items_qty": "2.0000",
            "products": [
                {
                    "product_id": null,
                    "product_url": "http://api.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "2.0000",
                    "price": "10.0000",
                    "price_total": "20.0000",
                    "discount": "5.0000"
                }
            ]
        }
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания объекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/refund-documents/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничения (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>order_id</code>, <code>shop_id</code>, <code>cashier_id</code>, <code>loyalty_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если не существует товара с указанным идентификатором <code>product_id</code> </li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) строчных символов. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>product_id</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
    "name": "Refund Document List",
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
            "url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "date": {
                "type": "datetime",
                "required": true,
                "read_only": false,
                "label": "Date"
            },
            "order_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Order id",
                "max_length": 200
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
            "cashier_id": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Cashier id",
                "max_length": 50
            },
            "cashier_url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Cashier url"
            },
            "loyalty_id": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Loyalty id",
                "max_length": 50
            },
            "loyalty_url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Loyalty url"
            },
            "price_total": {
                "type": "decimal",
                "required": true,
                "read_only": false,
                "label": "Price total"
            },
            "items_qty": {
                "type": "decimal",
                "required": true,
                "read_only": false,
                "label": "Items qty"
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
                        },
                        "discount": {
                            "type": "decimal",
                            "required": false,
                            "read_only": false,
                            "label": "Discount"
                        }
                    }
                }
            }
        }
    }
}