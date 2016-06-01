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
<h5 id="-">Параметры:</h5>
<ul>
<li>`format=json - взаємодіяти з сервером в форматі JSON </li>
<li>`format=api - взаємодіяти з сервером в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>список (list)</em>, который содержит один или более объект, описывающий новый терминал. Передача на сервер объектов не по одиночке, а списком позволяет значительно увеличить скорость передачи объектов.</p>
<p>Пример запроса на пакетное добавление трёх новых объектов в <em>Список кассовых терминалов</em>:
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
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статистику по добавленным/изменённым объектам. </p>
<p>Пример ответа сервера:</p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 3
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>terminal_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если не существует магазина с указанным идентификатором <code>shop_id</code> </li>
<li>Поле <code>name</code> не может быть пустым</li>
<li>Поле <code>name</code> должно быть уникальным в пределах одного магазина</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными в позиции объекта, в котором произошла ошибка, напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>shop_id</code> второго объекта передано неверным): </p>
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
</code></pre><p>Как видно, ошибка произошла во втором объекте, в поле <code>shop_id</code>. Тут же указана и причина ошибки.</p>
<h4 id="3-2-4-options-terminals-">3.2.4. <code>OPTIONS /terminals/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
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
</code></pre><h2 id="4-terminals-id-">4. Ресурс <code>terminals/{id}</code> - определенный объект из <em>Списка кассовых терминалов</em></h2>
<p>Воспользовавшись ресурсом <code>/terminals/{id}</code> можно получить с сервера, модифицировать полностью и частично, а также удалить выбранный объект из <em>Списка кассовых терминалов</em>. Для выбора нужного объекта необходимо заменить <code>{id}</code> в URL ресурса на идентификатор из поля <code>terminal_id</code> существующего объекта. Перечень существующих объектов и их идентификаторов можно получить воспользовавшись командой &#39;GET /terminals/&#39; (подробнее см.раздел <em>&quot;[3. Ресурс <code>/terminals/</code> (Список кассовых терминалов для каждого из магазинов, Коллекция)]&quot;</em>) </p>
<h3 id="4-1-">4.1. Структура объекта:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th style="text-align:center">размер</th>
<th style="text-align:center">Обязательное</th>
<th>Только чтение</th>
<th style="text-align:left">Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left">url этого объекта </td>
</tr>
<tr>
<td><code>terminal_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">должен быть уникальным и соответствовать<code>id</code> кассового терминала с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">код магазина из справочника <code>/shops/</code> (см.п.1)</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td style="text-align:center">100</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">наименование (либо код) кассового терминала, принятый для его обозначение в конкретном магазине</td>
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
<h3 id="4-2-">4.2. Доступные команды:</h3>
<p>С ресурсом <code>/terminals/{id}</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить объект с <code>terminal_id={id}</code></li>
<li><code>PUT</code> - <em>полностью</em> заменить объект на сервере новым </li>
<li><code>PATCH</code> - изменить значение <em>отдельных</em> полей объекта </li>
<li><code>DELETE</code> - изъять из <em>Списка кассовых терминалов</em> объект с <code>terminal_id={id}</code></li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="4-2-1-get-terminal_id-id-">4.2.1. <code>GET</code> - получить объект с <code>terminal_id={id}</code></h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/terminals/CAT11</code> - получить объект с <code>terminal_id=&quot;CAT11&quot;</code> </p>
<h5 id="-">Суфікси:</h5>
<ul>
<li><code>.json</code> - Отримати відповідь з серверу в форматі JSON </li>
<li><code>.api</code> - Отримати відповідь з серверу в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format=json|api</code> - установить формат данных. Аналог вышеуказанных суфіксів</li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>При отправке на сервер команды <code>GET /terminals/{id}</code> с пустым телом запроса сервер возвращает объект заданной структуры в формате JSON или сообщение об ошибке. </p>
<p>Например, <code>GET http://api.datawiz.io/api/v1/terminals/1-1/.json</code>: </p>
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
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="4-2-2-put-terminals-id-">4.2.2. <code>PUT /terminals/{id}/</code> - <em>полностью</em> заменить объект на сервере новым</h4>
<p>Фактически данный запрос работает, как два последовательных запроса: 
1 Удалить объект со старым terminal_id = {id} (<code>DELETE</code>) 
2 Создать новый объект с новым <code>terminal_id</code> (<code>POST</code>) </p>
<p>Вид команды: <code>PUT http://api.datawiz.io/api/v1/terminals/1-1/.json</code> - заменить объект с terminal_id=&quot;1-1&quot; на другой </p>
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
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект с новым значением объекта </p>
<p>Важны все три поля: <code>terminal_id</code>, <code>shop_id</code> и <code>name</code>. </p>
<p>Пример запроса на замену объекта в <em>Списке кассовых терминалов</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/terminals/1-1/.json</code> </p>
<pre><code>{
     &quot;terminal_id&quot;: &quot;1-100&quot;, 
     &quot;name&quot;: &quot;Another Name&quot;,
     &quot;shop_id&quot;: &quot;1&quot;
}
</code></pre><p>Здесь замене подлежат поля <code>terminal_id</code> и <code>name</code>. Нужно заметить, что при замене значения ключевого поля (<code>identifier</code>, в данном случае - <code>terminal_id</code>), данное поле изменяется везде, и все связи сохраняются.</p>
<h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и измененный объект с заполненным полем <code>url</code>. </p>
<p>ПРИМЕЧАНИЕ. Если менялось поле <code>terminal_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Пример ответа сервера: </p>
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
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>При замене нельзя указать другой <code>terminal_id</code>, если уже существует объект с таким же <code>terminal_id</code></li>
<li>Поле <code>shop_id</code> должно содержать корректное значение из справочника <em>Список магазинов</em> (см.п.1)</li>
<li>Поле <code>name</code> не может быть пустым</li>
<li>Поле <code>name</code> должно быть уникальным в пределах одного магазина</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>name</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="4-2-3-patch-terminals-id-">4.2.3. <code>PATCH /terminals/{id}/</code> - изменить значение <em>отдельных</em> полей объекта</h4>
<p>Команда <code>PATCH</code> используется, если нужно изменить отдельные поля объекта. Команда <code>PATCH</code> во всем похожа на команду <code>PUT</code>, только в ней можно указывать не весь объект, а только те поля, которые необходимо изменить. </p>
<p>Вид команды: <code>PATCH http://api.datawiz.io/api/v1/terminals/1-100/.json</code> - заменить отдельные поля объекта с <code>terminal_id=1-100</code> на другие</p>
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
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект с новым значением <em>отдельных</em> полей объекта </p>
<p>Важны все три поля: <code>terminal_id</code>, <code>shop_id</code> и <code>name</code>. </p>
<p>Пример запроса на замену значения поля <code>name</code> для объекта с <code>terminal_id=1-100</code> в <em>Списке кассовых терминалов</em>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/terminals/1-100/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;Terminal #100&quot; 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и измененный объект с заполненным полем <code>url</code>. </p>
<p>ПРИМЕЧАНИЕ! Если менялось поле <code>terminal_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Пример ответа сервера: </p>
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
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>При замене нельзя указывать другой <code>terminal_id</code>, если уже существует объект с таким же <code>terminal_id</code>. </li>
<li>Поле <code>shop_id</code> должно содержать корректное значение из справочника <em>Список магазинов</em> (см.п.1)</li>
<li>Поле <code>name</code> не может быть пустым</li>
<li>Поле <code>name</code> должно быть уникальным в пределах одного магазина</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанным напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>name</code> передано пустым): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="4-2-4-delete-terminals-id-">4.2.4. <code>DELETE /terminals/{id}/</code> - изъять из <em>Списка кассовых терминалов</em></h4>
<p>Команда <code>DELETE</code> используется для извлечения указанного объекта из <em>Списка кассовых терминалов</em> </p>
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
<h5 id="-">Данные запроса:</h5>
<p>В запросе ничего передавать не нужно. </p>
<h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса <em>204 NO CONTENT</em>.</p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 204 NO CONTENT 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
</code></pre><h5 id="-constraints-">Ограничение (Constraints):</h5>
<ul>
<li>Нельзя удалить терминал, который используется в чеках </li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанным в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="4-2-5-options-terminals-id-">4.2.5.<code>OPTIONS /terminals/{id}/</code> - мета-информация по структуре объекта</h4>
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