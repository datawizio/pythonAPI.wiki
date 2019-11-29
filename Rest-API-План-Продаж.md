<h3><code>/sales-plan/</code> - возвращает информацию по планам продаж
***
</h3>
<p>Пример запроса: </p>
<pre><code>{
    "category" : 68805,
    "shops" : [1,2,3,4,5],
    "date" : "2018-03"
}</code></pre>
<p>Пример ответа: </p>
<pre><code>
{
    "results": [
        {
            "shop": "1",
            "shop_name": "Магазин №31",
            "real": 2735261.1,
            "predicted": 3785583.6,
            "diff": -1050322.5,
            "diff_percent": -27.74,
            "estimate": 90.32
        },
        {
            "shop": "2",
            "shop_name": "Магазин №30",
            "real": 1638406.27,
            "predicted": 2075303.59,
            "diff": -436897.32,
            "diff_percent": -21.05,
            "estimate": 98.68
        },
        {
            "shop": "3",
            "shop_name": "Магазин №1",
            "real": 1506582.64,
            "predicted": 2120741.96,
            "diff": -614159.32,
            "diff_percent": -28.96,
            "estimate": 88.8
        },
        {
            "shop": "4",
            "shop_name": "Магазин №2",
            "real": 1202171.12,
            "predicted": 1793900.22,
            "diff": -591729.1,
            "diff_percent": -32.99,
            "estimate": 83.77
        },
        {
            "shop": "5",
            "shop_name": "Магазин №3",
            "real": 1290992.37,
            "predicted": 2001510.08,
            "diff": -710517.71,
            "diff_percent": -35.5,
            "estimate": 80.63
        },
        {
            "shop": "total",
            "shop_name": "total",
            "real": 8373413.5,
            "predicted": 11777039.45,
            "diff": -3403625.96,
            "diff_percent": -28.9,
            "estimate": 88.87
        }
    ]
}</code></pre>
<p>Запрос на получение плана продаж для категории '68805' за период 'март 2018' для магазинов '[1,2,3,4,5]'.</p>
<h3>HTTP Запрос</h3>
<code>POST http://api.datawiz.io/api/v1/sales-plan/</code>
<h3>POST-параметры запроса <code>/sales-plan/</code></h3>
<table>
<thead>
<tr>
<th>Имя параметра</th>
<th>Тип параметра</th>
<th>Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td>date</td>
<td>DateTime, String {"%Y-%m"}</td>
<td>Период по которому нужно вернуть данные</td>
</tr>
<tr>
<td>category</td>
<td>int</td>
<td>ID категории, для которой нужно вернуть данные</td>
</tr>
<tr>
<td>shops</td>
<td>int, List</td>
<td>ID магазина или список ID, для которых нужно вернуть данные</td>
</tr>
<tr>
<td>by</td>
<td>String</td>
<td>Тип возвращаемой таблицы</td>
</tr>
<tr>
<td>show</td>
<td>String</td>
<td>Тип вывода для именуемых колонок</td>
</tr>
<tr>
<td>on</td>
<td>String</td>
<td>Определяет как именно группировать результаты (по категориях или магазинах)</td>
</tr>
<tr>
<td>group_level</td>
<td>int(0-2)</td>
<td>Уровень плана, где 0 - без разделения, 1 - по группам магазинов, 2 - по магазинам</td>
</tr>
</tbody>
</table>
<h4>Параметр <code>date</code> обязательный для заполнения!</h4>
<h3>Параметры ответа <code>/sales-plan/</code></h3>
<table>
<thead>
<th>Параметр</th>
<th>Содержимое</th>
</thead>
<tbody>
<tr>
<td>shop</td>
<td>ID магазина</td>
</tr>
<tr>
<td>shop_name</td>
<td>Имя магазина</td>
</tr>
<tr>
<td>real</td>
<td>Реальный результат</td>
</tr>
<tr>
<td>predicted</td>
<td>Ожидаемый результат</td>
</tr>
<tr>
<td>diff</td>
<td>Разница между реальным и ожидаемым результатом</td>
</tr>
<tr>
<td>diff_percent</td>
<td>Разница в процентах</td>
</tr>
<tr>
<td>estimate</td>
<td>Ожидаемый процент исполнения</td>
</tr>
<tbody>
</table>
<h3>Содержимое параметров</h3>
<table>
<thead>
<th>Параметр</th>
<th>Содержимое</th>
<th>Описание</th>
</thead>
<tbody>
<tr>
<td>by</td>
<td>"qty", "turnover", "receipts_qty"</td>
<td>количество продаж, оборот, количество чеков</td>
</tr>
<tr>
<td>show</td>
<td>"id", "name", "both"</td>
<td>по ID, по имени, оба варианты</td>
</tr>
<tr>
<td>on</td>
<td>"category", "shops"</td>
<td>по категориях, по магазинах</td>
</tr>
</tbody>
</table>
<h3>Возвращает объект DataFrame в формате: </h3>
<h4>Для <code>on="shops"</code></h4>
<table>
<tr><td>diff</td><td>diff_percent</td><td>estimate</td><td>predicted</td><td>real</td><td>shop</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>...</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr></table>
<h4>Для <code>on="category"</code></h4>
<table>
<tr><td>category</td><td>diff</td><td>diff_percent</td><td>estimate</td><td>predicted</td><td>real</td><td>shop</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>...</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr></table>