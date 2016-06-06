<h1 id="-rest-api">Довідник ресурсів REST API</h1>
<p>Тепер, давайте ознайомимось з ресурсами REST API. Всього REST API надає доступ до 8 ресурсів:</p>
<ol>
<li><code>Shops</code> - список магазинів клієнта (тільки читання)</li>
<li><code>Terminals</code> - список касових терміналів для кожного з магазинів</li>
<li><code>Categories</code> - ієрархічний список категорій товарів</li>
<li><code>Units</code> - одиниці виміру</li>
<li><code>Products</code> - номенклатура (список товарів)</li>
<li><code>Loyalty</code> - програма лояльності</li>
<li><code>Cashiers</code> - список касирів</li>
<li><code>Receipts</code>/<code>Cartitems</code> - чеки</li>
</ol>
<p>Ресурси з п.1 по п.7 є довідниками і необхідні для правильного подання інформації з п.8 Чеки.</p>
<p>Всі ресурси зв'язані одне з одним. От короткий опис зв'язків:</p>
<ol>
<li>Користувач сервісу (<code>Client</code>) може змінити декілька магазинів (<code>Client-&gt;Shops</code>). Але не менше одного. - Зв'язок &quot;Один до багатьох&quot;</li>
<li>Магазин (<code>Shop</code>) може мати декілька касових терміналів (<code>Shop-&gt;Terminals</code>). Але не менше одного. - Зв'язок &quot;Один до багатьох&quot;</li>
<li>Список категорій товарів (<code>Categories</code>) - ієрархічна структура. Ієрархія створюється з допомогою поля <code>parent_id</code>,
в яке запується ідентифікатор батьківської категорії. Кореневий елемент ієрархії один, для якого
<code>parent_id</code> не визначений (пустий) і містить в полі &quot;Найменування категорії&quot; ім'я користувача сервісу (перший рівень ієрархії);
Категорії другого рівня представляють вершину ієрархії категорій товарів</li>
<li>Одиниці виміру (<code>Units</code>) можуть бути цілими (їх можна порахувати) (<code>шт.</code>) і дробовими (їх можна розділити на частини) (<code>кг.</code>).
Також одиниці виміру можуть бути упаковками (<code>ящ. 12 шт.</code>)</li>
<li>Номенклатура (список товарів) (<code>Products</code>) містить найменування товарів. Кожен товар зв'язаний (зв'язок 1:1) до одиниці виміру (<code>Product-&gt;Unit</code>)
і до категорії товару (<code>Product-&gt;Category</code>) (зв'язок 1:1). І в першому, і в другому варіанті зв'язки повинні бути визначені.</li>
<li>Програма лояльності (<code>Loyalty</code>) - дані про клієнта-учасника програми лояльності (ід.карточки клієнта, ім'я, день народження...)</li>
<li>Список касирів (<code>Cashiers</code>) - глобальний список (не прив'язаний до конкретного магазину) всіх касирів (ідентифікатор, ім'я)</li>
<li>Чеки. (<code>Receipts</code>) - список чеків. Центральний елемент всієї структури. Кожен чек ідентифікується сукупністю полів:
&quot;Дата чека&quot; (<code>date</code>)  + &quot;Касовий термінал&quot; (<code>terminal</code>) + &quot;Ідентифікатор чека&quot; (<code>check_id</code>) і має такі зв'язки:</li>
</ol>
<ul>
<li><code>Receipt-&gt;Shop</code> (зв'язок 1:1) - чек прив'язаний до Магазину. Зв'язок має бути визначеним</li>
<li><code>Receipt-&gt;Terminal</code> (зв'язок 1:1) - чек прив'язаний до конкретного касового терміналу. Зв'язок має бути визначеним</li>
<li><code>Receipt-&gt;Cashier</code> (зв'язок 1:1) - чек МОЖЕ БУТИ прив'язаний до касира. Цей зв'язок<strong> МОЖЕ</strong> бути <strong>НЕ ВИЗНАЧЕНИМ</strong></li>
<li><code>Receipt-&gt;Loyalty</code> (зв'язок 1:1) - чек МОЖЕ БУТИ прив'язаний до програми лояльності (вказує на клієнта, який здійснив покупку). Цей зв'язок <strong> МОЖЕ</strong> бути <strong>НЕ ВИЗНАЧЕНИМ</strong></li>
<li><code>Receipt-&gt;Cartitems</code> (зв'язок 1:N) - чек МІСТИТЬ 0 чи більше &quot;Позицій товарів&quot; (<code>Cartitems</code>).
Кожна позиція (<code>Cartitem</code>) вказує на товар із &quot;Списку номенклатури&quot; (<code>Product</code>) (зв'язок 1:1) (зв'язок має бути визначеним), містить ціну за одиницю товару, кількість та загальну ціну позиції.
ПРИМІТКА: <code>Cartitems</code> розглядається не як окремий ресурс, а як частина Чека (<code>Receipt</code>).</li>
</ul>
<p>Перелік основних ресурсів REST API можна знайти по адресу <a href="http://api.datawiz.io/api/v1/">http://api.datawiz.io/api/v1/</a>. Виконавши запит до цього ресурсу отримаємо наступний JSON-об'єкт типу <code>словник</code> (<code>dictionary</code>): 
Запит: <code>GET http://api.datawiz.io/api/v1</code></p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS

{
    &quot;terminals&quot;: &quot;http://api.datawiz.io/api/v1/terminals/&quot;, 
    &quot;products&quot;: &quot;http://api.datawiz.io/api/v1/products/&quot;, 
    &quot;cashiers&quot;: &quot;http://api.datawiz.io/api/v1/cashiers/&quot;, 
    &quot;units&quot;: &quot;http://api.datawiz.io/api/v1/units/&quot;, 
    &quot;shops&quot;: &quot;http://api.datawiz.io/api/v1/shops&quot;, 
    &quot;loyalty&quot;: &quot;http://api.datawiz.io/api/v1/loyalty/&quot;, 
    &quot;categories&quot;: &quot;http://api.datawiz.io/api/v1/categories/&quot;, 
    &quot;receipts&quot;: &quot;http://api.datawiz.io/api/v1/receipts/&quot;
}
</code></pre><h2 id="1-shops-">1. Ресурс <code>/shops/</code> (<em>Список магазинів</em>, Колекція, Тільки для читання)</h2>
<p><em>Список магазинів</em> - це список назв магазинів мережі клієнта і відповідні до них ідентифікатори. З допомогою ресурсу <code>/shops/</code> можна отримати доступ &quot;тільки для читання&quot; до списку магазинів. Додавати/видаляти магазини через REST API <em>не можна</em>. Якщо необхідно добавити/видалити магазин з сервісу звертайтесь до адміністратора сервісу.</p>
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
</code></pre><h4 id="1-2-2-options-shop-">1.2.2. <code>OPTIONS /shop/</code> - мета-інформація по структурі об'єкта</h4>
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
<p>У випадку виникнення помилки сервер повертає відповідь з відповідним статусом, а також повідомлення про помилку, записане в ключі <code>detail</code> і/чи в полі <code>http.response.content</code>: </p>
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