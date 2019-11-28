<h2> Ресурс <code> /olap-report/ POST </code> </h2>
<p><em>Данные по документам.</em> С помощью ресурса <code>/olap-report/</code> можно получить данные по выбранным документам ( чеки, остатки, заказы, получения от поставщиков, перемещение с магазина в магазин/склад, документы инвентаризации, оприходования/списания в результате инвентаризации), сгруппировать результат по дате, продуктам, магазинам (магазин отправителя, магазин получателя для документа перемещения с магазина в магазин/склад), брэндам, категориям, поставщикам и отфильтровать по дате и магазинам. </p>
<h3>POST-параметры:</h3>
<table>
<thead>
<tr>
<th>Название параметра</th>
<th>Тип параметра</th>
<th>Доступные значения</th>
<th>Значение по умолчанию</th>
<th style="text-align:left">Описание</th>
<th>Обязательный параметр</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>format</code></td>
<td>строка</td>
<td>"json", "api"</td>
<td>"json"</td>
<td style="text-align:center">Формат ответа сервера</td>
<td>Нет</td>
</tr>
<td><code>documents</code></td>
<td>строка</td>
<td>"doc_type", "group_by", "agg"</td>
<td>-</td>
<td style="text-align:center">Идентификатор документа, по которому выводить информацию</td>
<td>Да</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>id или список id</td>
<td>-</td>
<td>Все магазины</td>
<td style="text-align:left">Идентификатор магазинов, по которым будет осуществляться выборка</td>
<td>Нет</td>
</tr>
<tr>
<td><code>date_from</code></td>
<td>datetime, строка {%Y-%m-%d}</td>
<td>-</td>
<td>Дата последней подгрузки клиента - 30 дней</td>
<td style="text-align:left">Начальная дата выборки</td>
<td>Нет</td>
</tr>
<tr>
<td><code>date_to</code></td>
<td>datetime, строка {%Y-%m-%d}</td>
<td>-</td>
<td>Дата последней подгрузки клиента</td>
<td style="text-align:left">Конечная дата выборки</td>
<td>Нет</td>
</tr>
<tr>
<td><code>join</code></td>
<td>булевый</td>
<td>-</td>
<td>False</td>
<td style="text-align:left">Объединение таблиц в одну</td>
<td>Нет</td>
</tr>
</tbody>
</table>
<h3>Параметры поля documents:</h3>
<table>
<thead>
<tr>
<th>Название параметра</th>
<th>Тип параметра</th>
<th>Доступные значения</th>
<th>Значение по умолчанию</th>
<th style="text-align:left">Описание</th>
<th>Обязательный параметр</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>group_by</code></td>
<td>строка или список строк</td>
<td>"date", "shop", "product", "product_name", "product_brand_id", "product_brand_name", "product_producer_name", "product_producer_id", "product_category_name", "product_category_id", "shop-cid"</td>
<td>-</td>
<td style="text-align:center">Параметр по которому будут группироваться данные</td>
<td>Да</td>
</tr>
<tr>
<td><code>agg</code></td>
<td>"ключ" : "значение"</td>
<td>"agg_column" : "agg_func"</td>
<td>-</td>
<td style="text-align:left">Агрегатор данных</td>
<td>Да</td>
</tr>
<tr>
<td><code>agg_column</code></td>
<td>строка</td>
<td>"qty (stock_qty и fact_qty для stocktaking)", "price (original_price для inventory)", "total_price (stock_total_price для inventory)", "margin_price_total(для receipts)"</td>
<td>-</td>
<td style="text-align:left">Параметры "ключа" для агрегатора данных</td>
<td>Да</td>
</tr>
<tr>
<td><code>agg_func</code></td>
<td>строка</td>
<td>"sum", "mean", "max", "min", "count"</td>
<td>-</td>
<td style="text-align:left">Параметры "значения" для агрегатора данных</td>
<td>Да</td>
</tr>
</tbody>
</table>
<h3> Параметры ответа :</h3>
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
<td><code>receipts</code></td>
<td>список</td>
<td>нет</td>
<td style="text-align:left">Документ по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>date</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Дата, за которую осуществилась выборка</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Количество чеков</td>
</tr>
<td><code>receipts_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>receipts_margin_price_total</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Прибыль по чеках</td>
</tr>
<tr>
<td><code>shop</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Идентификатор магазина, по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>receipt</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Номер чека</td>
</tr>
<tr>
<td><code>receipts_total_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Оборот категории</td>
</tr>
<tr>
<td><code>receipts_receipts_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>receipts_original_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>product__name</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Имя товара</td>
</tr>
<tr>
<td><code>product__brand__name</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Имя брэнда</td>
</tr>
<tr>
<td><code>product</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>product__brand__id</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">ID брэнда</td>
</tr>
<tr>
<td><code>product__producer__id</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">ID производителя</td>
</tr>
<tr>
<td><code>product__producer__name</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Имя производителя</td>
</tr>
<tr>
<td><code>product__category__id</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">ID категории продукта</td>
</tr>
<tr>
<td><code>product__category__name</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Имя категории продукта</td>
</tr>
<tr>
<td><code>shop_cid</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>inventory</code></td>
<td>список</td>
<td>нет</td>
<td style="text-align:left">Документ по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>inventory_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Количество остатков</td>
</tr>
</tbody>
<tr>
<td><code>inventory_stock_total_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Общая цена остатков</td>
</tr>
<tr>
<td><code>inventory_original_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Собестоимость остатков</td>
</tr>
<tr>
<td><code>purchases</code></td>
<td>список</td>
<td>нет</td>
<td style="text-align:left">Документ по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>purchases_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Количество заказов</td>
</tr>
<tr>
<td><code>purchases_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Цена заказа</td>
</tr>
<tr>
<td><code>purchases_total_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>receives</code></td>
<td>список</td>
<td>нет</td>
<td style="text-align:left">Документ по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>receives_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Количество поставок</td>
</tr>
<tr>
<td><code>receives_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Стоимость поставки</td>
</tr>
<tr>
<td><code>receives_total_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Общая стоимость поставок</td>
</tr>
<tr>
<td><code>relocates</code></td>
<td>список</td>
<td>нет</td>
<td style="text-align:left">Документ по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>shop_receiver</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Магазин в который переместили</td>
</tr>
<tr>
<td><code>relocates_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>relocates_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>relocates_total_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>supplier_refunds</code></td>
<td>список</td>
<td>нет</td>
<td style="text-align:left">Документ по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>supplier_refunds_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Количество возвратов поставок</td>
</tr>
<tr>
<td><code>supplier_refunds_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>supplier_refunds_total_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>stocktaking</code></td>
<td>список</td>
<td>нет</td>
<td style="text-align:left">Документ по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>stocktaking_stock_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>stocktaking_fact_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>incoming</code></td>
<td>список</td>
<td>нет</td>
<td style="text-align:left">Документ по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>incoming_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>incoming_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>incoming_total_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>losses</code></td>
<td>список</td>
<td>нет</td>
<td style="text-align:left">Документ по которому осуществлялась выборка</td>
</tr>
<tr>
<td><code>losses_qty</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>losses_price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>losses_total-price</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">-</td>
</tr>
</table>
<h3>Структура объекта <code>/olap_report/</code> : </h3>
<pre><code>{
    documents: {
      "doc_type": {
        "group_by": ["group_by_column", ..],
          "agg": {
            "agg_column": "agg_func",
            ...,
          },
      ...
    }
}</code></pre>
<h3> Пример работы с ресурсом</h3>
<p>Команда: <code>POST https://api.datawiz.io/api/v1/olap-report/</code> </p>
<h5>Суффиксы ( аналог параметра <code>format</code> ) :</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> - получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5> Пример POST-параметров : </h5>
<pre><code>{
  "receipts": {
    "group_by": ["date"],
    "agg": {
      "qty": "sum",
      "price": "sum",
      "total_price": "sum",
      "profit": "sum"
    }
  },
  "shops": [1,2,3],
  "date_from": "2018-03-23",
  "date_to": "2018-03-25"
}</code></pre>
<h5>Ответ сервера:</h5>
<pre><code>
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: POST, OPTIONS
{
    "results": {
        "receipts": [
            {
                "date": "2018-03-25",
                "receipts_qty": 11438.692,
                "receipts_price": 274991.0998,
                "receipts_total_price": 200185.3836
            },
            {
                "date": "2018-03-23",
                "receipts_qty": 13341.864,
                "receipts_price": 334983.9234,
                "receipts_total_price": 239404.1748
            },
            {
                "date": "2018-03-24",
                "receipts_qty": 13530.844,
                "receipts_price": 335788.225,
                "receipts_total_price": 257349.3462
            }
        ]
    }
}</code></pre>