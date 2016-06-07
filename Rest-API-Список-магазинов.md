
<h2 id="1-shops-">1. Ресурс <code>/shops/</code> (<em>Список магазинов</em>, Коллекция, Только для чтения)</h2>
<p><em>Список магазинов</em> - это список названий магазинов сети клиента и соответствующие им идентификаторы. С помощью ресурса <code>/shops/</code> можно получить доступ &quot;только для чтения&quot; к списку магазинов. Удалять магазины через REST API <em>нельзя</em>. При необходимости добавить/удалить магазин из сервиса обращайтесь к администратору сервиса.</p>
<h3 id="1-1-shop-">1.1. Структура объекта Shop:</h3>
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
<td style="text-align:left">url этого объекта </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> магазина с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">наименование магазина</td>
</tr>
<tr>
<td><code>address</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">адреса магазина</td>
</tr>
<tr>
<td><code>open_date</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">дата открытия магазина</td>
</tr>
<tr>
<td><code>longitude</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">долгота</td>
</tr>
<tr>
<td><code>latitude</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">широта</td>
</tr>
</tbody>
</table>
<h3 id="1-2-">1.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/shops/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - добавить магазин, либо список магазинов</li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="1-2-1-get-shops-">1.2.1. <code>GET /shops/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/shops</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>page_size = nn</code> - установить размер страницы равен <code>nn</code> объектов </li>
<li><code>page = n</code> - загрузить страницу <code>n</code> </li>
<li><code>search = text</code> - отображать только объекты, в поле <code>name</code> которых найдено &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering = -name | -identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>Объект &quot;коллекция&quot; состоит из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/shops/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/shops/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 11, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/shops/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/shops/3&quot;, 
            &quot;shop_id&quot;: &quot;3&quot;, 
            &quot;name&quot;: &quot;Shop 1&quot;
            &quot;address&quot;: &quot;address Shop 1&quot; 
            &quot;longitude&quot;: &quot;123&quot;         
            &quot;latitude&quot;: &quot;123&quot;
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/shops/2&quot;, 
            &quot;shop_id&quot;: &quot;2&quot;, 
            &quot;name&quot;: &quot;Shop 2&quot;
            &quot;address&quot;: &quot;address Shop 1&quot; 
            &quot;longitude&quot;: &quot;123&quot;         
            &quot;latitude&quot;: &quot;123&quot;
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
<h4 id="1-2-2">1.2.2 <code>POST /shop/</code> - добавить один или несколько магазинов</h4>
<p>Вид команды: POST http://api.datawiz.io/api/v1/shops/?format=json</p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>


<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает новый магазин. Важны поля: <code>shop_id</code> и <code>name</code>. Порядок следования полей не принципиален.</p>
<p>Пример запроса на добавление одного нового магазина: 
<code>POST http://api.datawiz.io/api/v1/shops/.json</code> </p>
<pre><code>{
    &quot;shop_id&quot;: &quot;124&quot;, 
    &quot;name&quot;: &quot;Склад на алексадровской&quot;, 
    &quot;address&quot;: &quot;Александрова 5А&quot;, 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания обьекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/shops/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>shop_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Поле <code>name</code> не может быть пустым.</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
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


<h4 id="1-2-3-options-shop-">1.2.3. <code>OPTIONS /shop/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/shops/</code> </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS 

{
    &quot;name&quot;: &quot;Shop List&quot;, 
    &quot;description&quot;: &quot;&quot;, 
    &quot;renders&quot;: [
        &quot;application/json&quot;, 
        &quot;text/html&quot;
    ], 
    &quot;parses&quot;: [
        &quot;application/json&quot;, 
        &quot;application/x-www-form-urlencoded&quot;, 
        &quot;multipart/form-data&quot;
    ]
}
</code></pre><h2 id="2-shops-id-id-">2. Ресурс <code>/shops/{id}</code> - определенный объект из <em>Списка магазинов</em> с идентификатором <code>{id}</code></h2>
<p>Воспользовавшись ресурсом <code>/shops/{id}</code> можно загружать с сервера объект <code>Shop</code> из <em>Списка магазинов</em>. Для выбора нужного объекта необходимо заменить <code>{id}</code> в URL ресурса на идентификатор из поля <code>shop_id</code> существующего объекта. Перечень существующих объектов и их идентификаторов можно получить воспользовавшись командой <code>GET /shops/</code> (подробнее см.выше раздел <em>&quot;1. Ресурс <code>/shops/</code> (Список магазинов, Коллекция, Только для чтения)&quot;</em>)</p>
<h3 id="2-1-shop-">2.1. Структура объекта Shop:</h3>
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
<td style="text-align:left">url этого объекта </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> магазина с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">наименование магазина</td>
</tr>
<tr>
<td><code>address</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">адреса магазина</td>
</tr>
<tr>
<td><code>open_date</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">дата открытия магазина</td>
</tr>
<tr>
<td><code>longitude</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">долгота</td>
</tr>
<tr>
<td><code>latitude</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">широта</td>
</tr>
</tbody>
</table>
<h3 id="2-2-">2.2. Доступные команды:</h3>
<p>С ресурсом <code>/shops/{id}</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить объект с <code>shop_id = {id}</code></li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="2-2-1-get-shop_id-id-">2.2.1. <code>GET</code> - получить объект с <code>shop_id = {id}</code></h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/shops/12345</code> - получить объект с <code>shop_id = 12345</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервра в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервра в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>Format = json | api</code> - установить формат данных. Аналог вышеуказанных суффиксов </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>При отправке на сервер команды <code>GET /shops/{id}</code> с пустым телом запроса сервер возвращает объект заданной структуры в формате JSON или сообщение об ошибке. </p>
<p>Например, <code>GET http://api.datawiz.io/api/v1/shops/1/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/shops/1&quot;, 
    &quot;shop_id&quot;: &quot;1&quot;, 
    &quot;name&quot;: &quot;Shop 1&quot;
    &quot;address&quot;: &quot;address Shop 1&quot; 
    &quot;longitude&quot;: &quot;123&quot;         
    &quot;latitude&quot;: &quot;123&quot;

           
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанное в ключе <code>detail</code> и/или в поле <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="2-2-2-options-shops-id-">2.2.2.<code>OPTIONS/shops/{id}/</code>- мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/shops/1/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS

{
    &quot;name&quot;: &quot;Shop Detail&quot;, 
    &quot;description&quot;: &quot;&quot;, 
    &quot;renders&quot;: [
        &quot;application/json&quot;, 
        &quot;text/html&quot;
    ], 
    &quot;parses&quot;: [
        &quot;application/json&quot;, 
        &quot;application/x-www-form-urlencoded&quot;, 
        &quot;multipart/form-data&quot;
    ]
}
</code></pre>