<h2 id="11-loyalty-">11. Ресурс <code>/loyalty/</code> (Список клиентов, участвующих в программе лояльности, Коллекция)</h2>
<p><em>Список клиентов, участвующих в программе лояльности</em> - это список покупателей, зарегистрировавшихся в программе лояльности сети магазинов. С помощью данного списка владельцы сети могут изучать предпочтения своих покупателей, мониторить частоту покупок, проводить маркетинговые акции и т.д.. С помощью ресурса <code>/loyalty/</code> можно получить доступ к списку клиентов, участвующих в программе лояльности, а также добавлять в справочник новых учасников программы. </p>
<h3 id="11-1-">11.1. Структура объекта:</h3>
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
<td><code>loyalty_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> учасника программы лояльности с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>cardno</code></td>
<td>строка</td>
<td style="text-align:center">20</td>
<td style="text-align:center">нет</td>
<td>нет</td>
<td style="text-align:left">номер дисконтной карты</td>
</tr>
<tr>
<td><code>discount</code></td>
<td>число</td>
<td style="text-align:center">20.4</td>
<td style="text-align:center">нет</td>
<td>нет</td>
<td style="text-align:left">скидка</td>
</tr>
<tr>
<td><code>client_name</code></td>
<td>строка</td>
<td style="text-align:center">200</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">ФИО покупателя, учасника программы лояльности</td>
</tr>
<tr>
<td><code>client_birthday</code></td>
<td>дата</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">день рождения покупателя, участника программы лояльности</td>
</tr>
<tr>
<td><code>is_male</code></td>
<td>булевый</td>
<td style="text-align:center">1</td>
<td style="text-align:center">нет</td>
<td>нет</td>
<td style="text-align:left">пол покупателя: 0 - женский, 1 - мужской</td>
</tr>
</tbody>
</table>
<h3 id="11-2-">11.2. Доступные команды</h3>
<p>С ресурсом <code>/loyalty/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - добавить запись либо множество записей в <em>Список клиентов, участвующих в программе лояльности</em> </li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="2-2-1-get-loyalty-">11.2.1. <code>GET /loyalty/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/loyalty/</code> </p>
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
<li><code>is_male={True,False}</code> - отображать только: True-<em>мужчин</em> либо False-<em>женщин</em></li>
<li><code>search = {substring}</code> - отображать только объекты, в полях <code>client_name</code> либо <code>cardno</code> которых найдено фрагмент <em>&quot;{substring}&quot;</em> </li>
<li><code>ordering=cardno|client_name|client_birthday|identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering=-cardno|-client_name|-client_birthday|-identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<p><em>ЗАМЕЧАНИЕ:</em> <code>identifier</code> - означает сортировать по полю <code>loyalty_id</code></p>
<h5 id="-">Ответ с сервера:</h5>
<p>Объект &quot;коллекция&quot; из четырех полей (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/loyalty/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/loyalty/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;count&quot;: 3, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/loyalty/?page=2&amp;page_size=2&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/loyalty/3/&quot;, 
            &quot;loyalty_id&quot;: &quot;3&quot;, 
            &quot;cardno&quot;: &quot;33&quot;, 
            &quot;discount&quot;: &quot;15.00&quot;, 
            &quot;client_name&quot;: &quot;Mariya&quot;, 
            &quot;client_birthday&quot;: &quot;1982-11-17T00:00:00&quot;, 
            &quot;is_male&quot;: false, 
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/loyalty/2/&quot;, 
            &quot;loyalty_id&quot;: &quot;2&quot;, 
            &quot;cardno&quot;: &quot;22&quot;, 
            &quot;discount&quot;: &quot;10.00&quot;, 
            &quot;client_name&quot;: &quot;Vlad&quot;, 
            &quot;client_birthday&quot;: &quot;1976-05-12T00:00:00&quot;, 
            &quot;is_male&quot;: true, 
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
</code></pre><h4 id="11-2-2-post-loyalty-">11.2.2. <code>POST /loyalty/</code> - добавить одну запись в <em>Список клиентов, участвующих в программе лояльности</em></h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/loyalty/?format=json</code> </p>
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
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает новый товар. Важны поля: <code>loyalty_id</code>, <code>client_name</code>, <code>client_birthday</code>. Порядок следования полей не принципиален.</p>
<p>Пример запроса на добавление одного нового объекта в <em>Список клиентов, участвующих в программе лояльности</em>: 
<code>POST http://api.datawiz.io/api/v1/loyalty/.json</code> </p>
<pre><code>{
    &quot;loyalty_id&quot;: &quot;3&quot;, 
    &quot;cardno&quot;: &quot;33&quot;, 
    &quot;discount&quot;: &quot;15&quot;, 
    &quot;client_name&quot;: &quot;Mariya&quot;, 
    &quot;client_birthday&quot;: &quot;1982-11-17&quot;, 
    &quot;is_male&quot;: false, 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания обьекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/loyalty/3/ 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>loyalty_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Формат даты в поле <code>client_birthday</code> должен быть:  &#39;YYYY-MM-DD&#39; </li>
<li>Все остальные поля могут быть <code>null</code></li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>client_birthday</code> заполнено некоректно): </p>
<pre><code>HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;client_birthday&quot;: [
        &quot;Date has wrong format. Use one of these formats instead: YYYY[-MM[-DD]], YYYY-MM-DD&quot;
    ]
}
</code></pre><h4 id="11-2-3-post-loyalty-bulk-">11.2.3. <code>POST /loyalty/</code> - пакетное (<em>bulk</em>) добавление объектов в <em>Список клиентов, участвующих в программе лояльности</em></h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/loyalty/?format=json</code> </p>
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
<p>Пример запроса на пакетное добавление трёх новых объектов в <em>Список клиентов, участвующих в программе лояльности</em>:
<code>POST http://api.datawiz.io/api/v1/loyalty/.json</code> </p>
<pre><code>[
    {
        &quot;loyalty_id&quot;: &quot;10&quot;, 
        &quot;cardno&quot;: &quot;332&quot;, 
        &quot;discount&quot;: &quot;5&quot;, 
        &quot;client_name&quot;: &quot;Customer #1&quot;, 
        &quot;client_birthday&quot;: &quot;1970-10-20&quot;, 
        &quot;is_male&quot;: true, 
    },
    {
        &quot;loyalty_id&quot;: &quot;11&quot;, 
        &quot;cardno&quot;: &quot;333&quot;, 
        &quot;discount&quot;: &quot;5&quot;, 
        &quot;client_name&quot;: &quot;Customer #2&quot;, 
        &quot;client_birthday&quot;: &quot;1994-04-12&quot;, 
        &quot;is_male&quot;: false, 
    },
    {
        &quot;loyalty_id&quot;: &quot;12&quot;, 
        &quot;cardno&quot;: &quot;334&quot;, 
        &quot;discount&quot;: &quot;5&quot;, 
        &quot;client_name&quot;: &quot;Customer #3&quot;, 
        &quot;client_birthday&quot;: &quot;1985-06-11&quot;, 
        &quot;is_male&quot;: false, 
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
<li>Если объект с идентификатором <code>loyalty_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Формат даты в поле <code>client_birthday</code> должен быть:  &#39;YYYY-MM-DD&#39; </li>
<li>Все остальные поля могут быть <code>null</code></li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными в позиции объекта, в котором произошла ошибка, напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки: </p>
<pre><code>HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

[
    {}, 
    {}, 
    {
        &quot;discount&quot;: [
            &quot;Enter a number.&quot;
        ]
    }
]
</code></pre><p>Как видно, ошибка произошла в третьем объекте, в поле <code>name</code>. Тут же указана и причина ошибки.</p>
<h4 id="11-2-4-options-loyalty-">11.2.4. <code>OPTIONS /loyalty/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/loyalty/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;name&quot;: &quot;Loyalty List&quot;, 
    &quot;description&quot;: &quot;Loyalty&quot;, 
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
            &quot;loyalty_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 50
            }, 
            &quot;cardno&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;cardno&quot;, 
                &quot;max_length&quot;: 20
            }, 
            &quot;discount&quot;: {
                &quot;type&quot;: &quot;decimal&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;discount&quot;
            }, 
            &quot;client_name&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;client name&quot;, 
                &quot;max_length&quot;: 200
            }, 
            &quot;client_birthday&quot;: {
                &quot;type&quot;: &quot;date&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false
            }, 
            &quot;is_male&quot;: {
                &quot;type&quot;: &quot;boolean&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;is male&quot;
            }
        }
    }
}
</code></pre><h2 id="12-loyalty-id-">12. Ресурс <code>loyalty/{id}</code> - определенный объект из <em>Списка клиентов, участвующих в программе лояльности</em></h2>
<p>Воспользовавшись ресурсом <code>/loyalty/{id}</code> можно получить с сервера, модифицировать полностью и частично, а также удалить выбранный объект из <em>Списка клиентов, участвующих в программе лояльности</em>. Для выбора нужного объекта необходимо заменить <code>{id}</code> в URL ресурса на идентификатор из поля <code>loyalty_id</code> существующего объекта. Перечень существующих объектов и их идентификаторов можно получить воспользовавшись командой &#39;GET /loyalty/&#39; (подробнее см.раздел <em>&quot;[11. Ресурс <code>/loyalty/</code> (Список клиентов, участвующих в программе лояльности, Коллекция)]&quot;</em>) </p>
<h3 id="12-1-">12.1. Структура объекта:</h3>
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
<td><code>loyalty_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> учасника программы лояльности с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>cardno</code></td>
<td>строка</td>
<td style="text-align:center">20</td>
<td style="text-align:center">нет</td>
<td>нет</td>
<td style="text-align:left">номер дисконтной карты</td>
</tr>
<tr>
<td><code>discount</code></td>
<td>число</td>
<td style="text-align:center">20.4</td>
<td style="text-align:center">нет</td>
<td>нет</td>
<td style="text-align:left">скидка</td>
</tr>
<tr>
<td><code>client_name</code></td>
<td>строка</td>
<td style="text-align:center">200</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">ФИО покупателя, учасника программы лояльности</td>
</tr>
<tr>
<td><code>client_birthday</code></td>
<td>дата</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">день рождения покупателя, участника программы лояльности</td>
</tr>
<tr>
<td><code>is_male</code></td>
<td>булевый</td>
<td style="text-align:center">1</td>
<td style="text-align:center">нет</td>
<td>нет</td>
<td style="text-align:left">пол покупателя: 0 - женский, 1 - мужской</td>
</tr>
</tbody>
</table>
<h3 id="12-2-">12.2. Доступные команды:</h3>
<p>С ресурсом <code>/loyalty/{id}</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить объект с <code>loyalty_id={id}</code></li>
<li><code>PUT</code> - <em>полностью</em> заменить объект на сервере новым </li>
<li><code>PATCH</code> - изменить значение <em>отдельных</em> полей объекта </li>
<li><code>DELETE</code> - изъять из <em>Списка клиентов, участвующих в программе лояльности</em> объект с <code>loyalty_id={id}</code></li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="12-2-1-get-loyalty_id-id-">12.2.1. <code>GET</code> - получить объект с <code>loyalty_id={id}</code></h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/loyalty/4</code> - получить объект с <code>loyalty_id=4</code> </p>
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
<p>При отправке на сервер команды <code>GET /loyalty/{id}</code> с пустым телом запроса сервер возвращает объект заданной структуры в формате JSON или сообщение об ошибке. </p>
<p>Например, <code>GET http://api.datawiz.io/api/v1/loyalty/4/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/loyalty/4/&quot;, 
    &quot;loyalty_id&quot;: &quot;4&quot;, 
    &quot;cardno&quot;: &quot;331&quot;, 
    &quot;discount&quot;: &quot;3.00&quot;, 
    &quot;client_name&quot;: &quot;Mariya Dyvna&quot;, 
    &quot;client_birthday&quot;: &quot;1986-09-01T00:00:00&quot;, 
    &quot;is_male&quot;: false, 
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
</code></pre><h4 id="12-2-2-put-loyalty-id-">12.2.2. <code>PUT /loyalty/{id}/</code> - <em>полностью</em> заменить объект на сервере новым</h4>
<p>Фактически данный запрос работает, как два последовательных запроса: 
1 Удалить объект со старым loyalty_id = {id} (<code>DELETE</code>) 
2 Создать новый объект с новым <code>loyalty_id</code> (<code>POST</code>) </p>
<p>Вид команды: <code>PUT http://api.datawiz.io/api/v1/loyalty/4/.json</code> - заменить объект с loyalty_id=&quot;4&quot; на другой </p>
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
<p>Важно только поле: <code>loyalty_id</code>, остальные поля могут быть <code>null</code></p>
<p>Пример запроса на замену объекта в <em>Справочнике единиц измерения</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/loyalty/4/.json</code></p>
<pre><code>{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/loyalty/4/&quot;, 
    &quot;loyalty_id&quot;: &quot;4&quot;, 
    &quot;cardno&quot;: &quot;331&quot;, 
    &quot;discount&quot;: &quot;4.00&quot;, 
    &quot;client_name&quot;: &quot;Mariya Dyvna&quot;, 
    &quot;client_birthday&quot;: &quot;1986-09-01&quot;, 
    &quot;is_male&quot;: false, 
}
</code></pre><p>Здесь замене подлежит поле <code>discount</code>. Нужно заметить, что при замене значения ключевого поля (<code>identifier</code>, в данном случае - <code>loyalty_id</code>), данное поле изменяется везде, и все связи сохраняются.</p>
<h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и измененный объект с заполненным полем <code>url</code>. </p>
<p>ПРИМЕЧАНИЕ. Если менялось поле <code>loyalty_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/loyalty/4/&quot;, 
    &quot;loyalty_id&quot;: &quot;4&quot;, 
    &quot;cardno&quot;: &quot;331&quot;, 
    &quot;discount&quot;: &quot;4.00&quot;, 
    &quot;client_name&quot;: &quot;Mariya Dyvna&quot;, 
    &quot;client_birthday&quot;: &quot;1986-09-01&quot;, 
    &quot;is_male&quot;: false, 
}
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>loyalty_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Формат даты в поле <code>client_birthday</code> должен быть:  &#39;YYYY-MM-DD&#39; </li>
<li>Все остальные поля могут быть <code>null</code></li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>discount</code> не номер, поле <code>client_birthday</code> - неверный формат даты): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;discount&quot;: [
        &quot;Enter a number.&quot;
    ], 
    &quot;client_birthday&quot;: [
        &quot;Date has wrong format. Use one of these formats instead: YYYY-MM-DD&quot;
    ]
}
</code></pre><h4 id="12-2-3-patch-loyalty-id-">12.2.3. <code>PATCH /loyalty/{id}/</code> - изменить значение <em>отдельных</em> полей объекта</h4>
<p>Команда <code>PATCH</code> используется, если нужно изменить отдельные поля объекта. Команда <code>PATCH</code> во всем похожа на команду <code>PUT</code>, только в ней можно указывать не весь объект, а только те поля, которые необходимо изменить. </p>
<p>Вид команды: <code>PATCH http://api.datawiz.io/api/v1/loyalty/5/.json</code> - заменить отдельные поля объекта с <code>loyalty_id=5</code> на другие</p>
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
<p>Важно только поле <code>loyalty_id</code>. Остальные поля могут быть null. </p>
<p>Пример запроса на замену значения поля <code>discount</code> для объекта с <code>loyalty_id=4</code>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/loyalty/4/.json</code> </p>
<pre><code>{
    &quot;discount&quot;: &quot;5.00&quot;, 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и измененный объект с заполненным полем <code>url</code>. </p>
<p>ПРИМЕЧАНИЕ! Если менялось поле <code>loyalty_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/loyalty/4/&quot;, 
    &quot;loyalty_id&quot;: &quot;4&quot;, 
    &quot;cardno&quot;: &quot;331&quot;, 
    &quot;discount&quot;: &quot;5.00&quot;, 
    &quot;client_name&quot;: &quot;Mariya Dyvna&quot;, 
    &quot;client_birthday&quot;: &quot;1986-09-01T00:00:00&quot;, 
    &quot;is_male&quot;: false, 
}
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>loyalty_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Формат даты в поле <code>client_birthday</code> должен быть:  &#39;YYYY-MM-DD&#39; </li>
<li>Все остальные поля могут быть <code>null</code></li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>client_birthday</code> имеет неверный формат даты): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;client_birthday&quot;: [
        &quot;Date has wrong format. Use one of these formats instead: YYYY-MM-DD&quot;
    ]
}
</code></pre><h4 id="12-2-4-delete-loyalty-id-">12.2.4. <code>DELETE /loyalty/{id}/</code> - изъять из <em>Списка клиентов, участвующих в программе лояльности</em></h4>
<p>Команда <code>DELETE</code> используется для извлечения указанного объекта из <em>Списка клиентов, участвующих в программе лояльности</em> </p>
<p>Вид команды: <code>DELETE http://api.datawiz.io/api/v1/loyalty/100/</code> - изъять обьект с loyalty_id=<code>100</code></p>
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
<li>Нельзя удалить единицу измерения, которая уже используется в <em>Чеках</em></li>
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
</code></pre><h4 id="12-2-5-options-loyalty-id-">12.2.5.<code>OPTIONS /loyalty/{id}/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/loyalty/100/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;name&quot;: &quot;Loyalty Instance&quot;, 
    &quot;description&quot;: &quot;Loyalty&quot;, 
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
            &quot;loyalty_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 50
            }, 
            &quot;cardno&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;cardno&quot;, 
                &quot;max_length&quot;: 20
            }, 
            &quot;discount&quot;: {
                &quot;type&quot;: &quot;decimal&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;discount&quot;
            }, 
            &quot;client_name&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;client name&quot;, 
                &quot;max_length&quot;: 200
            }, 
            &quot;client_birthday&quot;: {
                &quot;type&quot;: &quot;date&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false
            }, 
            &quot;is_male&quot;: {
                &quot;type&quot;: &quot;boolean&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;is male&quot;
            }
        }
    }
}
</code></pre>