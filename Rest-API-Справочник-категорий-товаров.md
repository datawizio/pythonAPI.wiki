<h2 id="5-categories-">5. Ресурс <code>/categories/</code> (Справочник категорий товаров, Коллекция)</h2>
<p><em>Справочник категорий товаров</em> - это иерархический (древовидный) список категорий товаров. С помощью ресурса <code>/categories/</code> можно получить доступ к списку категорий товаров, а также добавлять в справочник новые категории и удалять ненужные. </p>
<h3 id="5-1-">5.1. Структура объекта:</h3>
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
<td><code>category_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> категории товара с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>parent_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">идентификатор родительской категории или null (для категорий верхнего уровня). <code>parent_id</code> должне соответствовать <code>id</code> категории товара с клиентской бухгалтерской программы</td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">наименование категории товара</td>
</tr>
<tr>
<td><code>parent_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td>да</td>
<td style="text-align:left">URL родительской категории</td>
</tr>
</tbody>
</table>
<h3 id="5-2-">5.2. Доступные команды</h3>
<p>С ресурсом <code>/categories/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - добавить новую категорию товара либо список категорий в <em>Справочник категорий товаров</em> </li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="5-2-1-get-categories-">5.2.1. <code>GET /categories/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/categories/</code> </p>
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
<li><code>parent_id={n}</code> - отображать только категории, принадлежащие родительской категории с <code>category id={n}</code></li>
<li><code>search = {substring}</code> - отображать только объекты, в поле <code>name</code> которых найдено фрагмент <em>&quot;{substring}&quot;</em> </li>
<li><code>ordering=name</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering=-name</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>Объект &quot;коллекция&quot; состоит из четырех полей (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/categories/.json/?search=unknown-name</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов, полученных по запросу: &quot;вернуть всех &#39;детей&#39; указанной категории&quot;: 
<code>GET http://api.datawiz.io/api/v1/categories/?parent_id=2</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;count&quot;: 2, 
    &quot;next&quot;: null, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/3/&quot;, 
            &quot;category_id&quot;: &quot;3&quot;, 
            &quot;name&quot;: &quot;cat1&quot;, 
            &quot;parent_id&quot;: &quot;2&quot;, 
            &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/4/&quot;, 
            &quot;category_id&quot;: &quot;4&quot;, 
            &quot;name&quot;: &quot;cat2&quot;, 
            &quot;parent_id&quot;: &quot;2&quot;, 
            &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;
        }
    ]
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записаннoe в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="5-2-2-post-categories-">5.2.2. <code>POST /categories/</code> - добавить один объект в <em>Справочник категорий товаров</em></h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/categories/?format=json</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format=json</code> - взаимодействовать с сервером в формате JSON </li>
<li><code>format=api</code> - взаимодействовать с сервером в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает новую категорию. Важны все поля: <code>category_id</code>, <code>parent_id</code>  и <code>name</code>. Поле <code>parent_id</code> может принимать значение null, если категория не имеет родителя (категория верхнего уровня). Порядок следования полей не принципиален.</p>
<p>Пример запроса на добавление одного нового объекта в <em>Справочник категорий товаров</em>: 
<code>POST http://api.datawiz.io/api/v1/categories/.json</code> </p>
<pre><code>{
    &quot;category_id&quot;: &quot;124&quot;, 
    &quot;name&quot;: &quot;Хлебо-булочные изделия&quot;, 
    &quot;parent_id&quot;: &quot;2&quot;, 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания обьекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/categories/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>category_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если не существует родительской категории с указанным идентификатором <code>parent_id</code> </li>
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
</code></pre><h4 id="5-2-3-post-categories-bulk-">5.2.3. <code>POST /categories/</code> - пакетное (<em>bulk</em>) добавление объектов в <em>Справочник категорий товаров</em></h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/categories/?format=json</code> </p>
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
<p>В запросе передается JSON-объект типа <em>список (list)</em>, который содержит один или более объект, описывающий новую категорию. Передача на сервер объектов не по одиночке, а списком позволяет значительно увеличить скорость передачи данных.</p>
<p>Пример запроса на пакетное добавление трёх новых объектов в <em>Справочник категорий товаров</em>:
<code>POST http://api.datawiz.io/api/v1/categories/.json</code> </p>
<pre><code>[
    {
        &quot;category_id&quot;: &quot;124&quot;, 
        &quot;name&quot;: &quot;Хлебо-булочные изделия&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    },
    {
        &quot;category_id&quot;: &quot;125&quot;, 
        &quot;name&quot;: &quot;Молочные продукты&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    },
    {
        &quot;category_id&quot;: &quot;126&quot;, 
        &quot;name&quot;: &quot;Кулинария&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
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
<li>Если объект с идентификатором <code>category_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если УЖЕ не существует родительской категории с указанным идентификатором <code>parent_id</code> </li>
<li>Поле <code>name</code> не может быть пустым.</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными в позиции объекта, в котором произошла ошибка, напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>parent_id</code> первого объекта передано неверным): </p>
<pre><code>HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

[
    {
        &quot;parent_id&quot;: [
            &quot;Parent category with id=122 does not exist&quot;
        ]
    }, 
    {}
]
</code></pre><p>Как видно, ошибка произошла в первом объекте, в поле <code>parent_id</code>. Тут же указана и причина ошибки.</p>
<h4 id="5-2-4-options-categories-">5.2.4. <code>OPTIONS /categories/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/categories/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;name&quot;: &quot;Category List&quot;, 
    &quot;description&quot;: &quot;Categories&quot;, 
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
            &quot;category_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;name&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;name&quot;, 
                &quot;max_length&quot;: 200
            }, 
            &quot;parent_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;parent_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }
        }
    }
}
</code></pre><h2 id="6-categories-id-">6. Ресурс <code>categories/{id}</code> - определенный объект из <em>Справочника категорий товаров</em></h2>
<p>Воспользовавшись ресурсом <code>/categories/{id}</code> можно получить с сервера, модифицировать полностью и частично, а также удалить выбранный объект из <em>Справочника категорий товаров</em>. Для выбора нужного объекта необходимо заменить <code>{id}</code> в URL ресурса на идентификатор из поля <code>category_id</code> существующего объекта. Перечень существующих объектов и их идентификаторов можно получить воспользовавшись командой &#39;GET /categories/&#39; (подробнее см.раздел <em>&quot;[5. Ресурс <code>/categories/</code> (Справочник категорий товаров, Коллекция)]&quot;</em>) </p>
<h3 id="6-1-">6.1. Структура объекта:</h3>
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
<td><code>category_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> категории товара с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>parent_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">идентификатор родительской категории или null (для категорий верхнего уровня). <code>parent_id</code> должне соответствовать <code>id</code> категории товара с клиентской бухгалтерской программы</td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">наименование категории товара</td>
</tr>
<tr>
<td><code>parent_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td>да</td>
<td style="text-align:left">URL родительской категории</td>
</tr>
</tbody>
</table>
<h3 id="6-2-">6.2. Доступные команды:</h3>
<p>С ресурсом <code>/categories/{id}</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить объект с <code>category_id={id}</code></li>
<li><code>PUT</code> - <em>полностью</em> заменить объект на сервере новым </li>
<li><code>PATCH</code> - изменить значение <em>отдельных</em> полей объекта </li>
<li><code>DELETE</code> - изъять из <em>Справочника категорий товаров</em> объект с <code>category_id={id}</code></li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="6-2-1-get-category_id-id-">6.2.1. <code>GET</code> - получить объект с <code>category_id={id}</code></h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/categories/1-1</code> - получить объект с <code>category_id=&quot;1-1&quot;</code> </p>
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
<p>При отправке на сервер команды <code>GET /categories/{id}</code> с пустым телом запроса сервер возвращает объект заданной структуры в формате JSON или сообщение об ошибке. </p>
<p>Например, <code>GET http://api.datawiz.io/api/v1/categories/126/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/126/&quot;, 
    &quot;category_id&quot;: &quot;126&quot;, 
    &quot;name&quot;: &quot;Кулинария&quot;, 
    &quot;parent_id&quot;: &quot;2&quot;, 
    &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;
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
</code></pre><h4 id="6-2-2-put-categories-id-">6.2.2. <code>PUT /categories/{id}/</code> - <em>полностью</em> заменить объект на сервере новым</h4>
<p>Фактически данный запрос работает, как два последовательных запроса: 
1 Удалить объект со старым category_id = {id} (<code>DELETE</code>) 
2 Создать новый объект с новым <code>category_id</code> (<code>POST</code>) </p>
<p>Вид команды: <code>PUT http://api.datawiz.io/api/v1/categories/126/.json</code> - заменить объект с category_id=&quot;126&quot; на другой </p>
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
<p>Важны все три поля: <code>category_id</code>, <code>parent_id</code> и <code>name</code>. Поле <code>parent_id</code> может принимать значение null, если категория не имеет родителя (категория верхнего уровня). Порядок следования полей не принципиален.</p>
<p>Пример запроса на замену объекта в <em>Списке кассовых терминалов</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/categories/126/.json</code> </p>
<pre><code>{
     &quot;category_id&quot;: &quot;126&quot;, 
     &quot;name&quot;: &quot;Кулинария (новая)&quot;,
     &quot;parent_id&quot;: &quot;3&quot;
}
</code></pre><p>Здесь замене подлежат поля <code>parent_id</code> и <code>name</code>. Нужно заметить, что при замене значения ключевого поля (<code>identifier</code>, в данном случае - <code>category_id</code>), данное поле изменяется везде, и все связи сохраняются.</p>
<h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и статус создания обьекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/categories/126/
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>category_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если УЖЕ не существует родительской категории с указанным идентификатором <code>parent_id</code> </li>
<li>Поле <code>name</code> не может быть пустым.</li>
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
</code></pre><h4 id="6-2-3-patch-categories-id-">6.2.3. <code>PATCH /categories/{id}/</code> - изменить значение <em>отдельных</em> полей объекта</h4>
<p>Команда <code>PATCH</code> используется, если нужно изменить отдельные поля объекта. Команда <code>PATCH</code> во всем похожа на команду <code>PUT</code>, только в ней можно указывать не весь объект, а только те поля, которые необходимо изменить. </p>
<p>Вид команды: <code>PATCH http://api.datawiz.io/api/v1/categories/1-100/.json</code> - заменить отдельные поля объекта с <code>category_id=1-100</code> на другие</p>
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
<p>Важны все три поля: <code>category_id</code>, <code>shop_id</code> и <code>name</code>. </p>
<p>Пример запроса на замену значения поля <code>name</code> для объекта с <code>category_id=100</code> в <em>Справочнике категорий товаров</em>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/categories/100/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;category #100&quot; 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и измененный объект с заполненным полем <code>url</code>. </p>
<p>ПРИМЕЧАНИЕ! Если менялось поле <code>category_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/100/&quot;, 
    &quot;category_id&quot;: &quot;100&quot;, 
    &quot;name&quot;: &quot;category #100&quot;, 
    &quot;parent_id&quot;: &quot;3&quot;, 
    &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/3/&quot;
}
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>category_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если УЖЕ не существует родительской категории с указанным идентификатором <code>parent_id</code> </li>
<li>Поле <code>name</code> не может быть пустым.</li>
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
</code></pre><h4 id="6-2-4-delete-categories-id-">6.2.4. <code>DELETE /categories/{id}/</code> - изъять из <em>Справочника категорий товаров</em></h4>
<p>Команда <code>DELETE</code> используется для извлечения указанного объекта из <em>Справочника категорий товаров</em> </p>
<p>Вид команды: <code>DELETE http://api.datawiz.io/api/v1/categories/100/</code> - изъять обьект с category_id=<code>100</code></p>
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
<li>Нельзя удалить категорию, если у нее есть &#39;дети&#39; и/или на нее ссылаются объекты из <em>Справочника номенклатуры</em> (<em>Справочника товаров</em>) (см.ниже) </li>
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
</code></pre><h4 id="6-2-5-options-categories-id-">6.2.5.<code>OPTIONS /categories/{id}/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/categories/100/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;name&quot;: &quot;Category Instance&quot;, 
    &quot;description&quot;: &quot;Categories&quot;, 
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
            &quot;category_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;name&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;name&quot;, 
                &quot;max_length&quot;: 200
            }, 
            &quot;parent_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;parent_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }
        }
    }
}
</code></pre>