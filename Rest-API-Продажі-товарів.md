</code></pre><h2 id="34-get_products_sale">34. Ресурс <code>/get_products_sale/ POST</code></h2>
<p><em>Продажі товарів</em>. З допомогою ресурсу <code>/get_products_sale/</code> можна отримати дані по продажах товарів, згрупувати результат по днях (тижнях, місяцях) і відфільтрувати по даті, магазинах і категоріях.</p>
<h3 id="34-1-get_categories_sale-">34.1. POST-параметри:</h3>
<table>
<thead>
<tr>
<th>Назван поля</th>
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
<td style="text-align:center">Формат відповіді серверу</td>
</tr>
<tr>
<td><code>products</code></td>
<td>число, список</td>
<td>-</td>
<td>Всі товари</td>
<td style="text-align:center">Ідентифікатор чи список ідентифікаторів товарів</td>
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
<td><code>weekday</code></td>
<td>число</td>
<td>0, 1, 2, 3, 4, 5, 6</td>
<td>Всі дни тижня</td>
<td style="text-align:left">День тижня, по якому здійснюється вибірка (Понеділок - 0, Неділя - 6)</td>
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
<td><code>interval</code></td>
<td>рядок</td>
<td>"days", "months", "weeks", "years"</td>
<td>"days"</td>
<td style="text-align:left">Інтервал для групування результату</td>
</tr>
<tr>
<td><code>select</code></td>
<td>рядок, список</td>
<td>"turnover", "qty", "profit", "sold_product_value", "receipts_qty", "self_price_per_product", "price"</td>
<td>"turnover"</td>
<td style="text-align:left">Показники, по яким здійснюється вибірка</td>
</tr>
</tbody>
</table>
<h3 id="3112-products">34.1.2. Параметри відповіді:</h3>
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
<td><code>date</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Дата, за яку здійснюється вибірка</td>
</tr>
<tr>
<td><code>product</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Ідентифікатор товару, по якому здійснюється вибірка</td>
</tr>
<tr>
<td><code>name</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Назва товару, по якому здійснюється вибірка</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Оборот товару</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">К-сть продажів товару</td>
</tr>
<tr>
<td><code>profit</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Прибуток товару</td>
</tr>
<tr>
<td><code>sold_product_value</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Собівартість проданого товару</td>
</tr>
<tr>
<td><code>self_price_per_product</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Собівартість товару</td>
</tr>
<tr>
<td><code>price</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Продажна ціна товару</td>
</tr>

</tbody>
</table>

<h3 id="31-2-">34.2. Приклад роботи з ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/get_products_sale/</code></p>
<h5 id="-">Суфікси (аналог параметру <code>format</code>):</h5>
<ul>
<li><code>.json</code> - отримати відповідь з серверу в форматі JSON </li>
<li><code>.api</code> -  отримати відповідь з серверу в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "categories": 68498,
  "date_from": "2018-01-01",
  "date_to": "2018-01-15",
  "select": ["qty", "turnover"],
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
      "date": "2018-01-01",
      "product": 2837768,
      "name": "Sunflower seeds Chumak Sunflower Seeds Roasted 150g",
      "profit": 28.78
    },
    {
      "date": "2018-01-01",
      "product": 2867868,
      "name": "Flint crackers wheat-rye with sour Cream and Herbs 130g",
      "profit": 56.34
    },
    {
      "date": "2018-01-15",
      "product": 2364568,
      "name": "Sunflower San Sanych Sunflower Seeds Roasted 15g",
      "profit": 13.53
    },
    {
      "date": "2018-01-15",
      "product": 2834578,
      "name": "Peanuts are moderately salty with the bacon 60g",
      "profit": 334.56
    }
  ]
}</code></pre>
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "products": [2345737],
  "shops": [674, 541],
  "date_from": "2018-01-01",
  "date_to": "2018-01-01",
  "select": "turnover",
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
      "product": 2345737,
      "name": "Sunflower seeds Chumak Sunflower Seeds Roasted 150g",
      "date": "2018-01-01",
      "turnover": 590.84,
      "qty": 8
    }
  ]
}</code></pre>