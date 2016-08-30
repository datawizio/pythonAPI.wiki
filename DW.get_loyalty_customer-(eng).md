<h3>DW.get_loyalty_customer - returns data about clients of loyalty program.</h3>

_Returns data about clients of loyalty program._

<b><p>Parameters:</b></p>
<li><code>date_from: datetime.date, str {%Y-%m-%d}</code>
<p>Starting date of selection.</p></li>
<li><code>date_to: datetime.date, str {%Y-%m-%d}</code>
<p>Ending date of selection.</p></li>
<p>If the interval <code>[date_from, date_to]</code> has not been set, all the time of the shop existence will be used for selection. If only one parameter has been set, then the first or the last day of shop existence will be used correspondingly.</p>
<li><code>shops: int, list</code>
<p>Id of the shop or a list of ids.</p></li>
<li><code>name: str, list</code>
<p>Name of the client or a list of names.</p></li>
<li><code>loyalty_id: int, list</code>
<p>Іd of the client or a list of ids.</p></li>
<li><code>cardno: str, list</code>
<p>Number of the client's card or a list of numbers.</p></li>   
<li><code>type: str, {"loyalty_id", "cardno", "name"}, default: loyalty_id</code>
<p>Type of identifier of a client (id, card number or name)</p></li>

<p><b>Returns:</b></p>
Returns object 'DataFrame' with selection results.
<table>
<tr><td>loyalty_id</td><td>last_visit</td><td>spend</td><td>number_visits</td><td>shop_name1</td><td>...</td><td>shop_nameN</td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
<tr><td>...<td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
</table>   
<p>where the first column depends on <code>type</code>.</p>