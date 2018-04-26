</code></pre><h2 id="39-categories-stock">39. Ресурс <code>/sale-info/ POST</code></h2>
<p><em>Інформація про акції</em>. З допомогою ресурсу <code>/sale-info/</code> можна отримати дані по продажах акційних товарів та відфільтрувати по магазинах.</p>
<h3 id="39-1-categories-stock-">39.1. POST-параметри:</h3>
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
<td><code>sale_id</code></td>
<td>число</td>
<td>-</td>
<td>Обов'язкове поле</td>
<td style="text-align:left">Ідентифікатор акції</td>
</tr>
</tbody>
</table>
<h3 id="3912-products">39.1.2. Параметри відповіді:</h3>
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
<td><code>product_name</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Назва акційного товару</td>
</tr>
<tr>
<td><code>shop_name</code></td>
<td>рядок</td>
<td>так</td>
<td style="text-align:left">Назва магазину</td>
</tr>
<tr>
<td><code>article</code></td>
<td>рядок</td>
<td>ні</td>
<td style="text-align:left">Артикул товару</td>
</tr>
<tr>
<td><code>profit</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Прибуток акційного товару за період акції</td>
</tr>
<tr>
<td><code>profit_prev</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Прибуток акційного товару за попередній період*</td>
</tr>
<tr>
<td><code>profit_percent_diff</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Зміна прибутку акційного товару між попереднім періодом* та періодом дії акції, %</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Оборот акційного товару за період дії акції</td>
</tr>
<tr>
<td><code>turnover_prev</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Оборот акційного товару за попередній період*</td>
</tr>
<tr>
<td><code>turnover_percent_diff</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Зміна обороту акційного товару між попереднім періодом* та періодом дії акції, %</td>
</tr>
<tr>
<td><code>products_qty</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть продажів акційного товару за період дії акції</td>
</tr>
<tr>
<td><code>products_qty_prev</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть продажів акційного товару за попередній період*</td>
</tr>
<tr>
<td><code>products_qty_percent_diff</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Зміна к-сті продажів акційного товару між попереднім періодом* та періодом акції, %</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть чеків з акційним товаром за період акції</td>
</tr>
<tr>
<td><code>receipts_qty_prev</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть чеків з акційним товаром за попередній період*</td>
</tr>
<tr>
<td><code>receipts_qty_percent_diff</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Зміна к-сті чеків з акційним товаром між попереднім періодом* та періодом акції, %</td>
</tr>
<tr>
<td><code>original_price</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Собівартість акційного товару</td>
</tr>
<tr>
<td><code>original_price_prev</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Собівартість акційного товару за попередній період*</td>
</tr>
<tr>
<td><code>original_price_percent_diff</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Зміна собівартості акційного товару між попереднім періодом* та періодом акції, %</td>
</tr>
<tr>
<td><code>price</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Продажна ціна акційного товару</td>
</tr>
<tr>
<td><code>price_prev</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Продажна ціна акційного товару за попередній період*</td>
</tr>
<tr>
<td><code>price_percent_diff</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Зміна продажної ціни акційного товару між попереднім періодом* та періодом акції, %</td>
</tr>
<tr>
<td><code>stock_qty</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть акційного товару на залишку</td>
</tr>
</tbody>
</table>
*Попередній період:<pre><code>Попередня дата закінцення вибірки = Дата початку вибірки - 1 день
Попередня дата початку вибірки = Попередня дата закінцення вибірки - (Дата закінчення вибірки - Дата початку вибірки)</code></pre>
<h3 id="39-2-">39.2. Приклад роботи з ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/sale-info/</code></p>
<h5 id="-">Суфікси (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> -  отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "sale_id": 12675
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
      "original_price": 11.27,
      "stock_qty": 2,
      "receipts_qty_percent_diff": 0,
      "profit_percent_diff": -31.98,
      "products_qty_prev": 16,
      "price_prev": 15.7,
      "article": "35157",
      "price_percent_diff": -4.43,
      "profit": 23.65,
      "receipts_qty": 13,
      "shop_name": "Сумгаитская",
      "original_price_prev": 11.27,
      "turnover_percent_diff": -4.43,
      "receipts_qty_prev": 13,
      "price": 15,
      "products_percent_diff": 0,
      "products_qty": 16,
      "original_price_percent_diff": 0,
      "turnover_prev": 251.2,
      "product_name": "Акционный товар №2",
      "turnover": 240.08,
      "profit_prev": 34.77
    },
    {
      "original_price": 11.27,
      "stock_qty": 8,
      "receipts_qty_percent_diff": 500,
      "profit_percent_diff": 121.64,
      "products_qty_prev": 4,
      "price_prev": 17.6,
      "article": "38972",
      "price_percent_diff": -12.34,
      "profit": 36.11,
      "receipts_qty": 18,
      "shop_name": "Сумгаитская",
      "original_price_prev": 11.27,
      "turnover_percent_diff": 316.41,
      "receipts_qty_prev": 3,
      "price": 15.43,
      "products_percent_diff": 375,
      "products_qty": 19,
      "original_price_percent_diff": 0.02,
      "turnover_prev": "Акционный товар №2",
      "turnover": 293.15,
      "profit_prev": 16.29
    }
  ]
}</code></pre>