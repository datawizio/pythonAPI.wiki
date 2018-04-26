</code></pre><h2 id="35-categories-stock">35. Ресурс <code>/categories-stock/ POST</code></h2>
<p><em>Залишки по категоріях</em>. З допомогою ресурсу <code>/categories-stock/</code> можна отримати дані по залишкам, відфільтрувати по даті, магазинах та категоріях.</p>
<h3 id="35-1-categories-stock-">35.1. POST-параметри:</h3>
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
<td><code>categories</code></td>
<td>число, список</td>
<td>-</td>
<td>Всі категорії</td>
<td style="text-align:center">Ідентифікатор чи список ідентифікаторів категорій, по яким здійснюється вибірка</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>число, список</td>
<td>-</td>
<td>Всі магазини</td>
<td style="text-align:left">Ідентифікатор чи список ідентифікаторів категорій, по яких здійснюється вибірка</td>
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
<td><code>select</code></td>
<td>рядок, список</td>
<td>"stock_qty", "stock_value"</td>
<td>"stock_qty"</td>
<td style="text-align:left">Показники, по яких здійснюється вибірка</td>
</tr>
</tbody>
</table>
<h3 id="3512-products">35.1.2. Параметри відповіді:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th>Обов'язкова присутність у відповіді</th>
<th>Опис</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>date</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Дата, за яку здійснюється вибірка</td>
</tr>
<tr>
<td><code>category</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Ідентифікатор категорії, по якій здійснюється вибірка</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Назва категорії, по якій здійснюється вибірка</td>
</tr>
<tr>
<td><code>stock_qty</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">К-сть товарів категорій на залишку</td>
</tr>
<tr>
<td><code>stock_value</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Собівартість товарів категорій на залишку</td>
</tr>
</tbody>
</table>

<h3 id="35-2-">35.2. Приклад роботи з ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/categories-stock/</code></p>
<h5 id="-">Суфікси (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> -  отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "categories": [68498, 65391],
  "shops": 674,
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
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "categories": [68498],
  "shops": [674, 541],
  "date_from": "2018-01-01",
  "date_to": "2018-01-01",
  "select": "stock_value",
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
      "category": 68498,
      "name": "SNACKS",
      "date": "2018-01-01",
      "stock_qty": 590.84
    }
  ]
}</code></pre>
