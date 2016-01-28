##DW.get_products_stock - возвращает информацию по остаткам товаров

####<b>Parameters</b>   
`categories: int, list`   
   id категории, или список с id по которым будет делаться выборка 
    `products: int, list`   
   id продукта или список с id по которым будет делаться выборка
     `shops: int, list`   
id магазина или список с id по которым будет делаться выборка  
 `date_from: datetime, str {%Y-%m-%d}`   
начальная дата виборки   
`date_to: datetime, str {%Y-%m-%d}`   
конечная дата виборки   

Если заданный только `date_to`, выборка будет проводиться только `date_to`   
Если заданный только `date_from`, выборка буде проводиться начиная с `date_from`   
`by: str,`
```
        {'qty': Количество товаров на остатке,
         'stock_value': себестоимость товаров на остатке},
          default: "qty"   
```
поле, по которому хотим получить результат выборки.
`show: str,`
```
                    {"name": <product_name> для названий колонок,
                     "id": <product_id> для названий колонок,
                     "both": <product_id>_
                     <product_name> для названий колонок,
                     default: "id" }
```
тип имени колонок




####<b>Returns</b>   
Возвращает объект DataFrame в формате
<table>
<tr><td></td><td>product1</td><td>product2</td><td>...productN</td></tr>
<tr><td>date1</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>date2</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>...</td></tr>
<tr><td>dateN</td><td>by</td><td>by</td><td>by</td></tr>



</table>


####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_products_stock(categories = [68805, 69607], by='stock_value',
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Вернуть данные стоимости товаров на остатке для товаров категорий  
с id `[68805, 69607]`, от `9-8-2015` до `9-9-2015` по магазинам  `[601, 641]`,
