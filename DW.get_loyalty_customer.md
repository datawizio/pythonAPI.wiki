<h3>DW.get_loyalty_customer - повертає дані по клієнтах програми лояльності.</h3>

_Повертає дані по клієнтах програми лояльності._

<p><b>Parameters:</b></p>
<ul>
<li><code>date_from: datetime.date, str {%Y-%m-%d}</code><p>Початкова дата вибірки.</p></li>
<li><code>date_to: datetime.date, str {%Y-%m-%d}</code><p>Кінцева дата вибірки.</p></li>
</ul>
<p>Якщо проміжок <code>[date_from, date_to]</code> не заданий, вибірка буде за весь час існування магазину.
Якщо ж заданий тільки один з параметрів, то замість іншого буде використанно перший
або останій день відповідно існування магазину.</p>
<ul>
<li><code>shops: int, list<</code><p>Id магазину або список id.</p></li>
<li><code>name: str, list</code><p>Ім’я клієнта або список імен.</p></li>
<li><code>loyalty_id: int, list</code><p>Іd клієнта або список id.</p></li>
<li><code>cardno: str, list</code><p>Номер карти клієнта або список номерів.</p></li>  
<li><code>type: str, {"loyalty_id", "cardno", "name"}, default: loyalty_id</code><p>Тип ідентифікатора клієнта (id, номер карти, або ім’я)</p></li>
</ul>
<p><b>Returns:</b></p>
Повертає об’єкт DataFrame з результатами вибірки.
<table>
<tr><td>loyalty_id</td><td>last_visit</td><td>spend</td><td>number_visits</td><td>shop_name1</td><td>...</td><td>shop_nameN</td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
<tr><td>...<td></tr>
<tr><td>&lt;loyalty_id&gt;</td><td>&lt;last_visit&gt;</td><td>&lt;spend&gt;</td><td>&lt;number_visits_total&gt;</td><td>&lt;number_visits&gt;</td><td> </td><td>&lt;number_visits&gt;</td></tr>
</table>   
<p>де перша колонка залежить від <code>type</code>.</p>