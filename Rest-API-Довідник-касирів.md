<h2 id="13-cashiers-">13. Ресурс <code>/cashiers/</code> (Довідник касирів, Колекція)</h2>
<p><em>Довідник касирів</em> - це загальний список касирів мережі магазинів (без прив'язки до конкретного магазину). З допомогою ресурсу <code>/cashiers/</code> можна отримати доступ до списку касирів, а також додати в довідник нові дані. </p>
<h3 id="13-1-">13.1. Структура об'єкта:</h3>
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
<td><code>cashier_id</code></td>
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
<td style="text-align:left">ПІП касира</td>
</tr>
</tbody>
</table>
<h3 id="13-2-">13.2. Доступні команди:</h3>
<p>З ресурсом <code>/cashiers/</code> підтримуються наступні команди:</p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - добавити одиницю виміру чи список одиниць виміру у <em>Довідник касирів</em> </li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді </li>
</ul>
<h4 id="2-2-1-get-cashiers-">13.2.1. <code>GET /cashiers/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/cashiers/</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json|api</code> - аналог вищевказаних суфіксів </li>
<li><code>page_size={nn}</code> - встановити розмір сторінки рівний <code>{nn}</code> об'єктів </li>
<li><code>page={n}</code> - завантажити сторінку <code>{n}</code></li>
<li><code>search = {substring}</code> - відображати тільки об'єкти, в полі <code>name</code>  яких знайдено фрагмент <em>&quot;{substring}&quot;</em> </li>
<li><code>ordering=name|identifier</code> - сортувати по полю в алфавітному порядку (від меншого - до більшого) </li>
<li><code>ordering=-name|-identifier</code> - сортувати по полю в зворотному порядку </li>
</ul>
<p><em>ПРИМІТКА:</em> <code>identifier</code> - означає сортування по полю <code>cashier_id</code></p>
<h5 id="-">Відповідь з сервера:</h5>
<p>Об'єкт &quot;колекція&quot; із чотирьох полів (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
<p>Приклад порожньої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/cashiers/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції із 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/cashiers/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;count&quot;: 5, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/cashiers/?page=2&amp;page_size=2&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/cashiers/001/&quot;, 
            &quot;cashier_id&quot;: &quot;001&quot;, 
            &quot;name&quot;: &quot;Cashier #1&quot;
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/cashiers/002/&quot;, 
            &quot;cashier_id&quot;: &quot;002&quot;, 
            &quot;name&quot;: &quot;Cashier #2&quot;
        }
    ]
}
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записаним в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="13-2-2-post-cashiers-">13.2.2. <code>POST /cashiers/</code> - добавити один об'єкт у <em>Довідник касирів</em>.</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/cashiers/?format=json</code> </p>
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
<p>В запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує новий товар. Важливі всі поля: <code>cashier_id</code> і <code>name</code>. Порядок послідовності полів не принциповий.</p>
<p>Приклад запиту на додавання одного нового об'єкта в <em>Довідник касирів</em>: 
<code>POST http://api.datawiz.io/api/v1/cashiers/.json</code> </p>
<pre><code>{
    &quot;cashier_id&quot;: &quot;20&quot;, 
    &quot;name&quot;: &quot;Cashier #20&quot; 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/cashiers/2/ 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови і обмеження (Constraints):</h5>
<ul>
<liЯкщо об'єкт з ідентифікатором <code>cashier_id</code> уже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="13-2-3-post-cashiers-bulk-">13.2.3. <code>POST /cashiers/</code> - пакетне (<em>bulk</em>) додавання об'єктів у <em>Довідник касирів</em>.</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/cashiers/?format=json</code> </p>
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
<p>В запиті передається JSON-об'єкт типу <em>список (list)</em>, який містить один чи більше об'єктів (json-словник(dictionary), див.п.13.2.2), які описують нову одиницю виміру. Передача на сервер об'єктів не по одинці, а списком дозволяє значно збільшити швидкість передачі об'єктів.</p>
<p>Приклад запиту на пакетне додавання трьох нових об'єктів у <em>Довідник касирів</em>:
<code>POST http://api.datawiz.io/api/v1/cashiers/.json</code> </p>
<pre><code>
[
    {
        &quot;cashier_id&quot;: &quot;001&quot;, 
        &quot;name&quot;: &quot;Cashier #1&quot;
    },
    {
        &quot;cashier_id&quot;: &quot;002&quot;, 
        &quot;name&quot;: &quot;Cashier #2&quot;
    },
    {
        &quot;cashier_id&quot;: &quot;003&quot;, 
        &quot;name&quot;: &quot;Cashier #1&quot;
    }
]
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статистику по доданих/змінених об'єктах. </p>
<p>Приклад відповіді сервера:</p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 3
}
</code></pre><h5 id="-constraints-">Умови і обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>cashier_id</code> уже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записаним в позиції об'єкта, в якому відбулась помилка, навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> другого об'єкта не заповнено): </p>
<pre><code>HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

