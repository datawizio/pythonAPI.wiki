<h2 id="36-brands">36. Ресурс <code>/supplier-products/</code> (Товары поставщиков, Коллекция)</h2>
<ul>
<li>Товары поставищков (<code>supplier-products</code>) - это товары поставщиков, которые присутствуют в сети. С помощью ресурса <code>/supplier-products/</code> можно получить доступ к товарам поставщиков, а также добавлять новые.</li>
</ul>
<h3 id="361">36.1. Структура связки товар-поставщик</h3>
<h4 id="3611-brands">36.1.1. Структура объекта <em>товар поставщика</em> (<code>supplier-products</code>):</h4>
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
<td>url этого объекта</td>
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
<td align="left"><code>shop_id</code></td>
<td align="left">строка</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>идентификатор магазина</td>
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
<td align="left"><code>deferment</code></td>
<td align="left">целое число</td>
<td></td>
<td>нет</td>
<td>нет</td>
<td>отсрочка</td>
</tr>
<tr>
<td align="left"><code>date_from</code></td>
<td align="left">строка</td>
<td></td>
<td>нет</td>
<td>нет</td>
<td>дата начала поставки</td>
</tr>
<tr>
<td align="left"><code>date_to</code></td>
<td align="left">строка</td>
<td></td>
<td>нет</td>
<td>нет</td>
<td>дата окончания поставки</td>
</tr>
</tbody>
</table>

<h3 id="362">36.2. Доступные команды</h3>
<p>С ресурсом <code>/supplier-products/</code> поддерживаются следующие команды: 

- <code>GET</code> - получить одну страницу коллекции 
- <code>POST</code> - добавить новый объект или список объектов
- <code>OPTIONS</code> - мета-информация по структуре объекта
- <code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </p>

<h4 id="3621-get-brands-">36.2.1. <code>GET /supplier-products/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/supplier-products/</code> </p>
<h5 id="">Суффиксы:</h5>
<ul>
<li><code>.json</code> -  Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  Получить ответ с сервера в формате HTML (тестовая платформа) 
&nbsp;&nbsp;</li>
</ul>
<h5 id="_1">Параметры:</h5>
<ul>
<li><code>Format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>Page_size = nn</code> - установить размер страницы равен <code>nn</code> объектов </li>
<li><code>Page = n</code> - скачать страницу <code>n</code> </li>
<li><code>Ordering = url | date | order_id</code> - сортировать по полю в сторону роста</li>
<li><code>Ordering = -url | -date | order_id</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="_2">Ответ с сервера:</h5>
<p>Объект "коллекция" из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/supplier-products/</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 0, 
&nbsp;&nbsp;&nbsp;&nbsp; "next": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "results": [] 
} 
</code></pre>

<p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/supplier-products/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 815,
    "next": "http://api.datawiz.io/api/v1/supplier-products/?page=2&product_id=52c89da2-e45d-11e0-bba8-003048d2b64d",
    "previous": null,
    "results": [
        {
            "url": "http://api.datawiz.io/api/v1/supplier-products/0027139014cf-e45d-11e0-bba8-c95004c5bba8_c95004c5-cbcb-11e0-83f6-0027139014cf_52c89da2-e45d-11e0-bba8-003048d2b64d/",
            "supplier_id": "0027139014cf-e45d-11e0-bba8-c95004c5bba8",
            "product_id": "52c89da2-e45d-11e0-bba8-003048d2b64d",
            "shop_id": "c95004c5-cbcb-11e0-83f6-0027139014cf",
            "bonus": "0.000",
            "deferment": 0,
            "date_from": "2018-01-15",
            "date_to": "2018-02-15"
        },
        {
            "url": "http://api.datawiz.io/api/v1/supplier-products/0027139014cf-e45d-11e0-bba8-c95004c5bbo1_c95004c5-cbcb-11e0-83f6-0027139014cf_64848087-cbc9-11e0-83f6-0027139014cf/",
            "supplier_id": "0027139014cf-e45d-11e0-bba8-c95004c5bbo1",
            "product_id": "64848087-cbc9-11e0-83f6-0027139014cf",
            "shop_id": "c95004c5-cbcb-11e0-83f6-0027139014cf",
            "bonus": "0.000",
            "deferment": 5,
            "date_from": null,
            "date_to": null
        },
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

<h4 id="3622-post-supplier-products-">36.2.2. <code>POST /supplier-products/</code> - добавить новый объект</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/supplier-products/?format=json</code> </p>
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
<p>В запросе передается JSON-объект, который описывает бренд. Важны три поля: <code>supplier_id</code>, <code>shop_id</code>, <code>product_id</code>. </p>
<p>Пример корректных запросов на добавление нового объекта: 
<code>POST http://api.datawiz.io/api/v1/supplier-products/.json</code>
<pre><code>{
            "supplier_id": "0fa9d963-62b9-11e5-81c6-001b21a1ef75",
            "shop_id": "c95004c5-cbcb-11e0-83f6-0027139014cf",
            "product_id": "52c89da2-e45d-11e0-bba8-003048d2b64d"
} 
</code></pre>


<h5 id="_7">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 статус создания объекта.</p>
<p>Пример ответа сервера:</p>
<pre><code>HTTP 201 CREATED 
Content-Type: application / json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/supplier-products/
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
&nbsp;&nbsp;&nbsp;&nbsp; "supplier_id": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "This field is required." 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h4 id="3623-options-reseipts-">36.2.3. <code>OPTIONS /supplier-products/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/supplier-products/</code> </p>

````
HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Supplier Products List",
    "description": "Each object supports full create/delete options",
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
                "type": "string",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "supplier_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Supplier id"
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
            "deferment": {
                "type": "int",
                "required": false,
                "read_only": false,
                "label": "Deferment",
            },
            "date_from": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Date from",
            "date_to": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Date to",
        }
    }
}