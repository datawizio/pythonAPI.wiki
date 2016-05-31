<h2 id="3-terminals-">3. Ресурс <code>/terminals/</code> (Список кассовых терминалов для каждого из магазинов, Коллекция)</h2>
<p><em>Список кассовых терминалов</em> - это список терминалов обслуживания покупателей (кассовые терминалов) применительно к каждому магазину торговой сети. С помощью ресурса <code>/terminals/</code> можно получить доступ к списку кассовых терминалов, а также добавлять в справочник новые терминалы. </p>
<h3 id="3-1-">3.1. Структура объекта:</h3>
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
<td><code>terminal_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> кассового терминала с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">код магазина из справочника <code>/shops/</code> (см.п.1)</td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">наименование (либо код) кассового терминала, принятый для его обозначение в конкретном магазине</td>
</tr>
<tr>
<td><code>shop_url</code></td>
<td>URL</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">URL магазина</td>
</tr>
</tbody>
</table>
<h3 id="3-2-">3.2. Доступные команды</h3>
<p>С ресурсом <code>/terminals/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - добавить новый терминал либо список терминалов в <em>Список кассовых терминалов</em> </li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="2-2-1-get-terminals-">3.2.1. <code>GET /terminals/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://bi.datawiz.io/api/v1/terminals/</code> </p>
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
<li><code>shop_id={n}</code> - отображать только терминалы, принадлежащие магазину с id=<code>{n}</code></li>
<li><code>search = {substring}</code> - отображать только объекты, в поле <code>name</code> которых найдено фрагмент <em>&quot;{substring}&quot;</em> </li>
<li><code>ordering=name|identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering=-name|-identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<p><em>ЗАМЕЧАНИЕ:</em> <code>identifier</code> - означает сортировать по полю <code>terminal_id</code></p>
<h5 id="-">Ответ с сервера:</h5>
<p>Объект &quot;коллекция&quot; из четырех полей (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://bi.datawiz.io/api/v1/terminals/.json/?search=unknown-shop_id</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
<code>GET http://bi.datawiz.io/api/v1/terminals/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;count&quot;: 39, 
    &quot;next&quot;: &quot;http://bi.datawiz.io/api/v1/terminals/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;url&quot;: &quot;http://bi.datawiz.io/api/v1/terminals/1-1/&quot;, 
            &quot;terminal_id&quot;: &quot;1-1&quot;, 
            &quot;name&quot;: &quot;Kassa 1&quot;, 
            &quot;shop_id&quot;: &quot;1&quot;, 
            &quot;shop_url&quot;: &quot;http://bi.datawiz.io/api/v1/shops/1&quot;
        }, 
        {
            &quot;url&quot;: &quot;http://bi.datawiz.io/api/v1/terminals/2-1/&quot;, 
            &quot;terminal_id&quot;: &quot;2-1&quot;, 
            &quot;name&quot;: &quot;Kassa 1&quot;, 
            &quot;shop_id&quot;: &quot;2&quot;, 
            &quot;shop_url&quot;: &quot;http://bi.datawiz.io/api/v1/shops/2&quot;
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
</code></pre><h4 id="3-2-2-post-terminals-">3.2.2. <code>POST /terminals/</code> - добавить один объект в <em>Список кассовых терминалов</em></h4>
<p>Вид команды: <code>POST http://bi.datawiz.io/api/v1/terminals/?format=json</code> </p>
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
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает новый товар. Важны все три поля: <code>terminal_id</code>, <code>shop_id</code> и <code>name</code>. Порядок следования полей не принципиален.</p>
<p>Пример запроса на добавление одного нового объекта в <em>Список кассовых терминалов</em>: 
<code>POST http://bi.datawiz.io/api/v1/terminals/.json</code> </p>
<pre><code>{
     &quot;terminal_id&quot;: &quot;1-4&quot;,
     &quot;shop_id&quot;: &quot;1&quot;,
     &quot;name&quot;: &quot;New terminal&quot;
     &quot;shop_url&quot;: &quot;!!!;
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания обьекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://bi.datawiz.io/api/v1/terminals/1-4/
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>terminal_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если не существует магазина с указанным идентификатором <code>shop_id</code> </li>
<li>Поле <code>name</code> не может быть пустым.</li>
<li>Поле <code>name</code> должно быть уникальным в пределах одного магазина</li>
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
</code></pre><h4 id="3-2-3-post-terminals-bulk-">3.2.3. <code>POST /terminals/</code> - пакетное (<em>bulk</em>) добавление объектов в <em>Список кассовых терминалов</em></h4>
<p>Вид команды: <code>POST http://bi.datawiz.io/api/v1/terminals/?format=json</code> </p>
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
<p>В запросе передается JSON-объект типа <em>список (list)</em>, который содержит один или более объект, описывающий новый терминал. Передача на сервер объектов не по одиночке, а списком позволяет значительно увеличить скорость передачи объектов.</p>
<p>Пример запроса на пакетное добавление трёх новых объектов в <em>Список кассовых терминалов</em>:
<code>POST http://bi.datawiz.io/api/v1/terminals/.json</code> </p>
<pre><code>[
   {
     &quot;terminal_id&quot;: &quot;1-4&quot;,
     &quot;shop_id&quot;: &quot;1&quot;,
     &quot;name&quot;: &quot;Terminal 4&quot;,
     &quot;shop_url&quot;: &quot;!!!&quot; 
   },
   {
     &quot;terminal_id&quot;: &quot;2-1&quot;,
     &quot;shop_id&quot;: &quot;2&quot;,
     &quot;name&quot;: &quot;Kassa 1&quot;,
     &quot;shop_url&quot;: &quot;!!!&quot;  
   },
   {
     &quot;terminal_id&quot;: &quot;2-2&quot;,
     &quot;shop_id&quot;: &quot;2&quot;,
     &quot;name&quot;: &quot;Kassa 2&quot;,
     &quot;shop_url&quot;: &quot;!!!&quot;  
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
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 3
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>terminal_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если не существует магазина с указанным идентификатором <code>shop_id</code> </li>
<li>Поле <code>name</code> не может быть пустым</li>
<li>Поле <code>name</code> должно быть уникальным в пределах одного магазина</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными в позиции объекта, в котором произошла ошибка, напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>shop_id</code> второго объекта передано неверным): </p>
<pre><code>HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

[
    {}, 
    {
        &quot;shop_id&quot;: [
            &quot;Shop with id=33 does not exist&quot;
        ]
    }, 
    {}
]
</code></pre><p>Как видно, ошибка произошла во втором объекте, в поле <code>shop_id</code>. Тут же указана и причина ошибки.</p>
<h4 id="3-2-4-options-terminals-">3.2.4. <code>OPTIONS /terminals/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/terminals/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;name&quot;: &quot;Terminal List&quot;, 
    &quot;description&quot;: &quot;Terminals&quot;, 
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
            &quot;terminal_id&quot;: {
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
            }, 
            &quot;shop_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 50
            }, 
            &quot;shop_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }
        }
    }
}
</code></pre><h2 id="4-terminals-id-">4. Ресурс <code>terminals/{id}</code> - определенный объект из <em>Списка кассовых терминалов</em></h2>
<p>Воспользовавшись ресурсом <code>/terminals/{id}</code> можно получить с сервера, модифицировать полностью и частично, а также удалить выбранный объект из <em>Списка кассовых терминалов</em>. Для выбора нужного объекта необходимо заменить <code>{id}</code> в URL ресурса на идентификатор из поля <code>terminal_id</code> существующего объекта. Перечень существующих объектов и их идентификаторов можно получить воспользовавшись командой &#39;GET /terminals/&#39; (подробнее см.раздел <em>&quot;[3. Ресурс <code>/terminals/</code> (Список кассовых терминалов для каждого из магазинов, Коллекция)]&quot;</em>) </p>
<h3 id="4-1-">4.1. Структура объекта:</h3>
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
<td><code>terminal_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">должен быть уникальным и соответствовать<code>id</code> кассового терминала с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">код магазина из справочника <code>/shops/</code> (см.п.1)</td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">наименование (либо код) кассового терминала, принятый для его обозначение в конкретном магазине</td>
</tr>
<tr>
<td><code>shop_url</code></td>
<td>URL</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">URL магазина</td>
</tr>
</tbody>
</table>
<h3 id="4-2-">4.2. Доступные команды:</h3>
<p>С ресурсом <code>/terminals/{id}</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить объект с <code>terminal_id={id}</code></li>
<li><code>PUT</code> - <em>полностью</em> заменить объект на сервере новым </li>
<li><code>PATCH</code> - изменить значение <em>отдельных</em> полей объекта </li>
<li><code>DELETE</code> - изъять из <em>Списка кассовых терминалов</em> объект с <code>terminal_id={id}</code></li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="4-2-1-get-terminal_id-id-">4.2.1. <code>GET</code> - получить объект с <code>terminal_id={id}</code></h4>
<p>Вид команды: <code>GET http://bi.datawiz.io/api/v1/terminals/CAT11</code> - получить объект с <code>terminal_id=&quot;CAT11&quot;</code> </p>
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
<p>При отправке на сервер команды <code>GET /terminals/{id}</code> с пустым телом запроса сервер возвращает объект заданной структуры в формате JSON или сообщение об ошибке. </p>
<p>Например, <code>GET http://bi.datawiz.io/api/v1/terminals/1-1/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://bi.datawiz.io/api/v1/terminals/1-1/&quot;, 
    &quot;terminal_id&quot;: &quot;1-1&quot;, 
    &quot;name&quot;: &quot;Kassa 1&quot;, 
    &quot;shop_id&quot;: &quot;1&quot;, 
    &quot;shop_url&quot;: &quot;http://bi.datawiz.io/api/v1/shops/1&quot;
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
</code></pre><h4 id="4-2-2-put-terminals-id-">4.2.2. <code>PUT /terminals/{id}/</code> - <em>полностью</em> заменить объект на сервере новым</h4>
<p>Фактически данный запрос работает, как два последовательных запроса: 
1 Удалить объект со старым terminal_id = {id} (<code>DELETE</code>) 
2 Создать новый объект с новым <code>terminal_id</code> (<code>POST</code>) </p>
<p>Вид команды: <code>PUT http://bi.datawiz.io/api/v1/terminals/1-1/.json</code> - заменить объект с terminal_id=&quot;1-1&quot; на другой </p>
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
<p>Важны все три поля: <code>terminal_id</code>, <code>shop_id</code> и <code>name</code>. </p>
<p>Пример запроса на замену объекта в <em>Списке кассовых терминалов</em>: </p>
<p><code>PUT http://bi.datawiz.io/api/v1/terminals/1-1/.json</code> </p>
<pre><code>{
     &quot;terminal_id&quot;: &quot;1-100&quot;, 
     &quot;name&quot;: &quot;Another Name&quot;,
     &quot;shop_id&quot;: &quot;1&quot;
}
</code></pre><p>Здесь замене подлежат поля <code>terminal_id</code> и <code>name</code>. Нужно заметить, что при замене значения ключевого поля (<code>identifier</code>, в данном случае - <code>terminal_id</code>), данное поле изменяется везде, и все связи сохраняются.</p>
<h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и измененный объект с заполненным полем <code>url</code>. </p>
<p>ПРИМЕЧАНИЕ. Если менялось поле <code>terminal_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
    &quot;url&quot;: &quot;http://bi.datawiz.io/api/v1/terminals/1-100/&quot;, 
    &quot;terminal_id&quot;: &quot;1-100&quot;, 
    &quot;name&quot;: &quot;Another Name&quot;, 
    &quot;shop_id&quot;: &quot;1&quot;, 
    &quot;shop_url&quot;: &quot;http://bi.datawiz.io/api/v1/shops/1&quot;
}
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>При замене нельзя указать другой <code>terminal_id</code>, если уже существует объект с таким же <code>terminal_id</code></li>
<li>Поле <code>shop_id</code> должно содержать корректное значение из справочника <em>Список магазинов</em> (см.п.1)</li>
<li>Поле <code>name</code> не может быть пустым</li>
<li>Поле <code>name</code> должно быть уникальным в пределах одного магазина</li>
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
</code></pre><h4 id="4-2-3-patch-terminals-id-">4.2.3. <code>PATCH /terminals/{id}/</code> - изменить значение <em>отдельных</em> полей объекта</h4>
<p>Команда <code>PATCH</code> используется, если нужно изменить отдельные поля объекта. Команда <code>PATCH</code> во всем похожа на команду <code>PUT</code>, только в ней можно указывать не весь объект, а только те поля, которые необходимо изменить. </p>
<p>Вид команды: <code>PATCH http://bi.datawiz.io/api/v1/terminals/1-100/.json</code> - заменить отдельные поля объекта с <code>terminal_id=1-100</code> на другие</p>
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
<p>Важны все три поля: <code>terminal_id</code>, <code>shop_id</code> и <code>name</code>. </p>
<p>Пример запроса на замену значения поля <code>name</code> для объекта с <code>terminal_id=1-100</code> в <em>Списке кассовых терминалов</em>: </p>
<p><code>PATCH http://bi.datawiz.io/api/v1/terminals/1-100/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;Terminal #100&quot; 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и измененный объект с заполненным полем <code>url</code>. </p>
<p>ПРИМЕЧАНИЕ! Если менялось поле <code>terminal_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;url&quot;: &quot;http://bi.datawiz.io/api/v1/terminals/1-100/&quot;, 
    &quot;terminal_id&quot;: &quot;1-100&quot;, 
    &quot;name&quot;: &quot;Terminal #100&quot;, 
    &quot;shop_id&quot;: &quot;1&quot;, 
    &quot;shop_url&quot;: &quot;http://bi.datawiz.io/api/v1/shops/1&quot;
}
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>При замене нельзя указывать другой <code>terminal_id</code>, если уже существует объект с таким же <code>terminal_id</code>. </li>
<li>Поле <code>shop_id</code> должно содержать корректное значение из справочника <em>Список магазинов</em> (см.п.1)</li>
<li>Поле <code>name</code> не может быть пустым</li>
<li>Поле <code>name</code> должно быть уникальным в пределах одного магазина</li>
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
</code></pre><h4 id="4-2-4-delete-terminals-id-">4.2.4. <code>DELETE /terminals/{id}/</code> - изъять из <em>Списка кассовых терминалов</em></h4>
<p>Команда <code>DELETE</code> используется для извлечения указанного объекта из <em>Списка кассовых терминалов</em> </p>
<p>Вид команды: <code>DELETE http://bi.datawiz.io/api/v1/terminals/1-100/</code> - изъять обьект с terminal_id=<code>1-100</code></p>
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
<li>Нельзя удалить терминал, который используется в чеках </li>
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
</code></pre><h4 id="4-2-5-options-terminals-id-">4.2.5.<code>OPTIONS /terminals/{id}/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/terminals/1-100/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;name&quot;: &quot;Terminal Instance&quot;, 
    &quot;description&quot;: &quot;my Terminal doc&quot;, 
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
            &quot;terminal_id&quot;: {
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
            }, 
            &quot;shop_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 50
            }, 
            &quot;shop_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }
        }
    }
}
</code></pre>