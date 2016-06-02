<h2 id="7-units-">7. Ресурс <code>/units/</code> (Довідник одиниць виміру товарів, Колекція)</h2>
<p><em>Довідник одиниць виміру</em> - це список одиниць виміру товарів (шт., кг., уп., і т.д.). З допомогою ресурсу <code>/units/</code> можна отримати доступ до списку одиниць виміру товарів, а також додавати в довідник нові од.виміру. </p>
<h3 id="7-1-">7.1. Структура об'єкта:</h3>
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
<td style="text-align:left">url цього об'єкта </td>
</tr>
<tr>
<td><code>unit_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">повинен бути унікальним та відповідати <code>id</code> одиниць виміру з клієнтської бухгалтерської програми </td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">найменування одиниці виміру</td>
</tr>
</tbody>
</table>
<h3 id="7-2-">7.2. Доступні команди</h3>
<p>З ресурсом <code>/units/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - добавити одиницю виміру чи список одиниць виміру в <em>Довідник одиниць виміру</em> </li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="2-2-1-get-units-">7.2.1. <code>GET /units/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/units/</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json|api</code> - аналог вищевказаних суфіксів </li>
<li><code>page_size={nn}</code> - встановити розмір сторінки рівний <code>{nn}</code> об'єктів</li>
<li><code>page={n}</code> - завантажити сторінку <code>{n}</code></li>
<li><code>search = {substring}</code> - відображати тільки об'єкти, в полі <code>name</code> яких знайдено фрагмент <em>&quot;{substring}&quot;</em> </li>
<li><code>ordering=name|identifier</code> - сортувати по полю в алфавітному порядку (від меншого - до більшого) </li>
<li><code>ordering=-name|-identifier</code> - сортувати по полю в зворотному порядку </li>
</ul>
<p><em>ПРИМІТКА:</em> <code>identifier</code> - означає сортування по полю <code>unit_id</code></p>
<h5 id="-">Відповідь з сервера:</h5>
<p>Об'єкт &quot;колекція&quot; із чотирьох полів (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
<p>Приклад пустої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/units/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції із 2-х елементів: 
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
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записану в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="7-2-2-post-units-">7.2.2. <code>POST /units/</code> - добавить один об'єкт в <em>Довідник одиниць виміру</em></h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/units/?format=json</code> </p>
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
<p>В запиті передається JSON-об'єкт типу <em>словарь (dictionary)</em>, который описывает новый товар. Важны все поля: <code>unit_id</code>, <code>name</code>. Порядок следования полей не принципиален.</p>
<p>Приклад запроса на добавление одного нового об'єкта в <em>Довідник одиниць виміру</em>: 
<code>POST http://api.datawiz.io/api/v1/units/.json</code> </p>
<pre><code>{
    &quot;unit_id&quot;: &quot;2&quot;, 
    &quot;name&quot;: &quot;кг&quot; 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания обьекта. </p>
<p>Приклад ответа сервера: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/units/2/ 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови і обмеження (Constraints):</h5>
<ul>
<li>Если об'єкт с идентификатором <code>unit_id</code> уже существует на сервере, то указанный запрос заменит об'єкт на сервере (replace) без предупреждения.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
<li>Поле <code>name</code> должно быть уникальным (на сервере не должен уже существовать об'єкт, с таким же именем)</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записаними навпроти імені поля, з яким ця помилка пов'язана. Если же ошибка касается не отдельного поля, а всего об'єкта, то повідомлення про помилку будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Каждое повідомлення про помилку представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Приклад ответа сервера при виникненні помилки (поле <code>name</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="7-2-3-post-units-bulk-">7.2.3. <code>POST /units/</code> - пакетное (<em>bulk</em>) добавление об'єктів у <em>Довідник одиниць виміру</em></h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/units/?format=json</code> </p>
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
<p>В запиті передається JSON-об'єкт типа <em>список (list)</em>, который содержит один или более об'єкт, описывающий новую единицу измерения. Передача на сервер об'єктів не по одиночке, а списком позволяет значительно увеличить скорость передачи об'єктів.</p>
<p>Пример запроса на пакетное добавление трёх новых об'єктів в <em>Довідник одиниць виміру</em>:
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
</code></pre><h5 id="-">Відповідь  сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статистику по добавленным/изменённым об'єктах. </p>
<p>Приклад відповіді сервера:</p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 1, 
    &quot;inserted&quot;: 2
}
</code></pre><h5 id="-constraints-">Умови і обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>unit_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
<li>Поле <code>name</code> должно быть уникальным (на сервере не должен уже существовать об'єкт, с таким же именем)</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записаними навпроти імені поля, з яким ця помилка пов'язана. Если же ошибка касается не отдельного поля, а всего об'єкта, то повідомлення про помилку будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Каждое повідомлення про помилку представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> второго об'єкта не уникально): </p>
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
</code></pre><p>Как видно, ошибка произошла во втором об'єкті, в поле <code>name</code>. Тут же указана и причина помилки.</p>
<h4 id="7-2-4-options-units-">7.2.4. <code>OPTIONS /units/</code> - мета-информация по структуре об'єкта</h4>
<p>При выполнении данной команди возвращается такая JSON-структура: </p>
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
</code></pre><h2 id="8-units-id-">8. Ресурс <code>units/{id}</code> - определенный об'єкт из <em>Довідника одиниць виміру</em></h2>
<p>Воспользовавшись ресурсом <code>/units/{id}</code> можно получить с сервера, модифицировать полностью и частично, а також удалить выбранный об'єкт из <em>Довідника одиниць виміру</em>. Для выбора нужного об'єкта необходимо заменить <code>{id}</code> в URL ресурса на идентификатор из поля <code>unit_id</code> существующего об'єкта. Перечень существующих об'єкт и их идентификаторов можно получить воспользовавшись командой &#39;GET /units/&#39; (подробнее см.раздел <em>&quot;[7. Ресурс <code>/units/</code> (Довідник одиниць виміру, Колекція)]&quot;</em>) </p>
<h3 id="8-1-">8.1. Структура об'єкта:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th style="text-align:center">розмір </th>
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
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>unit_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> единицы измерения с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">найменування одиниці виміру</td>
</tr>
</tbody>
</table>
<h3 id="8-2-">8.2. Доступні команди:</h3>
<p>З ресурсом <code>/units/{id}</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - получить об'єкт с <code>unit_id={id}</code></li>
<li><code>PUT</code> - <em>полностью</em> заменить об'єкт на сервере новым </li>
<li><code>PATCH</code> - изменить значение <em>отдельных</em> полей об'єкта</li>
<li><code>DELETE</code> - изъять из <em>Довідника одиниць виміру</em> об'єкт с <code>unit_id={id}</code></li>
<li><code>OPTIONS</code> - мета-информация по структуре об'єкта</li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="8-2-1-get-unit_id-id-">8.2.1. <code>GET</code> - получить об'єкт с <code>unit_id={id}</code></h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/units/4</code> - получить об'єкт с <code>unit_id=4</code> </p>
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
<p>При отправке на сервер команди <code>GET /units/{id}</code> с пустым телом запроса сервер возвращает об'єкт заданной структуры в формате JSON или повідомлення про помилку. </p>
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
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записану в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="8-2-2-put-units-id-">8.2.2. <code>PUT /units/{id}/</code> - <em>полностью</em> заменить об'єкт на сервере новым</h4>
<p>Фактически данный запрос работает, как два последовательных запроса: 
1 Удалить об'єкт со старым unit_id = {id} (<code>DELETE</code>) 
2 Создать новый об'єкт с новым <code>unit_id</code> (<code>POST</code>) </p>
<p>Вид команди: <code>PUT http://api.datawiz.io/api/v1/units/4/.json</code> - заменить об'єкт с unit_id=&quot;4&quot; на другой </p>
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
<p>В запиті передається JSON-об'єкт з новим значенням об'єкта</p>
<p>Важны все поля: <code>unit_id</code>, <code>name</code>. </p>
<p>Пример запроса на замену об'єктав <em>Довіднику единиц измерения</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/units/4/.json</code></p>
<pre><code>{
    &quot;unit_id&quot;: &quot;44&quot;, 
    &quot;name&quot;: &quot;Шт.&quot;
}
}
</code></pre><p>Здесь замене подлежат поля <code>unit_id</code> и <code>name</code>. Нужно заметить, что при замене значения ключевого поля (<code>identifier</code>, в данном случае - <code>unit_id</code>), данное поле изменяется везде, и все связи сохраняются.</p>
<h5 id="-">Відповідь сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и измененный об'єкт с заполненным полем <code>url</code>. </p>
<p>ПРИМІТКА. Если менялось поле <code>unit_id</code>, то и поле <code>url</code> також изменится! </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/units/5/&quot;, 
    &quot;unit_id&quot;: &quot;5&quot;, 
    &quot;name&quot;: &quot;Шт.&quot;
}
</code></pre><h5 id="-constraints-">Обмеження (Constraints):</h5>
<ul>
<li>Если об'єкт с идентификатором <code>unit_id</code> уже существует на сервере, то указанный запрос заменит об'єкт на сервере (replace) без предупреждения.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
<li>Поле <code>name</code> должно быть уникальным (на сервере не должен уже существовать об'єкт , с таким же именем)</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записаними навпроти імені поля, з яким ця помилка пов'язана. Если же ошибка касается не отдельного поля, а всего об'єкта, то повідомлення про помилку будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Каждое повідомлення про помилку представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="8-2-3-patch-units-id-">8.2.3. <code>PATCH /units/{id}/</code> - изменить значение <em>отдельных</em> полей об'єкта</h4>
<p>Команда <code>PATCH</code> используется, если нужно изменить отдельные поля об'єкта. Команда <code>PATCH</code> во всем похожа на команду <code>PUT</code>, только в ней можно указывать не весь об'єкт, а только те поля, которые необходимо изменить. </p>
<p>Вид команди: <code>PATCH http://api.datawiz.io/api/v1/units/5/.json</code> - заменить отдельные поля об'єктас <code>unit_id=5</code> на другие</p>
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
<p>В запиті передається JSON-об'єкт з новим значенням <em>окремих</em> полів об'єкта</p>
<p>Важливіны все поля: <code>unit_id</code>, <code>name</code>. </p>
<p>Пример запроса на замену значения полей <code>name</code> для об'єкта с <code>unit_id=5</code> в <em>Довіднику одиниць виміру</em>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/units/5/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;Уп.5шт.&quot; 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и измененный об'єкт с заполненным полем <code>url</code>. </p>
<p>ПРИМІТКА! Если менялось поле <code>unit_id</code>, то и поле <code>url</code> також изменится! </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/units/5/&quot;, 
    &quot;unit_id&quot;: &quot;5&quot;, 
    &quot;name&quot;: &quot;Уп.5шт.&quot;
}
</code></pre><h5 id="-constraints-">Обмеження (Constraints):</h5>
<ul>
<li>Если об'єкт с идентификатором <code>unit_id</code> уже существует на сервере, то указанный запрос заменит об'єкт на сервере (replace) без предупреждения.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
<li>Поле <code>name</code> должно быть уникальным (на сервере не должен уже существовать об'єкт, с таким же именем)</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записаними навпроти імені поля, з яким ця помилка пов'язана. Если же ошибка касается не отдельного поля, а всего об'єкта, то повідомлення про помилку будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Каждое повідомлення про помилку представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="8-2-4-delete-units-id-">8.2.4. <code>DELETE /units/{id}/</code> - изъять из <em>Довідника одиниць виміру</em></h4>
<p>Команда <code>DELETE</code> используется для извлечения указанного об'єкта из <em>Довідника одиниць виміру</em> </p>
<p>Вид команди: <code>DELETE http://api.datawiz.io/api/v1/units/100/</code> - изъять обьект с unit_id=<code>100</code></p>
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
<p>При корректной обработке запроса сервер возвращает код статуса <em>204 NO CONTENT</em>.</p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 204 NO CONTENT 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
</code></pre><h5 id="-constraints-">Обмеження (Constraints):</h5>
<ul>
<li>Нельзя удалить единицу измерения, которая используется в <em>Номенклатуре</em> (<em>Довіднику по товарах</em>)</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записану в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="8-2-5-options-units-id-">8.2.5.<code>OPTIONS /units/{id}/</code> - мета-информация по структуре об'єкта</h4>
<p>При выполнении данной команди возвращается такая JSON-структура: </p>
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