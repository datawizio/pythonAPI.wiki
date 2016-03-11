### DW.get_loyalty_customer - return data for client loyalty programs.

_Return data for client loyalty programs._

####Parameters:
`date_from: datetime.date, str {%Y-%m-%d}` 
<p>Start date sample.</p>
`date_to: datetime.date, str {%Y-%m-%d}` 
<p>Final date of sampling.</p>
<p>If interval <code>[date_from, date_to]</code> is not set, the sample will be for all time of existence the store.
If set only one of parameters, instead of the other will use the first
or the last day of existence  store.</p>
`shops: int, list`
<p>Id shop or list id.</p>
`name: str, list`
<p>Client name or list of names.</p>
`loyalty_id: int, list`
<p>Іd client or list id.</p>
`cardno: str, list`
<p>Client card number or list of numbers.</p>   
`type: str, {"loyalty_id", "cardno", "name"}, default: loyalty_id`   
<p>Type client identifier (id, card number, or name)</p>

####Returns:
Returns object DataFrame with sample results.
<table>
<tr><td>loyalty_id</td><td>last_visit</td><td>spend</td><td>number_visits</td><td>shop_name1</td><td>...</td><td>shop_nameN</td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
<tr><td>...<td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
</table>   
<p>where the first column depends on <code>type</code>.</p>