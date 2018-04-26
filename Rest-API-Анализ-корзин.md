</code></pre><h2 id="41-categories-stock">41. Ресурс <code>/pairs/ POST</code></h2>
<p><em>Анализ корзин</em>. С помощью ресурса <code>/pairs/</code> можно определить типичные корзины покупателей в торговой сети в разное время, разной стоимости и размера.</p>
<h3 id="41-1-categories-stock-">41.1. POST-параметры:</h3>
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
<td><code>product_id</code></td>
<td>число</td>
<td>-</td>
<td>Все товары</td>
<td style="text-align:left">Идентификатор товара</td>
</tr>
<tr>
<td><code>category_id</code></td>
<td>число</td>
<td>-</td>
<td>Все категории</td>
<td style="text-align:left">Идентификатор категории</td>
</tr>
<tr>
<td><code>level</code></td>
<td>число</td>
<td>-</td>
<td>1</td>
<td style="text-align:left">Уровень для анализа, начиная с первого (категории -> подкатегории -> .. -> товары)</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>число, список</td>
<td>-</td>
<td>Все магазины</td>
<td style="text-align:left">Идентификатор магазина</td>
</tr>
<tr>
<td><code>hours</code></td>
<td>число, список</td>
<td>0 - 23</td>
<td>Весь день</td>
<td style="text-align:left">Часы, по которым осуществлять выборку</td>
</tr>
<tr>
<td><code>price_from</code></td>
<td>число</td>
<td>-</td>
<td>0</td>
<td style="text-align:left">Минимальная цена товара</td>
</tr>
<tr>
<td><code>price_to</code></td>
<td>число</td>
<td>-</td>
<td>10000</td>
<td style="text-align:left">Максимальная цена товара</td>
</tr>
<tr>
<td><code>week_day</code></td>
<td>число, строка</td>
<td>0 - 6, "all"</td>
<td>"all"</td>
<td style="text-align:left">День недели, по которому осуществить выборку</td>
</tr>
<tr>
<td><code>date_from</code></td>
<td>строка</td>
<td>-</td>
<td>Дата последней подгрузки клиента - 30 дней</td>
<td style="text-align:left">Начальная дата выборки</td>
</tr>
<tr>
<td><code>date_to</code></td>
<td>строка</td>
<td>-</td>
<td>Дата последней подгрузки клиента</td>
<td style="text-align:left">Конечная дата выборки</td>
</tr>
<tr>
<td><code>interval</code></td>
<td>строка</td>
<td>"days", "weeks", "months", "years"</td>
<td>"days"</td>
<td style="text-align:left">Интервал для выборки</td>
</tr>
</tbody>
</table>
<h3 id="4112-products">41.1.2. Параметры ответа:</h3>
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
<td><code>product_1</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Идентификатор сопутствующего товара</td>
</tr>
<tr>
<tr>
<td><code>product_2</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Идентификатор сопутствующего товара</td>
</tr>
<tr>
<td><code>product_...</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Идентификатор сопутствующего товара</td>
</tr>
<tr>
<td><code>product_5</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Идентификатор сопутствующего товара</td>
</tr>
<tr>
<td><code>product_1_name</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Название сопутствующего товара</td>
</tr>
<tr>
<tr>
<td><code>product_2_name</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Название сопутствующего товара</td>
</tr>
<tr>
<td><code>product_..._name</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Название сопутствующего товара</td>
</tr>
<tr>
<td><code>product_5_name</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Название сопутствующего товара</td>
</tr>
<tr>
<td><code>confidence</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Достоверность</td>
</tr>
<tr>
<td><code>support</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Поддержка</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Кол-во чеков, в которых встречается типичная корзина</td>
</tr>
<tr>
<td><code>avg_number_of_items_in_check</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Средний размер чеков с типичной корзиной</td>
</tr>
<tr>
<td><code>avg_receipt</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Cредняя стоимость чеков, в которые попала типичная корзина</td>
</tr>
</tbody>
</table>

<h3 id="41-2-">41.2. Пример работы с ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/pairs/</code></p>
<h5 id="-">Суффиксы (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Пример POST-параметров:</h5>
<pre><code>{
  "shops": 674,
  "price_from": 10,
  "price_to": 200,
  "category_id": 75100,
  "level": 2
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
      "confidence": 13.12,
      "product_2": "77226",
      "product_1": "76805",
      "support": 0.01621,
      "product_1_name": "Овощи",
      "avg_number_of_items_in_check": 5.68,
      "receipts_qty": 10623,
      "avg_receipt": 127.84,
      "id": "76805-77226",
      "product_2_name": "Хлебобулочные изделия"
    },
    {
      "confidence": 13.3,
      "product_2": "76174",
      "product_1": "75642",
      "support": 0.01643,
      "product_1_name": "Бакалея (соленая)",
      "avg_number_of_items_in_check": 6.02,
      "receipts_qty": 10768,
      "avg_receipt": 136.07,
      "id": "75642-76174",
      "product_2_name": "Бакалея (сладкая)"
    },
    {
      "confidence": 15.23,
      "product_2": "76174",
      "product_1": "76805",
      "support": 0.01882,
      "product_1_name": "Овощи",
      "avg_number_of_items_in_check": 6.02,
      "receipts_qty": 12332,
      "avg_receipt": 137.7,
      "id": "76805-76174",
      "product_2_name": "Бакалея (соленая)"
    },
    {
      "confidence": 13.05,
      "product_2": "75642",
      "product_1": "76805",
      "support": 0.01612,
      "product_1_name": "Овощи",
      "avg_number_of_items_in_check": 5.95,
      "receipts_qty": 10561,
      "avg_receipt": 142.98,
      "id": "76805-75642",
      "product_2_name": "Бакалея (сладкая)"
    }
  ]
}</code></pre>