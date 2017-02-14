</code></pre><h2 id="24-categorical-manager-">24. Ресурс <code>/categorical-manager/</code> (<em>Список категорийных менеджеров</em>, Коллекция, Только для чтения)</h2>
<p><em>Список  категорийных менеджеров</em> - это список категорийных менеджеров, которые работают в магазинах сети клиента и соответствующие им идентификаторы. С помощью ресурса <code>/categorical-manager/</code> можно получить доступ &quot;только для чтения&quot; к списку категорийных менеджеров. </p>
<h3 id="24-1-categorical-manager-">24.1. Структура объекта Categorical-manager:</h3>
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
<td><code>manager_id</code></td>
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
<td style="text-align:left">магазин, за которым закреплен категорийный менеджер</td>
</tr>
<tr>
<td><code>categories</code></td>
<td>список</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">категории, за которые несет ответственность категорийный менеджер</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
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
<p>Для управления ресурсом <code>/categorical-manager/</code> поддерживаются следующие команды:</p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции</li>
<li><code>POST</code> - добавить нового категорийного менеджера</li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа</li>
</ul>
<h4 id="24-2-1-get-categorical-manager-">24.2.1. <code>GET /categorical-manager/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/categorical-manager</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  Получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>page_size = nn</code> - установить размер страницы равный <code>nn</code> объектов</li>
<li><code>page = n</code> - скачать страницу <code>n</code> </li>
<li><code>search = text</code> - отображать только категории, в поле <code>name</code> которых найдено &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering = -name | -identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>Объект &quot;коллекция&quot;  состоит из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/categorical-manager/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/categorical-manager/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 3, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/categorical-manager/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            "url": "http://api.datawiz.io/api/v1/categorical-manager/CATEGORICAL-ID-DPLD-2FQF-ZQSN/",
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
            "url": "http://api.datawiz.io/api/v1/categorical-manager/CATEGORICAL-ID-PGEK-DZFY-4FU2/",
            "manager_id": "CATEGORICAL-ID-PGEK-DZFY-4FU2",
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
Allow: GET, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre>
<h4 id="24-2-2">24.2.2 <code>POST /categorical-manager/</code> - добавить одного или нескольких категорийных менеджеров</h4>
<p>Вид команды: POST http://api.datawiz.io/api/v1/categorical-manager/?format=json</p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>

<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает новую категорию. Важны все поля: <code>manager_id</code>, <code>shops</code>, <code>categories</code> и <code>name</code>. Порядок следования полей не принципиален.</p>
<p>Пример запроса на добавление одного нового категорийного менеджера: 
<code>POST http://api.datawiz.io/api/v1/categorical-manager/.json</code> </p>
<pre><code>{
    &quot;manager_id&quot;: &quot;124&quot;, 
    &quot;shops&quot;: [&quot;Shop1&quot;, &quot;Shop2&quot;],
    &quot;categories&quot;: [&quot;Алкоголь&quot;], 
    &quot;name&quot;: &quot;Олег&quot;, 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания объекта.</p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/categorical-manager/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>manager_id</code> существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Поле <code>name</code> не может быть пустым.</li>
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

</code></pre><h4 id="24-2-3-options-categorical-manager-">24.2.3. <code>OPTIONS /categorical-manager/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/categorical-manager/</code> </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS 

{
    "name": "Categorical Manager List",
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
                "type": "string",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "manager_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Manager id",
                "max_length": 200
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
            "categories": {
                "type": "list",
                "required": true,
                "read_only": false,
                "label": "Categories",
                "child": {
                    "type": "integer",
                    "required": true,
                    "read_only": false
                }
            },
            "name": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Name",
                "max_length": 100
            },
            "date_from": {
                "type": "date",
                "required": false,
                "read_only": false,
                "label": "Date from"
            }
        }
    }
}
