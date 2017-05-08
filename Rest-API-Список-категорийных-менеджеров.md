</code></pre><h2 id="24-category-manager-">24. Ресурс <code>/category-managers/</code> (<em>Список категорийных менеджеров</em>, Коллекция)</h2>
<p><em>Список категорийных менеджеров</em> - это список категорийных менеджеров, которые работают в магазинах сети. С помощью ресурса <code>/category-managers/</code> можно получить доступ к списку категорийных менеджеров, а также добавить новых категорийных менеджеров. </p>
<h3 id="24-1-category-manager-">24.1. Структура объекта Category-manager:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th style="text-align:center">размер</th>
<th style="text-align:center">Обязательное</th>
<th style="text-align:center">Только чтение</th>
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
<td><code>identifier</code></td>
<td>строка</td>
<td style="text-align:center">200</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор категорийного менеджера</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>список</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">магазин, за которым закреплен категорийный менеджер<</td>
</tr>
<tr>
<td><code>categories</code></td>
<td>список</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left" rowspan="2">категории и продукты, за которые несет ответственность категорийный менеджер (можно задавать только категории, или только продукты)</td>
</tr>
<tr>
<td><code>products</code></td>
<td>список</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">имя категорийного менеджера</td>
</tr>
<tr>
<td><code>date_from</code></td>
<td>дата</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">дата, с которой работает категорийный менеджер</td>
</tr>
</tbody>
</table>
<h3 id="24-2-">24.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/category-managers/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции</li>
<li><code>POST</code> - добавить нового категорийного менеджера</li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
</ul>
<h4 id="24-2-1-get-category-manager-">24.2.1. <code>GET /category-managers/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/category-managers</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>page_size = nn</code> - установить размер страницы равный <code>nn</code> объектов</li>
<li><code>page = n</code> - скачать страницу <code>n</code> </li>
<li><code>search = text</code> - отображать только категории, в поле <code>name</code> которых найдено &quot;text&quot;</li>
<li><code>ordering = name | identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering = -name | -identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>Объект &quot;коллекция&quot;  состоит из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/category-managers/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/category-managers/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, OPTIONS
{
    &quot;count&quot;: 3, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/category-managers/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            "url": "http://api.datawiz.io/api/v1/category-managers/CATEGORY-ID-DPLD-2FQF-ZQSN/",
            "manager_id": "CATEGORY-ID-DPLD-2FQF-ZQSN",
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
            "url": "http://api.datawiz.io/api/v1/category-managers/CATEGORY-ID-PGEK-DZFY-4FU2/",
            "manager_id": "CATEGORY-ID-PGEK-DZFY-4FU2",
            "shops": [],
            "categories": [],
            "name": "Vasya",
            "date_from": null
        }
    ]
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанное в ключе <code>detail</code> и/или в поле <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre>
<h4 id="24-2-2">24.2.2 <code>POST /category-managers/</code> - добавить одного или нескольких категорийных менеджеров</h4>
<p>Вид команды: POST http://api.datawiz.io/api/v1/category-managers/?format=json</p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>


<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описует нового категорийного менеджера. Важные поля: <code>identifier</code>, <code>shops</code>, <code>categories</code>, <code>products</code>, <code>name</code> и <code>date_from</code>. Порядок следования полей не принципиален.</p>
<p>Пример запроса на добавление нового категорийного менеджера: 
<code>POST http://api.datawiz.io/api/v1/category-managers/.json</code> </p>
<pre><code>{
    &quot;identifier&quot;: &quot;124&quot;, 
    &quot;shops&quot;: [&quot;Shop1&quot;, &quot;Shop2&quot;],
    &quot;categories&quot;: [&quot;Алкогольные_напои&quot;], 
    &quot;name&quot;: &quot;Александр&quot;, 
    &quot;date_from&quot;: &quot;2016-11-10&quot;, 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания объекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/category-managers/124/
Allow: GET, POST, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничения (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>manager_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Поле <code>name</code> не может быть пустым.</li>
<li>Поле <code>identifier</code> не может быть пустым.</li>
<li>Поле <code>date_from</code> не может быть пустым.</li>
<li>Поле <code>shops</code> не может быть пустым.</li>
<li>Поля <code>categories</code> и <code>products</code> не могут отправляться одновременно.</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк.</p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>name</code> передано пустым): </p>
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

</code></pre><h4 id="24-2-3-options-category-manager-">24.2.3. <code>OPTIONS /category-managers/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/category-managers/</code> </p>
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
