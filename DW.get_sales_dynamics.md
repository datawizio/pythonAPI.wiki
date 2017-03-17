<h3>DW.get_sales_dynamics - повертає інформацію динаміки товарних акцій</h3>

<p><b>Parameters</b></p>  
<ul>
<li><code>sale_id: int, list</code><p>id акції, або список id</p></li>  
<li><code>shops: int, list</code><p>id магазину, або список з id по яких буде робитися вибірка</p></li>     
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p>початкова дата вибірки</p></li>     
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>кінцева дата вибірки</p></li> 

<p>Якщо проміжок<code> [date_from, date_to]</code> не заданий, то вибірка буде за останні 30 днів клієнта.</p>
<p>Якщо ж заданий тільки один з параметрів, то вибірка буде за 30 днів клієнта від вибраного параметра.</p>
    
<li><code>show: str, {"id", "name", "both", default="name"}</code><p> Тип назв колонок</p></li>  
</ul>   

`by: str`   

```        
          {'turnover': оборот,
           'receipts_qty': кількість чеків, 
            default="turnover"}
```   
Поле, по якому хочемо отримати результат вибірки   


<p><b>Returns</b></p>   
Повертає об’єкт DataFrame в форматі
<table>
<tr><td></td><td>Sale1</td><td>Sale2</td><td>Sale3</td><td>...</td><td>SaleN</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>
<tr><td>date</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td>&lt;by&gt;</td><td></td><td>&lt;by&gt;</td></tr>




</table>


<p><b>Examples</b></p>   

```
dw = datawiz.DW()
            dw.get_sales_dynamics(
                                date_from='2015-5-1',
                                date_to='2015-11-1',
                                by='receipts_qty', 
                                show='both'
				)
```
Повернути дані по кількості чеків для акцій, що проходили в період з `1-5-2015` до `1-11-2015`, для назв колонок використати ідентифікатор та ім`я акції