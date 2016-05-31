<h1 id="-rest-api">Справочник ресурсов REST API</h1>
<p>Теперь, давайте ознакомимся с ресурсами REST API. Всего REST API представляет доступ к 7 ресурсам:</p>
<ol>
<li><code>Shops</code> - список магазинов клиента (только чтение)</li>
<li><code>Terminals</code> - список кассовых терминалов для каждого из магазинов</li>
<li><code>Categories</code> - иерархический список категорий товаров</li>
<li><code>Units</code> - единицы измерения</li>
<li><code>Products</code> - номенклатура (список товаров)</li>
<li><code>Loyalty</code> - программа лояльности</li>
<li><code>Cashiers</code> - список кассиров</li>
<li><code>Receipts</code>/<code>Cartitems</code> - чеки</li>
</ol>
<p>Ресурсы с п.1 по п.6 являются справочниками и необходимы для правильного представление информации из п.7 Чеки.</p>
<p>Все ресурсы связаны друг с другом. Вот краткое описание связей:</p>
<ol>
<li>Пользователь сервиса (<code>Client</code>) может иметь несколько магазинов (<code>Client-&gt;Shops</code>). Но не менее одного. - Связь &quot;Один ко многим&quot;</li>
<li>Магазин (<code>Shop</code>) может иметь несколько кассовых терминалов (<code>Shop-&gt;Terminals</code>) . Но не менее одного. - Связь &quot;Один ко многим&quot;</li>
<li>Список категорий товаров (<code>Categories</code>) - иерархическая структура. Иерархия создается с помощью поля <code>parent_id</code>,
в которое записывается идентификатор родительской категории. Корневой елемент иерархии один, для которого
<code>parent_id</code> не определен (пустой) и содержит в поле &quot;Наименование категории&quot; имя пользователя сервиса (первый уровень иерархии);
Категории второго уровня представляют вершину иерархии категорий товаров</li>
<li>Единицы измерения (<code>Units</code>) могут быть целыми (их можно посчитать) (<code>шт.</code>) и дробными (их можно разделить на части) (<code>кг.</code>).
Также единицы измерения могут быть упаковками (<code>ящ. 12 шт.</code>)</li>
<li>Программа лояльности (<code>Loyalty</code>) - данные о клиенте-учаснике программы лояльности (ид.карточки клиента, имя, день рождения...)</li>
<li>Список кассиров (<code>Cashiers</code>) - глобальный список (не привязанный к конкретному магазину) всех касиров (идентификатор, имя)</li>
<li>Чеки. (<code>Receipts</code>) - список чеков. Центральный елемент всей структуры. Каждый чек идентифицируються связкой полей:
&quot;Дата чека&quot; (<code>date</code>)  + &quot;Кассовый терминал&quot; (<code>terminal</code>) + &quot;Идентификатор чека&quot; (<code>check_id</code>) и имеет такие связи:</li>
</ol>
<ul>
<li><code>Receipt-&gt;Shop</code> (связь 1:1) - чек привязан к Магазину. Связь должна быть определена</li>
<li><code>Receipt-&gt;Terminal</code> (связь 1:1) - чек привязан к конкретному кассовому терминалу. Связь должна быть определена</li>
<li><code>Receipt-&gt;Cashier</code> (связь 1:1) - чек МОЖЕТ БЫТЬ привязан к кассиру. Эта связь <strong>МОЖЕТ</strong> быть <strong>НЕ ОПРЕДЕЛЕНА</strong></li>
<li><code>Receipt-&gt;Loyalty</code> (связь 1:1) - чек МОЖЕТ БЫТЬ привязан к программе лояльности (указывать на клиента, совершившего покупку). Эта связь <strong>МОЖЕТ</strong> быть <strong>НЕ ОПРЕДЕЛЕНА</strong></li>
<li><code>Receipt-&gt;Cartitems</code> (связь 1:N) - чек СОДЕРЖИТ 0 или более &quot;Позиций товаров&quot; (<code>Cartitems</code>).
Каждая позиция (<code>Cartitem</code>) указывает на товар из &quot;Списка номенклатуры&quot; (<code>Product</code>) (связь 1:1) (связь должна быть определена), содержит цену за единицу товара, колличество и общую цену позиции.
ЗАМЕЧАНИЕ: <code>Cartitems</code> рассматривается не как отдельный ресурс, а как часть Чека (<code>Receipt</code>).</li>
</ul>
<p>Перечень основных ресурсов REST API можно найти по адресу <a href="http://api.datawiz.io/api/v1/">http://api.datawiz.io/api/v1/</a>. Выполнив запрос к этому ресурсу получим следующий JSON-объект типа <code>словарь</code> (<code>dictionary</code>): 
Запрос: <code>GET http://api.datawiz.io/api/v1</code></p>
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
</code></pre><h2 id="1-shops-">1. Ресурс <code>/shops/</code> (<em>Список магазинов</em>, Коллекция, Только для чтения)</h2>
<p><em>Список магазинов</em> - это список названий магазинов сети клиента и соответствующие им идентификаторы. С помощью ресурса <code>/shops/</code> можно получить доступ &quot;только для чтения&quot; к списку магазинов. Добавлять/удалять магазины через REST API <em>нельзя</em>. При необходимости добавить/удалить магазин из сервиса обращайтесь к администратору сервиса.</p>
<h3 id="1-1-shop-">1.1. Структура объекта Shop:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th style="text-align:center">размер</th>
<th style="text-align:center">Обязательное</th>
<th style="text-align:center">Только чтение</th>
<th style="text-align:left">Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта </td>
</tr>
<tr>
<td><code>terminal_id</code></td>
<td>строка</td>
<td style="text-align:center">!!!</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">идентификатор кассового аппарата </td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">наименование магазина</td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> магазина с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>shop_url</code></td>
<td>строка</td>
<td style="text-align:center">!!!</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url магазина</td>
</tr>
</tbody>
</table>
<h3 id="1-2-">1.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/shops/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="1-2-1-get-shops-">1.2.1. <code>GET /shops/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/shops</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>page_size = nn</code> - установить размер страницы равен <code>nn</code> объектов </li>
<li><code>page = n</code> - загрузить страницу <code>n</code> </li>
<li><code>search = text</code> - отображать только объекты, в поле <code>name</code> которых найдено &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering = -name | -identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>Объект &quot;коллекция&quot; состоит из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/shops/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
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
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/shops/2&quot;, 
            &quot;shop_id&quot;: &quot;2&quot;, 
            &quot;name&quot;: &quot;Shop 2&quot;
        }
    ]
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанное в ключе <code>detail</code> и/или в поле <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="1-2-2-options-shop-">1.2.2. <code>OPTIONS /shop/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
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
</code></pre><h2 id="2-shops-id-id-">2. Ресурс <code>/shops/{id}</code> - определенный объект из <em>Списка магазинов</em> с идентификатором <code>{id}</code></h2>
<p>Воспользовавшись ресурсом <code>/shops/{id}</code> можно загружать с сервера объект <code>Shop</code> из <em>Списка магазинов</em>. Для выбора нужного объекта необходимо заменить <code>{id}</code> в URL ресурса на идентификатор из поля <code>shop_id</code> существующего объекта. Перечень существующих объектов и их идентификаторов можно получить воспользовавшись командой <code>GET /shops/</code> (подробнее см.выше раздел <em>&quot;1. Ресурс <code>/shops/</code> (Список магазинов, Коллекция, Только для чтения)&quot;</em>)</p>
<h3 id="2-1-shop-">2.1. Структура объекта Shop:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th style="text-align:center">размер</th>
<th style="text-align:center">Обязательное</th>
<th style="text-align:center">Только чтение</th>
<th style="text-align:left">Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта </td>
</tr>
<tr>
<td><code>terminal_id</code></td>
<td>строка</td>
<td style="text-align:center">!!!</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">идентификатор кассового аппарата </td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">наименование магазина</td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> магазина с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>shop_url</code></td>
<td>строка</td>
<td style="text-align:center">!!!</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url магазина</td>
</tr>
</tbody>
</table>
<h3 id="2-2-">2.2. Доступные команды:</h3>
<p>С ресурсом <code>/shops/{id}</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить объект с <code>shop_id = {id}</code></li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="2-2-1-get-product_id-id-">2.2.1. <code>GET</code> - получить объект с <code>product_id = {id}</code></h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/shops/12345</code> - получить объект с <code>shop_id = 12345</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервра в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервра в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>Format = json | api</code> - установить формат данных. Аналог вышеуказанных суффиксов </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>При отправке на сервер команды <code>GET /shops/{id}</code> с пустым телом запроса сервер возвращает объект заданной структуры в формате JSON или сообщение об ошибке. </p>
<p>Например, <code>GET http://api.datawiz.io/api/v1/shops/1/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/shops/1&quot;, 
    &quot;shop_id&quot;: &quot;1&quot;, 
    &quot;name&quot;: &quot;Shop 1&quot;
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанное в ключе <code>detail</code> и/или в поле <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="2-2-2-options-shops-id-">2.2.2.<code>OPTIONS/shops/{id}/</code>- мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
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
</code></pre><h1 id="-rest-api">Справочник ресурсов REST API</h1>
<p>Теперь, давайте ознакомимся с ресурсами REST API. Всего REST API представляет доступ к 7 ресурсам:</p>
<ol>
<li><code>Shops</code> - список магазинов клиента (только чтение)</li>
<li><code>Terminals</code> - список кассовых терминалов для каждого из магазинов</li>
<li><code>Categories</code> - иерархический список категорий товаров</li>
<li><code>Units</code> - единицы измерения</li>
<li><code>Loyalty</code> - программа лояльности</li>
<li><code>Cashiers</code> - список кассиров</li>
<li><code>Receipts</code>/<code>Cartitems</code> - чеки</li>
</ol>
<p>Ресурсы с п.1 по п.6 являются спрвочниками и необходимы для правильного представление информации из п.7 Чеки.</p>
<p>Все ресурсы связаны друг с другом. Вот краткое описание связей:</p>
<ol>
<li>Пользователь сервиса (<code>Client</code>) может иметь несколько магазинов (<code>Client-&gt;Shops</code>). Но не менее одного. - Связь &quot;Один ко многим&quot;</li>
<li>Магазин (<code>Shop</code>) может иметь несколько кассовых терминалов (<code>Shop-&gt;Terminals</code>) . Но не менее одного. - Связь &quot;Один ко многим&quot;</li>
<li>Список категорий товаров (<code>Categories</code>) - иерархическая структура. Иерархия создается с помощью поля <code>parent_id</code>,
в которое записывается идентификатор родительской категории. Корневой елемент иерархии один, для которого
<code>parent_id</code> не определен (пустой) и содержит в поле &quot;Наименование категории&quot; имя пользователя сервиса (первый уровень иерархии);
Категории второго уровня представляют вершину иерархии категорий товаров</li>
<li>Единицы измерения (<code>Units</code>) могут быть целыми (их можно посчитать) (<code>шт.</code>) и дробными (их можно разделить на части) (<code>кг.</code>).
Также единицы измерения могут быть упаковками (<code>ящ. 12 шт.</code>)</li>
<li>Программа лояльности (<code>Loyalty</code>) - данные о клиенте-учаснике программы лояльности (ид.карточки клиента, имя, день рождения...)</li>
<li>Список кассиров (<code>Cashiers</code>) - глобальный список (не привязанный к конкретному магазину) всех касиров (идентификатор, имя)</li>
<li>Чеки. (<code>Receipts</code>) - список чеков. Центральный елемент всей структуры. Каждый чек идентифицируються связкой полей:
&quot;Дата чека&quot; (<code>date</code>)  + &quot;Кассовый терминал&quot; (<code>terminal</code>) + &quot;Идентификатор чека&quot; (<code>check_id</code>) и имеет такие связи:</li>
</ol>
<ul>
<li><code>Receipt-&gt;Shop</code> (связь 1:1) - чек привязан к Магазину. Связь должна быть определена</li>
<li><code>Receipt-&gt;Terminal</code> (связь 1:1) - чек привязан к конкретному кассовому терминалу. Связь должна быть определена</li>
<li><code>Receipt-&gt;Cashier</code> (связь 1:1) - чек МОЖЕТ БЫТЬ привязан к кассиру. Эта связь <strong>МОЖЕТ</strong> быть <strong>НЕ ОПРЕДЕЛЕНА</strong></li>
<li><code>Receipt-&gt;Loyalty</code> (связь 1:1) - чек МОЖЕТ БЫТЬ привязан к программе лояльности (указывать на клиента, совершившего покупку). Эта связь <strong>МОЖЕТ</strong> быть <strong>НЕ ОПРЕДЕЛЕНА</strong></li>
<li><code>Receipt-&gt;Cartitems</code> (связь 1:N) - чек СОДЕРЖИТ 0 или более &quot;Позиций товаров&quot; (<code>Cartitems</code>).
Каждая позиция (<code>Cartitem</code>) указывает на товар из &quot;Списка номенклатуры&quot; (<code>Product</code>) (связь 1:1) (связь должна быть определена), содержит цену за единицу товара, колличество и общую цену позиции.
ЗАМЕЧАНИЕ: <code>Cartitems</code> рассматривается не как отдельный ресурс, а как часть Чека (<code>Receipt</code>).</li>
</ul>
<p>Перечень основных ресурсов REST API можно найти по адресу <a href="http://api.datawiz.io/api/v1/">http://api.datawiz.io/api/v1/</a>. Выполнив запрос к этому ресурсу получим следующий JSON-объект типа <code>словарь</code> (<code>dictionary</code>): 
Запрос: <code>GET http://api.datawiz.io/api/v1</code></p>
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
</code></pre><h2 id="1-shops-">1. Ресурс <code>/shops/</code> (<em>Список магазинов</em>, Коллекция, Только для чтения)</h2>
<p><em>Список магазинов</em> - это список названий магазинов сети клиента и соответствующие им идентификаторы. С помощью ресурса <code>/shops/</code> можно получить доступ &quot;только для чтения&quot; к списку магазинов. Добавлять/удалять магазины через REST API <em>нельзя</em>. При необходимости добавить/удалить магазин из сервиса обращайтесь к администратору сервиса.</p>
<h3 id="1-1-shop-">1.1. Структура объекта Shop:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th style="text-align:center">размер</th>
<th style="text-align:center">Обязательное</th>
<th style="text-align:center">Только чтение</th>
<th style="text-align:left">Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> магазина с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">наименование магазина</td>
</tr>
</tbody>
</table>
<h3 id="1-2-">1.2. Доступные команды</h3>
<p>Для управления ресурсом <code>/shops/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="1-2-1-get-shops-">1.2.1. <code>GET /shops/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/shops</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format = json | api</code> - аналог вышеуказанных суффиксов </li>
<li><code>page_size = nn</code> - установить размер страницы равен <code>nn</code> объектов </li>
<li><code>page = n</code> - загрузить страницу <code>n</code> </li>
<li><code>search = text</code> - отображать только объекты, в поле <code>name</code> которых найдено &quot;text&quot; </li>
<li><code>ordering = name | identifier</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering = -name | -identifier</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>Объект &quot;коллекция&quot; состоит из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/shops/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0,
     &quot;next&quot;: null,
     &quot;previous&quot;: null,
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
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
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/shops/2&quot;, 
            &quot;shop_id&quot;: &quot;2&quot;, 
            &quot;name&quot;: &quot;Shop 2&quot;
        }
    ]
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанное в ключе <code>detail</code> и/или в поле <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="1-2-2-options-shop-">1.2.2. <code>OPTIONS /shop/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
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
</code></pre><h2 id="2-shops-id-id-">2. Ресурс <code>/shops/{id}</code> - определенный объект из <em>Списка магазинов</em> с идентификатором <code>{id}</code></h2>
<p>Воспользовавшись ресурсом <code>/shops/{id}</code> можно загружать с сервера объект <code>Shop</code> из <em>Списка магазинов</em>. Для выбора нужного объекта необходимо заменить <code>{id}</code> в URL ресурса на идентификатор из поля <code>shop_id</code> существующего объекта. Перечень существующих объектов и их идентификаторов можно получить воспользовавшись командой <code>GET /shops/</code> (подробнее см.выше раздел <em>&quot;1. Ресурс <code>/shops/</code> (Список магазинов, Коллекция, Только для чтения)&quot;</em>)</p>
<h3 id="2-1-shop-">2.1. Структура объекта Shop:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th style="text-align:center">размер</th>
<th style="text-align:center">Обязательное</th>
<th style="text-align:center">Только чтение</th>
<th style="text-align:left">Примечание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">url этого объекта </td>
</tr>
<tr>
<td><code>shop_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> магазина с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">нет</td>
<td style="text-align:center">да</td>
<td style="text-align:left">наименование магазина</td>
</tr>
</tbody>
</table>
<h3 id="2-2-">2.2. Доступные команды:</h3>
<p>С ресурсом <code>/shops/{id}</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить объект с <code>shop_id = {id}</code></li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="2-2-1-get-product_id-id-">2.2.1. <code>GET</code> - получить объект с <code>product_id = {id}</code></h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/shops/12345</code> - получить объект с <code>shop_id = 12345</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервра в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервра в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>Format = json | api</code> - установить формат данных. Аналог вышеуказанных суффиксов </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>При отправке на сервер команды <code>GET /shops/{id}</code> с пустым телом запроса сервер возвращает объект заданной структуры в формате JSON или сообщение об ошибке. </p>
<p>Например, <code>GET http://api.datawiz.io/api/v1/shops/1/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/shops/1&quot;, 
    &quot;shop_id&quot;: &quot;1&quot;, 
    &quot;name&quot;: &quot;Shop 1&quot;
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанное в ключе <code>detail</code> и/или в поле <code>http.response.content</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, HEAD, OPTIONS 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="2-2-2-options-shops-id-">2.2.2.<code>OPTIONS/shops/{id}/</code>- мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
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