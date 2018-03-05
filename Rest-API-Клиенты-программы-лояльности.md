</code></pre><h2 id="33-categories-stock">37. Ресурс <code>/get_loyalty_customer/ POST</code></h2>
<p><em>Клиенты программы лояльности</em>. С помощью ресурса <code>/get_loyalty_customer/</code> можно получить данные по клиентам программы лояльности, отфильтровать по дате, магазинам и т.д.</p>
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
<td style="text-align:left">Идентификатор или список идентификаторов категорий, по которым осуществлять выборку</td>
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
<td><code>loyalty_id</code></td>
<td>число, список</td>
<td>-</td>
<td>Все клиенты</td>
<td style="text-align:left">Идентификатор или список идентификаторов клиента программы лояльности</td>
</tr>
<tr>
<td><code>type</code></td>
<td>строка</td>
<td>"cardno", "name", "loyalty_id"</td>
<td>"loyalty_id"</td>
<td style="text-align:left">Идентификация клиента программы лояльности</td>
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
<td><code>loyalty_id</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Идентификатор клиента программы лояльности</td>
</tr>
<tr>
<td><code>cardno</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Номер карты клиента программа лояльности</td>
</tr>
<tr>
<td><code>name</code></td>
<td>строка</td>
<td>нет</td>
<td style="text-align:left">Имя клиента программы лояльности</td>
</tr>
<tr>
<td><code>last_visit</code></td>
<td>строка</td>
<td>да</td>
<td style="text-align:left">Дата последнего посещения</td>
</tr>
<tr>
<td><code>number_visits</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Общее кол-во посещений клиента программы лояльности</td>
</tr>
<tr>
<td><code>spend</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Общий оборот клиента программы лояльности</td>
</tr>
<tr>
<td><code>Магазин №1</code></td>
<td>число</td>
<td>да</td>
<td style="text-align:left">Оборот клиента программы лояльности по магазину "Магазин №1"</td>
</tr>
<tr>
<td><code>Магазин №...</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Оборот клиента программы лояльности по магазину "Магазин №..."</td>
</tr>
<tr>
<td><code>Магазин №N</code></td>
<td>число</td>
<td>нет</td>
<td style="text-align:left">Оборот клиента программы лояльности по магазину "Магазин №N"</td>
</tr>
</tbody>
</table>

<h3 id="31-2-">37.2. Пример работы с ресурсом</h3>
<p>Команда: <code>POST http://api.datawiz.io/api/v1/get_loyalty_customer/</code></p>
<h5 id="-">Суффиксы (аналог параметра <code>format</code>):</h5>
<ul>
<li><code>.json</code> - получить ответ с сервера в формате JSON </li>
<li><code>.api</code> -  получить ответ с сервера в формате HTML (тестовая платформа) </li>
</ul>
<h5 id="-">Пример POST-параметров:</h5>
<pre><code>{
  "date_from": "2018-01-01",
  "date_to": "2018-01-15",
  "shops": [674, 541],
  "type": "cardno"
}</code></pre>
<h5 id="-">Ответ сервера:</h5>
<pre><code>
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS
{
  "result": [
    {
      "last_visit": "2018-01-03",
      "cardno": "1212525",
      "Shop №1": 2,
      "Shop №2": 1,
      "spend": 56.23,
      "number_visits": 3
    },
    {
      "last_visit": "2018-01-05",
      "cardno": "1220710",
      "Shop №1": 1,
      "Shop №2": 0,
      "spend": 65.23,
      "number_visits": 1
    },
    ...
    {
      "last_visit": "2018-01-15",
      "cardno": "1205646",
      "Shop №1": 0,
      "Shop №2": 3,
      "spend": 123.79,
      "number_visits": 3
    },
    {
      "last_visit": "2018-01-15",
      "cardno": "1206491",
      "Shop №1": 1,
      "Shop №2": 1,
      "spend": 35.78,
      "number_visits": 2
    }
  ]
}</code></pre>