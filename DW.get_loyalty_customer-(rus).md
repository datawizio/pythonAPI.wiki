<h3>DW.get_loyalty_customer - возвращает данные по клиентам программы лояльности.</h3>

_Возвращает данные по клиентам программы лояльности._

<p><b>Parameters:</b></p>
<li><code>date_from: datetime.date, str {%Y-%m-%d}</code>
<p>Начальная дата выборки.</p></li>
<li><code>date_to: datetime.date, str {%Y-%m-%d}</code>
<p>Конечная дата выборки.</p></li>
<p>Если промежуток<code> [date_from, date_to]</code> не задан, тогда выборка будет за последние 30 дней клиента.</p>
<p>Если же задан только один с параметров, тогда выборка будет за 30 дней клиента от выбранного параметра.</p>

<li><code>shops: int, list</code>
<p>Id магазина или список id.</p></li>
<li><code>name: str, list</code>
<p>Имя клиента или список имен.</p></li>
<li><code>loyalty_id: int, list</code>
<p>Іd клиента или список id.</p></li>
<li><code>cardno: str, list</code>
<p>Номер карты клиента или список номеров.</p></li>   
<li><code>type: str, {"loyalty_id", "cardno", "name"}, default: loyalty_id</code>
<p>Тип идентификатор клиента (id, номер карты или имя)</p></li>

<p><b>Returns:</b></p>
Возвращает объект DataFrame с результатами выборки.
<table>
<tr><td>loyalty_id</td><td>last_visit</td><td>spend</td><td>number_visits</td><td>shop_name1</td><td>...</td><td>shop_nameN</td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
<tr><td>...<td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
</table>   
<p>где первая колонка зависит от <code>type</code></p>