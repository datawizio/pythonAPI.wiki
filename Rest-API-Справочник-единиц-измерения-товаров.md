<h2 id="7-units-">7. Ресурс <code>/units/</code> (Справочник единиц измерения товаров, Коллекция)</h2>
<p><em>Справочник единиц измерения</em> - это список единиц измерение товаров (шт., кг., уп., и т.д.). С помощью ресурса <code>/units/</code> можно получить доступ к списку единиц измерения товаров, а также добавлять в справочник новые ед.измерения. </p>
<h3 id="7-1-">7.1. Структура объекта:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th style="text-align:center">размер</th>
<th style="text-align:center">Обязательное</th>
<th>Только чтение</th>
<th style="text-align:left">Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td>да</td>
<td style="text-align:left">url этого объекта </td>
</tr>
<tr>
<td><code>unit_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> единицы измерения с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">наименование единицы измерения</td>
</tr>
</tbody>
</table>
<h3 id="7-2-">7.2. Доступные команды</h3>
<p>С ресурсом <code>/units/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - добавить единицу измерения либо список единиц измерения в <em>Справочник единиц измерения</em> </li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="2-2-1-get-units-">7.2.1. <code>GET /units/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/units/</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format=json|api</code> - аналог вышеуказанных суффиксов </li>
<li><code>page_size={nn}</code> - установить размер страницы равный <code>{nn}</code> объектов </li>
<li><code>page={n}</code> - скачать страницу <code>{n}</code></li>
<li><code>search = {substring}</code> - отображать только объекты, в поле <code>name</code> которых найдено фрагмент <em>&quot;{substring}&quot;</em> </li>
<li><code>ordering=name|identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering=-name|-identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<p><em>ЗАМЕЧАНИЕ:</em> <code>identifier</code> - означает сортировать по полю <code>unit_id</code></p>
<h5 id="-">Ответ с сервера:</h5>
<p>Объект &quot;коллекция&quot; из четырех полей (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/units/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/units/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;count&quot;: 39, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/units/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/units/1-1/&quot;, 
            &quot;unit_id&quot;: &quot;1-1&quot;, 
            &quot;name&quot;: &quot;Kassa 1&quot;, 
            &quot;shop_id&quot;: &quot;1&quot;, 
            &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/1&quot;
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/units/2-1/&quot;, 
            &quot;unit_id&quot;: &quot;2-1&quot;, 
            &quot;name&quot;: &quot;Kassa 1&quot;, 
            &quot;shop_id&quot;: &quot;2&quot;, 
            &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/2&quot;
        }
    ]
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанною в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="7-2-2-post-units-">7.2.2. <code>POST /units/</code> - добавить один объект в <em>Справочник единиц измерения</em></h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/units/?format=json</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li>`format=json - взаимодействовать с сервером в формате JSON </li>
<li>`format=api - взаимодействовать с сервером в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает новый товар. Важны все поля: <code>unit_id</code>, <code>name</code>. Порядок следования полей не принципиален.</p>
<p>Пример запроса на добавление одного нового объекта в <em>Справочник единиц измерения</em>: 
<code>POST http://api.datawiz.io/api/v1/units/.json</code> </p>
<pre><code>{
    &quot;unit_id&quot;: &quot;2&quot;, 
    &quot;name&quot;: &quot;кг&quot; 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания обьекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/units/2/ 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>unit_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Поле <code>name</code> не может быть пустым.</li>
<li>Поле <code>name</code> должно быть уникальным (на сервере не должен уже существовать объект, с таким же именем)</li>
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
</code></pre><h4 id="7-2-3-post-units-bulk-">7.2.3. <code>POST /units/</code> - пакетное (<em>bulk</em>) добавление объектов в <em>Справочник единиц измерения</em></h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/units/?format=json</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li>`format=json - взаимодействовать с сервером в формате JSON </li>
<li>`format=api - взаимодействовать с сервером в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>список (list)</em>, который содержит один или более объект, описывающий новую единицу измерения. Передача на сервер объектов не по одиночке, а списком позволяет значительно увеличить скорость передачи объектов.</p>
<p>Пример запроса на пакетное добавление трёх новых объектов в <em>Справочник единиц измерения</em>:
<code>POST http://api.datawiz.io/api/v1/units/.json</code> </p>
<pre><code>[
    {
        &quot;unit_id&quot;: &quot;2&quot;, 
        &quot;name&quot;: &quot;кг&quot; 
    }, 
    {
        &quot;unit_id&quot;: &quot;4&quot;, 
        &quot;name&quot;: &quot;уп 10шт&quot;
    },
    {
        &quot;unit_id&quot;: &quot;4&quot;, 
        &quot;name&quot;: &quot;шт&quot;
    }
]
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статистику по добавленным/изменённым объектам. </p>
<p>Пример ответа сервера:</p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 1, 
    &quot;inserted&quot;: 2
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>unit_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Поле <code>name</code> не может быть пустым.</li>
<li>Поле <code>name</code> должно быть уникальным (на сервере не должен уже существовать объект, с таким же именем)</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными в позиции объекта, в котором произошла ошибка, напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>name</code> второго объекта не уникально): </p>
<pre><code>HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

