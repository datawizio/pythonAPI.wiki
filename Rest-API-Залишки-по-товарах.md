</code></pre><h2 id="35-categories-stock">35. Ресурс <code>/products-stock/ POST</code></h2>
<p><em>Залишки по товарах </em>. З допомогою ресурса <code>/products-stock/</code> можна отримати дані по залишках, відфільтрувати по даті, магазинах, категоріях і товарах.</p>
<h3 id="33-1-categories-stock-">35.1. POST-параметри:</h3>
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
<td><code>products</code></td>
<td>число, список</td>
<td>-</td>
<td>Всі товари</td>
<td style="text-align:center">Ідентифікатор чи список ідентифікаторів товарів, по яких здійснюється вибірка</td>
</tr>
<tr>
<td><code>categories</code></td>
<td>число, список</td>
<td>-</td>
<td>Всі категорії</td>
<td style="text-align:center">Ідентифікатор чи список ідентифікаторів категорій, по яких здійснювати вибірку</td>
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
<tr>
<td><code>select</code></td>
<td>рядок, список</td>
<td>"stock_qty", "stock_value"</td>
<td>"stock_qty"</td>
<td style="text-align:left">Показники, по яких здійснювати вибірку</td>
</tr>
</tbody>
</table>
<h3 id="3112-products">35.1.2. Параметри відповіді:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th>Обов'яково наявність у відповіді</th>
<th>Опис</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>date</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Дата, за яку здійснювалась вибірка</td>
</tr>
<tr>
<td><code>category</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Ідентифікатор категорії, по якій здійснювалась вибірка</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Назва категорії, по якій здійснювалась вибірка</td>
</tr>
<tr>
<td><code>stock_qty</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">К-сть товарів категорії на залишку</td>
</tr>
<tr>
<td><code>stock_value</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Собівартість товарів категорії на залишку</td>
</tr>
</tbody>
</table>

<h3 id="31-2-">35.2. Приклад роботи з ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/products-stock/</code></p>
<h5 id="-">Суфікси (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> -  отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "products": [68498, 65391],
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
      "product": 68498,
      "name": "STC Orelsky tin 700g",
      "stock_qty": 38
    },
    {
      "date": "2018-01-02",
      "category": 68498,
      "name": "STC Orelsky tin 700g",
      "stock_qty": 34.34
    },
    {
      "date": "2018-01-14",
      "category": 68498,
      "name": "STC Orelsky tin 700g",
      "stock_qty": 16
    },
    {
      "date": "2018-01-15",
      "category": 68498,
      "name": "STC Orelsky tin 700g",
      "stock_qty": 18.34
    }
  ]
}</code></pre>