[
    {}, 
    {
        &quot;name&quot;: [
            &quot;This field is required.&quot;
        ]
    }, 
    {}
]
</code></pre><p>Як бачимо, помилка відбулась у другому об'єкті, в полі <code>name</code>. Тут же вказана і причина помилки.</p>
<h4 id="13-2-4-options-cashiers-">13.2.4. <code>OPTIONS /cashiers/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/cashiers/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;name&quot;: &quot;Cashier List&quot;, 
    &quot;description&quot;: &quot;this is my Cashier text. You can see this text on the REST-page&quot;, 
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
            &quot;cashier_id&quot;: {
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
</code></pre><h2 id="14-cashiers-id-">14. Ресурс <code>cashiers/{id}</code> - визначений об'єкт із <em>Довідника касирів</em>.</h2>
<p>Скориставшись ресурсом <code>/cashiers/{id}</code> можна отримати із сервера, модифікувати повністю і частково, а також видалити вибраний об'єкт із  <em>Довідника касирів</em>. Для вибору потрібного об'єкта необхідно замінити <code>{id}</code> в URL ресурсу на ідентифікатор із поля <code>cashier_id</code> існуючого об'єкта. Перелік існуючих об'єктів і їх ідентифікаторів можна отримати скориставшись командою &#39;GET /cashiers/&#39; (детальніше див.розділ <em>&quot;[13. Ресурс <code>/cashiers/</code> (Довідник касирів, Колекція)]&quot;</em>) </p>
<h3 id="14-1-">14.1. Структура об'єкта:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th style="text-align:center">розмір</th>
<th style="text-align:center">Обов'язково</th>
<th>Тільки читання</th>
<th style="text-align:left">ПРИМІТКА</th>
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
<td><code>cashier_id</code></td>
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
<td style="text-align:left">ПІП касира</td>
</tr>
</tbody>
</table>
<h3 id="14-2-">14.2. Доступні команди:</h3>
<p>З ресурсом <code>/cashiers/{id}</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати об'єкт з <code>cashier_id={id}</code></li>
<li><code>PUT</code> - <em>повністю</em> замінити об'єкт на сервері новим </li>
<li><code>PATCH</code> - змінити значення <em>окремих</em> полів об'єкта </li>
<li><code>DELETE</code> - вилучити із <em>Довідника касирів</em> об'єкт з <code>cashier_id={id}</code></li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді </li>
</ul>
<h4 id="14-2-1-get-cashier_id-id-">14.2.1. <code>GET</code> - отримати об'єкт з <code>cashier_id={id}</code></h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/cashiers/003</code> - отримати об'єкт з <code>cashier_id=003</code></p>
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
<p>При відправленні на сервер команди <code>GET /cashiers/{id}</code> з порожнім тілом запиту сервер повертає об'єкт заданої структури в форматі JSON чи повідомлення про помилку. </p>
<p>Наприклад, <code>GET http://api.datawiz.io/api/v1/cashiers/003/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/cashiers/003/&quot;, 
    &quot;cashier_id&quot;: &quot;003&quot;, 
    &quot;name&quot;: &quot;Cashier #3&quot;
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
</code></pre><h4 id="14-2-2-put-cashiers-id-">14.2.2. <code>PUT /cashiers/{id}/</code> - <em>повністю</em> замінити об'єкт на сервері новим.</h4>
<p>Фактично даний запит працює, як два послідовних запити: 
1 Видалити об'єкт із старим cashier_id = {id} (<code>DELETE</code>) 
2 Створити новий об'єкт із новим <code>cashier_id</code> (<code>POST</code>) </p>
<p>Вид команди: <code>PUT http://api.datawiz.io/api/v1/cashiers/003/.json</code> - замінити об'єкт з cashier_id=&quot;003&quot; на інший</p>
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
<p>В запиті передається JSON-об'єкт з новим значенням об'єкта </p>
<p>Важливі всі поля: <code>cashier_id</code> і <code>name</code>. </p>
<p>Приклад запиту на заміну об'єкта в <em>Довіднику касирів</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/cashiers/003/.json</code></p>
<pre><code>{
    &quot;cashier_id&quot;: &quot;0034&quot;, 
    &quot;name&quot;: &quot;Cashier #003 (Another Name)&quot; 
}
</code></pre><p>Тут під заміну попадає поле <code>name</code>. Зазначимо, що при заміні значення ключового поля (<code>identifier</code>, в даному випадку - <code>cashier_id</code>), дане поле зміниться всюди, і всі зв'язки збережуться.</p>
<h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 змінений об'єкт із заповненим полем <code>url</code>. </p>
<p>ПРИМІТКА. Якщо змінювалось поле <code>cashier_id</code>, то і поле <code>url</code> також зміниться! </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/cashiers/003/&quot;, 
    &quot;cashier_id&quot;: &quot;003&quot;, 
    &quot;name&quot;: &quot;Cashier #003 (Another Name)&quot; 
}
</code></pre><h5 id="-constraints-">Обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>cashier_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="14-2-3-patch-cashiers-id-">14.2.3. <code>PATCH /cashiers/{id}/</code> - змінити значення <em>окремих</em> полів об'єкта.</h4>
<p>Команда <code>PATCH</code> використовується, якщо потрібно змінити окремі поля об'єкта. Команда <code>PATCH</code> у всьому схожа на команду <code>PUT</code>, тільки в ній можна вказувати не весь об'єкт, а тільки ті поля, які необхідно змінити. </p>
<p>Вид команди: <code>PATCH http://api.datawiz.io/api/v1/cashiers/5/.json</code> - замінити окремі поля об'єкта з <code>cashier_id=5</code> на інші</p>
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
<p>В запиті передається JSON-об'єкт з новим значенням  <em>окремих</em> полів об'єкта </p>
<p>Важливі всі поля: <code>cashier_id</code>, <code>name</code>, <code>packed</code>, <code>pack_capacity</code>. </p>
<p>Приклад запиту на заміну значення полів <code>name</code> для об'єкта з <code>cashier_id=005</code> у <em>Довіднику касирів</em>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/cashiers/5/.json</code> </p>
<pre><code>{
    &quot;name&quot;: &quot;Cashier #5 (new name)&quot;
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 змінений об'єкт із заповненим полем <code>url</code>. </p>
<p>ПРИМІТКА! Якщо змінювалось поле <code>cashier_id</code>, то і поле <code>url</code> також зміниться! </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/cashiers/005/&quot;, 
    &quot;cashier_id&quot;: &quot;005&quot;, 
    &quot;name&quot;: &quot;Cashier #5 (new name)&quot;
}
</code></pre><h5 id="-constraints-">Обмеження  (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>cashier_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="14-2-4-delete-cashiers-id-">14.2.4. <code>DELETE /cashiers/{id}/</code> - вилучити із <em>Довідника касирів</em>.</h4>
<p>Команда <code>DELETE</code> використовується для видалення вказаного об'єкта із <em>Довідника касирів</em> </p>
<p>Вид команди: <code>DELETE http://api.datawiz.io/api/v1/cashiers/100/</code> - вилучити об'єкт з cashier_id=<code>100</code></p>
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
<li>Не можна видалити запис про касира, який використовується в <em>Чеках</em></li>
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
</code></pre><h4 id="14-2-5-options-cashiers-id-">14.2.5.<code>OPTIONS /cashiers/{id}/</code> - мета-інформація по структурі об'єкта.</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/cashiers/100/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;name&quot;: &quot;Cashier Instance&quot;, 
    &quot;description&quot;: &quot;this is my Cashier text. You can see this text on the REST-page&quot;, 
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
            &quot;cashier_id&quot;: {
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
