<h3>DW.get_categories_stock - повертає інформацію по залишкам категорій товарів.</h3>

<p><b>Parameters</b></p> 
<ul>
<li><code>categories: int, list</code><p>id категорії або список з id, по яких буде робитися вибірка</p></li>
<li><code>shops: int, list</code><p>id магазину або список з id, по яких буде робитися вибірка</p></li>
<li><code>date_from: datetime, str {%Y-%m-%d}</code><p>початкова дата вибірки</p></li>
<li><code>date_to: datetime, str {%Y-%m-%d}</code><p>кінцева дата вибірки.</p></li>
</ul>

Якщо заданий тільки `date_to`, вибірка буде проводитись за період `date_to` - 30 : `date_to`.
Якщо заданий тільки `date_from`, вибірка буде проводитися за період `date_from`: `date_from` + 30.
Якщо не задані - дані за останній 30 днів клієнта.

`by: str, list`
```
        {'stock_qty': Кількість товарів на залишку,
         'stock_value': собівартість товарів на залишку},
          default: "stock_qty"   
```
поле або поля, по яких хочемо отримати результат вибірки.   
`show: str,`
```
                    {"name": <category_name> для назв колонок,
                     "id": <category_id> для назв колонок,
                     "both": <category_id>_
                     <category_name> для назв колонок,
                     default: "id" }
```
тип імені колонок

<p><li><code>view_type: raw, represent</code></li></p>
формат представлення таблиці.


**Returns:**
якщо `view_type: raw`, то формує наступну таблицю:
<table>
    <tr>
        <td></td>
        <td>date</td>
        <td>product</td>
        <td>stock_qty</td>
        <td>...N</td>
    </tr>
    <tr>
        <td>1</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
    <tr>
        <td>2</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
    <tr>
        <td>...N</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
 </tr>
</table>

якщо `view_type: represent`, то формує таку таблицю:
<table>
<tr><td></td><td>category1</td><td>category2</td><td>...categoryN</td></tr>
<tr><td>date1</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>date2</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>...</td></tr>
<tr><td>dateN</td><td>by</td><td>by</td><td>by</td></tr>



</table>


<p><b>Examples</b></p>

```

dw = datawiz.DW()
            dw.get_categories_stock(categories = [68805, 69607], by='stock_value',
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Повернути дані вартості товарів на залишку для категорій   
з id `[68805, 69607]`, від `9-8-2015` до `9-9-2015` по магазинах  `[601, 641]`.