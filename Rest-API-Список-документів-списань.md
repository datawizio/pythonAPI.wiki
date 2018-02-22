</code></pre><h2 id="33-loss-documents">33. Ресурс <code>/loss-documents/</code> (<em>Документ списання</em>, Колекція, Тільки для читання)</h2>
<p><em>Документ списання</em>. За допомогою ресурсу <code>/loss-documents/</code> можна отримати доступ до списку документів списань. А також додавати в довідник нові документи.</p>
<h3 id="33-1-loss-documents-">33. Структура об'єкта Loss documents:</h3>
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
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>document_id</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор документа</td>
</tr>
<tr>
<td><code>loss_type_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор типу списання</td>
</tr>
<tr>
<td><code>loss_type_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>date</code></td>
<td>дата, час</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">дата та час інвентаризації</td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор магазину</td>
</tr>
<tr>
<td><code>shop_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>stuff_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор касира</td>
</tr>
<tr>
<td><code>stuff_url</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього касира</td>
</tr>
<tr>
<td><code>note</code></td>
<td>текст</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">опис списання</td>
</tr>
<tr>
<td><code>products</code></td>
<td>список</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">масив товарів</td>
</tr>
</tbody>
</table>
<h4 id="3312-products">33.1.2. Структура об'єкта <em>ТОВАРИ</em> (<code>PRODUCTS</code>):</h4>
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
<td style="text-align:left">кількість товару</td>
</tr>
<tr>
<td><code>price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">так</td>
<td style="text-align:left">прихідна ціна товару</td>
</tr>
<tr>
<td><code>total_price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">так</td>
<td style="text-align:left">сума (price * qty)</td>
</tr>
</tbody>
</table>
<h3 id="33-2-">33.2. Доступні команди</h3>
<p>Для управління ресурсом <code>/loss-documents/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - завантажити документи на повернення товару</li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="33-2-1-get-loss-documents">33.2.1. <code>GET /loss-documents/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/loss-documents</code></p>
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
<p><code>GET http://api.datawiz.io/api/v1/loss-documents/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції з 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/loss-documents/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
      [
            "url": "http://api.datawiz.io/api/v1/loss-documents/cb2084aa-4644-11e5-80d8-a01d4897e530/",
            "document_id": "cb2084aa-4644-11e5-80d8-a01d4897e530",
            "loss_type_id": "18",
            "loss_type_url": "http://api.test.datawiz.io/api/v1/loss-types/18/",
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
        },
        . . .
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
<h4 id="33-2-2">33.2.2 <code>POST /loss-documents/</code> - додати інформацію по документу інвентаризації</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/loss-documents/?format=json</code></p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>

<h5 id="-">Дані запиту:</h5>
<p>У запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує документ на отримання продукту. Важливі поля: <code>date</code>, <code>loss_type_id</code>, <code>document_id</code>, <code>shop_id</code>, <code>products</code>, <code>product_id</code>, <code>qty</code>, <code>price</code>, <code>total_price</code>. Послідовність полів не принципова.</p>
<p>Приклад запиту на завантаження документу на переміщення товару: 
<code>POST http://api.datawiz.io/api/v1/loss-documents/.json</code> </p>
<pre><code>{
            "url": "http://api.datawiz.io/api/v1/loss-documents/cb2084aa-4644-11e5-80d8-a01d4897e530/",
            "document_id": "cb2084aa-4644-11e5-80d8-a01d4897e530",
            "loss_type_id": "18",
            "loss_type_url": "http://api.test.datawiz.io/api/v1/loss-types/18/",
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
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/loss-documents/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>document_id</code>, <code>shop_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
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