<h2 id="9-products-">9. Ресурс <code>/products/</code> (Довідник по товарах, Колекція)</h2>
<p><em>Довідник по товарах</em> - це список назв товарів і відповідних до них ідентифікаторів. З допомогою ресурсу <code>/products/</code> можна отримати доступ до списку товарів, а також додавати в довідник нові товари. </p>
<h3 id="9-1-">9.1. Структура об'єкта:</h3>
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
<td><code>product_id</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">повинен бути унікальним і відповідати <code>id</code> товару з клієнтської бухгалтерської програми</td>
</tr>
<tr>
<td><code>barcode</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">штрих-код </td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">200</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">назва товару</td>
</tr>
<tr>
<td><code>category_id</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">ідентифікатор категорії. Повинен відповідати <code>category_id</code> із <em>Довідника категорій товарів</em> (див.п.5)</td>
</tr>
<tr>
<td><code>category_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">url категорії товару</td>
</tr>
<tr>
<td><code>unit_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">ідентифікатор одиниць виміру. Повинен відповідати <code>unit_id</code> із <em>Довідника одиниць виміру</em> (див.п.7)</td>
</tr>
<tr>
<td><code>unit_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">url одиниць виміру</td>
</tr>
<tr>
<td><code>markers</code></td>
<td>JSON</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">додаткові характеристики товару (вага, колір, комплектація і тд.)</td>
</tr>
</tbody>
</table>
<h3 id="9-2-">9.2. Доступні команди</h3>
<p>З ресурсом <code>/products/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - додати новий товар чи список товарів у <em>Довіднику по товарах</em> </li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="9-2-1-get-products-">9.2.1. <code>GET /products/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/products</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json|api</code> - аналог вищевказаних суфіксів </li>
<li><code>page_size={nn}</code> - встановити розмір сторінки рівний <code>nn</code> об'єктів </li>
<li><code>page={n}</code> - завантажити сторінку <code>n</code> </li>
<li><code>category_id={n}</code> - відображати тільки товар, який належить категорії з <code>category_id={n}</code></li>
<li><code>search = text</code> - відображати тільки об'єкти, в полі <code>name</code> яких знайдено &quot;text&quot; </li>
<li><code>ordering = name</code> - сортувати по полю в алфавітному порядку (від меншого - до більшого) </li>
<li><code>ordering = -name</code> - сортувати по полю в зворотньому порядку </li>
</ul>
<h5 id="-">Відповідь з сервера:</h5>
<p>Об'єкт &quot;колекція&quot; із чотирьох полів (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Приклад порожньої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/products/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції із 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/products/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;count&quot;: 8, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/products/?page=2&amp;page_size=2&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/proba/&quot;, 
            &quot;product_id&quot;: &quot;proba&quot;, 
            &quot;barcode&quot;: null, 
            &quot;name&quot;: &quot;\&quot;La Festa\&quot; Капучіно GV 12,5*10*8шт (нат/розч) (вершки&quot;, 
            &quot;category_id&quot;: &quot;2&quot;, 
            &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;, 
            &quot;unit_id&quot;: &quot;2&quot;, 
            &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/2/&quot;
            &quot;markers&quot;: {&quot;color&quot;: &quot;red&quot;,  &quot;size&quot;:&quot;2 inch&quot;}
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/1000/&quot;, 
            &quot;product_id&quot;: &quot;1000&quot;, 
            &quot;barcode&quot;: null, 
            &quot;name&quot;: &quot;\&quot;La Festa\&quot; Капучіно GV 12,5х10х8шт (нат/розч) горіх&quot; 
            &quot;category_id&quot;: &quot;2&quot;, 
            &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;, 
            &quot;unit_id&quot;: &quot;2&quot;, 
            &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/2/&quot;
            &quot;markers&quot;: {&quot;color&quot;: &quot;red&quot;,  &quot;size&quot;:&quot;2 inch&quot;}
        }
    ]
}
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записану в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="9-2-2-post-products-">9.2.2. <code>POST /products/</code> - додати один об'єкт у <em>Довідник по товарах</em>.</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/products/?format=json</code> </p>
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
<p>В запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує новий товар. Важливі всі поля: <code>product_id</code>, <code>category_id</code>, <code>name</code>, <code>unit_id</code>. Поле <code>unit_id</code> може приймати значення null. Порядок послідовності полів не принциповий.</p>
<p>Приклад запиту на додавання нового товару в <em>Довідник по товарах</em>: 
<code>POST http://api.datawiz.io/api/v1/products/.json</code> </p>
<pre><code>{
     &quot;product_id&quot;: &quot;123456-TEST&quot;, 
     &quot;barcode&quot;: null, 
     &quot;name&quot;: &quot;New Product&quot;,
     &quot;category_id&quot;: &quot;232&quot;,
     &quot;unit_id&quot;: &quot;2&quot;,
     &quot;markers&quot;: {&quot;power&quot;: &quot;50W&quot;}
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/products/123456-TEST/ 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>product_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Не можна додати на сервер об'єкт, якщо не існує категорії із вказаним ідентифікатором <code>category_id</code></li>
<li>Не можна додати на сервер об'єкт, якщо не існує одиниці виміру із вказаним ідентифікатором <code>unit_id</code></li>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаними навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа  <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="9-2-3-post-products-bulk-">9.2.3. <code>POST /products/</code> - пакетне (<em>bulk</em>) додавання об'єктів у <em>Довідник по товарах</em>.</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/products/?format=json</code> </p>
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
<p>В запиті передається JSON-об'єкт типу <em>список (list)</em>, який містить один чи більше об'єктів, що описують новий товар. Передача на сервер об'єктів не по одинці, а списком дозволяє значно збільшити швидкість передачі даних.</p>
<p>Приклад запиту на пакетне додавання трьох нових об'єктів у <em>Довідник по товарах</em>:
<code>POST http://api.datawiz.io/api/v1/products/.json</code> </p>
<pre><code>[
    {
        &quot;product_id&quot;: &quot;TEST-PRODUCT-0014&quot;, 
        &quot;barcode&quot;: &quot;null&quot;, 
        &quot;name&quot;: &quot;Батон звичайний&quot;, 
        &quot;category_id&quot;: &quot;2&quot;, 
        &quot;unit_id&quot;: &quot;2&quot;
        &quot;markers&quot;: {&quot;color&quot;: &quot;red&quot;,  &quot;size&quot;:&quot;6 inch&quot;}
    },
    {
        &quot;product_id&quot;: &quot;TEST-PRODUCT-0015&quot;, 
        &quot;barcode&quot;: &quot;null&quot;, 
        &quot;name&quot;: &quot;Молоко 3.2%&quot;, 
        &quot;category_id&quot;: &quot;2&quot;, 
        &quot;unit_id&quot;: &quot;2&quot;
        &quot;markers&quot;: {&quot;color&quot;: &quot;red&quot;,  &quot;size&quot;:&quot;1 inch&quot;}
    },
    {
        &quot;product_id&quot;: &quot;TEST-PRODUCT-0016&quot;, 
        &quot;barcode&quot;: &quot;null&quot;, 
        &quot;name&quot;: &quot;Хліб 1сорт&quot;, 
        &quot;category_id&quot;: &quot;2&quot;, 
        &quot;unit_id&quot;: &quot;2&quot;
        &quot;markers&quot;: {&quot;color&quot;: &quot;red&quot;,  &quot;size&quot;:&quot;4 inch&quot;}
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
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>product_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Не можна додати на сервер об'єкт, якщо не існує категорії із вказаним ідентифікатором <code>category_id</code></li>
<li>Не можна додати на сервер об'єкт, якщо не існує одиниці виміру із вказаним ідентифікатором <code>unit_id</code></li>
<li>Поле <code>name</code> не може бути порожнім.</li>
<li>В полі markers не допускається використання вкладених структур (масивів і вкладених об`єктів)</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним у позиції об'єкта, в якому відбулась помилка, навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядків символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>category_id</code> другого об'єкта передано невірно): </p>
<pre><code>HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

[
    {
        &quot;category_id&quot;: [
            &quot;Category with id=322 does not exist&quot;
        ]
    }
]
</code></pre><p>Як бачимо, помилка відбулась у другому об'єкті, в полі <code>category_id</code>. Тут вказана і причина помилки.</p>
<h4 id="10-2-4-options-products-">9.2.4. <code>OPTIONS /products/</code> - мета-інформація по структурі об'єкта.</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/products/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;name&quot;: &quot;Product List&quot;, 
    &quot;description&quot;: &quot;Products&quot;, 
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
            &quot;product_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;barcode&quot;: {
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
            &quot;category_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;category_url&quot;: {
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
            &quot;unit_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            },
            &quot;markers&quot;: {
                &quot;type&quot;: &quot;field&quot;,
                &quot;required&quot;: false,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Markers&quot;
            },
        }
    }
}
</code></pre><h2 id="10-products-id-">10. Ресурс <code>/products/{id}</code> - визначений об'єкт з <em>Довідника по товарах</em>.</h2>
<p>Скориставшись ресурсом <code>/products/{id}</code> можна завантажити з сервера, модифікувати повністю і частково, а також вилучити вибраний об'єкт з <em>Довідника по товарах</em>. Для вибору потрібного об'єкта необхідно замінити <code>{id}</code> в URL ресурсу на ідентифікатор із поля <code>product_id</code> існуючого об'єкта. Перелік існуючих об'єктів та їх ідентифікаторів можна отримати скориставшись командою &#39;GET /products/&#39; (детальніше див.розділ <em>&quot;[9. Ресурс <code>/products/</code> (Довідник по товарах, Колекція)]&quot;</em>) </p>
<h3 id="10-1-">10.1. Структура об'єкта:</h3>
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
<td><code>product_id</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">повинен бути унікальним і відповідати <code>id</code> товару з клієнтської бухгалтерської програми </td>
</tr>
<tr>
<td><code>barcode</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">дата/td>
<td>ні</td>
<td style="text-align:left">штрих-код</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">200</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">назва товару</td>
</tr>
<tr>
<td><code>category_id</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">ідентифікатор категорії. Повинен відповідати <code>category_id</code> із <em>Довідника категорій товарів</em> (див.п.5)</td>
</tr>
<tr>
<td><code>category_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">url категорії товару</td>
</tr>
<tr>
<td><code>unit_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">ідентифікатор одиниць виміру. Повинен відповідати <code>unit_id</code> із <em>Довідника одиниць виміру</em> (див.п.7)</td>
</tr>
<tr>
<td><code>unit_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">url одиниць виміру</td>
</tr>
<tr>
<td><code>markers</code></td>
<td>JSON</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">додаткові характеристики товару (вага, колір, комплектація і тд.)</td>
</tr>
</tbody>
</table>
<h3 id="10-2-">10.2. Доступні команди:</h3>
<p>З ресурсом <code>/products/{id}</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати об'єкт з <code>product_id = {id}</code></li>
<li><code>PUT</code> - <em>повністю</em> замінити об'єкт на сервері новим </li>
<li><code>PATCH</code> - змінити значення <em>окремих</em> полів об'єкта </li>
<li><code>DELETE</code> - вилучити із <em>Довідника по товарах</em> </li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді </li>
</ul>
<h4 id="10-2-1-get-product_id-id-">10.2.1. <code>GET</code> - отримати об'єкт з <code>product_id={id}</code>.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/products/12345</code> - отримати об'єкт з <code>product_id=12345</code> </p>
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
<p>При відправлені на сервер команди<code>GET /products/{id}</code> із порожнім тілом запиту сервер повертає об'єкт заданої структури в форматі JSON чи повідомлення про помилку. </p>
<p>Наприклад, <code>GET http://api.datawiz.io/api/v1/products/17786/.json</code>: </p>
<pre><code>{
     &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/17786/&quot;, 
     &quot;product_id&quot;: &quot;17786&quot;, 
     &quot;barcode&quot;: &quot;null&quot;,
     &quot;name&quot;: &quot;\&quot;La Festa\&quot; Капучіно GV 12,5*10*8шт (нат/розч) (вершки&quot;
     &quot;category_id&quot;: &quot;222&quot;,
     &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/222/&quot;, 
     &quot;unit_id&quot;: &quot;2&quot;, 
     &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/2/&quot;,
     &quot;markers&quot;: {&quot;power&quot;: &quot;50W&quot;}
}
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="10-2-2-put-products-id-">10.2.2. <code>PUT /products /{id}/</code> - <em>повністю</em> замінити об'єкт на сервері новим.</h4>
<p>Фактично даний запит працює, як два послідовних запити: 
1 Видалити об'єкт із старим product_id = {id} (<code>DELETE</code>) 
2 Створити новий об'єкт із новим <code>product_id</code> (<code>POST</code>) </p>
<p>Вид команди: <code>PUT http://api.datawiz.io/api/v1/products/12345/.json</code> - замінити об'єкт із product_id=12345 на інший</p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json - взаємодіяти з сервером в форматі JSON</code></li>
<li><code>format=api - взаємодіяти з сервером в форматі HTML (тестова платформа)</code></li>
</ul>
<h5 id="-">Дані запиту:</h5>
<p>В запиті передається JSON-об'єкт з новим значенням об'єкта </p>
<p>Важливі всі поля: <code>product_id</code>, <code>name</code>, <code>category_id</code> и <code>unit_id</code>. </p>
<p>Приклад запиту на заміну об'єкта в <em>Довіднику по товарах</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/products/123456-TEST/.json</code> </p>
<pre><code>{
     &quot;product_id&quot;: &quot;123456-NEW-ID&quot;, 
     &quot;barcode&quot;: &quot;null&quot;,
     &quot;name&quot;: &quot;Another Name&quot;,
     &quot;category_id&quot;: &quot;222&quot;,
     &quot;unit_id&quot;: &quot;2&quot;,
     &quot;markers&quot;: {&quot;power&quot;: &quot;50W&quot;}
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 і змінений об'єкт із заповненим полем <code>url</code>. </p>
<p>ПРИМІТКА. Якщо змінювалось поле <code>product_id</code>, то і поле <code>url</code> також зміниться! </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/123456-NEW-ID/&quot;, 
     &quot;product_id&quot;: &quot;123456-NEW-ID&quot;, 
     &quot;barcode&quot;: &quot;null&quot;,
     &quot;name&quot;: &quot;Another Name&quot;, 
     &quot;category_id&quot;: &quot;222&quot;, 
     &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/222/&quot;, 
     &quot;unit_id&quot;: &quot;2&quot;, 
     &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/2/&quot;,
     &quot;markers&quot;: {&quot;power&quot;: &quot;50W&quot;}
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>product_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Не можна додати на сервер об'єкт, якщо не існує категорії із вказаним ідентифікатором <code>category_id</code></li>
<li>Не можна додати на сервер об'єкт, якщо не існує одиниці виміру із вказаним ідентифікатором <code>unit_id</code></li>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
<p>ПРИМІТКА. Зміна вказаного об'єкта торкнеться <em>всіх</em> чеків, в яких згадується цей товар. В них також буде змінено назву (<code>name</code>) і <code>product_id</code> на нові. </p>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа  <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="10-2-3-patch-products-id-">10.2.3. <code>PATCH /products/{id}/</code> - змінити значення <em>окремих</em> полів об'єкта.</h4>
<p>Команда <code>PATCH</code> використовується, якщо потрібно змінити окремі поля об'єкта. Команда <code>PATCH</code> у всьому схожа на команду <code>PUT</code>, тільки в ній можна вказувати не всі об'єкти, а тільки ті поля, які необхідно змінити. </p>
<p>Вид команди: <code>PATCH http://api.datawiz.io/api/v1/products/12345/.json</code> - замінити окремі поля об'єкта з <code>product_id = 12345</code> на інші</p>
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
<p>В запиті передається JSON-об'єкт з новим значенням <em>окремих</em> полів об'єкта </p>
<p>Важливі всі поля: <code>product_id</code>, <code>name</code>, <code>category_id</code> і <code>unit_id</code>. </p>
<p>Приклад запиту на зміну значення поля <code>name</code> для об'єкта з <code>product_id=123456-NEW-ID</code> у <em>Довіднику по товарах</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/products/123456-NEW-ID/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;Corrected product name&quot; 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 і змінений об'єкт із заповненим полем <code>url</code>. 
ПРИМІТКА! Якщо змінювалось поле <code>product_id</code>, то поле <code>url</code> також зміниться! </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
     &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/123456-NEW-ID/&quot;, 
     &quot;product_id&quot;: &quot;123456-NEW-ID&quot;, 
     &quot;barcode&quot;: &quot;null&quot;,
     &quot;name&quot;: &quot;Corrected product name&quot; 
     &quot;category_id&quot;: &quot;222&quot;, 
     &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/222/&quot;, 
     &quot;unit_id&quot;: &quot;2&quot;, 
     &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/2/&quot;
     &quot;markers&quot;: {&quot;power&quot;: &quot;50W&quot;}
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>product_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Не можна додати на сервер об'єкт, якщо не існує категорії із вказаним ідентифікатором <code>category_id</code></li>
<li>Не можна додати на сервер об'єкт, якщо не існує одиниці виміру із вказаним ідентифікатором <code>unit_id</code></li>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
<p>ПРИМІТКА. Зміна вказаного об'єкта торкнеться <em>всіх</em> чеків, в яких згадується цей товар. В них також буде змінено назву (<code>name</code>) і <code>product_id</code> на нові. </p>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="10-2-4-delete-products-id-">10.2.4. <code>DELETE /products/{id}/</code> - вилучити із <em>Довідника по товарах</em></h4>
<p>Команда <code>DELETE</code> використовується для вилучення вказаного товару з <em>Довідника по товарах</em> </p>
<p>Вид команди: <code>DELETE http://api.datawiz.io/api/v1/products/12345/ - вилучити із product_id = 12345</code></p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>Format = json - взаємодіяти з сервером в форматі JSON</code></li>
<li><code>Format = api - взаємодіяти з сервером в форматі HTML (тестова платформа)</code></li>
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
</code></pre><h5 id="-constraints-">Обмеження(Constraints):</h5>
<ul>
<li>Не можна видалити товар, який використовується в чеках </li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="10-2-5-options-products-id-">10.2.5.<code>OPTIONS /products/{id}/</code>- мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/products/123456-NEW-ID/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;name&quot;: &quot;Product Instance&quot;, 
    &quot;description&quot;: &quot;Products&quot;, 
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
            &quot;product_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;barcode&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 
            }, 
            &quot;name&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;name&quot;, 
                &quot;max_length&quot;: 200
            }, 
            &quot;category_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;category_url&quot;: {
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
            &quot;unit_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            },
            &quot;markers&quot;: {
                &quot;type&quot;: &quot;field&quot;,
                &quot;required&quot;: false,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Markers&quot;
            }
        }
    }
}
</code></pre>