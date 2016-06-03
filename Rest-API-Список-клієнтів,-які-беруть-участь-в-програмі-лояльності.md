<h2 id="11-loyalty-">11. Ресурс <code>/loyalty/</code> (Список клієнтів, які беруть участь в програмі лояльності, Колекція)</h2>
<p><em>Список клієнтів, які беруть участь в програмі лояльності</em> - це список покупців, які зареєструвались в програмі лояльності мережі магазинів. З допомогою даного списку власники мережі можуть вивчати переваги своїх покупців, моніторити частоту покупок, проводити маркетингові акції і т.д.. З допомогою ресурсу <code>/loyalty/</code> можна отримати доступ до списку клієнтів, які беруть участь в програмі лояльності, а також добавлять в довідник нових учасників програми. </p>
<h3 id="11-1-">11.1. Структура об'єкта:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th style="text-align:center">розмір</th>
<th style="text-align:center">Обов'язково</th>
<th>Тільки читання</th>
<th style="text-align:left">Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">url этого об'єкта </td>
</tr>
<tr>
<td><code>loyalty_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> учасника программы лояльности с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>cardno</code></td>
<td>строка</td>
<td style="text-align:center">20</td>
<td style="text-align:center">ні</td>
<td>ні</td>
<td style="text-align:left">номер дисконтной карты</td>
</tr>
<tr>
<td><code>discount</code></td>
<td>число</td>
<td style="text-align:center">20.4</td>
<td style="text-align:center">ні</td>
<td>ні</td>
<td style="text-align:left">скидка</td>
</tr>
<tr>
<td><code>client_name</code></td>
<td>строка</td>
<td style="text-align:center">200</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">ПІП покупця, учасника програми лояльності</td>
</tr>
<tr>
<td><code>client_birthday</code></td>
<td>дата</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">день народження покупця, учасника програми лояльності</td>
</tr>
<tr>
<td><code>is_male</code></td>
<td>булевий</td>
<td style="text-align:center">1</td>
<td style="text-align:center">ні</td>
<td>ні</td>
<td style="text-align:left">стать покупця: 0 - жіноча, 1 - чоловіча</td>
</tr>
</tbody>
</table>
<h3 id="11-2-">11.2. Доступні команди</h3>
<p>З ресурсом <code>/loyalty/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - добавить запись либо множество записей в <em>Список клієнтів, які беруть участь в програмі лояльності</em> </li>
<li><code>OPTIONS</code> - мета-информация по структуре об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="2-2-1-get-loyalty-">11.2.1. <code>GET /loyalty/</code> - получить одну страницу коллекции.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/loyalty/</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json|api</code> - аналог вищевказаних суфіксів </li>
<li><code>page_size={nn}</code> - встановити розмір страницы равный <code>{nn}</code> объектов </li>
<li><code>page={n}</code> - скачать страницу <code>{n}</code></li>
<li><code>is_male={True,False}</code> - отображать только: True-<em>мужчин</em> либо False-<em>женщин</em></li>
<li><code>search = {substring}</code> - отображать только объекты, в полях <code>client_name</code> либо <code>cardno</code> которых найдено фрагмент <em>&quot;{substring}&quot;</em> </li>
<li><code>ordering=cardno|client_name|client_birthday|identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering=-cardno|-client_name|-client_birthday|-identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<p><em>ЗАМЕЧАНИЕ:</em> <code>identifier</code> - означает сортировать по полю <code>loyalty_id</code></p>
<h5 id="-">Відповідь з сервера:</h5>
<p>Объект &quot;колекція&quot; из четырех полей (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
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
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також сообщением об ошибке, записанною в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="11-2-2-post-loyalty-">11.2.2. <code>POST /loyalty/</code> - добавить одну запись в <em>Список клієнтів, які беруть участь в програмі лояльності</em></h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/loyalty/?format=json</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li>`format=json - взаємодіяти з сервером в форматі JSON </li>
<li>`format=api - взаємодіяти з сервером в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Дані запиту:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает новый товар. Важны поля: <code>loyalty_id</code>, <code>client_name</code>, <code>client_birthday</code>. Порядок следования полей не принципиален.</p>
<p>Пример запроса на добавление одного нового об'єкта в <em>Список клієнтів, які беруть участь в програмі лояльності</em>: 
<code>POST http://api.datawiz.io/api/v1/loyalty/.json</code> </p>
<pre><code>{
    &quot;loyalty_id&quot;: &quot;3&quot;, 
    &quot;cardno&quot;: &quot;33&quot;, 
    &quot;discount&quot;: &quot;15&quot;, 
    &quot;client_name&quot;: &quot;Mariya&quot;, 
    &quot;client_birthday&quot;: &quot;1982-11-17&quot;, 
    &quot;is_male&quot;: false, 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 и статус создания обьекта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/loyalty/3/ 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>loyalty_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Формат даты в поле <code>client_birthday</code> должен быть:  &#39;YYYY-MM-DD&#39; </li>
<li>Все остальные поля могут быть <code>null</code></li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всего об'єкта, то повідомлення про помилку будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>client_birthday</code> заполнено некоректно): </p>
<pre><code>HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;client_birthday&quot;: [
        &quot;Date has wrong format. Use one of these formats instead: YYYY[-MM[-DD]], YYYY-MM-DD&quot;
    ]
}
</code></pre><h4 id="11-2-3-post-loyalty-bulk-">11.2.3. <code>POST /loyalty/</code> - пакетное (<em>bulk</em>) добавление объектов в <em>Список клієнтів, які беруть участь в програмі лояльності</em></h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/loyalty/?format=json</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li>`format=json - взаємодіяти з сервером в форматі JSON </li>
<li>`format=api - взаємодіяти з сервером в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Дані запиту:</h5>
<p>В запросе передается JSON-объект типа <em>список (list)</em>, который содержит один или более объект, описывающий новую единицу измерения. Передача на сервер объектов не по одиночке, а списком позволяет значительно увеличить скорость передачи объектов.</p>
<p>Пример запроса на пакетное добавление трёх новых объектов в <em>Список клієнтів, які беруть участь в програмі лояльності</em>:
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
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 в статистику по доданих/змінених об'єктах. </p>
<p>Приклад відповіді сервера:</p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 1, 
    &quot;inserted&quot;: 2
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>loyalty_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Формат даты в поле <code>client_birthday</code> должен быть:  &#39;YYYY-MM-DD&#39; </li>
<li>Все остальные поля могут быть <code>null</code></li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом статусом, а також повідомленням про помилку, записанными в позиции об'єкта, в котором произошла ошибка, напротив имени поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всего об'єкта, то повідомлення про помилку будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів. </p>
<p>Приклад відповіді сервера при виникненні помилки: </p>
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
<h4 id="11-2-4-options-loyalty-">11.2.4. <code>OPTIONS /loyalty/</code> - мета-информация по структуре об'єкта </h4>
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
</code></pre><h2 id="12-loyalty-id-">12. Ресурс <code>loyalty/{id}</code> - определенный объект из <em>Списку клієнтів, які беруть участь в програмі лояльності</em></h2>
<p>Воспользовавшись ресурсом <code>/loyalty/{id}</code> можно получить с сервера, модифицировать полностью и частично, а також удалить выбранный объект из <em>Списку клієнтів, які беруть участь в програмі лояльності</em>. Для выбора нужного об'єкта необходимо заменить <code>{id}</code> в URL ресурса на идентификатор из поля <code>loyalty_id</code> существующего об'єкта. Перечень существующих объектов и их идентификаторов можно получить воспользовавшись командой &#39;GET /loyalty/&#39; (подробнее см.раздел <em>&quot;[11. Ресурс <code>/loyalty/</code> (Список клієнтів, які беруть участь в програмі лояльності, Колекція)]&quot;</em>) </p>
<h3 id="12-1-">12.1. Структура об'єкта:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th style="text-align:center">розмір</th>
<th style="text-align:center">Обов'язково</th>
<th>Тільки читання</th>
<th style="text-align:left">Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">url этого об'єкта </td>
</tr>
<tr>
<td><code>loyalty_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> учасника программы лояльности с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>cardno</code></td>
<td>строка</td>
<td style="text-align:center">20</td>
<td style="text-align:center">ні</td>
<td>ні</td>
<td style="text-align:left">номер дисконтной карты</td>
</tr>
<tr>
<td><code>discount</code></td>
<td>число</td>
<td style="text-align:center">20.4</td>
<td style="text-align:center">ні</td>
<td>ні</td>
<td style="text-align:left">скидка</td>
</tr>
<tr>
<td><code>client_name</code></td>
<td>строка</td>
<td style="text-align:center">200</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">ПІП покупця, учасника програми лояльності</td>
</tr>
<tr>
<td><code>client_birthday</code></td>
<td>дата</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">день народження покупця, учасника програми лояльності</td>
</tr>
<tr>
<td><code>is_male</code></td>
<td>булевий</td>
<td style="text-align:center">1</td>
<td style="text-align:center">ні</td>
<td>ні</td>
<td style="text-align:left">стать покупця: 0 - жіноча, 1 - чоловіча</td>
</tr>
</tbody>
</table>
<h3 id="12-2-">12.2. Доступні команди:</h3>
<p>З ресурсом <code>/loyalty/{id}</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати об'єкт з <code>loyalty_id={id}</code></li>
<li><code>PUT</code> - <em>полностью</em> заменить объект на сервере новым </li>
<li><code>PATCH</code> - изменить значение <em>отдельных</em> полей об'єкта </li>
<li><code>DELETE</code> - изъять из <em>Списку клієнтів, які беруть участь в програмі лояльності</em> объект с <code>loyalty_id={id}</code></li>
<li><code>OPTIONS</code> - мета-информация по структуре об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="12-2-1-get-loyalty_id-id-">12.2.1. <code>GET</code> - отримати об'єкт з <code>loyalty_id={id}</code></h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/loyalty/4</code> - отримати об'єкт з <code>loyalty_id=4</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json|api</code> - встановити формат даних. Аналог вищевказаних суфіксів </li>
</ul>
<h5 id="-">Відповідь з сервера:</h5>
<p>При відправленні на сервер команди <code>GET /loyalty/{id}</code> із порожнім тілом запиту сервер повертає об'єкт заданої структури в форматі JSON чи повідомлення про помилку. </p>
<p>Наприклад, <code>GET http://api.datawiz.io/api/v1/loyalty/4/.json</code>: </p>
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
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом статусом, а також сообщением об ошибке, записанным в ключе <code>detail</code>: </p>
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
<p>Вид команди: <code>PUT http://api.datawiz.io/api/v1/loyalty/4/.json</code> - заменить объект с loyalty_id=&quot;4&quot; на другой </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json</code> - взаємодіяти з сервером в форматі JSON</li>
<li><code>format=api</code> - взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Дані запиту:</h5>
<p>В запросе передается JSON-объект с новым значением об'єкта </p>
<p>Важно только поле: <code>loyalty_id</code>, остальные поля могут быть <code>null</code></p>
<p>Пример запроса на замену об'єкта в <em>Справочнике единиц измерения</em>: </p>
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
<h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 та змінений об'єкт із заповненим полем <code>url</code>. </p>
<p>ПРИМІТКА. Якщо змінювалось поле <code>loyalty_id</code>, то и поле <code>url</code> також зміниться! </p>
<p>Приклад відповіді сервера: </p>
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
</code></pre><h5 id="-constraints-">Обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>loyalty_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Формат дати в полі <code>client_birthday</code> повинен бути:  &#39;YYYY-MM-DD&#39; </li>
<li>Всі інші поля можуть бути <code>null</code></li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів. </p>
<p>Приклад відповіді серверу при виникненні помилки (поле <code>discount</code> на номер, поле <code>client_birthday</code> - невірний формат дати): </p>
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
</code></pre><h4 id="12-2-3-patch-loyalty-id-">12.2.3. <code>PATCH /loyalty/{id}/</code> - змінити значення <em>окремих</em> полів об'єкта </h4>
<p>Команда <code>PATCH</code> використовується, якщо потрібно змінити окремі поля об'єкта. Команда <code>PATCH</code> у всьому схожа на команду <code>PUT</code>, тільки в ній можна вказувати не ввесь об'єкт, а тільки ті поля, які необхідно змінити. </p>
<p>Вид команди: <code>PATCH http://api.datawiz.io/api/v1/loyalty/5/.json</code> - замінити окремі поля об'єкта з <code>loyalty_id=5</code> на інші</p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json</code> - взаємодіяти з сервером в форматі JSON</li>
<li><code>format=api</code> - взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Дані запиту:</h5>
<p>В запросе передается JSON-объект с новым значением <em>отдельных</em> полей об'єкта </p>
<p>Важно только поле <code>loyalty_id</code>. Остальные поля могут быть null. </p>
<p>Пример запроса на замену значения поля <code>discount</code> для об'єкта с <code>loyalty_id=4</code>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/loyalty/4/.json</code> </p>
<pre><code>{
    &quot;discount&quot;: &quot;5.00&quot;, 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 та змінений об'єкт із заповненим полем <code>url</code>. </p>
<p>ПРИМІТКА! Якщо змінювалось поле <code>loyalty_id</code>, то і поле <code>url</code> також зміниться! </p>
<p>Приклад відповіді сервера: </p>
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
</code></pre><h5 id="-constraints-">Обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>loyalty_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Формат дати в полі <code>client_birthday</code> повинен бути:  &#39;YYYY-MM-DD&#39; </li>
<li>Всі інші поля можуть бути <code>null</code></li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>client_birthday</code> має невірний формат дати): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;client_birthday&quot;: [
        &quot;Date has wrong format. Use one of these formats instead: YYYY-MM-DD&quot;
    ]
}
</code></pre><h4 id="12-2-4-delete-loyalty-id-">12.2.4. <code>DELETE /loyalty/{id}/</code> - вилучити із <em>Списку клієнтів, які беруть участь в програмі лояльності</em></h4>
<p>Команда <code>DELETE</code> використовується для вилучення вказаного об'єкта із <em>Списку клієнтів, які беруть участь в програмі лояльності</em> </p>
<p>Вид команди: <code>DELETE http://api.datawiz.io/api/v1/loyalty/100/</code> - вилучити об'єкт з loyalty_id=<code>100</code></p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json</code> - взаємодіяти з сервером в форматі JSON</li>
<li><code>format=api</code> - взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Дані запиту:</h5>
<p>В запиті нічого передавати не потрібно. </p>
<h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу <em>204 NO CONTENT</em>.</p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 204 NO CONTENT 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
</code></pre><h5 id="-constraints-">Обмеження (Constraints):</h5>
<ul>
<li>Не можна видалити одиницю виміру, яка вже використовується в <em>Чеках</em></li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом статусом, а також повідомлення про повідомлення, записаних у ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="12-2-5-options-loyalty-id-">12.2.5.<code>OPTIONS /loyalty/{id}/</code> - мета-информация по структуре об'єкта</h4>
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