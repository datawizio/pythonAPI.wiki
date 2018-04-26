</code></pre><h2 id="41-categories-stock">41. Ресурс <code>/pairs/ POST</code></h2>
<p><em>Аналіз корзин</em>. З допомогою ресурсу <code>/pairs/</code> можна визначити типові корзини покупців у торговій мережі в різний час, різної вартості та розміру.</p>
<h3 id="41-1-categories-stock-">41.1. POST-параметри:</h3>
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
<td><code>product_id</code></td>
<td>число</td>
<td>-</td>
<td>Всі товари</td>
<td style="text-align:left">Ідентифікатор товару</td>
</tr>
<tr>
<td><code>category_id</code></td>
<td>число</td>
<td>-</td>
<td>Всі категорії</td>
<td style="text-align:left">Ідентифікатор категорії</td>
</tr>
<tr>
<td><code>level</code></td>
<td>число</td>
<td>-</td>
<td>1</td>
<td style="text-align:left">Рівень для аналізу, починаючи з першого (категорії -> підкатегорії -> .. -> товари)</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>число, список</td>
<td>-</td>
<td>Всі магазини</td>
<td style="text-align:left">Ідентифікатор магазину</td>
</tr>
<tr>
<td><code>hours</code></td>
<td>число, список</td>
<td>0 - 23</td>
<td>Весь день</td>
<td style="text-align:left">Години, за якими здійснюється вибірка</td>
</tr>
<tr>
<td><code>price_from</code></td>
<td>число</td>
<td>-</td>
<td>0</td>
<td style="text-align:left">Мінімальна ціна товару</td>
</tr>
<tr>
<td><code>price_to</code></td>
<td>число</td>
<td>-</td>
<td>10000</td>
<td style="text-align:left">Максимальна ціна товару</td>
</tr>
<tr>
<td><code>week_day</code></td>
<td>число, рядок</td>
<td>0 - 6, "all"</td>
<td>"all"</td>
<td style="text-align:left">День тижня, по якому здійснюється вибірка</td>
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
<td>"days", "weeks", "months", "years"</td>
<td>"days"</td>
<td style="text-align:left">Інтервал для вибірки</td>
</tr>
</tbody>
</table>
<h3 id="4112-products">41.1.2. Параметри відповіді:</h3>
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
<td><code>product_1</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Ідентифікатор супутнього товару</td>
</tr>
<tr>
<tr>
<td><code>product_2</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Ідентифікатор супутнього товару</td>
</tr>
<tr>
<td><code>product_...</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Ідентифікатор супутнього товару</td>
</tr>
<tr>
<td><code>product_5</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Ідентифікатор супутнього товару</td>
</tr>
<tr>
<td><code>product_1_name</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Назва супутнього товару</td>
</tr>
<tr>
<tr>
<td><code>product_2_name</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Назва супутнього товару</td>
</tr>
<tr>
<td><code>product_..._name</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Назва супутнього товару</td>
</tr>
<tr>
<td><code>product_5_name</code></td>
<td>число</td>
<td>ні</td>
<td style="text-align:left">Назва супутнього товару</td>
</tr>
<tr>
<td><code>confidence</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Достовірність</td>
</tr>
<tr>
<td><code>support</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Підтримка</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">К-сть чеків, в яких зустрічається типова корзина</td>
</tr>
<tr>
<td><code>avg_number_of_items_in_check</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Середній розмір чеків з типовою корзиною</td>
</tr>
<tr>
<td><code>avg_receipt</code></td>
<td>число</td>
<td>так</td>
<td style="text-align:left">Середня вартість чеків, в які потрапила типова корзина</td>
</tr>
</tbody>
</table>

<h3 id="41-2-">41.2. Приклад роботи з ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/pairs/</code></p>
<h5 id="-">Суфікси (аналог параметру <code>format</code>):</h5>
<ul>
<li><code>.json</code> - отримати відповідь з сервера в форматі JSON </li>
<li><code>.api</code> -  отримати відповідь з сервера в форматі HTML (тестова платформа) </li>
</ul>
<h5 id="-">Приклад POST-параметрів:</h5>
<pre><code>{
  "shops": 674,
  "price_from": 10,
  "price_to": 200,
  "category_id": 75100,
  "level": 2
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
      "confidence": 13.12,
      "product_2": "77226",
      "product_1": "76805",
      "support": 0.01621,
      "product_1_name": "Овочі",
      "avg_number_of_items_in_check": 5.68,
      "receipts_qty": 10623,
      "avg_receipt": 127.84,
      "id": "76805-77226",
      "product_2_name": "Хлібобулочні вироби"
    },
    {
      "confidence": 13.3,
      "product_2": "76174",
      "product_1": "75642",
      "support": 0.01643,
      "product_1_name": "Бакалія (солена)",
      "avg_number_of_items_in_check": 6.02,
      "receipts_qty": 10768,
      "avg_receipt": 136.07,
      "id": "75642-76174",
      "product_2_name": "Бакалія (солодка)"
    },
    {
      "confidence": 15.23,
      "product_2": "76174",
      "product_1": "76805",
      "support": 0.01882,
      "product_1_name": "Овочі",
      "avg_number_of_items_in_check": 6.02,
      "receipts_qty": 12332,
      "avg_receipt": 137.7,
      "id": "76805-76174",
      "product_2_name": "Бакалія (солена)"
    },
    {
      "confidence": 13.05,
      "product_2": "75642",
      "product_1": "76805",
      "support": 0.01612,
      "product_1_name": "Овочі",
      "avg_number_of_items_in_check": 5.95,
      "receipts_qty": 10561,
      "avg_receipt": 142.98,
      "id": "76805-75642",
      "product_2_name": "Бакалія (солодка)"
    }
  ]
}</code></pre>