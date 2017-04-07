### get_categories_sale &ndash; повертає дані обороту по категоріях.
_Повертає дані по продажах заданих категорій за вказаний період. Показує оборот товару за вказаний період, кількість проданого товару, залишок товару на складі, його собівартість. Результат групується по днях, тижнях, місяцях, роках._

**Parameters:**

* `categories: int,list` id категорії або список з id, по яких буде робитися вибірка.
Передавши параметр "sum" останнім елементом списку, отримаємо додаткову колонку "sum" з сумою відповідного показника.
* `shops: int,list` id магазину або список з id, по яких буде робитися вибірка.
* `weekday: int {понеділок - 0, неділя - 6}` день тижня, по якому буде робитися вибірка.
* `date_from: datetime, str {%Y-%m-%d}` початкова дата вибірки.
* `date_to: datetime, str {%Y-%m-%d}` кінцева дата вибірки.

_Якщо проміжок `[date_from, date_to]` не заданий, то вибірка буде за останні 30 днів клієнта._
_Якщо ж заданий тільки один з параметрів, то вибірка буде за 30 днів клієнта від вибраного параметра._

* `interval: str,{"days","months","weeks","years", default: "days" }`
залежно від параметра, результат буде згруповано по днях, тижнях, місяцях, або роках.
* `window:` к-сть днів, за яку потрібно рахувати показники оборотності та доступності.  {default: date_to - date_from (але не менше 30)}
* `by: str, list`

 `{"turnover"`: оборот,

 `"qty"`: кількість проданих товарів,

 `"profit"`: прибуток,

 `"sold_product_value"`: собівартість проданих товарів,

 `"receipts_qty"`: кількість чеків,

 `"turnover_rate"`: оборотність грошових одиниць,

 `"availability_stock"`: доступність залишків,

 `"availability_sale"`: доступність продажів,

 `default:"turnover"}`: поле або поля, по яких хочемо отримати результат вибірки.


* `show:str,`

````
{"name": category_name; для назв колонок,
"id";:category_id; для назв колонок,
"both"; :category_id2;_;category_name&#62;` для назв колонок,
` default:"name"`
````

* `view_type: raw, represent`
формат представлення таблиці.

**Returns:**
якщо `view_type: raw`, то формує наступну таблицю:
<table>
    <tr>
        <td></td>
        <td>date</td>
        <td>category</td>
        <td>qty</td>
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
    <tr>
        <td></td>
        <td>category 1</td>
        <td>category 2</td>
        <td>category N</td>
    </tr>
    <tr>
        <td>date 1</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
    <tr>
        <td>date 2</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
    <tr>
        <td>date N</td>
        <td>by</td>
        <td>by</td>
        <td>by</td>
    </tr>
</table>

  **Examples:**

<pre><code>dw = datawiz.DW()
dw.get_categories_sale(categories = [50599, 50600, "sum"],
						by='turnover',
						shops = [305, 306, 318, 321],
						date_from = datetime.date(2015, 8, 9),
						date_to = datetime.date(2015, 9, 9)
						interval = datawiz.WEEKS)
</code></pre>
Повертає дані обороту по категоріях з id [50599, 50600], з 9-8-2015 по 9-9-2015 по магазинах [305, 306, 318, 321], згруповані по тижнях.
