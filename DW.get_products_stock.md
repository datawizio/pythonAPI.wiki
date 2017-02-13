<h3>DW.get_products_stock - повертає інформацію по залишках товарів.</h3>

**Parameters**
* `categories: int, list` id категорії або список з id, по яких буде робитися вибірка

* `products: int, list` id товару або список з id, по яких буде робитися вибірка

* `shops: int, list` id магазину або список з id, по яких буде робитися вибірка

* `date_from: datetime, str {%Y-%m-%d}` початкова дата вибірки

* `date_to: datetime, str {%Y-%m-%d}` кінцева дата вибірки.

Якщо заданий тільки `date_to`, вибірка буде проводитись за період `date_to` - 30 : `date_to`.
Якщо заданий тільки `date_from`, вибірка буде проводитися за період `date_from`: `date_from` + 30.
Якщо не задані - дані за останній 30 днів клієнта.

`by: str, list`
```
        {'stock_qty': Кількість товарів на залишку,
         'stock_value': собівартість товарів на залишку},
          default: "stock_qty"   
```
<p>поле або поля, по яких хочемо отримати результат вибірки.</p>
`show: str,`
```
                    {"name": <product_name> для назв колонок,
                     "id": <product_id> для назв колонок,
                     "both": <product_id>_
                     <product_name> для назв колонок,
                     default: "id" }
```
тип імені колонок.

`view_type: raw, represent`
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
<tr><td></td><td>product1</td><td>product2</td><td>...productN</td></tr>
<tr><td>date1</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>date2</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>...</td></tr>
<tr><td>dateN</td><td>by</td><td>by</td><td>by</td></tr>



</table>


<p><b>Examples</b></p>
```
dw = datawiz.DW()
            dw.get_products_stock(categories = [68805, 69607], by='stock_value',
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
<p>Повертає дані вартості товарів на залишку для товарів категорій  </p>
з id `[68805, 69607]`, від `9-8-2015` до `9-9-2015` по магазинах  `[601, 641]`.

