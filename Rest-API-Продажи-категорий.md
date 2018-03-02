</code></pre><h2 id="33-get_categories_sale">31. Ресурс <code>/get_categories_sale/</code></h2>
<p><em>Продажи категорий</em>. С помощью ресурса <code>/get_categories_sale/</code> можно получить данные по продажам категорий, сгруппировать результат по дням (неделям, месяцам) и отфильтровать по дате, магазинам и категориям.</p>
<h3 id="33-1-get_categories_sale-">33.1. POST-параметры:</h3>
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
<td>"turnover", "qty", "profit", "sold_product_value", "receipts_qty", "stock_qty", "stock_value", "avg_receipt", "turnover_rate", "availability_sale", "availability_stock"</td>
<td>"turnover"</td>
<td style="text-align:left">Показатели, по которым осуществлять выборку</td>
</tr>
<tr>
<td><code>per_shop</code></td>
<td>булевый</td>
<td>True, False</td>
<td>False</td>
<td style="text-align:left">Группировка результата по магазина</td>
</tr>
</tbody>
</table>
<h3 id="3112-products">31.1.2. Параметры ответа:</h3>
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
<td><code>shop</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Идентификатор магазина, по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>shop_name</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Название магазина, по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Оборот категории по выбранным магазинам за определенный период времени</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Кол-во продаж категории по выбранным магазинам за определенный период времени</td>
</tr>
<tr>
<td><code>profit</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Прибыль категории по выбранным магазинам за определенный период времени</td>
</tr>
<tr>
<td><code>sold_product_value</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Себестоимость проданных товаров категории по выбранным магазинам за определенный период времени</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Кол-во чеков, в которых встречается категория по выбранным магазинам за определенный период времени</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Кол-во чеков, в которых встречается категория по выбранным магазинам за определенный период времени</td>
</tr>
<tr>
<td><code>avg_receipt</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Средний чек категории по выбранным магазинам за определенный период времени</td>
</tr>
<tr>
<td><code>stock_value</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Себестоимость товаров категории на остатке по выбранным магазинам за определенный период времени</td>
</tr>
<tr>
<td><code>turnover_rate</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Оборачиваемость ден. ед. категории по выбранным магазинам за определенный период времени</td>
</tr>
<tr>
<td><code>availability_sale</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Доступность продаж категории по выбранным магазинам за определенный период времени</td>
</tr>
<tr>
<td><code>availability_stock</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Доступность остатков категории по выбранным магазинам за определенный период времени</td>
</tr>
</tbody>
</table>

<h3 id="31-2-">31.2. Пример работы с ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/get_categories_sale</code></p>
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
  "select": ["turnover_rate", "availability_sale"],
}</code></pre>
<h5 id="-">Ответ сервера:</h5>
<pre><code>
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
[
  {
    "date": "2018-01-01",
    "category": 68498,
    "availability_sale": 37.79,
    "name": "SNACKS",
    "turnover_rate": 18.02
  },
  {
    "date": "2018-01-01",
    "category": 65391,
    "availability_sale": 21.19,
    "name": "GROCERY",
    "turnover_rate": 19.03
  },
  {
    "date": "2018-01-02",
    "category": 68498,
    "availability_sale": 27.76,
    "name": "SNACKS",
    "turnover_rate": 23.12
  },
  {
    "date": "2018-01-02",
    "category": 65391,
    "availability_sale": 23.73,
    "name": "GROCERY",
    "turnover_rate": 21.43
  },
  ...
  {
    "date": "2018-01-14",
    "category": 68498,
    "availability_sale": 23.86,
    "name": "SNACKS",
    "turnover_rate": 16.45
  },
  {
    "date": "2018-01-14",
    "category": 65391,
    "availability_sale": 29.79,
    "name": "GROCERY",
    "turnover_rate": 18.14
  },
  {
    "date": "2015-01-15",
    "category": 68498,
    "availability_sale": 34.13,
    "name": "SNACKS",
    "turnover_rate": 18.34
  },
  {
    "date": "2015-01-15",
    "category": 65391,
    "availability_sale": 31.79,
    "name": "GROCERY",
    "turnover_rate": 19.02
  }
]</code></pre>
<h5 id="-">Пример POST-параметров:</h5>
<pre><code>{
  "categories": [68498],
  "shops": [674, 541],
  "date_from": "2018-01-01",
  "date_to": "2018-01-01",
  "select": "turnover",
  "per_shop": true
}</code></pre>
<h5 id="-">Ответ сервера:</h5>
<pre><code>
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
[
  {
    "category": 68498,
    "shop": 674,
    "name": "SNACKS",
    "shop_name": "Shop #1",
    "date": "2018-01-01",
    "turnover": 590.84
  },
  {
    "category": 68498,
    "shop": 541,
    "name": "ICE CREAM",
    "shop_name": "Shop #2",
    "date": "2018-01-01",
    "turnover": 152.74
  },
  {
    "category": 68498,
    "shop": 674,
    "name": "SNACKS",
    "shop_name": "Shop #1",
    "date": "2018-01-01",
    "turnover": 608.95
  },
  {
    "category": 68498,
    "shop": 541,
    "name": "ICE CREAM",
    "shop_name": "Shop #2",
    "date": "2018-01-01",
    "turnover": 162.31
  }
]</code></pre>