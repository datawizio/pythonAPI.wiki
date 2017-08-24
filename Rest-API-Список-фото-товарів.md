</code></pre><h2 id="31-">31. Ресурс <code>/product-photo/</code> (<em>Фото товару</em>, Колекція, Тільки для читання)</h2>
<p> З допомогою ресурсу <code>/product-photo/</code> можна завантажити фото для товарів .</p>
<h3 id="31-1-product-photo">31.1 Структура об'єкта Product Image:</h3>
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
<td><code>product_url</code></td>
<td>url</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td style="text-align:center">так</td>
<td style="text-align:left">посилання на товар</td>
</tr>
<tr>
<td><code>product_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">ідентифікатор товару</td>
</tr>
<tr>
<td><code>photo</code></td>
<td>рядок</td>
<td style="text-align:center">200</td>
<td style="text-align:center">так</td>
<td style="text-align:center">ні</td>
<td style="text-align:left">посилання на фото товару</td>
</tr>
</tbody>
</table>
<h3 id="23-2-">31.2. Доступні команди</h3>
<p>Для управління ресурсом <code>/product-photo/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - завантажити документи на повернення товару</li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="31-2-1-product-photo">31.2.1. <code>GET /product-photo/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/product-photo/</code></p>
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
<p><code>GET https://api.datawiz.io/api/v1/product-photo/</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції з 2-х елементів: 
<code>GET https://api.datawiz.io/api/v1/product-photo/</code>:</p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
            "product_url": "http://api.datawiz.io/api/v1/products/cb2084aa-4644-11e5-80d8-a01d4897e530/",
            "product_id": "cb2084aa-4644-11e5-80d8-a01d4897e530",
            "photo": null
            },
        {
            "product_url": "http://api.datawiz.io/api/v1/product-photo/e2df0ccd-5489-11e6-a618-e03f4978a152/",
            "product_id": "e2df0ccd-5489-11e6-a618-e03f4978a152",
            "photo": null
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
<h4 id="23-2-2">23.2.2 <code>POST /product-photo/</code> - додати фото товару</h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/product-photo/</code></p>

<h5 id="-">Дані запиту:</h5>
<p>Існують декілька варіантів для завантаження фото товару на сервіс. Перший варіант передбачає безпосереднє завантаження фото за допомогою Multipart-форми. Інший варіант дозволяє вказувати посилання на фото, в такому випадку сервіс сам отримає зображення по вказаній адресі</p>
<h4 id="31.3.1-product-photo">Завантаження фото за допомогою Multipart-форми</h5>
<p></p>
<p>Приклад запиту на завантаження фото для товару з ідентифікатором <code>PRODUCT-IDENTIFIER</code>: 
<code>POST http://api.datawiz.io/api/v1/product-photo/</code> </p>
<pre><code>
POST /api/v1/product-photo/ HTTP/1.1
Host: api.datawiz.io
Authorization: Bearer c3VwcG9ydF9ffs6
Cache-Control: no-cache
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="product_id"

PRODUCT-IDENTIFIER
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="photo"; filename="photo.jpg"
Content-Type: 

<< product photo binary data >>
------WebKitFormBoundary7MA4YWxkTrZu0gW--


</code></pre>
<p>Приклад запиту на додавання декількох фото - photo.jpg для товару з ідентифікатором <code>PRODUCT-1</code> та photo2.jpg для товару <code>PRODUCT-2</code></p>
<pre><code>
POST /api/v1/product-photo/ HTTP/1.1
Host: api.datawiz.io
Authorization: Bearer c3VwcG9ydF9ffs6
Cache-Control: no-cache
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="product_id"

PRODUCT-1
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="photo"; filename="photo.jpg"
Content-Type: 

<< product1 photo binary data >>
------WebKitFormBoundary7MA4YWxkTrZu0gW
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="product_id"

PRODUCT-2
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="photo"; filename="photo2.jpg"
Content-Type: 

<< product2 photo binary data >>
------WebKitFormBoundary7MA4YWxkTrZu0gW--


</code></pre>
<h4 id="31.2.4-product-photo">Додавання фото товару через посилання</h4>
<p>
Приклад запиту на завантаження фото для товару з ідентифікатором <code>PRODUCT-IDENTIFIER в JSON-форматі</code>
</p>
<pre><code>
POST 
{
POST /api/v1/product-photo/
{
   "product_id": "PRODUCT-IDENTIFIER",
   "photo": "https://google.com/logo.jpg"
}
</code></pre>
<p>Приклад запиту на додавання декількох фото в форматі JSON</p>
<pre><code>
POST /api/v1/product-photo/
[
 {
   "product_id": "PRODUCT-IDENTIFIER",
   "photo": "https://google.com/logo.jpg"
 },
 {
   "product_id": "PRODUCT-IDENTIFIER-2",
   "photo": "https://google.com/logo2.jpg"
 }
]
</code></pre>
<h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/product-photo/123/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 1, 
    &quot;inserted&quot;: 0
}
</code></pre>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не окремого поля, а всього об'єкта, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Кожне повідомлення про помилку являє собою <em>колекцію</em> (<em>масив</em>) рядкових символів. </p>
<p>Приклад відповіді сервера при виникненні помилки (товар з ідентифікатором <code>a123sd-a34-shj4544</code> не знайдено): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
    "product_id": "product with old_id a123sd-a34-shj4544 not found"
}