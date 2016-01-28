##DW.get_categories_stock - возвращает информацию по остаткам категорий товаров

####<b>Parameters</b>   
`categories: int, list`   
 id категории или список с id, по которым будет делаться выборка
`shops: int, list`   
id магазина или список с id, по которым будет делаться выборка
`date_from: datetime, str {%Y-%m-%d}`   
начальная дата выборки   
`date_to: datetime, str {%Y-%m-%d}`   
конечная дата выборки   

Если задан только `date_to`, выборка будет проводиться только для `date_to`   
Если задан только `date_from`, выборка будет проводиться начиная с `date_from`   
`by: str,`
```
        {'qty': Количество товаров на остатке,
         'stock_value': себестоимость товаров на остатке},
          default: "qty"   
```
поле, по которому хотим получить результат выборки.   
`show: str,`
```
                    {"name": <category_name> для названий колонок,
                     "id": <category_id> для названий колонок,
                     "both": <category_id>_
                     <category_name> для названий колонок,
                     default: "id" }
```
тип имени колонок




####<b>Returns</b>   
Возвращает объект DataFrame в формате
<table>
<tr><td></td><td>category1</td><td>category2</td><td>...categoryN</td></tr>
<tr><td>date1</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>date2</td><td>by</td><td>by</td><td>by</td></tr>
<tr><td>...</td></tr>
<tr><td>dateN</td><td>by</td><td>by</td><td>by</td></tr>



</table>


####<b>Examples</b>   
```
dw = datawiz.DW()
            dw.get_categories_stock(categories = [68805, 69607], by='stock_value',
				shops = [601, 641],
				date_from = datetime.date(2015, 8, 9),
				date_to = datetime.date(2015, 9, 9),
				)
```
Вернуть данные стоимости товаров на остатке для категорий   
с id `[68805, 69607]`, от `9-8-2015` до `9-9-2015` по магазинам  `[601, 641]`,