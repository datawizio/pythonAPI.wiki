</code></pre><h2 id="20-purchase-documents">20. Ресурс <code>/purchase-documents/</code> (<em>Документ на замовлення продукту</em>, Колекція, Тільки для читання)</h2>
<p><em>Документ на замовлення продукту</em> - це документ, який складається магазином під час замовлення товарів у постачальника чи виробника. Він включає назву товару, артикул, штрих-код, одиниці виміру, ціну та кількість  товару. З допомогою ресурсу <code>/purchase-documents/</code> можна отримати доступ до списку документів на замовлення товарів. А також додавати в довідник нові документи на замовлення</p>
<h3 id="20-1-purchase-documents-">20.1. Структура об'єкта Purchase documents:</h3>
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
<td><code>document_id</code></td>
<td>рядок</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор документа, повинен відповідати <code>id</code> з клієнтської бухгалтерської програми</td>
</tr>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center">50</td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>document_number</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td style="text-align:center">так</td>
<td style="text-align:left">порядковий номер документа </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">повинен відповідати <code>id</code> магазину з клієнтської бухгалтерської програми </td>
</tr>
<tr>
<td><code>shop_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>supplier_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">повинен відповідати <code>id</code> постачальника товару</td>
</tr>
<tr>
<td><code>supplier_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>product_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">повинен відповідати <code>id</code> товару з клієнтської бухгалтерської програми</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">кількість</td>
</tr>
<tr>
<td><code>document_date</code></td>
<td>дата, час</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">дата та час створення документа</td>
</tr>
<tr>
<td><code>responsible</code></td>
<td>рядок</td>
<td style="text-align:center">200</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">відповідальний за замовлення</code></td>
</tr>
<tr>
<td><code>order_date</code></td>
<td>дата, час</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">дата замовлення</td>
</tr>
<tr>
<td><code>price</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ціна за одиницю товару</td>
</tr>
<tr>
<td><code>price_total</code></td>
<td>число</td>
<td style="text-align:center"></td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">сумарна ціна, вираховується як <code>qty*price</code></td>
</tr>
</tbody>
</table>
<h3 id="20-2-">20.2. Доступні команди</h3>
<p>Для управління ресурсом <code>/purchase-documents/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - завантажити документи на замовлення продукту</li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>




<h4 id="1512-cartitems">15.1.2. Структура об'єкта <em>ПОЗИЦІЯ В ЧЕКУ</em> (<code>CARTITEMS</code>):</h4>
<p>В кожному чеку міститься список з 0 і більше товарних позицій такої структури:</p>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th align="left">Тип поля</th>
<th>розмір</th>
<th>Обов'язково</th>
<th align="left">Тільки читання</th>
<th>Примітка</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td align="left">так</td>
<td>url цього об'єкта</td>
</tr>
<tr>
<td><code>order_no</code></td>
<td align="left">ціле</td>
<td></td>
<td>так</td>
<td align="left">ні</td>
<td>довільний номер товарної позиції в чеку (унікальне ціле число в межах даного чека)</td>
</tr>
<tr>
<td><code>product_id</code></td>
<td align="left">рядок</td>
<td>200</td>
<td>так</td>
<td align="left">ні</td>
<td>ідентифікатор товару з <em>Довідника по товарах</em> (див.[<code>/products/</code>])</td>
</tr>
<tr>
<td><code>product_url</code></td>
<td align="left">URL</td>
<td></td>
<td>ні</td>
<td align="left">так</td>
<td>url ідентифікатора товару</td>
</tr>
<tr>
<td><code>base_price</code></td>
<td align="left">число</td>
<td></td>
<td>ні</td>
<td align="left">ні</td>
<td>ціна товару без надання знижок</td>
</tr>
<tr>
<td><code>price</code></td>
<td align="left">число</td>
<td></td>
<td>ні</td>
<td align="left">ні</td>
<td>реальна ціна позиції (якщо це поле відсутнє, чи <code>price</code>*<code>qty</code> &lt;&gt; <code>total_price</code>, то вираховується, як <code>total_price</code>/<code>qty</code>)</td>
</tr>
<tr>
<td><code>qty</code></td>
<td align="left">число</td>
<td></td>
<td>так</td>
<td align="left">ні</td>
<td>кількість</td>
</tr>
<tr>
<td><code>total_price</code></td>
<td align="left">число</td>
<td></td>
<td>так</td>
<td align="left">ні</td>
<td>загальна вартість позиції (= ціна * кількість)</td>
</tr>
</tbody>
</table>





