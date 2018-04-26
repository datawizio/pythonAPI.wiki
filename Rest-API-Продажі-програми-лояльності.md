</code></pre><h2 id="36-loyalty-sales">36. Ресурс <code>/loyalty-sales/ POST</code></h2>
<p><em>Продажі програми лояльності</em>. З допомогою ресурсу <code>/loyalty-sales/</code> можна отримати дані по продажах програми лояльності.</p>
<h3 id="36-1-get_categories_sale-">36.1. POST-параметри:</h3>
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
<td style="text-align:left">Ідентифікатор чи список ідентифікаторів категорій, по яких здійснювати вибірку</td>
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
</tbody>
</table>
<h3 id="3612-products">36.1.2. Параметри відповіді:</h3>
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
<td><code>dt</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Дата, за яку здійснювалась вибірка</td>
</tr>
<tr>
<td><code>new_clients</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть нових клієнтів</td>
</tr>
<tr>
<td><code>male_percent</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Відсоток чоловіків</td>
</tr>
<tr>
<td><code>conversion</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Відсоток продажів програми лояльності від загальної к-сті продажів</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>рядок</td>
<td>ні</td>
<td style="text-align:left">Оборот програми лояльності</td>
</tr>
<tr>
<td><code>profit</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Прибуток програми лояльності</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">К-сть чеків програми лояльності</td>
</tr>
</tbody>
</table>

<h3 id="36-2-">36.2. Приклад роботи з ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/loyalty-sales/</code></p>
<h5 id="-">Суфікси (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> -  отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "date_from": "2018-01-01",
  "date_to": "2018-01-15",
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