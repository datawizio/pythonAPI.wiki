### DW.get_loyalty_customer - возвращает данные по клиентам программы лояльности.

_Возвращает данные по клиентам программы лояльности._

####Parameters:
`date_from: datetime.date, str {%Y-%m-%d}` 
<p>Начальная дата выборки.</p>
`date_to: datetime.date, str {%Y-%m-%d}` 
<p>Конечная дата выборки.</p>
<p>Если промежуток <code>[date_from, date_to]</code> не задан, выборка будет за все время существования магазина.
Если же задан только один из параметров, то вместо другого будет использовано соответственно первый
или последний день существования магазина.</p>
`shops: int, list`
<p>Id магазина или список id.</p>
`name: str, list`
<p>Имя клиента или список имен.</p>
`loyalty_id: int, list`
<p>Іd клиента или список id.</p>
`cardno: str, list`
<p>Номер карты клиента или список номеров.</p>   
`type: str, {"loyalty_id", "cardno", "name"}, default: loyalty_id`   
<p>Тип идентификатор клиента (id, номер карты или имя)</p>

####Returns:
Возвращает объект DataFrame с результатами выборки.
<table>
<tr><td>loyalty_id</td><td>last_visit</td><td>spend</td><td>number_visits</td><td>shop_name1</td><td>...</td><td>shop_nameN</td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
<tr><td>...<td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
</table>   
<p>где первая колонка зависит от <code>type</code></p>