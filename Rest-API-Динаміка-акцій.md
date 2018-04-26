</code></pre><h2 id="40-categories-stock">40. Ресурс <code>/sale-dynamics/ POST</code></h2>
<p><em>Клієнти програми лояльності</em>. З допомогою ресурсу <code>/sale-dynamics/</code> можна отримати дані по акціях, відфільтрувати по даті, магазинах і т.д.</p>
<h3 id="40-1-categories-stock-">40.1. POST-параметри:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th>Доступні значення</th>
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
<td><code>select</code></td>
<td>рядок, список</td>
<td>"turnover", "receipts_qty"</td>
<td>"turnover"</td>
<td style="text-align:left">Показники, по яких робити вибірку</td>
</tr>
</tbody>
</table>
<h3 id="4012-products">40.1.2. Параметри відповіді:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th>Обов'якова наявність у відповіді</th>
<th>Опис</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>date</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Дата вибірки</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Назва акції</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Оборот акційних товарів</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">К-сть чеків з акційними товарами</td>
</tr>
</tbody>
</table>

<h3 id="40-2-">40.2. Приклад роботи з ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/sale-dynamics/</code></p>
<h5 id="-">Суфікси (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> -  отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "sale_id": [1267, 245],
  "shops": 12
}</code></pre>
<h5 id="-">Відповідь сервера:</h5>
<pre><code>
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
  "results": [
    {
      "date": "2018-02-16",
      "name": "Акція №1",
      "receipts_qty": 2,
      "turnover": 23.38
    },
    {
      "date": "2018-02-17",
      "name": "Акція №1",
      "receipts_qty": 11,
      "turnover": 128.59
    },
    {
      "date": "2018-02-18",
      "name": "Акція №1",
      "receipts_qty": 7,
      "turnover": 81.83
    },
    {
      "date": "2018-02-19",
      "name": "Акція №1",
      "receipts_qty": 4,
      "turnover": 46.76
    },
    {
      "date": "2018-02-20",
      "name": "Акція №1",
      "receipts_qty": 1,
      "turnover": 11.69
    },
    {
      "date": "2018-02-22",
      "name": "Акція №2",
      "receipts_qty": 1,
      "turnover": 11.69
    },
    {
      "date": "2018-02-23",
      "name": "Акція №2",
      "receipts_qty": 1,
      "turnover": 11.69
    },
    {
      "date": "2018-02-24",
      "name": "Акція №2",
      "receipts_qty": 5,
      "turnover": 70.14
    },
    {
      "date": "2018-02-25",
      "name": "Акція №2",
      "receipts_qty": 2,
      "turnover": 23.38
    },
    {
      "date": "2018-02-26",
      "name": "Акція №2",
      "receipts_qty": 1,
      "turnover": 40.28
    },
    {
      "date": "2018-02-27",
      "name": "Акція №2",
      "receipts_qty": 1,
      "turnover": 45.75
    }
  ]
}</code></pre>