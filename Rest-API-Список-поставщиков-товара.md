</code></pre><h2 id="19-suppliers">19. Ресурс <code>/suppliers/</code> (<em>Поставщики товара</em>, Коллекция, только для чтения)</h2>
<p><em>Поставщики товара</em> - это список всех поставщиков, с которыми были или ведутся торговые отношения. С помощью ресурса <code>/suppliers/</code> можно получить доступ к списку поставщиков товаров. А также добавлять в справочник новых поставщиков</p>
<h3 id="19-1-suppliers">19.1. Структура объекта Suppliers:</h3>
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
<td><code>supplier_id</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">идентификатор поставщика, должен соответствовать <code>id</code> поставщика товара</td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">200</td>
<td style="text-align:center">да</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">имя поставщика</td>
</tr>
<tr>
<td><code>supplier_code</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">код поставщика</td>
</tr>
<tr>
<td><code>phone</code></td>
<td>строка</td>
<td style="text-align:center">25</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">контактный номер телефона поставщика</td>
</tr>
<tr>
<td><code>commodity_credit_days</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">количество дней отложенного платежа</td>
</tr>
<tr>
<td><code>address</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">нет</td>
<td style="text-align:left">Адрес поставщика</td>
</tr>
</tbody>
</table>
<h3 id="19-2-">19.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/suppliers/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - загрузить информацию о поставщиках</li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа</li>
</ul>
<h4 id="19-2-1-get-suppliers">19.2.1. <code>GET /suppliers/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/suppliers</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>page_size = nn</code> - установить размер страницы равен <code>nn</code> объектов </li>
<li><code>page = n</code> - загрузить страницу <code>n</code> </li>
<li><code>search = text</code> - отображать только объекты, в поле <code>name</code>, где найдено &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering = -name | -identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ сервера:</h5>
<p>Объект &quot;коллекция&quot; состоит из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/suppliers/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/suppliers/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 11, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/suppliers/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;supplier_id&quot;: &quot;supplier-1&quot;,
            &quot;name&quot;: &quot;Vasya&quot;,
            &quot;supplier_code&quot;: &quot;11111&quot;,
            &quot;phone&quot;: null,
            &quot;commodity_credit_days&quot;: 2,
            &quot;address&quot;: null
        }, 
        {
            &quot;supplier_id&quot;: &quot;supplier-2&quot;,
            &quot;name&quot;: &quot;Roma&quot;,
            &quot;supplier_code&quot;: &quot;12345&quot;,
            &quot;phone&quot;: null,
            &quot;commodity_credit_days&quot;: 0,
            &quot;address&quot;: null
        }
    ]
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным в ключе  <code>detail</code> и / или в поле <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre>
<h4 id="19-2-2">19.2.2 <code>POST /suppliers/</code> - добавить информацию по поставщикам</h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/suppliers/?format=json</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>

<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает информацию о поставщиках. Важные поля: <code>supplier_id</code>, <code>name</code>. Последовательность полей не принципиальна.</p>
<p>Пример запроса на загрузку информации об поставщиках товара: 
<code>POST http://api.datawiz.io/api/v1/suppliers/.json</code> </p>
<pre><code>{
    &quot;supplier_id&quot;: &quot;supplier-1&quot;,
    &quot;name&quot;: &quot;Vasya&quot;,
    &quot;supplier_code&quot;: &quot;11111&quot;,
    &quot;phone&quot;: null,
    &quot;commodity_credit_days&quot;: 0,
    &quot;address&quot;: null
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания объекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/suppliers/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничения (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>supplier_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если нет товара с указанным идентификатором  <code>supplier_id</code> </li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) строчных символов. </p>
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

</code></pre><h4 id="19-2-3-options-purchase-documents">19.2.3. <code>OPTIONS /suppliers/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/suppliers/</code> </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Supplier List",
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
            "supplier_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Supplier id",
                "max_length": 12
            },
            "name": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Name",
                "max_length": 200
            },
            "supplier_code": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Supplier code",
                "max_length": 50
            },
            "phone": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Phone",
                "max_length": 25
            },
            "commodity_credit_days": {
                "type": "integer",
                "required": false,
                "read_only": false,
                "label": "Commodity credit days"
            },
            "address": {
                "type": "string",
                "required": false,
                "read_only": false,
                "label": "Address",
                "max_length": 50
            }
        }
    }
}