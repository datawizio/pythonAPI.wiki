
<h1 id="datawiz-business-intelligent-application-program-interface-v-1">Datawiz Business Intelligent Application Program Interface v.1</h1>
<p>Сервис Datawiz BI располагается в сети Интернет и предлагает услуги по анализу ретейл-данных, предоставленных его клиентами. Для успешной работы сервиса необходимо загрузить в него начальные данные (кассовые чеки и некоторые справочники) за сравнительно большой период (год и более), после чего ежедневно пополнять его новыми данными. Именно этим целям и служит Программный интерфейс взаимодействия (сокращенно - <a href="https://ru.wikipedia.org/wiki/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F_%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B9">API</a> - Application Program Interface) &quot;Datawiz BI API v.1.&quot; </p>
<p>Схема взаимодействия программного обеспечения клиента с сервисом Datawiz BI представляет собой классическую схему &quot;Клиент-сервер&quot;. Где в роли сервера выступает сервис &quot;Datawiz BI&quot;, а в роли клиента - программное обеспечение клиента сервиса. Исходя из этого можно легко представить себе основные елементы взаимодействия этих двух систем:</p>
<ol>
<li>Клиент обращается к серверу и устанавливает соединение</li>
<li>Клиент отправляет на сервер запрос с данными</li>
<li>Сервер возвращает ответ с данными либо кодом ошибки</li>
<li>Соединение разрывается</li>
</ol>
<p>Теперь о реализации. Datawiz BI API v.1 построен с использованием технологии [REST] (<a href="http://uk.wikipedia.org/wiki/REST">http://uk.wikipedia.org/wiki/REST</a>), что значительно упрощает процесс взаимодействия клиента и сервера. Давайте в дальнейшем будем именовать Datawiz BI API сокращенно: <em>REST API</em> и ознакомимся с его основными елементами:</p>
<h2 id="-rest-api-">Краткое описание REST API:</h2>
<h3 id="-">Ресурсы</h3>
<p>REST API для обеспечения взаимодействия сервера и клиента использует стандартный HTTP-протокол. Согласно этому протоколу вся информация, сосредоточенная в сети, называется <code>ресурсами</code>. Каждый такой <code>ресурс</code> имеет свой уникальный <em>унифицированный локатор ресурса</em> (Unified Resource Locator - [URL] (<a href="http://uk.wikipedia.org/wiki/URL">http://uk.wikipedia.org/wiki/URL</a>)) - адрес, с помощью которого можно четко идентифицировать тот или иной ресурс. </p>
<p>Пример ресурса: <a href="http://api.datawiz.io/api/v1/">http://api.datawiz.io/api/v1/</a> - указывает на корневой элемент REST API v.1 сервиса [datawiz BI] (<a href="http://api.datawiz.io">http://api.datawiz.io</a>) </p>
<p>Как видно, ресурс похож на путь файловой системы, указывающий на объект внутри её. Если внимательно разобрать, то можно увидить:  корневой каталог - <code>//</code>; первый уровень - доменное имя (<code>api.datawiz.io</code>); далее следует имя корневого каталога (<code>api</code>) на сервере, следующий уровень - его уточнение (<code>v1</code>) и т.д...</p>
<h3 id="-">Команды</h3>
<p>Взаимодействие клиента и сервера, в терминах HTTP-протокола, начинается отправкой запроса клиентом на сервер. При этом клиент передает на сервер заголовок и тело запроса, в заголовке указывается <code>команда</code> и другие необходимые параметры, в теле запроса направляется объект (в JSON формате), который необходимо добавить или изменить на сервере. В результате взаимодействия клиента с сервером клиент получает ответ сервера (заголовок и тело), в которых сервер передает HTTP-код ответа и данные (в JSON формате). Далее цикл взаимодействия клиента и сервера повторяется. </p>
<p>Для управления ресурсами используется стандартный набор команд HTTP-протокола: </p>
<table>
<thead>
<tr>
<th>Команда</th>
<th>Описание </th>
</tr>
</thead>
<tbody>
<tr>
<td><code>GET</code></td>
<td>для получения информации с сервера </td>
</tr>
<tr>
<td><code>POST</code></td>
<td>для добавления информации на сервер </td>
</tr>
<tr>
<td><code>PUT</code></td>
<td>для внесения изменений (модификации) информации на сервере </td>
</tr>
<tr>
<td><code>PATCH</code></td>
<td>для выборочного изменения информации (например, не целого объекта, а только отдельных его полей) </td>
</tr>
<tr>
<td><code>DELETE</code></td>
<td>для удаления информации с сервера </td>
</tr>
<tr>
<td><code>OPTIONS</code></td>
<td>получения мета-информации о ресурсе </td>
</tr>
<tr>
<td><code>HEAD</code></td>
<td>аналог <code>GET</code>, только с сервера возвращается один заголовок, без тела </td>
</tr>
</tbody>
</table>
<h3 id="-">Формат данных</h3>
<p>Объекты в теле запроса представляются в определенном формате. Самыми популярными форматами представления структурной информации в REST API являются [JSON] (<a href="http://uk.wikipedia.org/wiki/JSON">http://uk.wikipedia.org/wiki/JSON</a>), [XML] (<a href="http://uk.wikipedia.org/wiki/XML">http://uk.wikipedia.org/wiki/XML</a>), [HTML] (<a href="http://uk.wikipedia.org/wiki/HTML">http://uk.wikipedia.org/wiki/HTML</a>). Datawiz BI API v.1 использует формат JSON для взаимодействия приложений и HTML для презентационного представления API по адресу: <a href="http://api.datawiz.io/api/">http://api.datawiz.io/api/</a>. </p>
<p>Пример ответа сервера в формате JSON на запрос клиента <code>GET http://api.datawiz.io/api/.json</code>: </p>
<pre><code>{
     &quot;v1&quot;: &quot;http://api.datawiz.io/api/v1/&quot;, 
     &quot;v2&quot;: &quot;not available yet&quot; 
}
</code></pre><p>Выбор формата данных лежит на клиенте. И сделать это он может несколькими способами 
(представлено в порядке убывания приоритета): </p>
<ol>
<li>Формат данных можно указать в виде суффикса URL: <code>.json</code> (JSON) или<code>.api</code> (HTML). См. предыдущий пример. </li>
<li>Формат данных можно указать в виде дополнительного параметра <code>format</code>:<code>?Format=json</code> или <code>?Format=api</code>. Если одновременно указаны и суффикс и параметр, то предпочтен будет суффикс. Пример: <code>http://api.datawiz.io/api/?Format=api</code>. </li>
<li>Формат данных можно указать в заголовке HTTP <code>Content-Type</code> указав <code>application/json</code> или <code>application/html</code>. Этот способ выбора формата действует только тогда, когда другие способы выбора формата отсутствуют. </li>
<li>По договоренности, если ни один из вышеуказанных способов выбора формата не представлен, выбирается формат <code>JSON</code>. </li>
</ol>
<h2 id="-rest-api-">РЕСУРСЫ REST API:</h2>
<p>Ресурсы REST API представлены двумя видами: </p>
<ul>
<li>коллекции </li>
<li>объекты </li>
</ul>
<h3 id="-">Коллекции</h3>
<p>Коллекции - это списки объектов. Коллекции представляются в виде массивов JSON и используются для отправки на сервер или получения с сервера сразу нескольких объектов за один запрос. <em>Завершающий элемент</em> коллекции (<code>endpoint</code>) - это всегда <em>название</em> ресурса. </p>
<p>Пример ресурсов типа &quot;коллекция&quot;: </p>
<ul>
<li><code>/Products/</code> - получить первые 10 элементов из справочника по товарам либо отправить указанное клиентом колличество товаров на сервер</li>
<li><code>/Receipts/</code> - получить с сервера первые 10 чеков либо отправить указанное клиентом колличество чеков на сервер</li>
<li><code>/Receipts/1-1_20141120195527_297/cartitems/</code> - получить список (коллекцию) всех покупок с чека с id=1-1_20141120195527_297</li>
</ul>
<h4 id="-">Параметры управления коллекциями, получаемыми с сервера.</h4>
<p>Коллекции могут содержать в себе от нуля до нескольких десятков и даже сотен тысяч элементов. Получение всех этих элементов за один запрос может сильно загрузить сервер, сеть и клиентское программное обеспечение, поэтому возникает необходимость в дозированном получении необходимой информации с сервера. </p>
<p>Таким способом является &quot;<em>пролистывания</em>&quot; коллекций (<em>pagenating</em>). Под &quot;<em>пролистыванием</em>&quot; понимают разбиение коллекции на страницы и выгрузкой за один запрос всего одной такой страницы. </p>
<p>Для управления &quot;пролистыванием&quot; коллекций используются дополнительные параметры URL: </p>
<table>
<thead>
<tr>
<th>Параметр</th>
<th>Помощь </th>
</tr>
</thead>
<tbody>
<tr>
<td><code>page_size</code></td>
<td><em>размер страницы</em>. По договоренности, если этот параметр не указан, размер страницы - <code>10</code> элементов) </td>
</tr>
<tr>
<td><code>page</code></td>
<td><em>номер страницы</em>. По договоренности, если этот параметр не указан, выгружаются первые <code>page_size</code> элементов, то есть по договоренности - <code>page = 1</code>. </td>
</tr>
</tbody>
</table>
<h4 id="-">Структура коллекции</h4>
<p>Для легкого управления коллекцией (в том числе, для управления &quot;<em>пролистыванием</em>&quot;) каждая коллекция возвращает клиенту JSON-словарь, в котором представлены 4 параметра: </p>
<ul>
<li><code>Count</code> - общее количество объектов в коллекции </li>
<li><code>Next</code> - указатель (url) на следующую &quot;страницу&quot; данных в коллекции </li>
<li><code>Previous</code> - указатель (url) на предыдущую &quot;страницу&quot; данных в коллекции </li>
<li><code>Results</code> - массив объектов данной страницы. К-во элементов в массиве всегда меньше или равно <code>page_size</code>. </li>
</ul>
<p>Пример ответа сервера на запрос: &quot;Вернуть коллекцию из 2 записей из справочника по товарам в формате json&quot;: </p>
<p><code>GET http://api.datawiz.io/api/v1/products/?Format=json&amp;page_size=2</code>: </p>
<pre><code>{
     &quot;count&quot;: 24880, 
     &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/products/?page=2&amp;page_size=2&amp;format=json&quot;, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [
         {
             &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/17786/&quot;, 
             &quot;product_id&quot;: &quot;17786&quot;, 
             &quot;name&quot;: &quot;\&quot; La Festa \ &quot;Капучино GV 12,5 * 10 * 8шт (нап/раств) (сливки&quot; 
         } 
         {
             &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/17785/&quot;, 
             &quot;product_id&quot;: &quot;17785&quot;, 
             &quot;name&quot;: &quot;\&quot; La Festa \ &quot;Капучино GV 12,5х10х8шт (нап/раств) орех&quot; 
         } 
     ] 
}
</code></pre><h4 id="-">Управление коллекциями, отравляемых на сервер</h4>
<p>Коллекциями объектов, отправляемые на сервер управляет клиент. Именно он выбирает способ передачи данных на сервер - по-одиночке или списком. Тут нужно принять во внимание следующее: передача данных поодиночке - медленный процесс, и используется тогда, когда необходимо добавить или изменить один-два объекта, тогда как передача списком значительно ускоряет процесс передачи данных на сервер, но усложняет контроль над отдельными объектами. Кроме того нужно помнить, что сервер имеет ограничение на размер передаваемых данных (около 200Кб ~ 2000 объектов), поэтому при необходимости данные на сервер нужно передавать частями.</p>
<h3 id="-">Объекты</h3>
<p>Объекты - это структуры данных, представлены в виде словарей JSON, в которых ключевыми словами (ключами) служат названия полей, а данными - значения этих полей. Поля могут указывать на вложенные структы (словари и массивы), таким образом выстраивается сложная структура объекта. Получить информацию о структуре объекта можно, отправив на сервер запрос OPTIONS. <em>Завершающий элемент</em> объекта (<code>endpoint</code>) - это всегда <em>идентификатор</em> ресурса. </p>
<p>Пример ресурсов типа &quot;объект&quot;: </p>
<ul>
<li><code>/Products/*12345*</code> - взаимодействовать с определенным элементом из справочника по товарам с id = 12345 </li>
<li><code>/Receipts/*12345*</code> - получить доступ к чеку с id=12345 </li>
<li><code>/Receipts/*12345*/cartitems/*1*</code> - прочитать первую строчку в чеке с id = 12345 </li>
</ul>
<p>Пример ответа сервера на запрос: &quot;Вернуть запись из справочника по товарам с id=77087-24316 в формате json&quot;: 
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

<h1 id="-rest-api">Справочник ресурсов REST API</h1>
<p>Теперь, давайте ознакомимся с ресурсами REST API. Всего REST API представляет доступ к 8 ресурсам:</p>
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
<p>Ресурсы с п.1 по п.7 являются справочниками и необходимы для правильного представление информации из п.8 Чеки.</p>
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
<li>Номенклатура (список товаров) (<code>Products</code>) содержит наименования товаров. Каждый товар привязан (связь 1:1) к единице измерения (<code>Product-&gt;Unit</code>)
и к категории товара (<code>Product-&gt;Category</code>) (связь 1:1). И в первом и во втором случае связи должны быть определены.</li>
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
</code></pre>