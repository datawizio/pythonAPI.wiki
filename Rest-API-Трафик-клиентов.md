<h2 id="35-people-traffic">35. Ресурс <code>/people-traffic/</code> (Трафик клиентов, Коллекция)</h2>
<ul>
<li>Трафик клиентов. С помощью ресурса <code>/people-traffic/</code> можно получить доступ к трафику клиентов в магазине, а также добавлять новый трафик.</li>
</ul>
<h3 id="351">35.1. Структура трафика клиентов</h3>
<h4 id="3511-people-traffic">35.1.1. Структура обеєкта <em>Loss Type</em> (<code>people-traffic</code>):</h4>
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
<td align="left"><code>traffic_id</code></td>
<td align="left">строка</td>
<td>100</td>
<td>да</td>
<td>нет</td>
<td>идентификатор трафика клиентов</td>
</tr>
<tr>
<td align="left"><code>shop_id</code></td>
<td align="left">строка</td>
<td>100</td>
<td>да</td>
<td>нет</td>
<td>идентификатор магазина</td>
</tr>
<tr>
<td align="left"><code>date</code></td>
<td align="left">строка</td>
<td></td>
<td>да</td>
<td>нет</td>
<td>дата и время посещения магазина</td>
</tr>
</tbody>
</table>

<h3 id="352">35.2. Доступные команды</h3>
<p>С ресурсом <code>/people-traffic/</code> поддерживаются следующие команды: 

- <code>GET</code> - получить одну страницу коллекции 

- <code>POST</code> - добавить новый трафик

- <code>DELETE</code> - удалить трафик

- <code>OPTIONS</code> - мета-информация по структуре объекта 

- <code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </p>


<h4 id="3521-get-people-traffic-">35.2.1. <code>GET /loss-types/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/people-traffic/</code> </p>
<h5 id="">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая платформа) 
&nbsp;&nbsp;</li>
</ul>
<h5 id="_1">Параметры:</h5>
<ul>
<li><code>Format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>Page_size = nn</code> - установить размер страницы равный <code>nn</code> объектов </li>
<li><code>Page = n</code> - загрузить страницу <code>n</code> </li>
<li><code>Ordering = url | date | order_id</code> - сортировать по полю в сторону увеличения</li>
<li><code>Ordering = -url | -date | order_id</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="_2">Ответ с сервера:</h5>
<p>Объект "коллекция" из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/people-traffic/</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 0,
&nbsp;&nbsp;&nbsp;&nbsp; "next": null,
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null,
&nbsp;&nbsp;&nbsp;&nbsp; "results": []
}
</code></pre>

<p>Пример коллекции с 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/people-traffic/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 3,
    "next": null,
    "previous": null,
    "results": [
        {
            "url": "https://api.datawiz.io/api/v1/people-traffic/123/",
            "traffic_id": "123",
            "shop_id": "157",
            "shop_url": "https://api.datawiz.io/api/v1/shops/157/",
            "date": "2018-04-11T01:00:00"
        },
        {
            "url": "https://api.datawiz.io/api/v1/people-traffic/124/",
            "traffic_id": "124",
            "shop_id": "157",
            "shop_url": "https://api.datawiz.io/api/v1/shops/157/",
            "date": "2018-04-11T01:00:00"
        },
        {
            "url": "https://api.datawiz.io/api/v1/people-traffic/125/",
            "traffic_id": "125",
            "shop_id": "157",
            "shop_url": "https://api.datawiz.io/api/v1/shops/157/",
            "date": "2018-04-11T01:00:00"
        }
    ]
}
</code></pre>

<h5 id="_3">Сообщение о ошибке:</h5>
<p>В случаи возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщения о ошибке, записанное в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "detail": "Not found" 
} 
</code></pre>

<h4 id="3522-post-loss-types-">35.2.2. <code>POST /people-traffic/</code> - добавить новый трафик</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/people-traffic/?format=json</code> </p>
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
<p>В запросе передается JSON-объект, который описывает трафик. Важны три поля: <code>traffic_id</code>, <code>shop_id</code>,<code>date</code>. </p>
<p>Пример корректных запросов на добавления нового трафика: 
<code>POST http://api.datawiz.io/api/v1/people-traffic/?format=json</code>
<pre><code>{
    "traffic_id": "124",
    "shop_id": "157",
    "date": "2018-04-11T01:00:00"
}
</code></pre>


<h5 id="_7">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201  статус создания объекта.</p>
<p>Пример ответа сервера:</p>
<pre><code>HTTP 201 CREATED 
Content-Type: application / json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/people-traffic/
Allow: GET, POST, HEAD, OPTIONS 
{
"created": 1,
"updated": 0
} 
</code></pre>

<h5 id="constraints">Ограничения (Constraints):</h5>
<p>Не можно добавлять на сервер такой трафик, если он уже существует с таким идентификатором <code>traffic_id</code>, 
 и магазином <code>shop_id</code></p>

<h5 id="_8">Сообщение о ошибке:</h5>
<p>В случаи возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением о ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если ошибка касается не определенного поля, а всего объекта, то сообщение о ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение о ошибке являет собой * коллекцию * (<em> массив </em>) строк символов. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>traffic_id</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
&nbsp;&nbsp;&nbsp;&nbsp; "traffic_id": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "This field is required." 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h4 id="3523-options-reseipts-">35.2.3. <code>OPTIONS /people-traffic/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается така JSON-структура: </p>
<p><code>OPTIONS /api/v1/people-traffic/</code> </p>

````
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "People Traffic Instance",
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
        "PUT": {
            "url": {
                "type": "string",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "traffic_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Traffic id"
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
            }
        }
    }
}