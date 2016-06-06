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
<p>Приклад порожньої колекції, отриманої в результаті запиту: </p>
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
</code></pre><h4 id="7-2-2-post-units-">7.2.2. <code>POST /units/</code> - добавити один об'єкт в <em>Довідник одиниць виміру</em></h4>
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
<p>В запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує новий товар. Важливі всі поля: <code>unit_id</code>, <code>name</code>. Порядок послідовності полів не принциповий.</p>
<p>Приклад запиту на додавання одного нового об'єкту в <em>Довідник одиниць виміру</em>: 
<code>POST http://api.datawiz.io/api/v1/units/.json</code> </p>
<pre><code>{
    &quot;unit_id&quot;: &quot;2&quot;, 
    &quot;name&quot;: &quot;кг&quot; 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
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
<li>Якщо об'єкт з ідентифікатором<code>unit_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
<li>Поле <code>name</code> повинно бути унікальним (на сервері не має вже існувати об'єкта, з таким самим іменем).</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаними навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="7-2-3-post-units-bulk-">7.2.3. <code>POST /units/</code> - пакетне (<em>bulk</em>) додавання об'єктів у <em>Довідник одиниць виміру</em></h4>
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
<p>В запиті передається JSON-об'єкт типу <em>список (list)</em>, який містить один чи більше об'єктів, які описують нову одиницю виміру. Передача на сервер об'єктів не по одинці, а списком дозволяє значно збільшити швидкість передачі об'єктів.</p>
<p>Приклад запиту на пакетне додавання трьох нових об'єктів у <em>Довідник одиниць виміру</em>:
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
<p>При коректній обробці запиту сервер повертає код статусу 201 і статистику по доданих/змінених об'єктах. </p>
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
<li>Поле <code>name</code> повинно бути унікальним (на сервері не має вже існувати об'єкта, з таким самим іменем).</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаними навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> другого об'єкта не унікальне): </p>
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
</code></pre><p>Як бачимо, помилка відбулась у другому об'єкті, в полі <code>name</code>. Тут же вказана і причина помилки.</p>
<h4 id="7-2-4-options-units-">7.2.4. <code>OPTIONS /units/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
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
</code></pre><h2 id="8-units-id-">8. Ресурс <code>units/{id}</code> - визначений об'єкт із <em>Довідника одиниць виміру</em></h2>
<p>Скориставшись ресурсом <code>/units/{id}</code> можна отримати із сервера, модифікувати повністю і частково, а також видалити вибраний об'єкт із <em>Довідника одиниць виміру</em>. Для вибору потрібного об'єкта необхідно замінити <code>{id}</code> в URL ресурсу на ідентифікатор із поля <code>unit_id</code> існуючого об'єкта. Перелік існуючих об'єктів і їх ідентифікаторів можна отримати скориставшись командою &#39;GET /units/&#39; (детальніше див.розділ <em>&quot;[7. Ресурс <code>/units/</code> (Довідник одиниць виміру, Колекція)]&quot;</em>) </p>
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
<td style="text-align:left">повинен бути унікальними і відповідати <code>id</code> одиниці виміру з клієнтської бухгалтерської програми </td>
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
<li><code>GET</code> - отримати об'єкт з <code>unit_id={id}</code></li>
<li><code>PUT</code> - <em>повністю</em> замінити об'єкт на сервері новим </li>
<li><code>PATCH</code> - змінити значення <em>окремих</em> полів об'єкта</li>
<li><code>DELETE</code> - вилучити із <em>Довідника одиниць виміру</em> об'єкт з <code>unit_id={id}</code></li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта</li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="8-2-1-get-unit_id-id-">8.2.1. <code>GET</code> - отримати об'єкт з <code>unit_id={id}</code></h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/units/4</code> - отримати об'єкт з <code>unit_id=4</code> </p>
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
<p>При відправленні на сервер команди <code>GET /units/{id}</code> з порожнім тілом запиту сервер повертає об'єкт заданої структури в форматі JSON чи повідомлення про помилку. </p>
<p>Наприклад, <code>GET http://api.datawiz.io/api/v1/units/4/.json</code>: </p>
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
</code></pre><h4 id="8-2-2-put-units-id-">8.2.2. <code>PUT /units/{id}/</code> - <em>повністю</em> замінити об'єкт на сервері новим</h4>
<p>Фактично даний запит працює, як два послідовних запити: 
1 Видалити об'єкт із старим unit_id = {id} (<code>DELETE</code>) 
2 Створити новий об'єкт із новим <code>unit_id</code> (<code>POST</code>) </p>
<p>Вид команди: <code>PUT http://api.datawiz.io/api/v1/units/4/.json</code> - замінити об'єкт з unit_id=&quot;4&quot; на інший</p>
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
<p>Важливі всі поля: <code>unit_id</code>, <code>name</code>. </p>
<p>Приклад запиту на заміну об'єкта в <em>Довіднику одиниць виміру</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/units/4/.json</code></p>
<pre><code>{
    &quot;unit_id&quot;: &quot;44&quot;, 
    &quot;name&quot;: &quot;Шт.&quot;
}
}
</code></pre><p>Тут під заміну попадають поля <code>unit_id</code> і <code>name</code>. Зазначимо, що при заміні значення ключового поля (<code>identifier</code>, в даному випадку - <code>unit_id</code>), дане поле зміниться всюди, і всі зв'язки збережуться.</p>
<h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 і змінений об'єкт із заповненим полем <code>url</code>. </p>
<p>ПРИМІТКА. Якщо змінювалось поле <code>unit_id</code>, то і поле <code>url</code> також зміниться! </p>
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
<li>Якщо об'єкт з ідентифікатором <code>unit_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
<li>Поле <code>name</code> повинно бути унікальним (на сервері не має вже існувати об'єкта, з таким самим іменем).</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записаними навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="8-2-3-patch-units-id-">8.2.3. <code>PATCH /units/{id}/</code> - змінити значення  <em>окремих</em> полів об'єкта</h4>
<p>Команда <code>PATCH</code> використовується, якщо потрібно змінити окремі поля об'єкта. Команда <code>PATCH</code> у всьому схожа на команду <code>PUT</code>, тільки в ній можна вказувати не увесь об'єкт, а тільки ті поля, які необхідно змінити. </p>
<p>Вид команди: <code>PATCH http://api.datawiz.io/api/v1/units/5/.json</code> - замінити окремі поля об'єкта з <code>unit_id=5</code> на інші</p>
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
<p>Важливі всі поля: <code>unit_id</code>, <code>name</code>. </p>
<p>Приклад запиту на заміну значення полів <code>name</code> для об'єкта з <code>unit_id=5</code> у <em>Довіднику одиниць виміру</em>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/units/5/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;Уп.5шт.&quot; 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 і змінений об'єкт з заповненим полем <code>url</code>. </p>
<p>ПРИМІТКА! Якщо змінювалось поле <code>unit_id</code>, то і поле <code>url</code> також зміниться! </p>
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
<li>Якщо об'єкт з ідентифікатором <code>unit_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
<li>Поле <code>name</code> повинно бути унікальним (на сервері не має вже існувати об'єкта, з таким самим іменем).</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записаними навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="8-2-4-delete-units-id-">8.2.4. <code>DELETE /units/{id}/</code> - вилучити із <em>Довідника одиниць виміру</em></h4>
<p>Команда <code>DELETE</code> використовується для вилучення вказаного об'єкта із <em>Довідника одиниць виміру</em> </p>
<p>Вид команди: <code>DELETE http://api.datawiz.io/api/v1/units/100/</code> - вилучити об'єкт з unit_id=<code>100</code></p>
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
<li>Не можна видалити одиницю виміру, яка використовується  в <em>Номенклатурі</em> (<em>Довіднику по товарах</em>)</li>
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
</code></pre><h4 id="8-2-5-options-units-id-">8.2.5.<code>OPTIONS /units/{id}/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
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