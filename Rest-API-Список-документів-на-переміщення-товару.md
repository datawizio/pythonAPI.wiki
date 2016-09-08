</code></pre><h2 id="22-relocate-documents">22. Ресурс <code>/relocate-documents/</code> (<em>Документ на переміщення товару</em>, Колекція, Тільки для читання)</h2>
<p><em>Документ на переміщення товару</em> - це документ із зазначеними деталями відносно переміщення товару між складами та магазинами. З допомогою ресурсу <code>/relocate-documents/</code> можна отримати доступ до списку документів на переміщення товарів. А також додавати в довідник нові документи на переміщення .</p>
<h3 id="22-1-relocate-documents-">22.1. Структура об'єкта Relocate documents:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th style="text-align:center">розмір</th>
<th style="text-align:center">Обов'язково</th>
<th>Тільки читання</th>
<th style="text-align:left">Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>relocate_id</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор документа</td>
</tr>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>total_price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">загальна вартість</td>
</tr>
<tr>
<td><code>relocate_date</code></td>
<td>дата, час</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">дата та час документу на переміщення товару</td>
</tr>
<tr>
<td><code>responsible</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">відповідальний</td>
</tr>
<tr>
<td><code>sender_shop_id</code></td>
<td>URL</td>
<td style="text-align:center">50</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор магазину відправника</td>
</tr>
<tr>
<td><code>sender_shop_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>receiver_shop_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор магазину отримувача</td>
</tr>
<tr>
<td><code>receiver_shop_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>products</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">товари</td>
</tr>
</tbody>
</table>
<h4 id="2212-products">22.1.2. Структура об'єкта <em>ТОВАРИ</em> (<code>PRODUCTS</code>):</h4>
<p>Кожен товар містить в собі певні характеристики, які можна виразити в такій структурі:</p>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th align="left">Тип поля</th>
<th>розмір</th>
<th>Обов'язково</th>
<th align="left">Тільки читання</th>
<th>Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>product_id</code></td>
<td align="left">рядок</td>
<td>200</td>
<td>так</td>
<td align="left">ні</td>
<td>ідентифікатор товару з <em>Довідника по товарах</em> (див.[<code>/products/</code>])</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td align="left">так</td>
<td>url ідентифікатора товару</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">так</td>
<td style="text-align:left">кількість</td>
</tr>
<tr>
<td><code>price</code></td>
<td align="left">число</td>
<td></td>
<td>ні</td>
<td align="left">ні</td>
<td>реальна ціна позиції (якщо це поле відсутнє, чи <code>price</code>*<code>qty</code> &lt;&gt; <code>total_price</code>, то вираховується, як <code>total_price</code>/<code>qty</code>)</td>
</tr>
<tr>
<td><code>total_price</code></td>
<td align="left">число</td>
<td></td>
<td>так</td>
<td align="left">ні</td>
<td>загальна вартість позиції (= ціна * кількість)</td>
</tr>
</tbody>
</table>
<h3 id="22-2-">22.2. Доступні команди</h3>
<p>Для управління ресурсом <code>/relocate-documents/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - завантажити документи на переміщення товару</li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="22-2-1-get-relocate-documents">22.2.1. <code>GET /relocate-documents/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/relocate-documents</code></p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з серверу в форматі JSON </li>
<li><code>.api</code> -  Отримати відповідь з серверу в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>
<li><code>page_size = nn</code> - встановити розмір сторінки рівний <code>nn</code> об'єктів </li>
<li><code>page = n</code> - завантажити сторінку <code>n</code> </li>
<li><code>search = text</code> - відображати тільки об'єкти, в полі <code>name</code> яких знайдено &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - сортувати по полю в алфавітному порядку (від меншого - до більшого) </li>
<li><code>ordering = -name | -identifier</code> - сортувати по полю в зворотньому порядку </li>
</ul>
<h5 id="-">Відповідь сервера:</h5>
<p>Об'єкт &quot;колекція&quot; складається з чотирьох полів (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Приклад пустої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/relocate-documents/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції з 2-х елементів: 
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
            "total_price": "20.0000",
            "relocate_date": "2016-01-01T00:00:00",
            "responsible": "",
            "sender_shop_id": null,
            "sender_shop_url": null,
            "receiver_shop_id": null,
            "receiver_shop_url": null,
            "products": [
                {
                    "product_id": null,
                    "product_url": "http://api_local_db.test.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "2.0000",
                    "price": "10.0000",
                    "total_price": "20.0000"
                }
{
                    "product_id": null,
                    "product_url": "http://api_local_db.test.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "2.0000",
                    "price": "14.0000",
                    "total_price": "28.0000"
                }
            ]
        }, 
        {
            "relocate_id": "11114",
            "url": "http://api_local_db.test.datawiz.io/api/v1/relocate_documents/11114/",
            "total_price": "20.0000",
            "relocate_date": "2016-02-01T00:00:00",
            "responsible": "",
            "sender_shop_id": null,
            "sender_shop_url": null,
            "receiver_shop_id": null,
            "receiver_shop_url": null,
            "products": [
                {
                    "product_id": null,
                    "product_url": "http://api_local_db.test.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "3.0000",
                    "price": "10.0000",
                    "total_price": "30.0000"
                }
{
                    "product_id": null,
                    "product_url": "http://api_local_db.test.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "3.0000",
                    "price": "1.0000",
                    "total_price": "3.0000"
                }
            ]
        }
    ]
}
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомлення про помилку, записаним у ключі <code>detail</code> і/або в полі <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre>
<h4 id="22-2-2">22.2.2 <code>POST /relocate-documents/</code> - додати інформацію по документу на отримання продукту</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/relocate-documents/?format=json</code></p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>

<h5 id="-">Дані запиту:</h5>
<p>У запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує документ на отримання продукту. Важливі поля: <code>relocate_id</code>, <code>relocate_date</code>, <code>total_price</code>, <code>responsible</code>, <code>products</code>, <code>product_id</code>, <code>qty</code>, <code>price</code>,. Послідовність полів не принципова.</p>
<p>Приклад запиту на завантаження документу на переміщення товару: 
<code>POST http://api.datawiz.io/api/v1/relocate-documents/.json</code> </p>
<pre><code>{
            "relocate_id": "11113",
            "url": "http://api_local_db.test.datawiz.io/api/v1/relocate_documents/11113/",
            "total_price": "20.0000",
            "relocate_date": "2016-02-01T00:00:00",
            "responsible": "",
            "sender_shop_id": null,
            "sender_shop_url": null,
            "receiver_shop_id": null,
            "receiver_shop_url": null,
            "products": [
                {
                    "product_id": null,
                    "product_url": "http://api_local_db.test.datawiz.io/api/v1/products/a26f866b-1465-11e5-80cb-a01d4897e530/",
                    "qty": "3.0000",
                    "price": "10.0000",
                    "total_price": "20.0000"
                }
            ]
        }
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/relocate-documents/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>product_id, relocate_id, relocate_date</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Не можна додати на сервер об'єкт, якщо не існує документу з вказаним ідентифікатором <code>relocate_id</code> </li>
<li>Не можна додати на сервер об'єкт, якщо не існує товару з вказаним ідентифікатором <code>product_id</code> </li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>product_id</code> передано порожнім): </p>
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

</code></pre><h4 id="22-2-3-options-relocate-documents">22.2.3. <code>OPTIONS /relocate-documents/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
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
            "total_price": {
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
