<h2 id="5-categories-">5. Resource <code>/categories/</code> (Manual of goods' categories, Collections)</h2>
<p><em>Manual of goods' categories</em> - is an hierarchical (treelike) list of goods' categories. With the help of resource <code>/categories/</code> you can get the access to the list of goods' categories, and also add new categories to the manual and delete the unnecessary ones. </p>
<h3 id="5-1-">5.1. Object's structure:</h3>
<table>
<thead>
<tr>
<th>Name of the field</th>
<th>Type of the fieldя</th>
<th style="text-align:center">size</th>
<th style="text-align:center">Necessary</th>
<th>Only reading</th>
<th style="text-align:left">Note</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td>yes</td>
<td style="text-align:left">url of the object</td>
</tr>
<tr>
<td><code>category_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">should be unique and correspond to <code>id</code> of the goods' category from the client's account program </td>
</tr>
<tr>
<td><code>parent_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">identificator of the parent category or null (for the categories of the upper level). <code>parent_id</code> should correspond to <code>id</code> of the goods' category from the client's account program</td>
</tr>
<tr>
<td><code>name</code></td>
<td>line</td>
<td style="text-align:center">100</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">name of the goods' category</td>
</tr>
<tr>
<td><code>parent_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td>yes</td>
<td style="text-align:left">URL of the parent's category </td>
</tr>
</tbody>
</table>
<h3 id="5-2-">5.2. Available instructions</h3>
<p>With resource <code>/categories/</code> following instructions are performed: </p>
<ul>
<li><code>GET</code> - get one page of the collection </li>
<li><code>POST</code> - add new goods' category or the list of categories to <em>Manual of goods' categories</em> </li>
<li><code>OPTIONS</code> - meta-information of the object's structure</li>
<li><code>HEAD</code> - analog of <code>GET</code>, but returns only the title of the answer</li>
</ul>
<h4 id="5-2-1-get-categories-">5.2.1. <code>GET /categories/</code> - get one page of the collection.</h4>
<p>Type of the command: <code>GET http://api.datawiz.io/api/v1/categories/</code> </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - Get the answer from the server in JSON format </li>
<li><code>.api</code> - Get the answer from the server in HTML format (test platform) </li>
</ul>
<h5 id="-">Parameters:</h5>
<ul>
<li><code>format=json|api</code> - analogue of the above suffixes </li>
<li><code>page_size={nn}</code> - set up the size of the page equal <code>{nn}</code> objects </li>
<li><code>page={n}</code> - load the page <code>{n}</code></li>
<li><code>parent_id={n}</code> - show only categories which belong to the parent category from <code>category id={n}</code></li>
<li><code>search = {substring}</code> - show only objects in whose field <code>name</code> fragment<em>&quot;{substring} was found&quot;</em> </li>
<li><code>ordering=name</code> - sort in the field in alphabetical order (from smallest - to biggest) </li>
<li><code>ordering=-name</code> - sort in the field in alphabetical order </li>
</ul>
<h5 id="-">Answer from the server:</h5>
<p>Object &quot;collection&quot; from four fields (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
<p>Sample of empty collection received after request: </p>
<p><code>GET http://api.datawiz.io/api/v1/categories/.json/?search=unknown-name</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Sample of collection consisting of 2 elements received after request: &quot;return all &#39;children&#39; of the given category&quot;: 
<code>GET http://api.datawiz.io/api/v1/categories/?parent_id=2</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;count&quot;: 2, 
    &quot;next&quot;: null, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/3/&quot;, 
            &quot;category_id&quot;: &quot;3&quot;, 
            &quot;name&quot;: &quot;cat1&quot;, 
            &quot;parent_id&quot;: &quot;2&quot;, 
            &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/4/&quot;, 
            &quot;category_id&quot;: &quot;4&quot;, 
            &quot;name&quot;: &quot;cat2&quot;, 
            &quot;parent_id&quot;: &quot;2&quot;, 
            &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;
        }
    ]
}
</code></pre><h5 id="-">Error notification:</h5>
<p>In the case of the server error, the answer with the appropriate status returns, and also notification about the error posted in the key <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="5-2-2-post-categories-">5.2.2. <code>POST /categories/</code> - add one object to <em>Manual of goods' categories</em></h4>
<p>Type of the command: <code>POST http://api.datawiz.io/api/v1/categories/?format=json</code> </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - Interact with the server in JSON format </li>
<li><code>.api</code> - Interact with the server in HTML format (test platform)</li>
</ul>
<h5 id="-">Parametres:</h5>
<ul>
<li><code>format=json</code> - Interact with the server in JSON format </li>
<li><code>format=api</code> - Interact with the server in HTML format (test platform) </li>
</ul>
<h5 id="-">Data request:</h5>
<p>In the request JSON-object e.g. <em>словник (dictionary)</em> is delivered, which describes the new category. All fields are important: <code>category_id</code>, <code>parent_id</code> та <code>name</code>. Field <code>parent_id</code> can be null, if the category does not have the parent category (upper-level category). The order of the fields is not fundamental.</p>
<p>Sample of request to add one new object to <em>Manual of goods' categories</em>: 
<code>POST http://api.datawiz.io/api/v1/categories/.json</code> </p>
<pre><code>{
    &quot;category_id&quot;: &quot;124&quot;, 
    &quot;name&quot;: &quot;Bakery&quot;, 
    &quot;parent_id&quot;: &quot;2&quot;, 
}
</code></pre><h5 id="-">Answer of the server:</h5>
<p>If the request was processed properly, server returns the code of status 201 and status of the object's creation. </p>
<p>Sample of the answer of the server: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/categories/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Terms and Constraints (Constraints):</h5>
<ul>
<li>If the object with the identificator <code>category_id</code> already exists on the server, then the given request replaces the object on the server (replace) without warning.</li>
<li>The object can not be added to the server if the parent category does not exist with the mentioned identificator <code>parent_id</code> </li>
<li>Field <code>name</code> can not be empty .</li>
</ul>
<h5 id="-">Error notification:</h5>
<p>In the case of the error server returns the answer with the corresponding status and the error notification noted opposite the name of the field with which this error is connected. If the error concerns not the certan field but the whole object, then the error notification will be noted opposite the key <code>non_field_errors</code>. </p>
<p>NOTE. Every error notification embodies <em>collection</em> (<em>file</em>) of lines of symbols. </p>
<p>Sample of the answer of the server if the error occurs (field <code>name</code> is empty): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{ 
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="5-2-3-post-categories-bulk-">5.2.3. <code>POST /categories/</code> - batch (<em>bulk</em>) object's addition to <em>Manual of goods' categories</em></h4>
<p>Type of the command: <code>POST http://api.datawiz.io/api/v1/categories/?format=json</code> </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> -Interact with the server in JSON format </li>
<li><code>.api</code> - Interact with the server in HTML format (test platform)</li>
</ul>
<h5 id="-">Parametres:</h5>
<ul>
<li>`format=json - Interact with the server in JSON format </li>
<li>`format=api - Interact with the server in HTML format (test platform) </li>
</ul>
<h5 id="-">Data request:</h5>
<p>In the request JSON-object e.g. <em>список (list)</em> is delivered, which contains one or more objects which describe the new category. Transfer to the server not one by one but block-by-block allows to increase the data transfer rate.</p>
<p>Sample of the request to add three new objects to <em>Manual of goods' categories</em>:
<code>POST http://api.datawiz.io/api/v1/categories/.json</code> </p>
<pre><code>[
    {
        &quot;category_id&quot;: &quot;124&quot;, 
        &quot;name&quot;: &quot;Bakery&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    },
    {
        &quot;category_id&quot;: &quot;125&quot;, 
        &quot;name&quot;: &quot;Dairy products&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    },
    {
        &quot;category_id&quot;: &quot;126&quot;, 
        &quot;name&quot;: &quot;Cookery&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    }
]
</code></pre><h5 id="-">Answer of the server:</h5>
<p>If the request was processed properly, server returns the code of status 201 and statistics of added/edited objects. </p>
<p>Sample of the answer of the server:</p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 1, 
    &quot;inserted&quot;: 2
}
</code></pre><h5 id="-constraints-">Terms and constraints (Constraints):</h5>
<ul>
<li>If the object with the identificator <code>category_id</code> already exists on the server, then the given request replaces the object on the server (replace) without warning.</li>
<li>The object can not be added to the server if the parent category does not ALREADY exist with the mentioned identificator <code>parent_id</code> </li>
<li>Field <code>name</code> can not be empty.</li>
</ul>
<h5 id="-">Error notification:</h5>
<p>In the case of the error server returns the answer with the corresponding status and the error notification noted in the position of the object where the error happenned, opposite the name of the field with which this error is connected. If the error concerns not the certan field but the whole object, then the error notification will be noted opposite the key <code>non_field_errors</code>. </p>
<p>NOTE. Every error notification embodies <em>collection</em> (<em>file</em>) of lines of symbols. </p>
<p>Sample of the answer of the server if the error occurs (field <code>parent_id</code> of thefirst object is transfered incorrectly): </p>
<pre><code>HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

