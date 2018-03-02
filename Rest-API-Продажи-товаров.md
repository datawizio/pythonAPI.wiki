</code></pre><h2 id="34-get_products_sale">34. Ресурс <code>/get_products_sale/ POST</code></h2>
<p><em>Продажи категорий</em>. С помощью ресурса <code>/get_products_sale/</code> можно получить данные по продажам товаров, сгруппировать результат по дням (неделям, месяцам) и отфильтровать по дате, магазинам и категориям.</p>
<h3 id="34-1-get_categories_sale-">34.1. POST-параметры:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th>Доступные значения</th>
<th>Значение по умолчанию</th>
<th style="text-align:left">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>format</code></td>
<td>строка</td>
<td>"json", "api"</td>
<td>"json"</td>
<td style="text-align:center">Формат ответа сервера</td>
</tr>
<tr>
<td><code>products</code></td>
<td>число, список</td>
<td>-</td>
<td>Все товары</td>
<td style="text-align:center">Идентификатор или список идентификаторов товаров</td>
</tr>
<tr>
<td><code>categories</code></td>
<td>число, список</td>
<td>-</td>
<td>Все категории</td>
<td style="text-align:center">Идентификатор или список идентификаторов категорий, по которым осуществлять выборку</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>число, список</td>
<td>-</td>
<td>Все магазины</td>
<td style="text-align:left">Идентификатор или список идентификаторов категорий, по которым осуществлять выборку</td>
</tr>
<tr>
<td><code>weekday</code></td>
<td>число</td>
<td>0, 1, 2, 3, 4, 5, 6</td>
<td>Все дни недели</td>
<td style="text-align:left">День недели, по которому осуществлять выборку (Понедельник - 0, Воскресенье - 6)</td>
</tr>
<tr>
<td><code>date_from</code></td>
<td>строка</td>
<td>-</td>
<td>Дата последней подгрузки клиента - 30 дней</td>
<td style="text-align:left">Начальная дата выборки</td>
</tr>
<tr>
<td><code>date_to</code></td>
<td>строка</td>
<td>-</td>
<td>Дата последней подгрузки клиента</td>
<td style="text-align:left">Конечная дата выборки</td>
</tr>
<tr>
<td><code>interval</code></td>
<td>строка</td>
<td>"days", "months", "weeks", "years"</td>
<td>"days"</td>
<td style="text-align:left">Интервал для группировки результата</td>
</tr>
<tr>
<td><code>select</code></td>
<td>строка, список</td>
<td>"turnover", "qty", "profit", "sold_product_value", "receipts_qty", "self_price_per_product", "price"</td>
<td>"turnover"</td>
<td style="text-align:left">Показатели, по которым осуществлять выборку</td>
</tr>
</tbody>
</table>
<h3 id="3112-products">34.1.2. Параметры ответа:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th>Обязательно присутствует в ответе</th>
<th>Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>date</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Дата, за которую осуществилась выборка</td>
</tr>
<tr>
<td><code>product</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Идентификатор товара, по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Название товара, по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Оборот товара</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Кол-во продаж товара</td>
</tr>
<tr>
<td><code>profit</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Прибыль товара</td>
</tr>
<tr>
<td><code>sold_product_value</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Себестоимость проданного товара</td>
</tr>
<tr>
<td><code>self_price_per_product</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Себестоимость товара</td>
</tr>
<tr>
<td><code>price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Продажная цена товара</td>
</tr>

</tbody>
</table>

<h3 id="31-2-">34.2. Пример работы с ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/get_products_sale/</code></p>
<h5 id="-">Суффиксы (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Пример POST-параметров:</h5>
<pre><code>{
  "categories": 68498,
  "date_from": "2018-01-01",
  "date_to": "2018-01-15",
  "select": ["qty", "turnover"],
}</code></pre>
<h5 id="-">Ответ сервера:</h5>
<pre><code>
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
  "results": [
    {
      "date": "2018-01-01",
      "product": 2837768,
      "name": "Sunflower seeds Chumak Sunflower Seeds Roasted 150g",
      "profit": 28.78
    },
    {
      "date": "2018-01-01",
      "product": 2867868,
      "name": "Flint crackers wheat-rye with sour Cream and Herbs 130g",
      "profit": 56.34
    },
    {
      "date": "2018-01-15",
      "product": 2364568,
      "name": "Sunflower San Sanych Sunflower Seeds Roasted 15g",
      "profit": 13.53
    },
    {
      "date": "2018-01-15",
      "product": 2834578,
      "name": "Peanuts are moderately salty with the bacon 60g",
      "profit": 334.56
    }
  ]
}</code></pre>
<h5 id="-">Пример POST-параметров:</h5>
<pre><code>{
  "products": [2345737],
  "shops": [674, 541],
  "date_from": "2018-01-01",
  "date_to": "2018-01-01",
  "select": "turnover",
}</code></pre>
<h5 id="-">Ответ сервера:</h5>
<pre><code>
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
  "results": [
    {
      "product": 2345737,
      "name": "Sunflower seeds Chumak Sunflower Seeds Roasted 150g",
      "date": "2018-01-01",
      "turnover": 590.84,
      "qty": 8
    }
  ]
}</code></pre>