</code></pre><h2 id="33-get_categories_sale">33. Ресурс <code>/get_categories_sale/ POST</code></h2>
<p><em>Продажі категорій</em>. З допомогою ресурсу <code>/get_categories_sale/</code> можна отримати дані по продажах категорій, згрупувати результат по днях (тижнях, місяцях) і відфільтрувати по даті, магазинах та категоріях.</p>
<h3 id="33-1-get_categories_sale-">33.1. POST-параметри:</h3>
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
<td style="text-align:center">Ідентифікатор чи список ідентифікаторів категорій, по яких здійснюють вибірку</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>число, список</td>
<td>-</td>
<td>Всі магазини</td>
<td style="text-align:left">Ідентифікатор чи список ідентифікаторів категорій, по яких здійснюють вибірку</td>
</tr>
<tr>
<td><code>weekday</code></td>
<td>число</td>
<td>0, 1, 2, 3, 4, 5, 6</td>
<td>Всі дні тижня</td>
<td style="text-align:left">День тижня, по якому здійснюють вибірку (Понеділок - 0, Неділя - 6)</td>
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
<td>"turnover", "qty", "profit", "sold_product_value", "receipts_qty", "stock_qty", "stock_value", "avg_receipt", "turnover_rate", "availability_sale", "availability_stock"</td>
<td>"turnover"</td>
<td style="text-align:left">Показники, по яких здійснювати вибірку</td>
</tr>
<tr>
<td><code>per_shop</code></td>
<td>булевий</td>
<td>True, False</td>
<td>False</td>
<td style="text-align:left">Групування результату по магазину</td>
</tr>
</tbody>
</table>
<h3 id="3312-products">33.1.2. Параметри відповіді:</h3>
<table>
<thead>
<tr>
<th>Назва поля</th>
<th>Тип поля</th>
<th>Обов'язково наявні у відповіді</th>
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
<td><code>shop</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Ідентифікатор магазину, по якому здійснювалась вибірка</td>
</tr>
<tr>
<td><code>shop_name</code></td>
<td>рядок</td>
<td>ні</td>
<td style="text-align:left">Назва магазину, по якому здійснювалась вибірка</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Оборот категорії</td>
</tr>
<tr>
<td><code>qty</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">К-сть продажів категорії</td>
</tr>
<tr>
<td><code>profit</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Прибуток категорії</td>
</tr>
<tr>
<td><code>sold_product_value</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Собівартість проданих товарів категорії</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">К-сть чеків, в яких зустрічається категорія</td>
</tr>
<tr>
<td><code>avg_receipt</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Середній чек категорії</td>
</tr>
<tr>
<td><code>stock_value</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Собівартість товарів категорії на залишку</td>
</tr>
<tr>
<td><code>turnover_rate</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Оборотність грош. од.</td>
</tr>
<tr>
<td><code>availability_sale</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Доступність продажів категорії</td>
</tr>
<tr>
<td><code>availability_stock</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Доступність залишків категорії</td>
</tr>
</tbody>
</table>

<h3 id="33-2-">33.2. Приклад роботи з ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/get_categories_sale/</code></p>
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
  "select": ["turnover_rate", "availability_sale"],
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
      "category": 68498,
      "availability_sale": 37.79,
      "name": "SNACKS",
      "turnover_rate": 18.02
    },
    {
      "date": "2018-01-01",
      "category": 65391,
      "availability_sale": 21.19,
      "name": "GROCERY",
      "turnover_rate": 19.03
    },
    {
      "date": "2018-01-02",
      "category": 68498,
      "availability_sale": 27.76,
      "name": "SNACKS",
      "turnover_rate": 23.12
    },
    {
      "date": "2018-01-02",
      "category": 65391,
      "availability_sale": 23.73,
      "name": "GROCERY",
      "turnover_rate": 21.43
    },
    {
      "date": "2018-01-14",
      "category": 68498,
      "availability_sale": 23.86,
      "name": "SNACKS",
      "turnover_rate": 16.45
    },
    {
      "date": "2018-01-14",
      "category": 65391,
      "availability_sale": 29.79,
      "name": "GROCERY",
      "turnover_rate": 18.14
    },
    {
      "date": "2018-01-15",
      "category": 68498,
      "availability_sale": 34.13,
      "name": "SNACKS",
      "turnover_rate": 18.34
    },
    {
      "date": "2018-01-15",
      "category": 65391,
      "availability_sale": 31.79,
      "name": "GROCERY",
      "turnover_rate": 19.02
    }
  ]
}</code></pre>
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "categories": [68498],
  "shops": [674, 541],
  "date_from": "2018-01-01",
  "date_to": "2018-01-01",
  "select": "turnover",
  "per_shop": true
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
      "category": 68498,
      "shop": 674,
      "name": "SNACKS",
      "shop_name": "Shop #1",
      "date": "2018-01-01",
      "turnover": 590.84
    },
    {
      "category": 68498,
      "shop": 541,
      "name": "ICE CREAM",
      "shop_name": "Shop #2",
      "date": "2018-01-01",
      "turnover": 152.74
    },
    {
      "category": 68498,
      "shop": 674,
      "name": "SNACKS",
      "shop_name": "Shop #1",
      "date": "2018-01-01",
      "turnover": 608.95
    },
    {
      "category": 68498,
      "shop": 541,
      "name": "ICE CREAM",
      "shop_name": "Shop #2",
      "date": "2018-01-01",
      "turnover": 162.31
    }
  ]
}</code></pre>
