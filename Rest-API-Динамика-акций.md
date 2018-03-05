</code></pre><h2 id="33-categories-stock">40. Ресурс <code>/sale-dynamics/ POST</code></h2>
<p><em>Клиенты программы лояльности</em>. С помощью ресурса <code>/sale-dynamics/</code> можно получить данные по акциям, отфильтровать по дате, магазинам и т.д.</p>
<h3 id="33-1-categories-stock-">40.1. POST-параметры:</h3>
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
<td><code>select</code></td>
<td>строка, список</td>
<td>"turnover", "receipts_qty"</td>
<td>"turnover"</td>
<td style="text-align:left">Показатели, по которым делать выборку</td>
</tr>
</tbody>
</table>
<h3 id="3112-products">40.1.2. Параметры ответа:</h3>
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
<td style="text-align:left">Дата выборки</td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Название акции</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Оборот акционных товаров</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Кол-во чеков с акционными товарами</td>
</tr>
</tbody>
</table>

<h3 id="31-2-">40.2. Пример работы с ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/sale-dynamics/</code></p>
<h5 id="-">Суффиксы (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Пример POST-параметров:</h5>
<pre><code>{
  "sale_id": [1267, 245],
  "shops": 12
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
      "date": "2018-02-16",
      "name": "Акция №1",
      "receipts_qty": 2,
      "turnover": 23.38
    },
    {
      "date": "2018-02-17",
      "name": "Акция №1",
      "receipts_qty": 11,
      "turnover": 128.59
    },
    {
      "date": "2018-02-18",
      "name": "Акция №1",
      "receipts_qty": 7,
      "turnover": 81.83
    },
    {
      "date": "2018-02-19",
      "name": "Акция №1",
      "receipts_qty": 4,
      "turnover": 46.76
    },
    {
      "date": "2018-02-20",
      "name": "Акция №1",
      "receipts_qty": 1,
      "turnover": 11.69
    },
    {
      "date": "2018-02-22",
      "name": "Акция №2",
      "receipts_qty": 1,
      "turnover": 11.69
    },
    {
      "date": "2018-02-23",
      "name": "Акция №2",
      "receipts_qty": 1,
      "turnover": 11.69
    },
    {
      "date": "2018-02-24",
      "name": "Акция №2",
      "receipts_qty": 5,
      "turnover": 70.14
    },
    {
      "date": "2018-02-25",
      "name": "Акция №2",
      "receipts_qty": 2,
      "turnover": 23.38
    },
    {
      "date": "2018-02-26",
      "name": "Акция №2",
      "receipts_qty": 1,
      "turnover": 40.28
    },
    {
      "date": "2018-02-27",
      "name": "Акция №2",
      "receipts_qty": 1,
      "turnover": 45.75
    }
  ]
}</code></pre>