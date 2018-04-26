</code></pre><h2 id="37-categories-stock">37. Ресурс <code>/get_loyalty_customer/ POST</code></h2>
<p><em>Клієнти програми лояльності</em>. З допомогою ресурсу <code>/get_loyalty_customer/</code> можна отримати дані по клієнтах програми лояльності, відфільтрувати по даті, магазинах і т.д.</p>
<h3 id="37-1-categories-stock-">37.1. POST-параметри:</h3>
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
<td><code>loyalty_id</code></td>
<td>число, список</td>
<td>-</td>
<td>Всі клиенти</td>
<td style="text-align:left">Ідентифікатор чи список ідентифікаторів клієнта програми лояльності</td>
</tr>
<tr>
<td><code>type</code></td>
<td>рядок</td>
<td>"cardno", "name", "loyalty_id"</td>
<td>"loyalty_id"</td>
<td style="text-align:left">Ідентифікація клієнта програми лояльності</td>
</tr>
</tbody>
</table>
<h3 id="3712-products">37.1.2. Параметри відповіді:</h3>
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
<td><code>loyalty_id</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Ідентифікатор клієнта програми лояльності</td>
</tr>
<tr>
<td><code>cardno</code></td>
<td>рядок</td>
<td>ні</td>
<td style="text-align:left">Номер карти клієнта програми лояльності</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td>ні</td>
<td style="text-align:left">Ім'я клієнта програми лояльності</td>
</tr>
<tr>
<td><code>last_visit</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Дата останнього відвідування</td>
</tr>
<tr>
<td><code>number_visits</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Загальна к-сть відвідувань клієнта програми лояльності</td>
</tr>
<tr>
<td><code>spend</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Загальний оборот клієнта програми лояльності</td>
</tr>
<tr>
<td><code>Магазин №1</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Оборот клієнта програми лояльності по магазину "Магазин №1"</td>
</tr>
<tr>
<td><code>Магазин №...</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Оборот клієнта програми лояльності по магазину "Магазин №..."</td>
</tr>
<tr>
<td><code>Магазин №N</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Оборот клієнта програми лояльності по магазину "Магазин №N"</td>
</tr>
</tbody>
</table>

<h3 id="37-2-">37.2. Приклад роботи з ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/get_loyalty_customer/</code></p>
<h5 id="-">Суфікси (аналог параметру <code>format</code>):</h5>
<ul>
<li><code>.json</code> - отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> -  отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "date_from": "2018-01-01",
  "date_to": "2018-01-15",
  "shops": [674, 541],
  "type": "cardno"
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
      "last_visit": "2018-01-03",
      "cardno": "1212525",
      "Shop №1": 2,
      "Shop №2": 1,
      "spend": 56.23,
      "number_visits": 3
    },
    {
      "last_visit": "2018-01-05",
      "cardno": "1220710",
      "Shop №1": 1,
      "Shop №2": 0,
      "spend": 65.23,
      "number_visits": 1
    },
    ...
    {
      "last_visit": "2018-01-15",
      "cardno": "1205646",
      "Shop №1": 0,
      "Shop №2": 3,
      "spend": 123.79,
      "number_visits": 3
    },
    {
      "last_visit": "2018-01-15",
      "cardno": "1206491",
      "Shop №1": 1,
      "Shop №2": 1,
      "spend": 35.78,
      "number_visits": 2
    }
  ]
}</code></pre>