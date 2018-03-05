</code></pre><h2 id="33-categories-stock">37. Ресурс <code>/sale-info/ POST</code></h2>
<p><em>Информация о акции</em>. С помощью ресурса <code>/sale-info/</code> можно получить данные по продажам акционных товаров и отфильтровать по магазинам.</p>
<h3 id="33-1-categories-stock-">37.1. POST-параметры:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th>Доступные значения</th>
<th>Значение по умолчанию</th>
<th style="text-align:left">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>format</code></td>
<td>строка</td>
<td>"json", "api"</td>
<td>"json"</td>
<td style="text-align:center">Формат ответа сервера</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>число, список</td>
<td>-</td>
<td>Все магазины</td>
<td style="text-align:left">Идентификатор или список идентификаторов магазинов</td>
</tr>
<tr>
<td><code>sale_id</code></td>
<td>число</td>
<td>-</td>
<td>Обязательное поле</td>
<td style="text-align:left">Идентификатор акции</td>
</tr>
</tbody>
</table>
<h3 id="3112-products">37.1.2. Параметры ответа:</h3>
<table>
<thead>
<tr>
<th>Название поля</th>
<th>Тип поля</th>
<th>Обязательно присутствует в ответе</th>
<th>Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>product_name</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Название акционного товара</td>
</tr>
<tr>
<td><code>shop_name</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Название магазина</td>
</tr>
<tr>
<td><code>article</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Артикул товара</td>
</tr>
<tr>
<td><code>profit</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Прибыль акционного товара за период акции</td>
</tr>
<tr>
<td><code>profit_prev</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Прибыль акционного товара за предыдущий период</td>
</tr>
<tr>
<td><code>profit_percent_diff</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Изменение прибыли акционного товара между предыдущим периодом и периодом акции, %</td>
</tr>
<tr>
<td><code>turnover</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Оборот акционного товара за период акции</td>
</tr>
<tr>
<td><code>turnover_prev</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Оборот акционного товара за предыдущий период</td>
</tr>
<tr>
<td><code>turnover_percent_diff</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Изменение оборота акционного товара между предыдущим периодом и периодом акции, %</td>
</tr>
<tr>
<td><code>products_qty</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во продаж акционного товара за период акции</td>
</tr>
<tr>
<td><code>products_qty_prev</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во продаж акционного товара за предыдущий период</td>
</tr>
<tr>
<td><code>products_qty_percent_diff</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Изменение кол-ва продаж акционного товара между предыдущим периодом и периодом акции, %</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во чеков с акционным товаром за период акции</td>
</tr>
<tr>
<td><code>receipts_qty_prev</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во чеков с акционным товаром за предыдущий период*</td>
</tr>
<tr>
<td><code>receipts_qty_percent_diff</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Изменение кол-ва чеков с акционным товаром между предыдущим периодом* и периодом акции, %</td>
</tr>
<tr>
<td><code>original_price</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Себестоимость акционного товара</td>
</tr>
<tr>
<td><code>original_price_prev</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Себестоимость акционного товара за предыдущий период*</td>
</tr>
<tr>
<td><code>original_price_percent_diff</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Изменение себестоимость акционного товара между предыдущим периодом* и периодом акции, %</td>
</tr>
<tr>
<td><code>price</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Продажная цена акционного товара</td>
</tr>
<tr>
<td><code>price_prev</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Продажная цена акционного товара за предыдущий период*</td>
</tr>
<tr>
<td><code>price_percent_diff</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Изменение продажной цены акционного товара между предыдущим периодом* и периодом акции, %</td>
</tr>
<tr>
<td><code>stock_qty</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во акционного товара на остатке</td>
</tr>
</tbody>
</table>
*Предыдущий период:<pre><code>Предыдущая дата конца выборки = Дата начала выборки - 1 день
Предыдущая дата начала выборки = Предыдущая дата конца выборки - (Дата конца выборки - Дата начала выборки)</code></pre>
<h3 id="31-2-">37.2. Пример работы с ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/sale-info/</code></p>
<h5 id="-">Суффиксы (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Пример POST-параметров:</h5>
<pre><code>{
  "sale_id": 12675
}</code></pre>
<h5 id="-">Ответ сервера:</h5>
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