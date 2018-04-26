</code></pre><h2 id="38-categories-stock">38. Ресурс <code>/sales/ POST</code></h2>
<p><em>Акції</em>. З допомогою ресурсу <code>/sales/</code> можна отримати агреговані дані по акціях, відфільтрувати по даті, магазинах і т.д.</p>
<h3 id="38-1-categories-stock-">38.1. POST-параметри:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th>Доступне значення</th>
<th>Значення за замовчуванням</th>
<th style="text-align:left">Опис</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>format</code></td>
<td>рядок</td>
<td>"json", "api"</td>
<td>"json"</td>
<td style="text-align:center">Формат відповіді сервера</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>число, список</td>
<td>-</td>
<td>Всі магазини</td>
<td style="text-align:left">Ідентифікатор чи список ідентифікаторів магазинів</td>
</tr>
<tr>
<td><code>date_from</code></td>
<td>рядок</td>
<td>-</td>
<td>Дата останньої підгрузки клієнта - 30 днів</td>
<td style="text-align:left">Початкова дата вибірки</td>
</tr>
<tr>
<td><code>date_to</code></td>
<td>рядок</td>
<td>-</td>
<td>Дата останньої підгрузки клієнта</td>
<td style="text-align:left">Кінцева дата вибірки</td>
</tr>
<tr>
<td><code>sale_id</code></td>
<td>число, список</td>
<td>-</td>
<td>Всі акції</td>
<td style="text-align:left">Ідентифікатор чи список ідентифікаторів акцій</td>
</tr>
<tr>
<td><code>active</code></td>
<td>булевий</td>
<td>True, False</td>
<td>Всі акції</td>
<td style="text-align:left">Показувати акції тільки ті, які дійсні станом на сьогоднішній день</td>
</tr>
</tbody>
</table>
<h3 id="3112-products">37.1.2. Параметри відповіді:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th>Обов'язкова наявність у відповіді</th>
<th>Опис</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Назва акції</td>
</tr>
<tr>
<td><code>sale_id</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Ідентифікатор акції</td>
</tr>
<tr>
<td><code>date_from</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Дата початку акції</td>
</tr>
<tr>
<td><code>date_to</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Дата закінчення акції</td>
</tr>
<tr>
<td><code>profit</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Прибуток акційних товарів</td>
</tr>
<tr>
<td><code>profit_prev</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Прибуток акційних товарів за попередній період</td>
</tr>
<tr>
<td><code>profit_prev_year</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Прибуток акційних товарів за попередній рік</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Оборот акційних товарів</td>
</tr>
<tr>
<td><code>turnover_prev</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Оборот акційних товарів за попередній період</td>
</tr>
<tr>
<td><code>turnover_prev_year</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Оборот акційних товарів за попередній рік</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть продажів акційних товарів</td>
</tr>
<tr>
<td><code>qty_prev</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть продажів акційних товарів за попередній період</td>
</tr>
<tr>
<td><code>qty_prev_year</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть продажів акційних товарів за попередній рік</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть чеків з акційними товарами</td>
</tr>
<tr>
<td><code>receipts_qty_prev</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть чеків з акційними товарами за попередній період</td>
</tr>
<tr>
<td><code>receipts_qty_prev_year</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть чеків з акційними товарами за попередній рік</td>
</tr>
</tbody>
</table>

<h3 id="38-2-">38.2. Приклад роботи з ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/sales/</code></p>
<h5 id="-">Суфікси (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> -  отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "date_from": "2018-01-01",
  "date_to": "2018-01-15",
  "shops": 674,
}</code></pre>
<h5 id="-">Відповідь сервера:</h5>
<pre><code>
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
  "result": [
    {
      "receipts_qty_prev": 74,
      "name": "Акція №1",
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
      "name": "Акція №2",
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
      "name": "Акція №3",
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