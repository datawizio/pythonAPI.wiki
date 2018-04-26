</code></pre><h2 id="38-categories-stock">38. Ресурс <code>/sales/ POST</code></h2>
<p><em>Акции</em>. С помощью ресурса <code>/sales/</code> можно получить агрегированные данные по акциям, отфильтровать по дате, магазинам и т.д.</p>
<h3 id="38-1-categories-stock-">38.1. POST-параметры:</h3>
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
<td><code>shops</code></td>
<td>число, список</td>
<td>-</td>
<td>Все магазины</td>
<td style="text-align:left">Идентификатор или список идентификаторов магазинов</td>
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
<td><code>sale_id</code></td>
<td>число, список</td>
<td>-</td>
<td>Все акции</td>
<td style="text-align:left">Идентификатор или список идентификаторов акций</td>
</tr>
<tr>
<td><code>active</code></td>
<td>булевый</td>
<td>True, False</td>
<td>Все акции</td>
<td style="text-align:left">Показывать акции только те, которые действуют на сегодняшний день</td>
</tr>
</tbody>
</table>
<h3 id="3112-products">37.1.2. Параметры ответа:</h3>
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
<td><code>name</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Название акции</td>
</tr>
<tr>
<td><code>sale_id</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Идентификатор акции</td>
</tr>
<tr>
<td><code>date_from</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Дата начала акции</td>
</tr>
<tr>
<td><code>date_to</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Дата окончания акции</td>
</tr>
<tr>
<td><code>profit</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Прибыль акционных товаров</td>
</tr>
<tr>
<td><code>profit_prev</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Прибыль акционных товаров за предыдущий период</td>
</tr>
<tr>
<td><code>profit_prev_year</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Прибыль акционных товаров за прошлый год</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Оборот акционных товаров</td>
</tr>
<tr>
<td><code>turnover_prev</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Оборот акционных товаров за предыдущий период</td>
</tr>
<tr>
<td><code>turnover_prev_year</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Оборот акционных товаров за прошлый год</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во продаж акционных товаров</td>
</tr>
<tr>
<td><code>qty_prev</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во продаж акционных товаров за предыдущий период</td>
</tr>
<tr>
<td><code>qty_prev_year</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во продаж акционных товаров за прошлый год</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во чеков с акционными товарами</td>
</tr>
<tr>
<td><code>receipts_qty_prev</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во чеков с акционными товарами за предыдущий период</td>
</tr>
<tr>
<td><code>receipts_qty_prev_year</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во чеков с акционными товарами за прошлый год</td>
</tr>
</tbody>
</table>

<h3 id="38-2-">38.2. Пример работы с ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/sales/</code></p>
<h5 id="-">Суффиксы (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Пример POST-параметров:</h5>
<pre><code>{
  "date_from": "2018-01-01",
  "date_to": "2018-01-15",
  "shops": 674,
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
      "receipts_qty_prev": 74,
      "name": "Акция №1",
      "profit": 160.7261,
      "receipts_qty_prev_year": 0,
      "date_from": "2018-01-03",
      "sale_id": 12553,
      "receipts_qty": 33,
      "qty": 18.05,
      "turnover_prev_year": 0,
      "profit_prev": 261.6029,
      "date_to": "2018-01-14",
      "turnover_prev": 1754.92,
      "turnover": 900.79,
      "qty_prev": 37.22,
      "profit_prev_year": 0,
      "qty_prev_year": 0
    },
    {
      "receipts_qty_prev": 15,
      "name": "Акция №2",
      "profit": 24.42,
      "receipts_qty_prev_year": 0,
      "date_from": "2018-01-10",
      "sale_id": 12582,
      "receipts_qty": 23,
      "qty": 37,
      "turnover_prev_year": 0,
      "profit_prev": 23.04,
      "date_to": "2018-01-15",
      "turnover_prev": 172.8,
      "turnover": 255.3,
      "qty_prev": 24,
      "profit_prev_year": 0,
      "qty_prev_year": 0
    },
    {
      "receipts_qty_prev": 16,
      "name": "Акция №3",
      "profit": 59.758,
      "receipts_qty_prev_year": 0,
      "date_from": "2018-01-07",
      "sale_id": 12626,
      "receipts_qty": 31,
      "qty": 35,
      "turnover_prev_year": 0,
      "profit_prev": 51.0601,
      "date_to": "2018-01-14",
      "turnover_prev": 321.6,
      "turnover": 533.23,
      "qty_prev": 20,
      "profit_prev_year": 0,
      "qty_prev_year": 0
    }
  ]
}</code></pre>