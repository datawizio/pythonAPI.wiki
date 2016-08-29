<h3>W.get_products_stock - возвращает информацию по остаткам товаров</h3>

<p><b>Parameters</b></p>  
<li><code>categories: int, list</code> 
<p>id категории или список с id, по которым будет делаться выборка</p></li>   
<li><code>products: int, list</code> 
<p>id товара или список с id, по которым будет делаться выборка</p></li>   
<li><code>shops: int, list</code> 
<p>id магазина или список с id, по которым будет делаться выборка</p></li>   
<li><code>date_from: datetime, str {%Y-%m-%d}</code> 
<p>начальная дата выборки</p></li>   
<li><code>date_to: datetime, str {%Y-%m-%d}</code> 
<p>конечная дата выборки.</p></li>  

Если заданный только `date_to`, выборка будет проводиться только `date_to`.
Если заданный только `date_from`, выборка буде проводиться начиная с `date_from`   
<li><code>by: str,</code>

<code>
        {<code>qty</code>: Количество товаров на остатке,
         <code>stock_value</code>: себестоимость товаров на остатке},
          default: "qty"   
</code>
<p>поле, по которому хотим получить результат выборки.</p></li>
<li><code>show: str,</code>`
```
                    {"name": <product_name> для названий колонок,
                     "id": <product_id> для названий колонок,
                     "both": <product_id>_
                     <product_name> для названий колонок,
                     default: "id" }
````
<p>тип имени колонок.</p></li>




<p><b>Returns</b></p>   
Возвращает объект DataFrame в формате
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
Вернуть данные стоимости товаров на остатке для товаров категорий  
с id `[68805, 69607]`, от `9-8-2015` до `9-9-2015` по магазинам  `[601, 641]`.
