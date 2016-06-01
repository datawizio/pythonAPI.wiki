<h2 id="3-terminals-">3. Ресурс <code>/terminals/</code> (Список касових терміналів для кожного з магазинів, Колекція)</h2>
<p><em>Список касових терміналів</em> - це список терміналів обслуговування покупців (касові термінали) стосовно кожного магазину торгової мережі. З допомогою ресурсу <code>/terminals/</code> можна отримати доступ до списку касових терміналів, а також додавати у довідник нові термінали. </p>
<h3 id="3-1-">3.1. Структура об'єкта:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th style="text-align:center">розмір</th>
<th style="text-align:center">Обов'язкове</th>
<th>Тільки читання</th>
<th style="text-align:left">Примітки</th>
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
<td><code>terminal_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">повинен бути унікальним і відповідати <code>id</code> касового терміналу з клієнтської бухгалтерської програми </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">код магазину із довідника <code>/shops/</code> (див.п.1)</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">найменування (або код) касового терміналу, прийнятий для його позначення у конкретному магазині</td>
</tr>
<tr>
<td><code>shop_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">URL магазину</td>
</tr>
</tbody>
</table>
<h3 id="3-2-">3.2. Доступні команди</h3>
<p>З ресурсом <code>/terminals/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - добавити новий термінал або список терміналів у <em>Список касових терміналів</em> </li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="2-2-1-get-terminals-">3.2.1. <code>GET /terminals/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/terminals/</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з серверу в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з серверу в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json|api</code> - аналог вищевказаних суфіксів </li>
<li><code>page_size={nn}</code> - встановити розмір сторінки рівний <code>{nn}</code> об'єктів </li>
<li><code>page={n}</code> - завантажити сторінку <code>{n}</code></li>
<li><code>shop_id={n}</code> - відображати тільки термінали, які належать магазину з id=<code>{n}</code></li>
<li><code>search = {substring}</code> - відображати тільки об'єкти, в полі <code>name</code> яких знайдено фрагмент <em>&quot;{substring}&quot;</em> </li>
<li><code>ordering=name|identifier</code> - сортувати по полю в алфавітному порядку (від меншого - до більшого) </li>
<li><code>ordering=-name|-identifier</code> - сортувати по полю в зворотному порядку </li>
</ul>
<p><em>ПРИМІТКА:</em> <code>identifier</code> - означає сортувати по полю <code>terminal_id</code></p>
<h5 id="-">Відповідь з сервера:</h5>
<p>Об'єкт &quot;колекція&quot; із чотирьох полів (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
<p>Приклад пустої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/terminals/.json/?search=unknown-shop_id</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції із 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/terminals/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;count&quot;: 39, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/terminals/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/terminals/1-1/&quot;, 
            &quot;terminal_id&quot;: &quot;1-1&quot;, 
            &quot;name&quot;: &quot;Kassa 1&quot;, 
            &quot;shop_id&quot;: &quot;1&quot;, 
            &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/1&quot;
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/terminals/2-1/&quot;, 
            &quot;terminal_id&quot;: &quot;2-1&quot;, 
            &quot;name&quot;: &quot;Kassa 1&quot;, 
            &quot;shop_id&quot;: &quot;2&quot;, 
            &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/2&quot;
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
</code></pre><h4 id="3-2-2-post-terminals-">3.2.2. <code>POST /terminals/</code> - добавити один об'єкт у <em>Список касових терміналів</em></h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/terminals/?format=json</code> </p>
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
<p>В запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує новий товар. Важливі всі три поля: <code>terminal_id</code>, <code>shop_id</code> і <code>name</code>. Послідовність полів не принципова.</p>
<p>Приклад запиту на додавання одного нового об'єкта в <em>Список касових терміналів</em>: 
<code>POST http://api.datawiz.io/api/v1/terminals/.json</code> </p>
<pre><code>{
     &quot;terminal_id&quot;: &quot;1-4&quot;,
     &quot;shop_id&quot;: &quot;1&quot;,
     &quot;name&quot;: &quot;New terminal&quot;
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректному опрацюванні запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/terminals/1-4/
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>terminal_id</code> уже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Не можна добавити на сервер об'єкт, якщо не існує магазина з вказаним ідентифікатором <code>shop_id</code> </li>
<li>Поле <code>name</code> не може бути порожнім.</li>
<li>Поле <code>name</code> повинно бути унікальним в межах одного магазину</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленнями про помилку, записаними навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не конкретного поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядків із символами. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>name</code> передано пустим): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="3-2-3-post-terminals-bulk-">3.2.3. <code>POST /terminals/</code> - пакетне (<em>bulk</em>) додавання об'єктів у <em>Список касових терміналів</em></h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/terminals/?format=json</code> </p>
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
<p>В запиті передається JSON-об'єкт типу <em>список (list)</em>, який містить один чи більше об'єктів, що описує новий термінал. Передача на сервер об'єктів не поодиноко, а списком дозволяє значно збільшити швидкість передачі об'єктів.</p>
<p>Приклад запиту на пакетне додавання трьох нових об'єктів у <em>Список касових терміналів</em>:
<code>POST http://api.datawiz.io/api/v1/terminals/.json</code> </p>
<pre><code>[
   {
     &quot;terminal_id&quot;: &quot;1-4&quot;,
     &quot;shop_id&quot;: &quot;1&quot;,
     &quot;name&quot;: &quot;Terminal 4&quot;,
   },
   {
     &quot;terminal_id&quot;: &quot;2-1&quot;,
     &quot;shop_id&quot;: &quot;2&quot;,
     &quot;name&quot;: &quot;Kassa 1&quot;, 
   },
   {
     &quot;terminal_id&quot;: &quot;2-2&quot;,
     &quot;shop_id&quot;: &quot;2&quot;,
     &quot;name&quot;: &quot;Kassa 2&quot;,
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
</code></pre><h5 id="-constraints-">Умови та обмеження(Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>terminal_id</code> уже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Не можна добавити на сервер об'єкт, якщо не існує магазину із вказаним ідентифікатором <code>shop_id</code> </li>
<li>Поле <code>name</code> не може бути пустим</li>
<li>Поле <code>name</code> повинно бути унікальним у межах одного магазину</li>
</ul>
<h5 id="-"Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомленнями про помилку, записаними в позиції об'єкта, в якому виникла помилка, навпроти імені поля, із яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>shop_id</code> другого об'єкта передано невірно): </p>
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
</code></pre><p>Як видно, помилка відбулась у другому об'єкті, в полі <code>shop_id</code>. Тут вказана і причина помилки.</p>
<h4 id="3-2-4-options-terminals-">3.2.4. <code>OPTIONS /terminals/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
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
</code></pre><h2 id="4-terminals-id-">4. Ресурс <code>terminals/{id}</code> - певний об'єкт із <em>Списку касових терміналів</em></h2>
<p>Скориставшись ресурсом <code>/terminals/{id}</code> можна отримати із сервера, модифікувати повністю і частково, а також видалити вибраний об'єкт із <em>Списку касових терміналів</em>. Для вибору потрібного об'єкта необхідно замінити <code>{id}</code> в URL ресурсі на ідентифікатор із поля <code>terminal_id</code> існуючого об'єкта. Перелік існуючих об'єктів і їх ідентифікаторів можна отримати скориставшись командою &#39;GET /terminals/&#39; (детальніше див.розділ <em>&quot;[3. Ресурс <code>/terminals/</code> (Список касових терміналів для кожного із магазинів, Колекція)]&quot;</em>) </p>
<h3 id="4-1-">4.1. Структура об'єкта:</h3>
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
<td style="text-align:left">url цього об'єкта </td>
</tr>
<tr>
<td><code>terminal_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">повинен бути унікальним і відповідати <code>id</code> касового терміналу з клієнтської бухгалтерської програми </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">код магазину із довідника <code>/shops/</code> (див.п.1)</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">найменування (чи код) касового терміналу, прийнятий для його позначення в конкретному магазині</td>
</tr>
<tr>
<td><code>shop_url</code></td>
<td>URL</td>
<td style="text-align:center">100</td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">URL магазина</td>
</tr>
</tbody>
</table>
<h3 id="4-2-">4.2. Доступні команди:</h3>
<p>С ресурсом <code>/terminals/{id}</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати об'єкт з <code>terminal_id={id}</code></li>
<li><code>PUT</code> - <em>повністю</em> замінити об'єкт на сервері новим </li>
<li><code>PATCH</code> - змінити значення <em>окремих</em> полів об'єкта </li>
<li><code>DELETE</code> - вилучити із <em>Списку касових терміналів</em> об'єкт з <code>terminal_id={id}</code></li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="4-2-1-get-terminal_id-id-">4.2.1. <code>GET</code> - отримати об'єкт із <code>terminal_id={id}</code></h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/terminals/CAT11</code> - отримати об'єкт з <code>terminal_id=&quot;CAT11&quot;</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з серверу в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з серверу в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json|api</code> - встановити формат даних. Аналог вищевказаних суфіксів</li>
</ul>
<h5 id="-">Відповідь з сервера:</h5>
<p>При відправці на сервер команди <code>GET /terminals/{id}</code> із порожнім тілом запиту сервер повертає об'єкт заданої структури в форматі JSON чи повідомлення про помилку. </p>
<p>Наприклад, <code>GET http://api.datawiz.io/api/v1/terminals/1-1/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/terminals/1-1/&quot;, 
    &quot;terminal_id&quot;: &quot;1-1&quot;, 
    &quot;name&quot;: &quot;Kassa 1&quot;, 
    &quot;shop_id&quot;: &quot;1&quot;, 
    &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/1&quot;
}
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, яке записане в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="4-2-2-put-terminals-id-">4.2.2. <code>PUT /terminals/{id}/</code> - <em>повністю</em> замінити об'єкт на сервері новим</h4>
<p>Фактично даний запит працює, як два послідовних запити: 
1 Видалити об'єкт із старим terminal_id = {id} (<code>DELETE</code>) 
2 Створити новий об'єкт із новим <code>terminal_id</code> (<code>POST</code>) </p>
<p>Вид команди: <code>PUT http://api.datawiz.io/api/v1/terminals/1-1/.json</code> - замчнити об'єкт з terminal_id=&quot;1-1&quot; на інший</p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json</code> - взаємодіяти з сервером в форматі JSON</li>
<li><code>format=api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Дані запиту:</h5>
<p>В запиті передається JSON-об'єкт з новим значенням об'єкта </p>
<p>Важні всі три поля: <code>terminal_id</code>, <code>shop_id</code> і <code>name</code>. </p>
<p>Приклад запиту на заміну об'єкта в <em>Списку касових терміналів</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/terminals/1-1/.json</code> </p>
<pre><code>{
     &quot;terminal_id&quot;: &quot;1-100&quot;, 
     &quot;name&quot;: &quot;Another Name&quot;,
     &quot;shop_id&quot;: &quot;1&quot;
}
</code></pre><p>Тут замінити потрібно поля <code>terminal_id</code> та <code>name</code>. Зазначимо, що при заміні значення ключового поля (<code>identifier</code>, в даному випадку - <code>terminal_id</code>), дане поле зміниться всюди, і всі зв'язки збережуться.</p>
<h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 та змінений об'єкт із заповненим полем <code>url</code>. </p>
<p>ПРИМІТКА. Якщо змінювалось поле <code>terminal_id</code>, то і поле <code>url</code> також зміниться! </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/terminals/1-100/&quot;, 
    &quot;terminal_id&quot;: &quot;1-100&quot;, 
    &quot;name&quot;: &quot;Another Name&quot;, 
    &quot;shop_id&quot;: &quot;1&quot;, 
    &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/1&quot;
}
</code></pre><h5 id="-constraints-">Обмеження(Constraints):</h5>
<ul>
<li>При заміні не можна вказати інший <code>terminal_id</code>, якщо вже існує об'єкт з таким самим <code>terminal_id</code></li>
<li>Поле <code>shop_id</code> повинно містити коректне значення із довідника <em>Список магазинів</em> (див.п.1)</li>
<li>Поле <code>name</code> не може бути порожнім</li>
<li>Поле <code>name</code> повинно бути унікальним в межах одного магазина</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язанаэта ошибка связана. Если же ошибка касается не отдельного поля, а всего об'єкта, то повідомлення про помилку будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Каждое повідомлення про помилку представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Приклад відповіді сервера при возникновении ошибки (поле <code>name</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="4-2-3-patch-terminals-id-">4.2.3. <code>PATCH /terminals/{id}/</code> - изменить значение <em>отдельных</em> полей об'єкта</h4>
<p>Команда <code>PATCH</code> используется, если нужно изменить отдельные поля об'єкта. Команда <code>PATCH</code> во всем похожа на команду <code>PUT</code>, только в ней можно указывать не весь об'єкт, а только те поля, которые необходимо изменить. </p>
<p>Вид команды: <code>PATCH http://api.datawiz.io/api/v1/terminals/1-100/.json</code> - заменить отдельные поля об'єкта с <code>terminal_id=1-100</code> на другие</p>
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
<p>В запросе передается JSON-об'єкт с новым значением <em>отдельных</em> полей об'єкта </p>
<p>Важны все три поля: <code>terminal_id</code>, <code>shop_id</code> и <code>name</code>. </p>
<p>Приклад запроса на замену значения поля <code>name</code> для об'єкта с <code>terminal_id=1-100</code> в <em>Списку касових терміналів</em>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/terminals/1-100/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;Terminal #100&quot; 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 и измененный об'єкт з заполненным полем <code>url</code>. </p>
<p>ПРИМІТКА! Если менялось поле <code>terminal_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/terminals/1-100/&quot;, 
    &quot;terminal_id&quot;: &quot;1-100&quot;, 
    &quot;name&quot;: &quot;Terminal #100&quot;, 
    &quot;shop_id&quot;: &quot;1&quot;, 
    &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/1&quot;
}
</code></pre><h5 id="-constraints-">Обмеження(Constraints):</h5>
<ul>
<li>При замене нельзя указывать другой <code>terminal_id</code>, если уже існує об'єкт с таким же <code>terminal_id</code>. </li>
<li>Поле <code>shop_id</code> должно содержать корректное значение из справочника <em>Список магазинов</em> (см.п.1)</li>
<li>Поле <code>name</code> не может быть пустым</li>
<li>Поле <code>name</code> должно быть уникальным в пределах одного магазина</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего об'єкта, то повідомлення про помилку будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Каждое повідомлення про помилку представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Приклад відповіді сервера при возникновении ошибки (поле <code>name</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="4-2-4-delete-terminals-id-">4.2.4. <code>DELETE /terminals/{id}/</code> - изъять из <em>Списку касових терміналів</em></h4>
<p>Команда <code>DELETE</code> используется для извлечения указанного об'єкта из <em>Списку касових терміналів</em> </p>
<p>Вид команды: <code>DELETE http://api.datawiz.io/api/v1/terminals/1-100/</code> - изъять обьект с terminal_id=<code>1-100</code></p>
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
<p>В запросе ничего передавать не нужно. </p>
<h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу <em>204 NO CONTENT</em>.</p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 204 NO CONTENT 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
</code></pre><h5 id="-constraints-">Обмеження(Constraints):</h5>
<ul>
<li>Нельзя удалить терминал, который используется в чеках </li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="4-2-5-options-terminals-id-">4.2.5.<code>OPTIONS /terminals/{id}/</code> - мета-інформація по структуре об'єкта</h4>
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