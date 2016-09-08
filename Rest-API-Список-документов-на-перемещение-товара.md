</code></pre><h2 id="22-relocate-documents">22. Ресурс <code>/relocate-documents/</code> (<em>Документ на перемещение товара</em>, Коллекция, только для чтения)</h2>
<p><em>Документ на перемещение товара</em> - это документ с указанными деталями по поводу перемещения товара между складами и магазинами. С помощью ресурса <code>/relocate-documents/</code> можно получить доступ к списку документов на получение товаров. А также добавлять в справочник новые документы на получение. </p>
<h3 id="22-1-relocate-documents-">22.1. Структура объекта Relocate documents:</h3>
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
<td><code>relocate_id</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор документа</td>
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
<td><code>price_total</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">общая стоимость</td>
</tr>
<tr>
<td><code>relocate_date</code></td>
<td>дата, время</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">дата и время документа на перемещение товара</td>
</tr>
<tr>
<td><code>responsible</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">ответственный</td>
</tr>
<tr>
<td><code>sender_shop_id</code></td>
<td>URL</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор магазина отправителя</td>
</tr>
<tr>
<td><code>sender_shop_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта</td>
</tr>
<tr>
<td><code>receiver_shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор магазина получателя</td>
</tr>
<tr>
<td><code>receiver_shop_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта</td>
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
<h4 id="2212-products">22.1.2. Структура объекта<em>ТОВАРЫ</em> (<code>PRODUCTS</code>):</h4>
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
<td>реальная стоимость позиции (если это поле отсутствует, или <code>price</code>*<code>qty</code> &lt;&gt; <code>price_total</code>, то вычисляется, как <code>price_total</code>/<code>qty</code>)</td>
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
<h3 id="22-2-">22.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/relocate-documents/</code> поддерживаются следующие команды:</p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции</li>
<li><code>POST</code> - загрузить документы на перемещение товара</li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта</li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа</li>
</ul>
<h4 id="22-2-1-get-relocate-documents">22.2.1. <code>GET /relocate-documents/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/relocate-documents</code></p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов</li>
<li><code>page_size = nn</code> - установить размер страницы равен <code>nn</code> объектов</li>
<li><code>page = n</code> - загрузить страницу <code>n</code> </li>
<li><code>search = text</code> - отображать только объекты, в поле <code>name</code>, где найдено &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering = -name | -identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ сервера:</h5>
<p>Объект &quot;коллекция&quot; состоит из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса:</p>
<code>GET http://api.datawiz.io/api/v1/relocate-documents/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 11, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/relocate-documents/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            "relocate_id": "11112",
            "url": "http://api_local_db.test.datawiz.io/api/v1/relocate_documents/11112/",
            "price_total": "48.0000",
            "relocate_date": "2016-01-01T00:00:00",
            "responsible": "",
            "sender_shop_id": null,
            "sender_shop_url": null,
            "receiver_shop_id": null,
            "receiver_shop_url": null,
            "products": [
                {
                    "product_id": "a26f866b-1465-11e5-80cb-a01d4897e530",
                    "product_url": "http://api_local_db.test.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "2.0000",
                    "price": "10.0000",
                    "price_total": "20.0000"
                }
{
                    "product_id": "a26f866b-1465-11e5-80cb-a01d4897e531",
                    "product_url": "http://api_local_db.test.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e531/",
                    "qty": "2.0000",
                    "price": "14.0000",
                    "price_total": "28.0000"
                }
            ]
        }, 
        {
            "relocate_id": "11114",
            "url": "http://api_local_db.test.datawiz.io/api/v1/relocate_documents/11114/",
            "price_total": "33.0000",
            "relocate_date": "2016-02-01T00:00:00",
            "responsible": "",
            "sender_shop_id": null,
            "sender_shop_url": null,
            "receiver_shop_id": null,
            "receiver_shop_url": null,
            "products": [
                {
                    "product_id": "a26f866b-1465-11e5-80cb-a01d4897e531",
                    "product_url": "http://api_local_db.test.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e531/",
                    "qty": "3.0000",
                    "price": "10.0000",
                    "price_total": "30.0000"
                }
{
                    "product_id": "a26f866b-1465-11e5-80cb-a01d4897e532",
                    "product_url": "http://api_local_db.test.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e532/",
                    "qty": "3.0000",
                    "price": "1.0000",
                    "price_total": "3.0000"
                }
            ]
        }
    ]
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным в ключе <code>detail</code> и / или в поле  <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre>
<h4 id="22-2-2">22.2.2 <code>POST /relocate-documents/</code> - добавить информацию по документу на перемещение товара</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/relocate-documents/?format=json</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>

<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает документ на получение продукта. Важные поля: <code>relocate_id</code>, <code>relocate_date</code>, <code>price_total</code>, <code>responsible</code>, <code>products</code>, <code>product_id</code>, <code>qty</code>, <code>price</code>. Последовательность полей не принципиальна.</p>
<p>Пример запроса на загрузку документа на перемещение товара: 
<code>POST http://api.datawiz.io/api/v1/relocate-documents/.json</code> </p>
<pre><code>{
            "relocate_id": "11113",
            "url": "http://api_local_db.test.datawiz.io/api/v1/relocate_documents/11113/",
            "price_total": "30.0000",
            "relocate_date": "2016-02-01T00:00:00",
            "responsible": "",
            "sender_shop_id": null,
            "sender_shop_url": null,
            "receiver_shop_id": null,
            "receiver_shop_url": null,
            "products": [
                {
                    "product_id": "a26f866b-1465-11e5-80cb-a01d4897e530",
                    "qty": "3.0000",
                    "price": "10.0000",
                    "price_total": "30.0000"
                }
            ]
        }
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания объекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/relocate-documents/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничения (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>relocate_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если не существует товара с указанным идентификатором  <code>product_id</code> </li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию </em> (<em>массив</em>) строчных символов. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>product_id</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;product_id&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre>

</code></pre><h4 id="22-2-3-options-relocate-documents">22.2.3. <code>OPTIONS /relocate-documents/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/relocate-documents/</code> </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Relocate Document List",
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
            "relocate_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Relocate id"
            },
            "url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "price_total": {
                "type": "decimal",
                "required": true,
                "read_only": false,
                "label": "Total price"
            },
            "relocate_date": {
                "type": "datetime",
                "required": true,
                "read_only": false,
                "label": "Relocate date"
            },
            "responsible": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Responsible",
                "max_length": 200
            },
            "sender_shop_id": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Sender shop id",
                "max_length": 50
            },
            "sender_shop_url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Sender shop url"
            },
            "receiver_shop_id": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Receiver shop id",
                "max_length": 50
            },
            "receiver_shop_url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Receiver shop url"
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
                            "label": "Total price"
                        }
                    }
                }
            }
        }
    }
}