<h4 id="20-2-1-get-purchase-documents-">20.2.1. <code>GET /purchase-documents/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/purchase-documents</code></p>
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
<h5 id="-">Відповідь сервера:</h5>
<p>Об'єкт &quot;колекція&quot; складається з чотирьох полів (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Приклад пустої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/purchase-documents/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції з 2-х елементів: 
<code>GET http://api.datawiz.io/api/v1/purchase-documents/?format=api&amp;page_size=2</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
    &quot;count&quot;: 11, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/purchase-documents/?page=2&amp;page_size=2&amp;format=api&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;document_id&quot;: &quot;p-document-1&quot;
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/purchase-documents/p-document-1/&quot;, 
            &quot;document_number&quot;: &quot;111222&quot;
            &quot;shop_id&quot;: &quot;863&quot;             
            &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/9856d0f5-0929-11e5-80d8-7054d2c57800/&quot;         
            &quot;supplier_id&quot;: &quot;2&quot;
            &quot;supplier_url&quot;: &quot;http://api.datawiz.io/api/v1/suppliers/supplier-1/&quot;
            &quot;product_id&quot;: &quot;3276889&quot;
            &quot;product_url&quot;: &quot;http://api.datawiz.io/api/v1/products/0d02db66-a273-11e5-825c-000c29883704/&quot;
            &quot;qty&quot;: &quot;2.0000&quot;    
            &quot;document_date&quot;: &quot;2016-02-10T00:00:00&quot;         
            &quot;responsible&quot;: &quot;Petro&quot;        
            &quot;order_date&quot;: &quot;2016-02-10T00:00:00&quot;   
            &quot;price&quot;: &quot;10.0000&quot;         
            &quot;price_total&quot;: &quot;20.0000&quot;
        }, 
        {
            &quot;document_id&quot;: &quot;p-document-2&quot;
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/purchase-documents/p-document-2/&quot;, 
            &quot;document_number&quot;: &quot;111333&quot;
            &quot;shop_id&quot;: &quot;863&quot;             
            &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/9856d0f5-0929-11e5-80d8-7054d2c57800/&quot;         
            &quot;supplier_id&quot;: &quot;2&quot;
            &quot;supplier_url&quot;: &quot;http://api.datawiz.io/api/v1/suppliers/supplier-1/&quot;
            &quot;product_id&quot;: &quot;3276889&quot;
            &quot;product_url&quot;: &quot;http://api.datawiz.io/api/v1/products/0d02db66-a273-11e5-825c-000c29883704/&quot;
            &quot;qty&quot;: &quot;2.0000&quot;    
            &quot;document_date&quot;: &quot;2016-02-10T00:00:00&quot;         
            &quot;responsible&quot;: &quot;Petro&quot;        
            &quot;order_date&quot;: &quot;2016-02-10T00:00:00&quot;   
            &quot;price&quot;: &quot;20.0000&quot;         
            &quot;price_total&quot;: &quot;40.0000&quot;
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
<h4 id="20-2-2">20.2.2 <code>POST /purchase-documents/</code> - додати інформацію по документу на замовлення продукту</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/purchase-documents/?format=json</code></p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format = json | api</code> - аналог вищевказаних суфіксів </li>

<h5 id="-">Дані запиту:</h5>
<p>У запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує документ на замовлення продукту. Важливі поля: <code>document_id</code>, <code>shop_id</code>, <code>supplier_id</code>, <code>product_id</code>, <code>qty</code>, <code>document_date</code>, <code>responsible</code>, <code>order_date</code>, <code>price_total</code>,      <code>price></code> . Послідовність полів не принципова.</p>
<p>Приклад запиту на завантаження документу на замовлення продукту: 
<code>POST http://api.datawiz.io/api/v1/purchase-documents/.json</code> </p>
<pre><code>{
    &quot;document_id&quot;: &quot;p-document-1&quot;
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/purchase-documents/p-document-1/&quot;, 
    &quot;document_number&quot;: &quot;111222&quot;
    &quot;shop_id&quot;: &quot;863&quot;             
    &quot;shop_url&quot;: &quot;http://api.datawiz.io/api/v1/shops/9856d0f5-0929-11e5-80d8-7054d2c57800/&quot;         
    &quot;supplier_id&quot;: &quot;2&quot;
    &quot;supplier_url&quot;: &quot;http://api.datawiz.io/api/v1/suppliers/supplier-1/&quot;
    &quot;product_id&quot;: &quot;3276889&quot;
    &quot;product_url&quot;: &quot;http://api.datawiz.io/api/v1/products/0d02db66-a273-11e5-825c-000c29883704/&quot;
    &quot;qty&quot;: &quot;2.0000&quot;    
    &quot;document_date&quot;: &quot;2016-02-10T00:00:00&quot;         
    &quot;responsible&quot;: &quot;Petro&quot;        
    &quot;order_date&quot;: &quot;2016-02-10T00:00:00&quot;   
    &quot;price&quot;: &quot;10.0000&quot;         
    &quot;price_total&quot;: &quot;20.0000&quot;
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/purchase-documents/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>product_id, shop_id, date</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li><code>price_total</code> повинен бути рівним <code>price</code>*<code>qty</code>.
<li>Не можна додати на сервер об'єкт, якщо не існує магазину з вказаним ідентифікатором <code>shop_id</code> </li>
<li>Не можна додати на сервер об'єкт, якщо не існує товару з вказаним ідентифікатором <code>product_id</code> </li>
<li>Не можна додати на сервер об'єкт, якщо не існує постачальника із вказаним ідентифікатором <code>supplier_id</code> </li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (поле <code>qty</code> передано порожнім): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;qty&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre>

</code></pre><h4 id="20-2-3-options-purchase-documents">20.2.3. <code>OPTIONS /purchase-documents/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/purchase-documents/</code> </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "Purchase Order Document Instance",
    "description": "this is my text. You can see this text on the REST-page",
    "renders": [
        "application/json",
        "text/html"
    ],
    "parses": [
        "application/json",
        "application/x-www-form-urlencoded",
        "multipart/form-data"
    ],
    "actions": {
        "PUT": {
            "document_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Document id"
            },
            "url": {
                "type": "field",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            &quot;document_number&quot;: {
                &quot;type&quot;: "string",
                &quot;required&quot;: false,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Document number&quot;,
                &quot;max_length&quot;: 50
            },
            &quot;shop_id&quot;: {
                &quot;type&quot;: &quot;string&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Shop id&quot;,
                &quot;max_length&quot;: 50
            },
            &quot;shop_url&quot;: {
                &quot;type&quot;: &quot;field&quot;,
                &quot;required&quot;: false,
                &quot;read_only&quot;: true,
                &quot;label&quot;: &quot;Shop url&quot;
            },
            &quot;supplier_id&quot;: {
                &quot;type&quot;: &quot;string&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Supplier id&quot;,
                &quot;max_length&quot;: 50
            },
            &quot;supplier_url&quot;: {
                &quot;type&quot;: "field",
                &quot;required&quot;: false,
                &quot;read_only&quot;: true,
                &quot;label&quot;: &quot;Supplier url&quot;
            },
            &quot;product_id&quot;: {
                &quot;type&quot;: &quot;string&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Product id&quot;,
                &quot;max_length&quot;: 50
            },
            &quot;product_url&quot;: {
                &quot;type&quot;: &quot;field&quot;,
                &quot;required&quot;: false,
                &quot;read_only&quot;: true,
                &quot;label&quot;: &quot;Product url&quot;
            },
            &quot;qty&quot;: {
                &quot;type&quot;: &quot;decimal&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Qty&quot;
            },
            &quot;document_date&quot;: {
                &quot;type&quot;: &quot;datetime&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Document date&quot;
            },
            &quot;responsible&quot;: {
                &quot;type&quot;: &quot;string&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Responsible&quot;,
                &quot;max_length&quot;: 200
            },
            &quot;order_date&quot;: {
                &quot;type&quot;: &quot;datetime&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Order date&quot;
            },
            &quot;price&quot;: {
                &quot;type&quot;: &quot;decimal&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Price&quot;
            },
            &quot;price_total&quot;: {
                &quot;type&quot;: &quot;decimal&quot;,
                &quot;required&quot;: true,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Price total&quot;
            }
        }
    }
}