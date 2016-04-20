### DW.get_loyalty_customer - returns data about clients of loyalty program.

_Returns data about clients of loyalty program._

####Parameters:
`date_from: datetime.date, str {%Y-%m-%d}` 
<p>Starting date of the selection.</p>
`date_to: datetime.date, str {%Y-%m-%d}` 
<p>Ending date of the selection.</p>
<p>If the interval <code>[date_from, date_to]</code> has not been set, all the time of the shop existence will be used for the selection. If only one parameter has been set, then the first or the last day of shop existence will be used correspondingly.</p>
`shops: int, list`
<p>Id of the shop or a list of ids.</p>
`name: str, list`
<p>Name of the client or a list of names.</p>
`loyalty_id: int, list`
<p>Іd of the client or a list of ids.</p>
`cardno: str, list`
<p>Number of the client's card or a list of numbers.</p>   
`type: str, {"loyalty_id", "cardno", "name"}, default: loyalty_id`   
<p>Type of identifier of a client (id, card number or name)</p>

####Returns:
Returns object 'DataFrame' with results of the selection.
<table>
<tr><td>loyalty_id</td><td>last_visit</td><td>spend</td><td>number_visits</td><td>shop_name1</td><td>...</td><td>shop_nameN</td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
<tr><td>...<td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
</table>   
<p>where the first column depends on <code>type</code>.</p>