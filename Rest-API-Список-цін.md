</code></pre><h2 id="1-prices-">17. Ресурс <code>/prices/</code> (<em>Список цін</em>, Колекція, Тільки для читання)</h2>
<p><em>Список цін</em> - це список цін товарів у магазинах мережі клієнта. З допомогою ресурсу <code>/prices/</code> можна отримати доступ до списку цін на товари. А також додавати нові ціни</p>
<h3 id="1-1-prices-">17.1. Структура об'єкта Prices:</h3>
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
<td><code>shop_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">повинен бути унікальним і відповідати <code>id</code> магазину з клієнтської бухгалтерії програми </td>
</tr>
<tr>
<td><code>product_id</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">повинен бути унікальним і відповідати <code>id</code> товару з клієнтської бухгалтерської програми</td>
</tr>
<tr>
<td><code>date</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">дата завезення товару/встановлення ціни на товар???</td>
</tr>
<tr>
<td><code>original_price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">ціна без націнки</td>
</tr>
<tr>
<td><code>price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">реальна ціна позиції (якщо це поле відсутнє, чи <code>price</code>*<code>qty</code> &lt;&gt; <code>total_price</code>, то вираховується, як <code>total_price</code>/<code>qty</code>)</td>
</tr>
</tbody>
</table>
<h3 id="17-2-">17.2. Доступні команди</h3>
<p>Для управління ресурсом <code>/prices/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="17-2-1-get-prices-">17.2.1. <code>GET /prices/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/prices</code></p>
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
<p><code>GET http://api.datawiz.io/api/v1/prices/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції з 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/prices/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 11, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/prices/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;shop_id&quot;: &quot;3&quot;, 
            &quot;product_id&quot;: &quot;6313&quot;
            &quot;date&quot;: &quot;2016-06-07&quot; 
            &quot;original_price&quot;: &quot;49.6600&quot;         
            &quot;price&quot;: &quot;0.00&quot;
        }, 
        {
            &quot;shop_id&quot;: &quot;3&quot;, 
            &quot;product_id&quot;: &quot;6314&quot;
            &quot;date&quot;: &quot;2016-06-07&quot; 
            &quot;original_price&quot;: &quot;21.9000&quot;         
            &quot;price&quot;: &quot;0.00&quot;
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
<h4 id="17-2-2">17.2.2 <code>POST /prices/</code> - додати одну чи декілька цін</h4>
<p>Вид команди: POST http://api.datawiz.io/api/v1/prices/?format=json</p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>


<h5 id="-">Дані запиту:</h5>
<p>У запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує нову ціну товару. Важливі всі поля: <code>product_id</code>, <code>shop_id</code>, <code>date</code>б <code>original_price</code> і <code>price</code>. Послідовність полів не принципова.</p>
<p>Приклад запиту на додавання однієї нової ціни товару: 
<code>POST http://api.datawiz.io/api/v1/prices/.json</code> </p>
<pre><code>{
    &quot;shop_id&quot;: &quot;3&quot;, 
    &quot;product_id&quot;: &quot;631&quot;
    &quot;original_price&quot;: &quot;21.9000&quot;         
    &quot;price&quot;: &quot;0.00&quot;
    &quot;data&quot;: &quot;2016-06-07&quot;
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/prices/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>product_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li><code>total_price</code> повинен бути рівним <code>price</code>*<code>qty</code>. Якщо це не так, то поле <code>price</code> фіксується як <code>total_price</code>/<code>qty</code> </li>
<li>Не можна добавити на сервер об'єкт, якщо не існує магазину з вказаним ідентифікатором <code>shop_id</code> </li>
<li>Всі поля не можуть бути порожніми.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>price</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;price&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre>

</code></pre><h4 id="1-2-3-options-prices-">1.2.3. <code>OPTIONS /prices/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/prices/</code> </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS 

{
    &quot;prices&quot;: &quot;Shop List&quot;, 
    &quot;description&quot;: &quot;&quot;, 
    &quot;renders&quot;: [
        &quot;application/json&quot;, 
        &quot;number/html&quot;
    ], 
    &quot;parses&quot;: [
        &quot;application/json&quot;, 
        &quot;application/x-www-form-urlencoded&quot;, 
        &quot;multipart/form-data&quot;
    ]
}
</code></pre><h2 id="18-shops-id-id-">2. Ресурс <code>/prices/{id}</code> - певний об'єкт із <em>Списку цін</em> з ідентифікатором <code>{id}</code></h2>
<p>Скориставшись ресурсом <code>/prices/{id}</code> можна завантажити з серверу об'єкт <code>Prices</code> із <em>Списку цін</em>. Для вибору потрібного об'єкта необхідно замінити <code>{id}</code> в URL ресурсу на ідентифікатор із поля <code>shop_id</code> існуючого об'єкта. Перелік наявних об'єктів та їх ідентифікатори можна отримати скориставшись командою <code>GET /prices/</code> (детальніше див.вище розділ <em>&quot;17. Ресурс <code>/prices/</code> (Список магазинів, Колекція, Тільки для читання)&quot;</em>)</p>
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