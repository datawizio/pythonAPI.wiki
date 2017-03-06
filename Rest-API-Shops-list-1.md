</code></pre><h2 id="1-shops-">1. Resource <code>/shops/</code> (<em>Shops list</em>, Collection, only for reading)</h2>
<p><em>Shops list</em> - is the list of shops name and shops id. Resource <code>/shops/</code> helps to get access &quot;only for reading&quot; to shops list. There are <em>no possibility</em> to delete shops with REST API. If you need to delete or add shop than you must turn to admin.</p>
<h3 id="1-1-shop-">1.1. Структура об'єкта Shop:</h3>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th style="text-align:center">Size</th>
<th style="text-align:center">Required</th>
<th style="text-align:center">Only for reading</th>
<th style="text-align:left">Note</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">url of this object</td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>string</td>
<td style="text-align:center">50</td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">must be unique and agree with shop <code>id</code> into clients accounts program </td>
</tr>
<tr>
<td><code>name</code></td>
<td>string</td>
<td style="text-align:center">100</td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">shops name</td>
</tr>
<tr>
<td><code>address</code></td>
<td>string</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">shops adress</td>
</tr>
<tr>
<td><code>open_date</code></td>
<td>string</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">day of shops opening</td>
</tr>
<tr>
<td><code>longitude</code></td>
<td>decimal</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">longitude</td>
</tr>
<tr>
<td><code>latitude</code></td>
<td>decimal</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">latitude</td>
</tr>
</tbody>
</table>
<h3 id="1-2-">1.2. Available commands</h3>
<p>For management <code>/shops/</code> are available next commands: </p>
<ul>
<li><code>GET</code> - get one page of collection </li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - analog to <code>GET</code>, but answers headline is only return</li>
</ul>
<h4 id="1-2-1-get-shops-">1.2.1. <code>GET /shops/</code> - to get one collections page.</h4>
<p>Command mode: <code>GET http://api.datawiz.io/api/v1/shops</code></p>
<h5 id="-">Suffix:</h5>
<ul>
<li><code>.json</code> - to get answer from server in format JSON </li>
<li><code>.api</code> -  to get answer from server in format (test platform) </li>
</ul>
<h5 id="-">Parameters:</h5>
<ul>
<li><code>format = json | api</code> - analog previously mentioned suffix </li>
<li><code>page_size = nn</code> - to set size that equal <code>nn</code> objects </li>
<li><code>page = n</code> - to charge page <code>n</code> </li>
<li><code>search = text</code> - show only objects in field <code>name</code> where is &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - to sort by fiels in alphabetically (from less to more) </li>
<li><code>ordering = -name | -identifier</code> - to sort by fiels in reserve </li>
</ul>
<h5 id="-">Servers answer:</h5>
<p>Object &quot;collection&quot; consist of four fields (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Example of empty collection. It is received as result of: </p>
<p><code>GET http://api.datawiz.io/api/v1/shops/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Example of collection, which consist of 2 components: 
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
</code></pre><h5 id="-">Error message:</h5>
<p>When there is error than Server returned the answer with error status and message. It is put down in key <code>detail</code> і/або в полі <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre>
<h4 id="1-2-2">1.2.2 <code>POST /shop/</code> - add one or один чи few shops</h4>
<p>Command type: POST http://api.datawiz.io/api/v1/shops/?format=json</p>
<h5 id="-">Suffix:</h5>
<ul>
<li><code>.json</code> - to get answer from server in format JSON </li>
<li><code>.api</code> - to get answer from server in format HTML (test platform) </li>
</ul>
<h5 id="-">Parameters:</h5>
<ul>
<li><code>format = json | api</code> - analog previously mentioned suffix</li>


<h5 id="-">Data of request :</h5>
<p>In request deliver JSON-object the type of <em>dictionary (dictionary)</em>, wich describe new shop. Important field: <code>shop_id</code> and <code>name</code>. Succession can be free.</p>
<p>Example of request for adding one new shop: 
<code>POST http://api.datawiz.io/api/v1/shops/.json</code> </p>
<pre><code>{
    &quot;shop_id&quot;: &quot;124&quot;, 
    &quot;name&quot;: &quot;warehouse at 123Aven&quot;, 
    &quot;address&quot;: &quot;15А&quot;, 
}
</code></pre><h5 id="-">Servers answer:</h5>
<p>When requst works correctly then Server returns status code 201 and status of creating object. </p>
<p>Example of servers answer </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/shops/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-"> Constraints:</h5>
<ul>
<li>If object with id <code>shop_id</code> already is into Server, then request replace the object without notification.</li>
<li>Field <code>name</code> can not be empty.</li>
</ul>
<h5 id="-">Error message:</h5>
<p>When there is error than Server returned the answer with error status and error message. Error message is note opposite field name, where is error. If error is at all object then message will be note opposite key <code>non_field_errors</code>. </p>
<p>NOTE. Every error message is <em>collection</em> (<em>array</em>) lowercase symbols. </p>
<p>Example of server answer, when there is error (field <code>name</code> pass empty): </p>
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

</code></pre><h4 id="1-2-3-options-shop-">1.2.3. <code>OPTIONS /shop/</code> - мета-інформація of structure object</h4>
<p>When command is done then return JSON-structure: </p>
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
</code></pre><h2 id="2-shops-id-id-">2. Resource <code>/shops/{id}</code> - is some object by <em>Shops list</em> with <code>{id}</code></h2>
<p>Скориставшись ресурсом <code>/shops/{id}</code> можна завантажити з серверу об'єкт <code>Shop</code> із <em>Списку магазинів</em>. Для вибору потрібного об'єкта необхідно замінити <code>{id}</code> в URL ресурсу на ідентифікатор із поля <code>shop_id</code> існуючого об'єкта. Перелік наявних об'єктів та їх ідентифікатори можна отримати скориставшись командою <code>GET /shops/</code> (детальніше див.вище розділ <em>&quot;1. Ресурс <code>/shops/</code> (Shops list, Collection, Only for reading)&quot;</em>)</p>
<h3 id="2-1-shop-">2.1. Object structure Shop:</h3>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th style="text-align:center">size</th>
<th style="text-align:center">Required</th>
<th style="text-align:center">Only reading</th>
<th style="text-align:left">Note</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">url of this object </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>string</td>
<td style="text-align:center">50</td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">must be unique and agree with shop <code>id</code> into clients accounts program</td>
</tr>
<tr>
<td><code>name</code></td>
<td>string</td>
<td style="text-align:center">100</td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">shop name</td>
</tr>
<tr>
<td><code>address</code></td>
<td>string</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">shop address</td>
</tr>
<tr>
<td><code>open_date</code></td>
<td>string</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">date of shop opening</td>
</tr>
<tr>
<td><code>longitude</code></td>
<td>decimal</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">longitude</td>
</tr>
<tr>
<td><code>latitude</code></td>
<td>decimal</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td style="text-align:center">yes</td>
<td style="text-align:left">latitude</td>
</tr>
</tbody>
</table>
<h3 id="2-2-">2.2. Available commands:</h3>
<p>With <code>/shops/{id}</code> is available the next commands: </p>
<ul>
<li><code>GET</code> - get objct with <code>shop_id = {id}</code></li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта</li>
<li><code>HEAD</code> - analog <code>GET</code>, but answers headline is only return</li>
</ul>
<h4 id="2-2-1-get-shop_id-id-">2.2.1. <code>GET</code> - get object with <code>shop_id = {id}</code></h4>
<p>Command mode: <code>GET http://api.datawiz.io/api/v1/shops/12345</code> - get object with <code>shop_id = 12345</code> </p>
<h5 id="-">Suffix:</h5>
<ul>
<li><code>.json</code> - to get answer from server in format JSON </li>
<li><code>.api</code> - to get answer from server in format HTML (test platform)</li>
</ul>
<h5 id="-">Parameters:</h5>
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