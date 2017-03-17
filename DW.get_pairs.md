### get_pairs &#8211; повертає пари категорій або товарів.
_Повертає пари категорій та товарів, достовірність і підтримку кожної пари._

**Parameters:**

* `date_from: datetime` початкова дата періоду побудови пар.
* `date_to: datetime` кінцева дата періоду побудови пар.

_Якщо проміжок `[date_from, date_to]` не заданий, то вибірка буде за останні 30 днів клієнта._
_Якщо ж заданий тільки один з параметрів, то вибірка буде за 30 днів клієнта від вибраного параметра._

* `shops: int, list` id магазину або список магазинів.
* `hours: list [&#60;0...23&#62;, &#60;0...23&#62;, ...]` години.
* `week_day:  int&#60;0...6&#62;, default: "all"` день тижня.
* `product_id: int` id продукта.
* `category_id: int` id категорії.
* `price_from: int, defaul:0` ціна від.
* `price_to: int, default:10000` ціна до.
* `pair_by: str, ["category", "product"], default: "category"` побудова пар для категорій чи продуктів.
* `map: int, default: 1 ` на якому рівні рахувати супутні товари.
* `show: str, ['id', 'name', 'both'], default: 'id'` показувати id, ім’я або обидва параметри

**Returns:**

Повертає об’єкт DataFrame з результатами вибірки.
Для параметра show = "id".

<table>
    <tr>
        <td> 0 name</td>
        <td>1 name</td>
        <td>...</td>
        <td>N name</td>
        <td>&#60;data columns&#62;</td>
    </tr>
    <tr>
        <td>&#60;id&#62;</td>
        <td>&#60;id&#62;</td>
        <td>...</td>
        <td>&#60;id&#62;</td>
        <td>&#60;data&#62;</td>
    </tr>
</table>


Для параметра show = "both".

<table>
    <tr>
        <td>0 name</td>
        <td>0 name_name</td>
        <td>...</td>
        <td> N name</td>
        <td>N name_name</td>
        <td>&#60;data columns&#62;</td>
    </tr>
    <tr>
        <td>&#60;id&#62;</td>
        <td>&#60;name&#62;</td>
        <td>...</td>
        <td>&#60;id&#62;</td>
        <td>&#60;name&#62;</td>
        <td>&#60;data&#62;</td>
    </tr>
</table>

При pair_by = "category", функція будує пари для категорій (або категорії, указаної в category_id), pair_by = "product" - для товарів (або товару, вказаного в product_id).

**Examples:**

<pre><code>dw = datawiz.DW()
dw.get_pairs(date_from = datetime.date(2015, 10, 1),
<ul>date_to = datetime.date(2015, 10, 3),
category_id = 50601,
show = 'both')</ul></pre></code>
<p>В результаті отримали пари за період з 2015.10.1 по 2015.10.3 для категорії 50601, показали id та ім’я категорій.</p>