[
    {}, 
    {
        &quot;name&quot;: [
            &quot;The name &#39;уп 10шт&#39; is already used for object with `unit_id`=4&quot;
        ]
    }, 
    {}
]
</code></pre><p>Как видно, ошибка произошла во втором объекте, в поле <code>name</code>. Тут же указана и причина ошибки.</p>
<h4 id="7-2-4-options-units-">7.2.4. <code>OPTIONS /units/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/units/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;name&quot;: &quot;Unit List&quot;, 
    &quot;description&quot;: &quot;Units&quot;, 
    &quot;renders&quot;: [
        &quot;application/json&quot;, 
        &quot;text/html&quot;
    ], 
    &quot;parses&quot;: [
        &quot;application/json&quot;, 
        &quot;application/x-www-form-urlencoded&quot;, 
        &quot;multipart/form-data&quot;
    ], 
    &quot;actions&quot;: {
        &quot;POST&quot;: {
            &quot;url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }, 
            &quot;unit_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 50
            }, 
            &quot;name&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;name&quot;, 
                &quot;max_length&quot;: 100
            }
        }
    }
}
</code></pre><h2 id="8-units-id-">8. Ресурс <code>units/{id}</code> - определенный объект из <em>Справочника единиц измерения</em></h2>
<p>Воспользовавшись ресурсом <code>/units/{id}</code> можно получить с сервера, модифицировать полностью и частично, а также удалить выбранный объект из <em>Справочника единиц измерения</em>. Для выбора нужного объекта необходимо заменить <code>{id}</code> в URL ресурса на идентификатор из поля <code>unit_id</code> существующего объекта. Перечень существующих объектов и их идентификаторов можно получить воспользовавшись командой &#39;GET /units/&#39; (подробнее см.раздел <em>&quot;[7. Ресурс <code>/units/</code> (Справочник единиц измерения, Коллекция)]&quot;</em>) </p>
<h3 id="8-1-">8.1. Структура объекта:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th style="text-align:center">размер</th>
<th style="text-align:center">Обязательное</th>
<th>Только чтение</th>
<th style="text-align:left">Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td>да</td>
<td style="text-align:left">url этого объекта </td>
</tr>
<tr>
<td><code>unit_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> единицы измерения с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">наименование единицы измерения</td>
</tr>
</tbody>
</table>
<h3 id="8-2-">8.2. Доступные команды:</h3>
<p>С ресурсом <code>/units/{id}</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить объект с <code>unit_id={id}</code></li>
<li><code>PUT</code> - <em>полностью</em> заменить объект на сервере новым </li>
<li><code>PATCH</code> - изменить значение <em>отдельных</em> полей объекта </li>
<li><code>DELETE</code> - изъять из <em>Справочника единиц измерения</em> объект с <code>unit_id={id}</code></li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="8-2-1-get-unit_id-id-">8.2.1. <code>GET</code> - получить объект с <code>unit_id={id}</code></h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/units/4</code> - получить объект с <code>unit_id=4</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервра в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервра в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format=json|api</code> - установить формат данных. Аналог вышеуказанных суффиксов </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>При отправке на сервер команды <code>GET /units/{id}</code> с пустым телом запроса сервер возвращает объект заданной структуры в формате JSON или сообщение об ошибке. </p>
<p>Например, <code>GET http://api.datawiz.io/api/v1/units/4/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/units/4/&quot;, 
    &quot;unit_id&quot;: &quot;4&quot;, 
    &quot;name&quot;: &quot;шт&quot;
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="8-2-2-put-units-id-">8.2.2. <code>PUT /units/{id}/</code> - <em>полностью</em> заменить объект на сервере новым</h4>
<p>Фактически данный запрос работает, как два последовательных запроса: 
1 Удалить объект со старым unit_id = {id} (<code>DELETE</code>) 
2 Создать новый объект с новым <code>unit_id</code> (<code>POST</code>) </p>
<p>Вид команды: <code>PUT http://api.datawiz.io/api/v1/units/4/.json</code> - заменить объект с unit_id=&quot;4&quot; на другой </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format=json</code> - взаимодействовать с сервером в формате JSON</li>
<li><code>format=api</code> - взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект с новым значением объекта </p>
<p>Важны все поля: <code>unit_id</code>, <code>name</code>. </p>
<p>Пример запроса на замену объекта в <em>Справочнике единиц измерения</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/units/4/.json</code></p>
<pre><code>{
    &quot;unit_id&quot;: &quot;44&quot;, 
    &quot;name&quot;: &quot;Шт.&quot;
}
}
</code></pre><p>Здесь замене подлежат поля <code>unit_id</code> и <code>name</code>. Нужно заметить, что при замене значения ключевого поля (<code>identifier</code>, в данном случае - <code>unit_id</code>), данное поле изменяется везде, и все связи сохраняются.</p>
<h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и измененный объект с заполненным полем <code>url</code>. </p>
<p>ПРИМЕЧАНИЕ. Если менялось поле <code>unit_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/units/5/&quot;, 
    &quot;unit_id&quot;: &quot;5&quot;, 
    &quot;name&quot;: &quot;Шт.&quot;
}
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>unit_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Поле <code>name</code> не может быть пустым.</li>
<li>Поле <code>name</code> должно быть уникальным (на сервере не должен уже существовать объект, с таким же именем)</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="8-2-3-patch-units-id-">8.2.3. <code>PATCH /units/{id}/</code> - изменить значение <em>отдельных</em> полей объекта</h4>
<p>Команда <code>PATCH</code> используется, если нужно изменить отдельные поля объекта. Команда <code>PATCH</code> во всем похожа на команду <code>PUT</code>, только в ней можно указывать не весь объект, а только те поля, которые необходимо изменить. </p>
<p>Вид команды: <code>PATCH http://api.datawiz.io/api/v1/units/5/.json</code> - заменить отдельные поля объекта с <code>unit_id=5</code> на другие</p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format=json</code> - взаимодействовать с сервером в формате JSON</li>
<li><code>format=api</code> - взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект с новым значением <em>отдельных</em> полей объекта </p>
<p>Важны все поля: <code>unit_id</code>, <code>name</code>. </p>
<p>Пример запроса на замену значения полей <code>name</code> для объекта с <code>unit_id=5</code> в <em>Справочнике единиц измерения</em>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/units/5/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;Уп.5шт.&quot; 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и измененный объект с заполненным полем <code>url</code>. </p>
<p>ПРИМЕЧАНИЕ! Если менялось поле <code>unit_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/units/5/&quot;, 
    &quot;unit_id&quot;: &quot;5&quot;, 
    &quot;name&quot;: &quot;Уп.5шт.&quot;
}
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>unit_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Поле <code>name</code> не может быть пустым.</li>
<li>Поле <code>name</code> должно быть уникальным (на сервере не должен уже существовать объект, с таким же именем)</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="8-2-4-delete-units-id-">8.2.4. <code>DELETE /units/{id}/</code> - изъять из <em>Справочника единиц измерения</em></h4>
<p>Команда <code>DELETE</code> используется для извлечения указанного объекта из <em>Справочника единиц измерения</em> </p>
<p>Вид команды: <code>DELETE http://api.datawiz.io/api/v1/units/100/</code> - изъять обьект с unit_id=<code>100</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format=json</code> - взаимодействовать с сервером в формате JSON</li>
<li><code>format=api</code> - взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Данные запроса:</h5>
<p>В запросе ничего передавать не нужно. </p>
<h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса <em>204 NO CONTENT</em>.</p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 204 NO CONTENT 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>Нельзя удалить единицу измерения, которая используется в <em>Номенклатуре</em> (<em>Справочнике по товарам</em>)</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="8-2-5-options-units-id-">8.2.5.<code>OPTIONS /units/{id}/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/units/1-100/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;name&quot;: &quot;Unit Instance&quot;, 
    &quot;description&quot;: &quot;Units&quot;, 
    &quot;renders&quot;: [
        &quot;application/json&quot;, 
        &quot;text/html&quot;
    ], 
    &quot;parses&quot;: [
        &quot;application/json&quot;, 
        &quot;application/x-www-form-urlencoded&quot;, 
        &quot;multipart/form-data&quot;
    ], 
    &quot;actions&quot;: {
        &quot;PUT&quot;: {
            &quot;url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }, 
            &quot;unit_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 50
            }, 
            &quot;name&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;name&quot;, 
                &quot;max_length&quot;: 100
            }
        }
    }
}
</code></pre>
