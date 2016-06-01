<h2 id="5-categories-">5. Ресурс <code>/categories/</code> (Довідник категорій товарів, Колекція)</h2>
<p><em>Довідник категорій товарів</em> - це ієрархічний (деревоподібний) список категорій товарів. З допомогою ресурсу <code>/categories/</code> можна отримати доступ до списку категорій товарів, а також додавати в довідник нові категорії та видаляти не потрібні. </p>
<h3 id="5-1-">5.1. Структура об'єкта:</h3>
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
<td style="text-align:left">повинен бути унікальним та відповідати <code>id</code> категорії товару з клієнтської  бухгалтерської програми </td>
</tr>
<tr>
<td><code>parent_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">ідентифікатор батьківської категорії чи null (для категорій верхнього рівня). <code>parent_id</code> повинен відповідати <code>id</code>категорії товару з клієнтської  бухгалтерської програми</td>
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
<td style="text-align:left">URL батьківської категорії </td>
</tr>
</tbody>
</table>
<h3 id="5-2-">5.2. Доступні команди</h3>
<p>С ресурсом <code>/categories/</code> підтримуються наступні команди: </p>
<ul>
<li><code>GET</code> - отримати одну сторінку колекції </li>
<li><code>POST</code> - добавити нову категорію товару або список категорій в <em>Довіднику категорій товарів</em> </li>
<li><code>OPTIONS</code> - мета-інформація по структурі об'єкта</li>
<li><code>HEAD</code> - аналог <code>GET</code>, але повертається тільки заголовок відповіді</li>
</ul>
<h4 id="5-2-1-get-categories-">5.2.1. <code>GET /categories/</code> - отримати одну сторінку колекції.</h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/categories/</code> </p>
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
<li><code>parent_id={n}</code> - відображати тільки категорії, які належать до батьківської категорії з <code>category id={n}</code></li>
<li><code>search = {substring}</code> - відображати тільки об'єкти, в полі <code>name</code> яких знайдено фрагмент <em>&quot;{substring}&quot;</em> </li>
<li><code>ordering=name</code> - сортувати по полю в алфавітному порядку (від меншого - до більшого) </li>
<li><code>ordering=-name</code> - сортувати по полю в алфавітному порядку </li>
</ul>
<h5 id="-">Відповідь з сервера:</h5>
<p>Об'єкт &quot;колекція&quot; із чотирьох полів (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
<p>Приклад пустої колекції, отриманої в результаті запиту: </p>
<p><code>GET http://api.datawiz.io/api/v1/categories/.json/?search=unknown-name</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Приклад колекції із 2-х елементів, отриманих по запиту: &quot;повернути всіх &#39;дітей&#39; вказаної категорії&quot;: 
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
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки серверу повертає відповідь з відповідним статусом, а також повідомленням про помилку, записану в ключі <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="5-2-2-post-categories-">5.2.2. <code>POST /categories/</code> - добавити один об'єкт в <em>Довідник категорій товарів</em></h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/categories/?format=json</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Взаємодіяти з сервером в форматі JSON </li>
<li><code>.api</code> - Взаємодіяти з сервером в форматі HTML (тестова платформа)</li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json</code> - взаємодіяти з сервером в форматі JSON </li>
<li><code>format=api</code> - взаємодіяти з сервером в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Дані запиту:</h5>
<p>В запиті передається JSON-об'єкт типу <em>словник (dictionary)</em>, який описує нову категорію. Важливі всі поля: <code>category_id</code>, <code>parent_id</code> та <code>name</code>. Поле <code>parent_id</code> може приймати значення null, якщо категорія не має батьківської (категорії верхнього рівня). Порядок слідування полів не принциповий.</p>
<p>Приклад запиту на додавання одного нового об'єкта в <em>Довідник категорій товарів</em>: 
<code>POST http://api.datawiz.io/api/v1/categories/.json</code> </p>
<pre><code>{
    &quot;category_id&quot;: &quot;124&quot;, 
    &quot;name&quot;: &quot;Хлібо-булочні вироби&quot;, 
    &quot;parent_id&quot;: &quot;2&quot;, 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статус створення об'єкта. </p>
<p>Приклад відповіді сервера: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/categories/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Умови та обмеження (Constraints):</h5>
<ul>
<li>Якщо об'єкт із ідентифікатором <code>category_id</code> вже існує на сервере, то указанный запрос заменит об'єкт на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер об'єкт, если не існує батьківської категорії с указанным ідентифікатором <code>parent_id</code> </li>
<li>Поле <code>name</code> не может быть пустым.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>В случае возникновения ошибки сервер возвращает відповідь с соответствующим статусом, а також повідомлення про помилку, записанными напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего об'єкта, то повідомлення про помилку будет записано напротив ключа <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="5-2-3-post-categories-bulk-">5.2.3. <code>POST /categories/</code> - пакетное (<em>bulk</em>) добавление об'єктів в <em>Довідник категорій товарів</em></h4>
<p>Вид команди: <code>POST http://api.datawiz.io/api/v1/categories/?format=json</code> </p>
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
<p>В запросе передается JSON-об'єкт типа <em>список (list)</em>, который содержит один или более об'єкт, описывающий новую категорию. Передача на сервер об'єктів не по одиночке, а списком позволяет значительно увеличить скорость передачи данных.</p>
<p>Приклад запиту на пакетное добавление трёх новых об'єктів в <em>Довідник категорій товарів</em>:
<code>POST http://api.datawiz.io/api/v1/categories/.json</code> </p>
<pre><code>[
    {
        &quot;category_id&quot;: &quot;124&quot;, 
        &quot;name&quot;: &quot;Хлебо-булочные изделия&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    },
    {
        &quot;category_id&quot;: &quot;125&quot;, 
        &quot;name&quot;: &quot;Молочные продукты&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    },
    {
        &quot;category_id&quot;: &quot;126&quot;, 
        &quot;name&quot;: &quot;Кулінарія&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    }
]
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 201 і статистику по добавленным/изменённым об'єктах. </p>
<p>Приклад відповіді сервера:</p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 1, 
    &quot;inserted&quot;: 2
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если об'єкт с ідентифікатором <code>category_id</code> уже існує на сервере, то указанный запрос заменит об'єкт на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер об'єкт, если УЖЕ не існує батьківської категорії с указанным ідентифікатором <code>parent_id</code> </li>
<li>Поле <code>name</code> не может быть пустым.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>В случае возникновения ошибки сервер возвращает відповідь с соответствующим статусом, а також повідомлення про помилку, записанными в позиции об'єкта, в котором произошла ошибка, напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего об'єкта, то повідомлення про помилку будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМІТКА. Каждое повідомлення про помилку представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Приклад відповіді сервера при возникновении ошибки (поле <code>parent_id</code> первого об'єкта передано неверным): </p>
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
</code></pre><p>Как видно, ошибка произошла в первом об'єкті, в поле <code>parent_id</code>. Тут же указана и причина ошибки.</p>
<h4 id="5-2-4-options-categories-">5.2.4. <code>OPTIONS /categories/</code> - мета-информация по структуре об'єкта</h4>
<p>При выполнении данной команди возвращается такая JSON-структура: </p>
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
</code></pre><h2 id="6-categories-id-">6. Ресурс <code>categories/{id}</code> - определенный об'єкт из <em>Довідника категорій товарів</em></h2>
<p>Воспользовавшись ресурсом <code>/categories/{id}</code> можна отримати с сервера, модифицировать полностью и частично, а також удалить выбранный об'єкт из <em>Довідника категорій товарів</em>. Для выбора нужного об'єкта необходимо заменить <code>{id}</code> в URL ресурса на ідентифікатор из поля <code>category_id</code> существующего об'єкта. Перечень существующих об'єктів и их ідентифікаторів можна отримати воспользовавшись командой &#39;GET /categories/&#39; (подробнее см.раздел <em>&quot;[5. Ресурс <code>/categories/</code> (Довідник категорій товарів, Колекція)]&quot;</em>) </p>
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
<td style="text-align:left">url этого об'єкта</td>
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
<li><code>GET</code> - отримати об'єкт с <code>category_id={id}</code></li>
<li><code>PUT</code> - <em>полностью</em> заменить об'єкт на сервере новым </li>
<li><code>PATCH</code> - изменить значение <em>отдельных</em> полей об'єкта </li>
<li><code>DELETE</code> - изъять из <em>Довідника категорій товарів</em> об'єкт с <code>category_id={id}</code></li>
<li><code>OPTIONS</code> - мета-информация по структуре об'єкта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок відповіді </li>
</ul>
<h4 id="6-2-1-get-category_id-id-">6.2.1. <code>GET</code> - отримати об'єкт с <code>category_id={id}</code></h4>
<p>Вид команди: <code>GET http://api.datawiz.io/api/v1/categories/1-1</code> - отримати об'єкт с <code>category_id=&quot;1-1&quot;</code> </p>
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
<p>При отправке на сервер команди <code>GET /categories/{id}</code> с пустым телом запиту сервер возвращает об'єкт заданной структуры в форматі JSON или повідомлення про помилку. </p>
<p>Наприклад , <code>GET http://api.datawiz.io/api/v1/categories/126/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/126/&quot;, 
    &quot;category_id&quot;: &quot;126&quot;, 
    &quot;name&quot;: &quot;Кулинария&quot;, 
    &quot;parent_id&quot;: &quot;2&quot;, 
    &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;
}
</code></pre><h5 id="-">Повідомлення про помилку:</h5>
<p>В случае возникновения ошибки сервер возвращает відповідь с соответствующим статусом, а також повідомлення про помилку, записанным в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="6-2-2-put-categories-id-">6.2.2. <code>PUT /categories/{id}/</code> - <em>полностью</em> заменить об'єкт на сервере новым</h4>
<p>Фактически данный запрос работает, как два последовательных запити: 
1 Удалить об'єкт со старым category_id = {id} (<code>DELETE</code>) 
2 Создать новый об'єкт с новым <code>category_id</code> (<code>POST</code>) </p>
<p>Вид команди: <code>PUT http://api.datawiz.io/api/v1/categories/126/.json</code> - заменить об'єкт с category_id=&quot;126&quot; на другой </p>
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
<h5 id="-">Данные запиту:</h5>
<p>В запросе передается JSON-об'єкт с новым значением об'єкта </p>
<p>Важны все три поля: <code>category_id</code>, <code>parent_id</code> и <code>name</code>. Поле <code>parent_id</code> может принимать значение null, если категория не имеет родителя (категория верхнего уровня). Порядок следования полей не принципиален.</p>
<p>Приклад запиту на замену об'єкта в <em>Списке кассовых терминалов</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/categories/126/.json</code> </p>
<pre><code>{
     &quot;category_id&quot;: &quot;126&quot;, 
     &quot;name&quot;: &quot;Кулинария (новая)&quot;,
     &quot;parent_id&quot;: &quot;3&quot;
}
</code></pre><p>Здесь замене подлежат поля <code>parent_id</code> и <code>name</code>. Нужно заметить, что при замене значения ключевого поля (<code>identifier</code>, в данном случае - <code>category_id</code>), данное поле изменяется везде, и все связи сохраняются.</p>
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
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>Если об'єкт с ідентифікатором <code>category_id</code> уже існує на сервере, то указанный запрос заменит об'єкт на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер об'єкт, если УЖЕ не існує батьківської категорії с указанным ідентифікатором <code>parent_id</code> </li>
<li>Поле <code>name</code> не может быть пустым.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>В случае возникновения ошибки сервер возвращает відповідь с соответствующим статусом, а також повідомлення про помилку, записанным напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего об'єкта, то повідомлення про помилку будет записано напротив ключа <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="6-2-3-patch-categories-id-">6.2.3. <code>PATCH /categories/{id}/</code> - изменить значение <em>отдельных</em> полей об'єкта</h4>
<p>Команда <code>PATCH</code> используется, если нужно изменить отдельные поля об'єкта. Команда <code>PATCH</code> во всем похожа на команду <code>PUT</code>, только в ней можна указывать не весь об'єкт, а только те поля, которые необходимо изменить. </p>
<p>Вид команди: <code>PATCH http://api.datawiz.io/api/v1/categories/1-100/.json</code> - заменить отдельные поля об'єкта с <code>category_id=1-100</code> на другие</p>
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
<h5 id="-">Данные запиту:</h5>
<p>В запросе передается JSON-об'єкт с новым значением <em>отдельных</em> полей об'єкта </p>
<p>Важны все три поля: <code>category_id</code>, <code>shop_id</code> и <code>name</code>. </p>
<p>Приклад запиту на замену значения поля <code>name</code> для об'єкта с <code>category_id=100</code> в <em>Довіднику категорій товарів</em>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/categories/100/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;category #100&quot; 
}
</code></pre><h5 id="-">Відповідь сервера:</h5>
<p>При коректній обробці запиту сервер повертає код статусу 200 і измененный об'єкт с заполненным полем <code>url</code>. </p>
<p>ПРИМІТКА! Если менялось поле <code>category_id</code>, то и поле <code>url</code> також изменится! </p>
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
<li>Якщо об'єкт з ідентифікатором <code>category_id</code> вже існує на сервері, то вказаний запит замінить об'єкт на сервері (replace) без упередження.</li>
<li>Не можна добавити на сервер об'єкт, якщо ВЖЕ не існує батьківської категорії з вказаним ідентифікатором <code>parent_id</code> </li>
<li>Поле <code>name</code> не може бути порожнім.</li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>У випадку виникнення помилки сервер повертає відповідь із відповідним статусом, а також повідомленням про помулку, записаним навпроти імені поля, з яким ця помилка пов'язана. Якщо помилка стосується не визначеного поля, а всього об'єкту, то повідомлення про помилку буде записано навпроти ключа <code>non_field_errors</code>. </p>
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
<li>Не можна видалити категорію, якщо у неї є &#39;діти&#39; і/або на неї посилаються об'єкти із <em>Довідника номенклатури</em> (<em>Довідника товарів</em>) (див.нижче) </li>
</ul>
<h5 id="-">Повідомлення про помилку:</h5>
<p>В случае возникновения ошибки сервер возвращает відповідь с соответствующим статусом, а також повідомлення про помилку, записанным в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="6-2-5-options-categories-id-">6.2.5.<code>OPTIONS /categories/{id}/</code> - мета-информация по структуре об'єкта</h4>
<p>При выполнении данной команди возвращается такая JSON-структура: </p>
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