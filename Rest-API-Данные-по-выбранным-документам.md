<h2> Ресурс <code> /olap-report/ POST </code> </h2>
<p> С помощью ресурса <code>/olap-report/</code> можно получить данные по выбранным документам ( чеки, остатки, заказы, получения от поставщиков, перемещение с магазина в магазин/склад, документы инвентаризации, оприходования/списания в результате инвентаризации), сгруппировать результат по дате, продуктам, брэндам, производителям, категориям, магазинам и отфильтровать по дате и магазинам. </p>
<h3>POST-параметры:</h3>
<h3> Пример работы с ресурсом </h3>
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