[
    {
        &quot;parent_id&quot;: [
            &quot;Parent category with id=122 does not exist&quot;
        ]
    }, 
    {}
]
</code></pre><p>Apparently the error occured in the first object in the field <code>parent_id</code>. Here the reason of the error is noted.</p>
<h4 id="5-2-4-options-categories-">5.2.4. <code>OPTIONS /categories/</code> - meta-information of the object's structure</h4>
<p>JSON-structure is returned when the given command is performed: </p>
<p><code>OPTIONS /api/v1/categories/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;name&quot;: &quot;Category List&quot;, 
    &quot;description&quot;: &quot;Categories&quot;, 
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
            &quot;category_id&quot;: {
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
            &quot;parent_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;parent_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }
        }
    }
}
</code></pre><h2 id="6-categories-id-">6. Ресурс <code>categories/{id}</code> - визначений об'єкт із <em>Довідника категорій товарів</em></h2>
<p>Скориставшись ресурсом <code>/categories/{id}</code> можна отримати з сервера, модифікувати повністю чи частково, а також видалити вибраний об'єкт із <em>Довідника категорій товарів</em>. Для вибору потрібного об'єкта необхідно замінити <code>{id}</code> в URL ресурсу на ідентифікатор із поля <code>category_id</code> існуючого об'єкта. Перелік існуючих об'єктів і їх ідентифікаторів можна отримати скориставшись командою &#39;GET /categories/&#39; (детальніше див.розділ <em>&quot;[5. Ресурс <code>/categories/</code> (Довідник категорій товарів, Колекція)]&quot;</em>) </p>
<h3 id="6-1-">6.1. Структура об'єкта:</h3>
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
<td style="text-align:left">url цього об'єкта</td>
</tr>
<tr>
<td><code>category_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">повинен бути унікальним та відповідати<code>id</code> категорії товару з клієнтської  бухгалтерської програми</td>
</tr>
<tr>
<td><code>parent_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">ідентифікатор батьківської категорії чи null (для категорій верхнього рівня). <code>parent_id</code> повинен відповідати <code>id</code> категорії товару з клієнтської  бухгалтерської програми</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">найменування категорії товару</td>
</tr>
<tr>
<td><code>parent_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">URL батьківської категорії</td>
</tr>
</tbody>
</table>
<h3 id="6-2-">6.2. Доступні команди:</h3>
<p>З ресурсом <code>/categories/{id}</code> підтримують наступні команди: </p>
<ul>
<li><code>GET</code> - отримати об'єкт з <code>category_id={id}</code></li>
<li><code>PUT</code> - <em>повністю</em> замінити об'єкт на сервері новим </li>
<li><code>PATCH</code> - змінити значення <em>окремих</em> полів об'єкта </li>
<li><code>DELETE</code> - вилучити із <em>Довідника категорій товарів</em> об'єкт з <code>category_id={id}</code></li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді </li>
</ul>
<h4 id="6-2-1-get-category_id-id-">6.2.1. <code>GET</code> - отримати об'єкт з <code>category_id={id}</code></h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/categories/1-1</code> - отримати об'єкт з <code>category_id=&quot;1-1&quot;</code> </p>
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
<p>При відправлені на сервер команди <code>GET /categories/{id}</code> з порожнім тілом запиту сервер повертає об'єкт заданої структури в форматі JSON чи повідомлення про помилку. </p>
<p>Наприклад , <code>GET http://api.datawiz.io/api/v1/categories/126/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/126/&quot;, 
    &quot;category_id&quot;: &quot;126&quot;, 
    &quot;name&quot;: &quot;Кулінарія&quot;, 
    &quot;parent_id&quot;: &quot;2&quot;, 
    &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;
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
</code></pre><h4 id="6-2-2-put-categories-id-">6.2.2. <code>PUT /categories/{id}/</code> - <em>повністю</em> замінити об'єкт на сервері новим</h4>
<p>Фактично даний запит працює, як два послідовних запити: 
1 Видалити об'єкт із старим category_id = {id} (<code>DELETE</code>) 
2 Створити новий об'єкт із новим <code>category_id</code> (<code>POST</code>) </p>
<p>Вид команди: <code>PUT http://api.datawiz.io/api/v1/categories/126/.json</code> - замінити об'єкт з category_id=&quot;126&quot; на інший</p>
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
<p>В запиті передається JSON-об'єкт із новим значенням об'єкта </p>
<p>Важливі всі три поля: <code>category_id</code>, <code>parent_id</code> і <code>name</code>. Поле <code>parent_id</code> може приймати значення null, якщо категорія не має батьківської (категорія верхнього рівня). Порядок слідування полів не принциповий.</p>
<p>Приклад запиту на заміну об'єкта в <em>Списку касових терміналів</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/categories/126/.json</code> </p>
<pre><code>{
     &quot;category_id&quot;: &quot;126&quot;, 
     &quot;name&quot;: &quot;Кулінарія (нова)&quot;,
     &quot;parent_id&quot;: &quot;3&quot;
}
</code></pre><p>Тут під заміну попадають поля <code>parent_id</code> і <code>name</code>. Зауважимо, що при заміні значення ключового поля (<code>identifier</code>, в даному випадку- <code>category_id</code>), дане поле зміниться всюди, і всі зв'язки збережуться.</p>
<h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/categories/126/
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Обмеження(Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>category_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Не можна добавити на сервер об'єкт, якщо ВЖЕ не існує батьківської категорії із вказаним ідентифікатором <code>parent_id</code> </li>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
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
</code></pre><h4 id="6-2-3-patch-categories-id-">6.2.3. <code>PATCH /categories/{id}/</code> - змінити значення <em>окремих</em> полів об'єкта</h4>
<p>Команда <code>PATCH</code> використовується, якщо потрібно змінити окремі поля об'єкта. Команда <code>PATCH</code> у всьому схожа на команду <code>PUT</code>, тільки в ній можна вказувати не ввесь об'єкт, а тільки ті поля, які необхідно змінити. </p>
<p>Вид команди: <code>PATCH http://api.datawiz.io/api/v1/categories/1-100/.json</code> - замінити окремі поля об'єкта з <code>category_id=1-100</code> на інші</p>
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
<p>Важливі всі три поля: <code>category_id</code>, <code>shop_id</code> і <code>name</code>. </p>
<p>Приклад запиту на заміну значення поля <code>name</code> для об'єкта з <code>category_id=100</code> в <em>Довіднику категорій товарів</em>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/categories/100/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;category #100&quot; 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 і змінений об'єкт із заповненим полем <code>url</code>. </p>
<p>ПРИМІТКА! Якщо змінювалось поле <code>category_id</code>, то і поле <code>url</code> також зміниться! </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/100/&quot;, 
    &quot;category_id&quot;: &quot;100&quot;, 
    &quot;name&quot;: &quot;category #100&quot;, 
    &quot;parent_id&quot;: &quot;3&quot;, 
    &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/3/&quot;
}
</code></pre><h5 id="-constraints-">Обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт з ідентифікатором <code>category_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без попередження.</li>
<li>Не можна добавити на сервер об'єкт, якщо ВЖЕ не існує батьківської категорії з вказаним ідентифікатором <code>parent_id</code> </li>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помилку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не визначеного поля, а всього об'єкту, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="6-2-4-delete-categories-id-">6.2.4. <code>DELETE /categories/{id}/</code> - вилучити із <em>Довідника категорій товарів</em></h4>
<p>Команда <code>DELETE</code> використовується для вилучення вказаного об'єкта із <em>Довідника категорій товарів</em> </p>
<p>Вид команди: <code>DELETE http://api.datawiz.io/api/v1/categories/100/</code> - вилучити об'єкт з category_id=<code>100</code></p>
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
<h5 id="-">Данні запиту:</h5>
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
<li>Не можна видалити категорію, якщо у неї є &#39;діти&#39; і/або на неї посилаються об'єкти із <em>Довідника номенклатури</em> (<em>Довідника товарів</em>) </li>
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
</code></pre><h4 id="6-2-5-options-categories-id-">6.2.5.<code>OPTIONS /categories/{id}/</code> - мета-інформація по структурі об'єкта</h4>
<p>При виконанні даної команди повертається така JSON-структура: </p>
<p><code>OPTIONS /api/v1/categories/100/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;name&quot;: &quot;Category Instance&quot;, 
    &quot;description&quot;: &quot;Categories&quot;, 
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
            &quot;category_id&quot;: {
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
            &quot;parent_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;parent_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }
        }
    }
}
</code></pre>