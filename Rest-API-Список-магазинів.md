</code></pre><h2 id="1-shops-">1. Ресурс <code>/shops/</code> (<em>Список магазинів</em>, Колекція, Тільки для читання)</h2>
<p><em>Список магазинів</em> - це список назв магазинів мережі клієнта і відповідні до них ідентифікатори. З допомогою ресурсу <code>/shops/</code> можна отримати доступ &quot;тільки для читання&quot; до списку магазинів. Видаляти магазини через REST API <em>не можна</em>. Якщо необхідно добавити/видалити магазин з сервісу звертайтесь до адміністратора сервісу.</p>
<h3 id="1-1-shop-">1.1. Структура об'єкта Shop:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th style="text-align:center">розмір</th>
<th style="text-align:center">Обов'язкове</th>
<th style="text-align:center">Тільки читання</th>
<th style="text-align:left">Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">повинен бути унікальним і відповідати <code>id</code> магазину з клієнтської бухгалтерії програми </td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">найменування магазину</td>
</tr>
<tr>
<td><code>address</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">адреса магазину</td>
</tr>
<tr>
<td><code>open_date</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">дата відкриття магазину</td>
</tr>
<tr>
<td><code>longitude</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">довгота</td>
</tr>
<tr>
<td><code>latitude</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">широта</td>
</tr>
</tbody>
</table>
<h3 id="1-2-">1.2. Доступні команди</h3>
<p>Для управління ресурсом <code>/shops/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="1-2-1-get-shops-">1.2.1. <code>GET /shops/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/shops</code></p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з серверу в форматі JSON </li>
<li><code>.api</code> -  Отримати відповідь з серверу в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>
<li><code>page_size = nn</code> - встановити розмір сторінки рівний <code>nn</code> об'єктів </li>
<li><code>page = n</code> - завантажити сторінку <code>n</code> </li>
<li><code>search = text</code> - відображати тільки об'єкти, в полі <code>name</code> яких знайдено &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - сортувати по полю в алфавітному порядку (від меншого - до більшого) </li>
<li><code>ordering = -name | -identifier</code> - сортувати по полю в зворотньому порядку </li>
</ul>
<h5 id="-">Відповідь з серверу:</h5>
<p>Об'єкт &quot;колекція&quot; складається з чотирьох полів (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Приклад пустої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/shops/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції з 2-х елементів: 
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
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомлення про помилку, записаним у ключі <code>detail</code> і/або в полі <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre>
<h4 id="1-2-2">1.2.2 <code>POST /shop/</code> - додати один чи декілька магазинів</h4>
<p>Вид команди: POST http://api.datawiz.io/api/v1/shops/?format=json</p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>


<h5 id="-">Дані запиту:</h5>
<p>У запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує новий магазин. Важливі поля: <code>shop_id</code> і <code>name</code>. Послідовність полів не принципова.</p>
<p>Приклад запиту на додавання одного нового магазину: 
<code>POST http://api.datawiz.io/api/v1/shops/.json</code> </p>
<pre><code>{
    &quot;shop_id&quot;: &quot;124&quot;, 
    &quot;name&quot;: &quot;Склад на олексадрівській&quot;, 
    &quot;address&quot;: &quot;Олександрова 5А&quot;, 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/shops/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>shop_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів. </p>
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
</code></pre>

</code></pre><h4 id="1-2-3-options-shop-">1.2.3. <code>OPTIONS /shop/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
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
</code></pre><h2 id="2-shops-id-id-">2. Ресурс <code>/shops/{id}</code> - певний об'єкт із <em>Списку магазинів</em> з ідентифікатором <code>{id}</code></h2>
<p>Скориставшись ресурсом <code>/shops/{id}</code> можна завантажити з серверу об'єкт <code>Shop</code> із <em>Списку магазинів</em>. Для вибору потрібного об'єкта необхідно замінити <code>{id}</code> в URL ресурсу на ідентифікатор із поля <code>shop_id</code> існуючого об'єкта. Перелік наявних об'єктів та їх ідентифікатори можна отримати скориставшись командою <code>GET /shops/</code> (детальніше див.вище розділ <em>&quot;1. Ресурс <code>/shops/</code> (Список магазинів, Колекція, Тільки для читання)&quot;</em>)</p>
<h3 id="2-1-shop-">2.1. Структура об'єкта Shop:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th style="text-align:center">розмір</th>
<th style="text-align:center">Обов'язкове</th>
<th style="text-align:center">Тільки читання</th>
<th style="text-align:left">Примітки</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">повинен бути унікальним і відповідати <code>id</code> магазину з клієнтської бухгалтерії програми </td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">найменування магазину</td>
</tr>
<tr>
<td><code>address</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">адрес магазину</td>
</tr>
<tr>
<td><code>open_date</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">дата відкриття магазину</td>
</tr>
<tr>
<td><code>longitude</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">довгота</td>
</tr>
<tr>
<td><code>latitude</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">широта</td>
</tr>
</tbody>
</table>
<h3 id="2-2-">2.2. Доступні команди:</h3>
<p>З ресурсом <code>/shops/{id}</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати об'єкт з <code>shop_id = {id}</code></li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта</li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="2-2-1-get-shop_id-id-">2.2.1. <code>GET</code> - отримати об'єкт з <code>shop_id = {id}</code></h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/shops/12345</code> - отримати об'єкт з <code>shop_id = 12345</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з серверу в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з серверу в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>Format = json | api</code> - встановити формат даних. Аналог вищевказаних суфіксів </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>При відправці на сервер команди <code>GET /shops/{id}</code> з пустим тілом запиту сервер повертає об'єкт заданої структури в форматі JSON чи повідомлення про помилку. </p>
<p>Наприклад, <code>GET http://api.datawiz.io/api/v1/shops/1/.json</code>: </p>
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
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомлення про помилку, записаним в ключі <code>detail</code> і/чи в полі <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="2-2-2-options-shops-id-">2.2.2.<code>OPTIONS/shops/{id}/</code>- мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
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