
<h1 id="datawiz-business-intelligent-application-program-interface-v-1">Datawiz Business Intelligent Application Program Interface v.1</h1>
<p>Сервіс Datawiz BI розміщений в мережі Інтернет і пропонує послуги аналізу рітейл-даних, які надають клієнти компанії. Для успішної роботи сервісу необхідно завантажити в нього стартові дані (касові чеки і деякі довідники) за порівняно великий період (рік чи більше), після чого щоденно поповнювати його новими даними. Саме для цього застосовується Програмний інтерфейс взаємодії (скорочено - <a href="https://ru.wikipedia.org/wiki/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F_%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B9">API</a> - Application Program Interface) &quot;Datawiz BI API v.1.&quot; </p>
<p>Схема взаємодії програмного забезпечення клієнта із сервісом Datawiz BI являє собою класичну схему &quot;Клієнт-сервер&quot;. Де в ролі сервера виступає сервіс &quot;Datawiz BI&quot;, а в ролі клієнта - програмне забезпечення клієнта сервісу. З цього можна легко уявити собі основні елементи взаємодії цих двох систем:</p>
<ol>
<li>Клієнт звертається до сервера і встановлює з'єднання</li>
<li>Клієнт відправляє на сервер запит з даними</li>
<li>Сервер повертає відповідь з даними чи кодом помилки</li>
<li>З'єднання розривається</li>
</ol>
<p>Тепер про реалізацію. Datawiz BI API v.1 побудований з використанням технології [REST] (<a href="http://uk.wikipedia.org/wiki/REST">http://uk.wikipedia.org/wiki/REST</a>), що значно спрощує процес взаємодії клієнта і сервера. Давайте в подальшому будемо називати Datawiz BI API скорочено: <em>REST API</em> і познайомимось з його основними елементами:</p>
<h2 id="-rest-api-">Короткий опис REST API:</h2>
<h3 id="-">Ресурси</h3>
<p>REST API для забезпечення взаємодії сервера і клієнта використовує стандартний HTTP-протокол. Згідно до цього  протоколу вся інформація, яка зосереджена в мережі, називається <code>ресурсами</code>. Кожен такий <code>ресурс</code> має свій унікальний <em>уніфікований локатор ресурсу</em> (Unified Resource Locator - [URL] (<a href="http://uk.wikipedia.org/wiki/URL">http://uk.wikipedia.org/wiki/URL</a>)) - адрес, з допомогою якого можна чітко ідентифікувати той чи інший ресурс. </p>
<p>Приклад ресурсу: <a href="http://api.datawiz.io/api/v1/">http://api.datawiz.io/api/v1/</a> - вказує на кореневий елемент REST API v.1 сервісу [datawiz BI] (<a href="http://api.datawiz.io">http://api.datawiz.io</a>) </p>
<p>Як видно, ресурс схожий на шлях файлової системи, яка вказує на об'єкт в середині себе. Якщо уважно розібратись, то можна побачити:  кореневий каталог - <code>//</code>; перший рівень - доменне ім'я (<code>api.datawiz.io</code>); далі слідує ім'я кореневого каталогу (<code>api</code>) на сервері, наступний рівень - його уточнення (<code>v1</code>) і т.д...</p>
<h3 id="-">Команди</h3>
<p>Взаємодія клієнта і сервера, в термінах HTTP-протоколу розпочинається із відправлення запиту клієнтом на сервер. При цьому клієнт передає на сервер заголовок і тіло запиту, в заголовку вказується <code>команда</code> та інші необхідні  параметри, в тілі запиту направляється рівень (в JSON форматі), який необхідно додати чи замінити на сервері. В результаті взаємодії клієнта із сервером клієнт отримує відповідь сервера (заголовок і тіло), в яких сервер передає HTTP-код відповіді та дані (в JSON форматі). Далі цикл взаємодії клієнта і сервера повторюється. </p>
<p>Для управління ресурсами використовується стандартний набір команд HTTP-протоколу: </p>
<table>
<thead>
<tr>
<th>Команда</th>
<th>Опис </th>
</tr>
</thead>
<tbody>
<tr>
<td><code>GET</code></td>
<td>для отримання інформації з сервера </td>
</tr>
<tr>
<td><code>POST</code></td>
<td>для додавання інформації на сервер </td>
</tr>
<tr>
<td><code>PUT</code></td>
<td>для внесення змін (модифікацій) інформації на сервері </td>
</tr>
<tr>
<td><code>PATCH</code></td>
<td>для вибіркової зміни інформації (наприклад, не цілого об'єкта, а тільки окремих його полів) </td>
</tr>
<tr>
<td><code>DELETE</code></td>
<td>для видалення інформації з сервера </td>
</tr>
<tr>
<td><code>OPTIONS</code></td>
<td>отримання мета-інформації про ресурс </td>
</tr>
<tr>
<td><code>HEAD</code></td>
<td>аналог <code>GET</code>, тільки із сервера повертається один заголовок, без тіла </td>
</tr>
</tbody>
</table>
<h3 id="-">Формат даних</h3>
<p>Об'єкти в тілі запиту надаються в визначеному форматі. Найпопулярнішим форматами подання структурної інформації в REST API є [JSON] (<a href="http://uk.wikipedia.org/wiki/JSON">http://uk.wikipedia.org/wiki/JSON</a>), [XML] (<a href="http://uk.wikipedia.org/wiki/XML">http://uk.wikipedia.org/wiki/XML</a>), [HTML] (<a href="http://uk.wikipedia.org/wiki/HTML">http://uk.wikipedia.org/wiki/HTML</a>). Datawiz BI API v.1 використовує формат JSON для взаємодії додатків та HTML для презентаційного представлення API по адресу: <a href="http://api.datawiz.io/api/">http://api.datawiz.io/api/</a>. </p>
<p>Приклад відповіді сервера в форматі JSON на запит клієнта <code>GET http://api.datawiz.io/api/.json</code>: </p>
<pre><code>{
     &quot;v1&quot;: &quot;http://api.datawiz.io/api/v1/&quot;, 
     &quot;v2&quot;: &quot;not available yet&quot; 
}
</code></pre><p>Вибір формату даних лежить на клієнті. І зробити це він може декількома способами 
(представлено в порядку зменшення пріоритету): </p>
<ol>
<li>Формат даних можна вказати в виді суфікса URL: <code>.json</code> (JSON) чи <code>.api</code> (HTML). Див. попередній приклад. </li>
<li>Формат даних можна вказати в виді додаткового параметра <code>format</code>:<code>?Format=json</code> чи <code>?Format=api</code>. Якщо одночасно вказані і суфікс і параметр, то перевага надаватиметься суфіксу. Приклад: <code>http://api.datawiz.io/api/?Format=api</code>. </li>
<li>Формат даних можна вказати в заголовку HTTP <code>Content-Type</code> вказавши <code>application/json</code> чи <code>application/html</code>. Цей спосіб вибору формату діє тільки тоді, коли інші способи вибору формату відсутні. </li>
<li>По домовленості, якщо ні один із вищевказаних способів вибору формату не представлений, вибирається формат <code>JSON</code>. </li>
</ol>
<h2 id="-rest-api-">РЕСУРСИ REST API:</h2>
<p>Ресурси REST API представлені двома видами: </p>
<ul>
<li>колекції </li>
<li>об'єкти </li>
</ul>
<h3 id="-">Колекції</h3>
<p>Колекції - це списки об'єктів. Колекції представляються в виді масивів JSON та використовуються для відправлення на сервер чи отримання із сервера відразу декількох об'єктів за один запит. <em>Заключний елемент</em> колекції (<code>endpoint</code>) - це завжди <em>назва</em> ресурсу. </p>
<p>Приклад ресурсів типу &quot;колекція&quot;: </p>
<ul>
<li><code>/Products/</code> - отримати перші 10 елементів із довідника по товарах чи відправити вказану клієнтом кількість товарів на сервер</li>
<li><code>/Receipts/</code> - отримати із сервера перші 10 чеків або відправити вказану клієнтом кількість чеків на сервер</li>
<li><code>/Receipts/1-1_20141120195527_297/cartitems/</code> - отримати список (колекцію) всіх покупок із чека з id=1-1_20141120195527_297</li>
</ul>
<h4 id="-">Параметри управління колекціями, які отримуємо із сервера.</h4>
<p>Колекції можуть містити в собі від нуля до декількох десятків і навіть сотень тисяч елементів. Отримання всіх цих елементів за один запит може сильно завантажити сервер, мережу та клієнтське програмне забезпечення, тому виникає необхідність в дозованому отриманні необхідної інформації із сервера. </p>
<p>Таким способом є &quot;<em>гортання</em>&quot; колекцій (<em>pagenating</em>). Під &quot;<em>гортанням</em>&quot; розуміють розбивання колекції на сторінки і вивантаженням за один запит всього однієї такої сторінки. </p>
<p>Для управління &quot;гортанням&quot; колекцій використовуються додаткові параметри URL: </p>
<table>
<thead>
<tr>
<th>Параметр</th>
<th>Допомога</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>page_size</code></td>
<td><em>розмір сторінки</em>. За домовленістю, якщо цей параметр не вказаний, розмір сторінки - <code>10</code> елементів) </td>
</tr>
<tr>
<td><code>page</code></td>
<td><em>номер сторінки</em>. За домовленістю, якщо цей параметр не вказаний, вивантажуються перші <code>page_size</code> елементи, тобто за  по домовленістю - <code>page = 1</code>. </td>
</tr>
</tbody>
</table>
<h4 id="-">Структура колекції</h4>
<p>Для легкого управління колекцій (в тому числі, для управління &quot;<em>гортанням</em>&quot;) кожна колекція повертає клієнту JSON-словник, в якому представлені 4 параметри: </p>
<ul>
<li><code>Count</code> - загальна кількість об'єктів у колекції </li>
<li><code>Next</code> - вказівник (url) на наступну &quot;сторінку&quot; даних у колекції </li>
<li><code>Previous</code> - вказівник (url) на попередню&quot;сторінку&quot; даних у колекції </li>
<li><code>Results</code> - масив об'єктів даної сторінки. К-сть елементів у масиві завжди менша чи рівна <code>page_size</code>. </li>
</ul>
<p>Приклад відповіді сервера на запит: &quot;Повернути колекцію із 2 записів із довідника по товарах в форматі json&quot;: </p>
<p><code>GET http://api.datawiz.io/api/v1/products/?Format=json&amp;page_size=2</code>: </p>
<pre><code>{
     &quot;count&quot;: 24880, 
     &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/products/?page=2&amp;page_size=2&amp;format=json&quot;, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [
         {
             &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/17786/&quot;, 
             &quot;product_id&quot;: &quot;17786&quot;, 
             &quot;name&quot;: &quot;\&quot; La Festa \ &quot;Капучіно GV 12,5 * 10 * 8шт (нат/розч) (вершки&quot; 
         } 
         {
             &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/17785/&quot;, 
             &quot;product_id&quot;: &quot;17785&quot;, 
             &quot;name&quot;: &quot;\&quot; La Festa \ &quot;Капучіно GV 12,5х10х8шт (нат/розч) горіх&quot; 
         } 
     ] 
}
</code></pre><h4 id="-">Управління колекціями, які відправляють на сервер</h4>
<p>Колекціями об'єктів, які відправляють на сервер управляє клієнт. Саме він вибираєИменно он выбирает способ передачи данных на сервер - по-одиночке или списком. Тут нужно принять во внимание следующее: передача данных поодиночке - медленный процесс, и используется тогда, когда необходимо добавить или изменить один-два объекта, тогда как передача списком значительно ускоряет процесс передачи данных на сервер, но усложняет контроль над отдельными объектами. Кроме того нужно помнить, что сервер имеет ограничение на размер передаваемых данных (около 200Кб ~ 2000 объектов), поэтому при необходимости данные на сервер нужно передавать частями.</p>
<h3 id="-">Объекты</h3>
<p>Объекты - это структуры данных, представлены в виде словарей JSON, в которых ключевыми словами (ключами) служат названия полей, а данными - значения этих полей. Поля могут указывать на вложенные структы (словари и массивы), таким образом выстраивается сложная структура объекта. Получить информацию о структуре объекта можно, отправив на сервер запрос OPTIONS. <em>Завершающий элемент</em> объекта (<code>endpoint</code>) - это всегда <em>идентификатор</em> ресурса. </p>
<p>Приклад ресурсов типа &quot;объект&quot;: </p>
<ul>
<li><code>/Products/*12345*</code> - взаимодействовать с определенным элементом из справочника по товарам с id = 12345 </li>
<li><code>/Receipts/*12345*</code> - получить доступ к чеку с id=12345 </li>
<li><code>/Receipts/*12345*/cartitems/*1*</code> - прочитать первую строчку в чеке с id = 12345 </li>
</ul>
<p>Приклад ответа сервера на запрос: &quot;Вернуть запись из справочника по товарам с id=77087-24316 в формате json&quot;: 
<code>GET http://api.datawiz.io/api/v1/products/77087-24316/.json</code>: </p>
<pre><code>{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/77087-24316/&quot;, 
    &quot;product_id&quot;: &quot;77087-24316&quot;, 
    &quot;name&quot;: &quot;. баликова н/к 1с. (ш/о/б) вак . (кг)&quot;, 
    &quot;category_id&quot;: &quot;79&quot;, 
    &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/79/&quot;, 
    &quot;unit_id&quot;: &quot;3-1-0&quot;, 
    &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/3-1-0/&quot;
}
</code></pre><p>Если же вместо GET указать OPTIONS, то для вышеуказанного запроса будем иметь описание структуры вышеуказанного запроса: </p>
<p><code>OPTIONS http://api.datawiz.io/api/v1/products/77087-24316/.json</code></p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
{
    &quot;name&quot;: &quot;Product Instance&quot;, 
    &quot;description&quot;: &quot;Объект &#39;Товар&#39; предназначен для хранения информации о товаре&quot;, 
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
            }
        }
    }
}
</code></pre><p>Описание структуры, предоставленное по запросу <code>OPTIONS</code> позволяет понять, какие данные мы можем получить с сервера, или какие данные необходимо подготовить для внесения изменений на сервере. Например, анализируя параметры <code>required</code> и <code>read_only</code> можно понять, какие поля можно модифицировать и какие из них обязательны к заполнению. </p>
<p>Из вышеуказанного результата <code>команды</code> <code>OPTIONS</code> видно, что для регистрации нового товара в справочнике по товарам небходимо и достаточно заполнить 4 обязательных поля: <code>product_id</code>, <code>name</code>, <code>category_id</code> и <code>unit_id</code>. Как несложно догадаться, поля category_id и unit_id - идентификаторы из справочников &quot;Категории товаров&quot; и &quot;Единицы измерения&quot;.</p>
<h3 id="-url-">Идентификаторы ресурсов (поле <code>url</code>)</h3>
<p>Для надежной идентификации ресурсов и связывания их между собой используются идентификаторы объектов. Идентификаторы объектов представляют собой URL, записанные в поле <code>url</code>. При необходимости загрузить данные из связанного объекта достаточно прочитать содержимое поля <code>url</code> и использовать его в GET-запросе. Поля <code>url</code> являются полями &quot;только для чтения&quot;, поэтому при передаче объектов на сервер их заполнять не нужно. </p>
<h3 id="-sandbox-">Тестовая площадка</h3>
<p>Для лучшего понимания структуры REST API и команд, которые он представляет, можно воспользоваться <em>тестовой площадкой</em> по адресу <a href="http://api.datawiz.io/api/">http://api.datawiz.io/api/</a>. Получить доступ к нему можно, указав имя клиента и пароль, используемые для входа в веб-интерфейс ресурса <a href="http://api.datawiz.io">http://api.datawiz.io</a></p>
<h3 id="-">Авторизация доступа</h3>
<p>На данный момент REST API поддерживает 2 модели авторизации:</p>
<ol>
<li><a href="http://tools.ietf.org/html/rfc6749"><code>OAuth v2</code></a> - с помощью имени и пароля</li>
<li>Авторизации на базе подписи (<a href="https://datatracker.ietf.org/doc/draft-cavage-http-signatures/"><code>HTTP Signature Authentication</code></a>) </li>
</ol>