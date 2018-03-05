</code></pre><h2 id="33-loyalty-sales">36. Ресурс <code>/loyalty-sales/ POST</code></h2>
<p><em>Продажи программы лояльности</em>. С помощью ресурса <code>/loyalty-sales/</code> можно получить данные по продажам программы лояльности.</p>
<h3 id="33-1-get_categories_sale-">36.1. POST-параметры:</h3>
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
</tbody>
</table>
<h3 id="3112-products">36.1.2. Параметры ответа:</h3>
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
<td><code>dt</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Дата, за которую осуществилась выборка</td>
</tr>
<tr>
<td><code>new_clients</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во новых клиентов</td>
</tr>
<tr>
<td><code>male_percent</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Процент мужчин</td>
</tr>
<tr>
<td><code>conversion</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Процент продаж программы лояльности от общего кол-ва продаж</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Оборот программы лояльности</td>
</tr>
<tr>
<td><code>profit</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Прибыль программы лояльности</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Кол-во чеков программы лояльности</td>
</tr>
</tbody>
</table>

<h3 id="31-2-">36.2. Пример работы с ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/loyalty-sales/</code></p>
<h5 id="-">Суффиксы (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Пример POST-параметров:</h5>
<pre><code>{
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
      "conversion": 3.03,
      "profit": 456.45,
      "male_percent": 4.33,
      "new_clients": 1,
      "receipts_qty": 716,
      "dt": "2018-01-01",
      "turnover": 16801.57
    },
    {
      "conversion": 4.13,
      "profit": 543.34,
      "male_percent": 4.53,
      "new_clients": 5,
      "receipts_qty": 123,
      "dt": "2018-01-02",
      "turnover": 13581.57
    },
    ...
    {
      "conversion": 3.03,
      "profit": 34,
      "male_percent": 7.33,
      "new_clients": 1,
      "receipts_qty": 76,
      "dt": "2018-01-14",
      "turnover": 5467.57
    },
    {
      "conversion": 3.56,
      "profit": 667.45,
      "male_percent": 7.43,
      "new_clients": 2,
      "receipts_qty": 716,
      "dt": "2018-01-15",
      "turnover": 26851.57
    }
  ]
}</code></pre>