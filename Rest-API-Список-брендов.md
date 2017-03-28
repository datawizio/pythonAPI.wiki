<h2 id="26-brands">26. Ресурс <code>/brands/</code> (Список брендов, Коллекция)</h2>
<ul>
<li>Список брендов (<code>brands</code>) - это список брендов, которые присутствуют в сети. С помощью ресурса <code>/brands/</code> можно получить доступ к списку брендов, а также добавлять новые бренды.</li>
</ul>
<h3 id="261">26.1. Структура бренда</h3>
<h4 id="2611-brands">26.1.1. Структура обьекта <em>бренд</em> (<code>brands</code>):</h4>
<table>
<thead>
<tr>
<th align="left">Название поля</th>
<th align="left">Тип поля</th>
<th>размер</th>
<th>Обовязательно</th>
<th>Только чтение</th>
<th>Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td>так</td>
<td>url этого обьекта</td>
</tr>
<tr>
<td align="left"><code>brand_id</code></td>
<td align="left">строка</td>
<td></td>
<td>так</td>
<td>ні</td>
<td>идентификатор бренда</td>
</tr>
<tr>
<td align="left"><code>name</code></td>
<td align="left">строка</td>
<td></td>
<td>нет</td>
<td>нет</td>
<td>название бренда</td>
</tr>
</tbody>
</table>

<h3 id="262">26.2. Доступные команды</h3>
<p>С ресурсом <code>/brands/</code> поддерживаются следующие команды: 

- <code>GET</code> - получить одну страницу коллекции 
- <code>POST</code> - добавить новый бренд или список брендов
- <code>OPTIONS</code> - мета-информация по структуре объекта
- <code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </p>

<h4 id="2621-get-brands-">26.2.1. <code>GET /brands/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/brands/</code> </p>
<h5 id="">Суфікси:</h5>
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
<p><code>GET http://api.datawiz.io/api/v1/brands/?max_date=0000-00-00</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 0, 
&nbsp;&nbsp;&nbsp;&nbsp; "next": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null, 
&nbsp;&nbsp;&nbsp;&nbsp; "results": [] 
} 
</code></pre>

<p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/brands/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 1650,
    "next": null,
    "previous": "http://api.datawiz.io/api/v1/brands/?page=164",
    "results": [
        {
            "url": "http://api.datawiz.io/api/v1/brands/0fa9d963-62b9-11e5-81c6-001b21a1ef75/",
            "brand_id": "0fa9d963-62b9-11e5-81c6-001b21a1ef75",
            "name": "КАЛИНОВКА"
        },
        {
            "url": "http://api.datawiz.io/api/v1/brands/61ff1de8-b8e0-11e3-b1b7-001b21a1ef75/",
            "brand_id": "61ff1de8-b8e0-11e3-b1b7-001b21a1ef75",
            "name": "SANO"
        }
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

<h4 id="2622-post-brands-">26.2.2. <code>POST /brands/</code> - додавить новый бренд</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/brands/?format=json</code> </p>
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
<p>В запросе передается JSON-объект, который описывает бренд. Важны два поля: <code>brand_id</code>. </p>
<p>Пример корректных запросов на добавление нового бренда: 
<code>POST http://api.datawiz.io/api/v1/brands/.json</code>
<pre><code>{
            "brand_id": "0fa9d963-62b9-11e5-81c6-001b21a1ef75",
            "name": "КАЛИНОВКА"
} 
</code></pre>


<h5 id="_7">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 статус создания обьекта.</p>
<p>Пример ответа сервера:</p>
<pre><code>HTTP 201 CREATED 
Content-Type: application / json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/brands/
Allow: GET, POST, HEAD, OPTIONS 
{
"created": 1,
"updated": 0
} 
</code></pre>

<h5 id="constraints">Ограничение (Constraints):</h5>
<p>Не можно добавить на сервер бренд, если уже существует бренд с таким идентификатором <code>brand_id</code> </p>

<h5 id="_8">Сообщение о ошыбке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой * коллекцию * (<em> массив </em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>brand_id</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
&nbsp;&nbsp;&nbsp;&nbsp; "brand_id": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "This field is required." 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h4 id="2623-options-reseipts-">26.2.3. <code>OPTIONS /brands/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/brands/</code> </p>

````
HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Brand List",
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
            "brand_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Brand id"
            },
            "name": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Name",
                "max_length": 200
            }
        }
    }
}