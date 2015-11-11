get_pairs(self, **kwargs)
 Parameters:
 |      ------------
 |      date_from: datetime
 |      Початкова дата періоду побудови пар
 |      date_to: datetime
 |      Кінцева дата періоду побудови пар
 |      shops: int, list
 |      id магазину або список магазинів
 |      hours: list [<0...23>, <0...23>, ...]
 |      Години
 |      week_day:  int<0...6>, default: "all"
 |      День тижня
 |      product_id: int
 |      id продукта
 |      category_id: int
 |      id категорії
 |      price_from: int, defaul: 0
 |      Ціна від
 |      price_to: int, default: 10000
 |      Ціна до
 |      pair_by: str, ["category", "product"], default: "category"
 |      Побудова пар для категорій чи продуктів
 |      map: int, default: 1
 |      на якому рівні рахувати супутні товари
 |      show: str, ['id', 'name', 'both'], default: 'id'
 |      Показувати id, ім’я, або обидва параметри
 |      
 |      Returns
 |      ------------
 |      Повертає об’єкт DataFrame з результатами вибірки
 |      Для параметра show = "id"
 |      
 |          ------------------------------------------
 |          0name | 1name |...| Nname | <data columns> |
 |          -------------------------------------------
 |          <id> | <id>  |...| <id>  |     <data>     |
 |      
 |          ...
 |      Для параметра show = "both"
 |      
 |          ------------------------------------------
 |          0name | 0name_name |...| Nname | Nname_name | <data_columns> |
 |          -------------------------------------------
 |          <id> |    <name>  |...| <id>  |  <name>    |   <data>       |
 |      
 |      При pair_by = "category", функція будує пари для категорій (або категорії, указаної в category_id),
 |      pair_by = "product" - для продуктів (або продукта, указаного в product_id).
 |      
 |      Examples
 |      ------------
 |      dw = datawiz.DW()
 |      dw.get_pairs(date_from = datetime.date(2015, 10, 1),
 |                  date_to = datetime.date(2015, 10, 3),
 |                  category_id = 50601,
 |                  show = 'both')
 |      Побудувати пари за період 2015, 10, 1 - 2015, 10, 3 для категорії 50601,
 |      показати id та ім’я категорій