</code></pre><h2 id="24-categorical-manager-">24. Ресурс <code>/categorical-managers/</code> (<em>Список категорійних менеджерів</em>, Колекція)</h2>
<p><em>Список категорійних менеджерів</em> - це список категорійних менеджерів, які працюють в магазинах мережі клієнта і відповідні до них ідентифікатори. З допомогою ресурсу <code>/categorical-managers/</code> можна отримати доступ до списку категорійних менеджерів, а також додавати нових категорійних менеджерів. </p>
<h3 id="24-1-categorical-manager-">24.1. Структура об'єкта Categorical-manager:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th style="text-align:center">розмір</th>
<th style="text-align:center">Обов'язкове</th>
<th style="text-align:center">Тільки читання</th>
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
<td style="text-align:left">url цього об'єкта </td>
</tr>
<tr>
<td><code>identifier</code></td>
<td>рядок</td>
<td style="text-align:center">200</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор категорійного менеджера</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>список</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">магазин, за яким закріплений категорійний менеджер</td>
</tr>
<tr>
<td><code>categories</code></td>
<td>список</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left" rowspan="2">категорії і продукти, за які відповідальний категорійний менеджер (одночасно можна задавати тільки категорії, або тільки продукти)</td>
</tr>
<tr>
<td><code>products</code></td>
<td>список</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ім'я категорійного менеджера</td>
</tr>
<tr>
<td><code>date_from</code></td>
<td>дата</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">дата, з якої працює категорійний менеджер</td>
</tr>
</tbody>
</table>
<h3 id="24-2-">24.2. Доступні команди</h3>
<p>Для управління ресурсом <code>/categorical-managers/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - добавити нового категорійного менеджера</li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
</ul>
<h4 id="24-2-1-get-categorical-manager-">24.2.1. <code>GET /categorical-managers/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/categorical-managers</code></p>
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
<h5 id="-">Відповідь з серверу:</h5>
<p>Об'єкт &quot;колекція&quot; складається з чотирьох полів (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Приклад пустої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/categorical-managesr/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції з 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/categorical-managers/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, OPTIONS
{
    &quot;count&quot;: 3, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/categorical-managers/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            "url": "http://api.datawiz.io/api/v1/categorical-managers/CATEGORICAL-ID-DPLD-2FQF-ZQSN/",
            "manager_id": "CATEGORICAL-ID-DPLD-2FQF-ZQSN",
            "shops": [
                "9856d0f5-0929-11e5-80d8-7054d2c57800"
            ],
            "categories": [
                "99fdc926-5e2b-11e6-bfc8-00505600b73b"
            ],
            "name": "Vasya",
            "date_from": null
        },
        {
            "url": "http://api.datawiz.io/api/v1/categorical-managers/CATEGORICAL-ID-PGEK-DZFY-4FU2/",
            "manager_id": "CATEGORICAL-ID-PGEK-DZFY-4FU2",
            "shops": [],
            "categories": [],
            "name": "Vasya",
            "date_from": null
        }
    ]
}
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомлення про помилку, записаним у ключі <code>detail</code> і/або в полі <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre>
<h4 id="24-2-2">24.2.2 <code>POST /categorical-managers/</code> - додати одного чи декількох категорійних менеджерів</h4>
<p>Вид команди: POST http://api.datawiz.io/api/v1/categorical-managers/?format=json</p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>


<h5 id="-">Дані запиту:</h5>
<p>У запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує нового категорійного менеджера. Важливі поля: <code>identifier</code>, <code>shops</code>, <code>categories</code>, <code>products</code>, <code>name</code> і <code>date_from</code>. Послідовність полів не принципова.</p>
<p>Приклад запиту на додавання одного нового категорійного менеджера: 
<code>POST http://api.datawiz.io/api/v1/categorical-managers/.json</code> </p>
<pre><code>{
    &quot;identifier&quot;: &quot;124&quot;, 
    &quot;shops&quot;: [&quot;Shop1&quot;, &quot;Shop2&quot;],
    &quot;categories&quot;: [&quot;Алкогольні_напої&quot;], 
    &quot;name&quot;: &quot;Олександр&quot;, 
    &quot;date_from&quot;: &quot;2016-11-10&quot;, 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/categorical-managers/124/
Allow: GET, POST, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>manager_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
<li>Поле <code>identifier</code> не може бути порожнім.</li>
<li>Поле <code>date_from</code> не може бути порожнім.</li>
<li>Поле <code>shops</code> не може бути порожнім.</li>
<li>Поля <code>categories</code> і <code>products</code> не можуть надсилатись одночасно.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів.</p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre>

</code></pre><h4 id="24-2-3-options-categorical-manager-">24.2.3. <code>OPTIONS /categorical-managers/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/categorical-managers/</code> </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS 

{
  "name": "Category Manager List",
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
      "categories": {
        "type": "list",
        "required": false,
        "read_only": false,
        "label": "Categories",
        "child": {
          "type": "integer",
          "required": true,
          "read_only": false
        }
      },
      "products": {
        "type": "list",
        "required": false,
        "read_only": false,
        "label": "Products",
        "child": {
          "type": "string",
          "required": true,
          "read_only": false
        }
      },
      "shops": {
        "type": "list",
        "required": true,
        "read_only": false,
        "label": "Shops",
        "child": {
          "type": "integer",
          "required": true,
          "read_only": false
        }
      },
      "date_from": {
        "type": "date",
        "required": true,
        "read_only": false,
        "label": "Date from"
      },
      "identifier": {
        "type": "string",
        "required": true,
        "read_only": false,
        "label": "Identifier",
        "max_length": 200
      },
      "name": {
        "type": "string",
        "required": true,
        "read_only": false,
        "label": "Name",
        "max_length": 100
      },
      "categorymanageraccess": {
        "type": "field",
        "required": false,
        "read_only": false,
        "label": "Categorymanageraccess",
        "child": {
          "type": "nested object",
          "required": false,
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
            }
          }
        }
      }
    }
  }
}
