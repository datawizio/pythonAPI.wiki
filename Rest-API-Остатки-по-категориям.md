</code></pre><h2 id="35-categories-stock">35. Ресурс <code>/categories-stock/ POST</code></h2>
<p><em>Остатки по категориям</em>. С помощью ресурса <code>/categories-stock/</code> можно получить данные по остаткам, отфильтровать по дате, магазинам и категориям.</p>
<h3 id="35-1-categories-stock-">35.1. POST-параметры:</h3>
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
<td><code>select</code></td>
<td>строка, список</td>
<td>"stock_qty", "stock_value"</td>
<td>"stock_qty"</td>
<td style="text-align:left">Показатели, по которым осуществлять выборку</td>
</tr>
</tbody>
</table>
<h3 id="3512-products">35.1.2. Параметры ответа:</h3>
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
<td><code>category</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Идентификатор категории, по которой осуществлялась выборка</td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Название категории, по которой осуществлялась выборка</td>
</tr>
<tr>
<td><code>stock_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Кол-во товаров категории на остатке</td>
</tr>
<tr>
<td><code>stock_value</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Себестоимость товаров категории на остатке</td>
</tr>
</tbody>
</table>

<h3 id="35-2-">35.2. Пример работы с ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/categories-stock/</code></p>
<h5 id="-">Суффиксы (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Пример POST-параметров:</h5>
<pre><code>{
  "categories": [68498, 65391],
  "shops": 674,
  "date_from": "2018-01-01",
  "date_to": "2018-01-15",
}</code></pre>
<h5 id="-">Ответ сервера:</h5>
<pre><code>
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
  "result": [
    {
      "date": "2018-01-01",
      "category": 68498,
      "name": "SNACKS",
      "stock_qty": 38
    },
    {
      "date": "2018-01-01",
      "category": 65391,
      "name": "GROCERY",
      "stock_qty": 219.04
    },
    {
      "date": "2018-01-02",
      "category": 68498,
      "name": "SNACKS",
      "stock_qty": 34.34
    },
    {
      "date": "2018-01-02",
      "category": 65391,
      "name": "GROCERY",
      "stock_qty": 13.3
    },
    {
      "date": "2018-01-14",
      "category": 68498,
      "name": "SNACKS",
      "stock_qty": 16
    },
    {
      "date": "2018-01-14",
      "category": 65391,
      "availability_sale": 29.79,
      "name": "GROCERY",
      "stock_qty": 18.45
    },
    {
      "date": "2018-01-15",
      "category": 68498,
      "name": "SNACKS",
      "stock_qty": 18.34
    },
    {
      "date": "2018-01-15",
      "category": 65391,
      "name": "GROCERY",
      "stock_qty": 19.02
    }
  ]
}</code></pre>
<h5 id="-">Пример POST-параметров:</h5>
<pre><code>{
  "categories": [68498],
  "shops": [674, 541],
  "date_from": "2018-01-01",
  "date_to": "2018-01-01",
  "select": "stock_value",
}</code></pre>
<h5 id="-">Ответ сервера:</h5>
<pre><code>
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
  "result": [
    {
      "category": 68498,
      "name": "SNACKS",
      "date": "2018-01-01",
      "stock_qty": 590.84
    }
  ]
}</code></pre>
