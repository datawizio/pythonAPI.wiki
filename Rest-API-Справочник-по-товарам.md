<h2 id="9-products-">9. Ресурс <code>/products/</code> (Справочник по товарам, Коллекция)</h2>
<p><em>Справочник по товарам</em> - это список названий товаров и соответствующих им идентификаторов. С помощью ресурса <code>/products/</code> можно получить доступ к списку товаров, а также добавлять в справочник новые товары. </p>
<h3 id="9-1-">9.1. Структура объекта:</h3>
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
<td style="text-align:center">нет</td>
<td>да</td>
<td style="text-align:left">url этого объекта </td>
</tr>
<tr>
<td><code>product_id</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">штрих-код</td>
</tr>
<tr>
<td><code>barcode</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> товара с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">200</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">наименование товара</td>
</tr>
<tr>
<td><code>category_id</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">идентификатор категории. Должен соответствовать <code>category_id</code> из <em>Справочника категорий товаров</em> (см.п.5)</td>
</tr>
<tr>
<td><code>category_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td>да</td>
<td style="text-align:left">url категории товара</td>
</tr>
<tr>
<td><code>brand_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">нет</td>
<td>нет</td>
<td style="text-align:left">идентификатор бренда. Должен соответствовать <code>brand_id</code> из <em>Список брендов</em> (см.п.26)</td>
</tr>
<tr>
<td><code>brand_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td>да</td>
<td style="text-align:left">url бренда</td>
</tr>
<tr>
<td><code>unit_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">идентификатор единицы измерения. Должен соответствовать <code>unit_id</code> из <em>Справочника единиц измерения</em> (см.п.7)</td>
</tr>
<tr>
<td><code>unit_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td>да</td>
<td style="text-align:left">url единицы измерения</td>
</tr>
<tr>
<td><code>markers</code></td>
<td>JSON</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td>так</td>
<td style="text-align:left">дополнительные характеристики товара (вес, цвет, комплектация и др.)</td>
</tr>
</tbody>
</table>
<h3 id="9-2-">9.2. Доступные команды</h3>
<p>С ресурсом <code>/products/</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить одну страницу коллекции </li>
<li><code>POST</code> - добавить новый товар либо список товаров в <em>Справочник по товарам</em> </li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="9-2-1-get-products-">9.2.1. <code>GET /products/</code> - получить одну страницу коллекции.</h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/products</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервера в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format=json|api</code> - аналог вышеуказанных суффиксов </li>
<li><code>page_size={nn}</code> - установить размер страницы равен <code>nn</code> объектов </li>
<li><code>page={n}</code> - скачать страницу <code>n</code> </li>
<li><code>category_id={n}</code> - отображать только товар, который принадлежит категории с <code>category_id={n}</code></li>
<li><code>search = text</code> - отображать только объекты, в поле <code>name</code> которых найдено &quot;text&quot; </li>
<li><code>ordering = name</code> - сортировать по полю в алфавитном порядке (от меньшего - к большему) </li>
<li><code>ordering = -name</code> - сортировать по полю в обратном порядке </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>Объект &quot;коллекция&quot; из четырех полей (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>Пример пустой коллекции, полученной в результате запроса: </p>
<p><code>GET http://api.datawiz.io/api/v1/products/.json/?search=unknown-string</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Пример коллекции из 2-х элементов: 
<code>GET http://api.datawiz.io/api/v1/products/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;count&quot;: 8, 
    &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/products/?page=2&amp;page_size=2&quot;, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/proba/&quot;, 
            &quot;product_id&quot;: &quot;proba&quot;, 
            &quot;barcode&quot;: &quot;null&quot;, 
            &quot;name&quot;: &quot;\&quot;La Festa\&quot; Капучино GV 12,5*10*8шт (нап/раств) (сливки&quot;, 
            &quot;category_id&quot;: &quot;2&quot;, 
            &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;, 
            &quot;brand_id&quot;: &quot;132&quot;, 
            &quot;brand_url&quot;: &quot;http://api.datawiz.io/api/v1/brands/132/&quot;
            &quot;unit_id&quot;: &quot;2&quot;, 
            &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/2/&quot;
            &quot;markers&quot;: {&quot;color&quot;: &quot;red&quot;,  &quot;size&quot;:&quot;2 inch&quot;}
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/1000/&quot;, 
            &quot;product_id&quot;: &quot;1000&quot;, 
            &quot;barcode&quot;: &quot;null&quot;, 
            &quot;name&quot;: &quot;\&quot;La Festa\&quot; Капучино GV 12,5х10х8шт (нап/раств) орех&quot; 
            &quot;category_id&quot;: &quot;2&quot;, 
            &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;, 
            &quot;brand_id&quot;: &quot;432&quot;, 
            &quot;brand_url&quot;: &quot;http://api.datawiz.io/api/v1/brands/432/&quot;
            &quot;unit_id&quot;: &quot;2&quot;, 
            &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/2/&quot;
            &quot;markers&quot;: {&quot;color&quot;: &quot;red&quot;,  &quot;size&quot;:&quot;2 inch&quot;}
        }
    ]
}
</code></pre><h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщением об ошибке, записанную в ключе <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="9-2-2-post-products-">9.2.2. <code>POST /products/</code> - добавить один объект в <em>Справочник по товарам</em></h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/products/?format=json</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li>`format=json - взаимодействовать с сервером в формате JSON </li>
<li>`format=api - взаимодействовать с сервером в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>словарь (dictionary)</em>, который описывает новый товар. Важны все поля: <code>product_id</code>, <code>category_id</code>, <code>name</code>, <code>unit_id</code>, <code>brand_id</code>. Поля <code>unit_id</code>, <code>brand_id</code> могут принимать значение null. Порядок следования полей не принципиален.</p>
<p>Пример запроса на добавление нового товара в <em>Справочник по товарам</em>: 
<code>POST http://api.datawiz.io/api/v1/products/.json</code> </p>
<pre><code>{
     &quot;product_id&quot;: &quot;123456-TEST&quot;, 
     &quot;barcode&quot;: &quot;null&quot;, 
     &quot;name&quot;: &quot;New Product&quot;,
     &quot;category_id&quot;: &quot;232&quot;,
     &quot;unit_id&quot;: &quot;2&quot;
     &quot;brand_id&quot;: &quot;45&quot;
     &quot;markers&quot;: {&quot;power&quot;: &quot;50W&quot;}
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 201 и статус создания обьекта. </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/products/123456-TEST/ 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>product_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если не существует категории с указанным идентификатором <code>category_id</code></li>
<li>Нельзя добавить на сервер объект, если не существует единицы измерения с указанным идентификатором <code>unit_id</code></li>
<li>Нельзя добавить на сервер объект, если не существует бренда с указанным идентификатором <code>brand_id</code></li>
<li>Поле <code>name</code> не может быть пустым.</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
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
</code></pre><h4 id="9-2-3-post-products-bulk-">9.2.3. <code>POST /products/</code> - пакетное (<em>bulk</em>) добавление объектов в <em>Справочник по товарам</em></h4>
<p>Вид команды: <code>POST http://api.datawiz.io/api/v1/products/?format=json</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li>`format=json - взаимодействовать с сервером в формате JSON </li>
<li>`format=api - взаимодействовать с сервером в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект типа <em>список (list)</em>, который содержит один или более объект, описывающий новый товар. Передача на сервер объектов не по одиночке, а списком позволяет значительно увеличить скорость передачи данных.</p>
<p>Пример запроса на пакетное добавление трёх новых объектов в <em>Справочник по товарам</em>:
<code>POST http://api.datawiz.io/api/v1/products/.json</code> </p>
<pre><code>[
    {
        &quot;product_id&quot;: &quot;TEST-PRODUCT-0014&quot;, 
        &quot;barcode&quot;: &quot;null&quot;, 
        &quot;name&quot;: &quot;Батон обычный&quot;, 
        &quot;category_id&quot;: &quot;2&quot;, 
        &quot;brand_id&quot;: &quot;46&quot;,
        &quot;unit_id&quot;: &quot;2&quot;
        &quot;markers&quot;: {&quot;color&quot;: &quot;red&quot;,  &quot;size&quot;:&quot;6 inch&quot;}
    },
    {
        &quot;product_id&quot;: &quot;TEST-PRODUCT-0015&quot;, 
        &quot;barcode&quot;: &quot;null&quot;, 
        &quot;name&quot;: &quot;Молоко 3.2%&quot;, 
        &quot;category_id&quot;: &quot;2&quot;, 
        &quot;brand_id&quot;: &quot;null&quot;,
        &quot;unit_id&quot;: &quot;2&quot;
        &quot;markers&quot;: {&quot;color&quot;: &quot;red&quot;,  &quot;size&quot;:&quot;1 inch&quot;}
    },
    {
        &quot;product_id&quot;: &quot;TEST-PRODUCT-0016&quot;, 
        &quot;barcode&quot;: &quot;null&quot;, 
        &quot;name&quot;: &quot;Хлеб 1сорт&quot;, 
        &quot;category_id&quot;: &quot;2&quot;, 
        &quot;brand_id&quot;: &quot;123&quot;
        &quot;unit_id&quot;: &quot;2&quot;
        &quot;markers&quot;: {&quot;color&quot;: &quot;red&quot;,  &quot;size&quot;:&quot;4 inch&quot;}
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
<li>Если объект с идентификатором <code>product_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если не существует категории с указанным идентификатором <code>category_id</code></li>
<li>Нельзя добавить на сервер объект, если не существует единицы измерения с указанным идентификатором <code>unit_id</code></li>
<li>Поле <code>name</code> не может быть пустым.</li>
</ul>
<h5 id="-">Сообщение об ошибке:</h5>
<p>В случае возникновения ошибки сервер возвращает ответ с соответствующим статусом, а также сообщениями об ошибке, записанными в позиции объекта, в котором произошла ошибка, напротив имени поля, с которым эта ошибка связана. Если же ошибка касается не отдельного поля, а всего объекта, то сообщение об ошибке будет записано напротив ключа <code>non_field_errors</code>. </p>
<p>ПРИМЕЧАНИЕ. Каждое сообщение об ошибке представляет собой <em>коллекцию</em> (<em>массив</em>) символьных строк. </p>
<p>Пример ответа сервера при возникновении ошибки (поле <code>category_id</code> второго объекта передано неверным): </p>
<pre><code>HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

[
    {}, 
    {
        &quot;category_id&quot;: [
            &quot;Category with id=322 does not exist&quot;
        ]
    }, 
    {}
]
</code></pre><p>Как видно, ошибка произошла во втором объекте, в поле <code>category_id</code>. Тут же указана и причина ошибки.</p>
<h4 id="10-2-4-options-products-">9.2.4. <code>OPTIONS /products/</code> - мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/products/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;name&quot;: &quot;Product List&quot;, 
    &quot;description&quot;: &quot;Products&quot;, 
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
            &quot;product_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;barcode&quot;: {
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
            },
            &quot;markers&quot;: {
                &quot;type&quot;: &quot;field&quot;,
                &quot;required&quot;: false,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Markers&quot;
            },
        }
    }
}
</code></pre><h2 id="10-products-id-">10. Ресурс <code>/products/{id}</code> - определенный объект с <em>Справочника по товарам</em></h2>
<p>Воспользовавшись ресурсом <code>/products/{id}</code> можно загружать с сервера, модифицировать полностью и частично, а также изъять выбранный объект с <em>Справочника по товарам</em>. Для выбора нужного объекта необходимо заменить <code>{id}</code> в URL ресурса на идентификатор из поля <code>product_id</code> существующего объекта. Перечень существующих объектов и их идентификаторов можно получить воспользовавшись командой &#39;GET /products/&#39; (подробнее см.раздел <em>&quot;[9. Ресурс <code>/products/</code> (Справочник по товарам, Коллекция)]&quot;</em>) </p>
<h3 id="10-1-">10.1. Структура объекта:</h3>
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
<td style="text-align:center">нет</td>
<td>да</td>
<td style="text-align:left">url этого объекта </td>
</tr>
<tr>
<td><code>product_id</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">должен быть уникальным и соответствовать <code>id</code> товара с клиентской бухгалтерской программы </td>
</tr>
<tr>
<td><code>barcode</code></td>
<td>строка</td>
<td style="text-align:center"></td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">штрих-код</td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td style="text-align:center">200</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">наименование товара</td>
</tr>
<tr>
<td><code>category_id</code></td>
<td>строка</td>
<td style="text-align:center">100</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">идентификатор категории. Должен соответствовать <code>category_id</code> из <em>Справочника категорий товаров</em> (см.п.5)</td>
</tr>
<tr>
<td><code>category_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td>да</td>
<td style="text-align:left">url категории товара</td>
</tr>
<tr>
<td><code>unit_id</code></td>
<td>строка</td>
<td style="text-align:center">50</td>
<td style="text-align:center">да</td>
<td>нет</td>
<td style="text-align:left">идентификатор единицы измерения. Должен соответствовать <code>unit_id</code> из <em>Справочника единиц измерения</em> (см.п.7)</td>
</tr>
<tr>
<td><code>unit_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td>да</td>
<td style="text-align:left">url единицы измерения</td>
</tr>
<tr>
<td><code>markers</code></td>
<td>JSON</td>
<td style="text-align:center"></td>
<td style="text-align:center">нет</td>
<td>так</td>
<td style="text-align:left">дополнительные характеристики товара (вес, цвет, комплектация и тд.)</td>
</tr>
</tbody>
</table>
<h3 id="10-2-">10.2. Доступные команды:</h3>
<p>С ресурсом <code>/products/{id}</code> поддерживаются следующие команды: </p>
<ul>
<li><code>GET</code> - получить объект с <code>product_id = {id}</code></li>
<li><code>PUT</code> - <em>полностью</em> заменить объект на сервере новым </li>
<li><code>PATCH</code> - изменить значение <em>отдельных</em> полей объекта </li>
<li><code>DELETE</code> - изъять из <em>Справочника по товарам</em> </li>
<li><code>OPTIONS</code> - мета-информация по структуре объекта </li>
<li><code>HEAD</code> - аналог <code>GET</code>, но возвращается только заголовок ответа </li>
</ul>
<h4 id="10-2-1-get-product_id-id-">10.2.1. <code>GET</code> - получить объект с <code>product_id={id}</code></h4>
<p>Вид команды: <code>GET http://api.datawiz.io/api/v1/products/12345</code> - получить объект с <code>product_id=12345</code> </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Получить ответ с сервра в формате JSON </li>
<li><code>.api</code> - Получить ответ с сервра в формате HTML (тестовая площадка) </li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format=json|api</code> - установить формат данных. Аналог вышеуказанных суффиксов </li>
</ul>
<h5 id="-">Ответ с сервера:</h5>
<p>При отправке на сервер команды <code>GET /products/{id}</code> с пустым телом запроса сервер возвращает объект заданной структуры в формате JSON или сообщение об ошибке. </p>
<p>Например, <code>GET http://api.datawiz.io/api/v1/products/17786/.json</code>: </p>
<pre><code>{
     &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/17786/&quot;, 
     &quot;product_id&quot;: &quot;17786&quot;, 
     &quot;barcode&quot;: &quot;null&quot;,
     &quot;name&quot;: &quot;\&quot;La Festa\&quot; Капучино GV 12,5*10*8шт (нап/раств) (сливки&quot;
     &quot;category_id&quot;: &quot;222&quot;,
     &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/222/&quot;, 
     &quot;unit_id&quot;: &quot;2&quot;, 
     &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/2/&quot;
     &quot;markers&quot;: {&quot;power&quot;: &quot;50W&quot;}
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
</code></pre><h4 id="10-2-2-put-products-id-">10.2.2. <code>PUT /products /{id}/</code> - <em>полностью</em> заменить объект на сервере новым</h4>
<p>Фактически данный запрос работает, как два последовательных запросы: 
1 Удалить объект со старым product_id = {id} (<code>DELETE</code>) 
2 Создать новый объект с новым <code>product_id</code> (<code>POST</code>) </p>
<p>Вид команды: <code>PUT http://api.datawiz.io/api/v1/products/12345/.json</code> - заменить объект с product_id=12345 на другой </p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format=json - взаимодействовать с сервером в формате JSON</code></li>
<li><code>format=api - взаимодействовать с сервером в формате HTML (тестовая площадка)</code></li>
</ul>
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект с новым значением объекта </p>
<p>Важны все поля: <code>product_id</code>, <code>name</code>, <code>category_id</code> и <code>unit_id</code>. </p>
<p>Пример запроса на замену объекта в <em>Справочник по товарам</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/products/123456-TEST/.json</code> </p>
<pre><code>{
     &quot;product_id&quot;: &quot;123456-NEW-ID&quot;, 
     &quot;barcode&quot;: &quot;null&quot;,
     &quot;name&quot;: &quot;Another Name&quot;,
     &quot;category_id&quot;: &quot;222&quot;,
     &quot;unit_id&quot;: &quot;2&quot;
     &quot;markers&quot;: {&quot;power&quot;: &quot;50W&quot;}
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и изменен объект с заполненным полем <code>url</code>. </p>
<p>ПРИМЕЧАНИЕ. Если менялось поле <code>product_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/123456-NEW-ID/&quot;, 
     &quot;product_id&quot;: &quot;123456-NEW-ID&quot;, 
     &quot;barcode&quot;: &quot;null&quot;,
     &quot;name&quot;: &quot;Another Name&quot;, 
     &quot;category_id&quot;: &quot;222&quot;, 
     &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/222/&quot;, 
     &quot;unit_id&quot;: &quot;2&quot;, 
     &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/2/&quot;
     &quot;markers&quot;: {&quot;power&quot;: &quot;50W&quot;}
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>product_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если не существует категории с указанным идентификатором <code>category_id</code></li>
<li>Нельзя добавить на сервер объект, если не существует единицы измерения с указанным идентификатором <code>unit_id</code></li>
<li>Поле <code>name</code> не может быть пустым.</li>
</ul>
<p>ПРИМЕЧАНИЕ. Изменения указанного объекта коснутся <em>всех</em> чеков, в котором упоминается этот товар. В них также будет изменено название (<code>name</code>) и <code>product_id</code> на новые. </p>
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
</code></pre><h4 id="10-2-3-patch-products-id-">10.2.3. <code>PATCH /products/{id}/</code> - изменить значение <em>отдельных</em> полей объекта</h4>
<p>Команда <code>PATCH</code> используется, если нужно изменить отдельные поля объекта. Команда <code>PATCH</code> во всем похожа на команду <code>PUT</code>, только в ней можно указывать не все объект, а только те поля, которые необходимо изменить. </p>
<p>Вид команды: <code>PATCH http://api.datawiz.io/api/v1/products/12345/.json</code> - заменить отдельные поля объекта с <code>product_id = 12345</code> на другие</p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>format=json</code> - взаимодействовать с сервером в формате JSON</li>
<li><code>format=api</code> - взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Данные запроса:</h5>
<p>В запросе передается JSON-объект с новым значением <em>отдельных</em> полей объекта </p>
<p>Важны все поля: <code>product_id</code>, <code>name</code>, <code>category_id</code> и <code>unit_id</code>. </p>
<p>Пример запроса на замену значения поля <code>name</code> для объекта с <code>product_id=123456-NEW-ID</code> в <em>Справочнике по товарам</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/products/123456-NEW-ID/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;Corrected product name&quot; 
}
</code></pre><h5 id="-">Ответ сервера:</h5>
<p>При корректной обработке запроса сервер возвращает код статуса 200 и изменен объект с заполненным полем <code>url</code>. 
ПРИМЕЧАНИЕ! Если менялось поле <code>product_id</code>, то и поле <code>url</code> также изменится! </p>
<p>Пример ответа сервера: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
     &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/123456-NEW-ID/&quot;, 
     &quot;product_id&quot;: &quot;123456-NEW-ID&quot;, 
     &quot;barcode&quot;: &quot;null&quot;,
     &quot;name&quot;: &quot;Corrected product name&quot; 
     &quot;category_id&quot;: &quot;222&quot;, 
     &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/222/&quot;, 
     &quot;unit_id&quot;: &quot;2&quot;, 
     &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/2/&quot;
     &quot;markers&quot;: {&quot;power&quot;: &quot;50W&quot;}
}
</code></pre><h5 id="-constraints-">Условия и ограничение (Constraints):</h5>
<ul>
<li>Если объект с идентификатором <code>product_id</code> уже существует на сервере, то указанный запрос заменит объект на сервере (replace) без предупреждения.</li>
<li>Нельзя добавить на сервер объект, если не существует категории с указанным идентификатором <code>category_id</code></li>
<li>Нельзя добавить на сервер объект, если не существует единицы измерения с указанным идентификатором <code>unit_id</code></li>
<li>Поле <code>name</code> не может быть пустым.</li>
</ul>
<p>ПРИМЕЧАНИЕ Изменения указанного объекта коснутся <em>всех</em> чеков, в котором упоминается этот товар. В них также будет изменено название (<code>name</code>) и <code>product_id</code> на новые. </p>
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
</code></pre><h4 id="10-2-4-delete-products-id-">10.2.4. <code>DELETE /products/{id}/</code> - изъять из <em>Справочника по товарам</em></h4>
<p>Команда <code>DELETE</code> используется для извлечения указанного товара с <em>Справочника по товарам</em> </p>
<p>Вид команды: <code>DELETE http://api.datawiz.io/api/v1/products/12345/ - изъять из product_id = 12345</code></p>
<h5 id="-">Суффиксы:</h5>
<ul>
<li><code>.json</code> - Взаимодействовать с сервером в формате JSON </li>
<li><code>.api</code> - Взаимодействовать с сервером в формате HTML (тестовая площадка)</li>
</ul>
<h5 id="-">Параметры:</h5>
<ul>
<li><code>Format = json - взаимодействовать с сервером в формате JSON</code></li>
<li><code>Format = api - взаимодействовать с сервером в формате HTML (тестовая площадка)</code></li>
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
<li>Нельзя удалить товар, который используется в чеках </li>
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
</code></pre><h4 id="10-2-5-options-products-id-">10.2.5.<code>OPTIONS /products/{id}/</code>- мета-информация по структуре объекта</h4>
<p>При выполнении данной команды возвращается такая JSON-структура: </p>
<p><code>OPTIONS /api/v1/products/123456-NEW-ID/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;name&quot;: &quot;Product Instance&quot;, 
    &quot;description&quot;: &quot;Products&quot;, 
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
            &quot;barcode&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 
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
            },
            &quot;markers&quot;: {
                &quot;type&quot;: &quot;field&quot;,
                &quot;required&quot;: false,
                &quot;read_only&quot;: false,
                &quot;label&quot;: &quot;Markers&quot;
            }
        }
    }
}
</code></pre>