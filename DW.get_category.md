### get_category &#8211;  повертає категорію або дерево категорій.

_Показує назву обраної категорії, список товарів, які до неї входять, а також батьківську та дочірню категорії._

**Parameters:**
    
`categories: int,list, default:None`

id категорії, або список категорій, які вибираємо. Якщо не задано, береться категорія найвищого рівня.

**Returns:**

повертає об’єкт категорії, або список об’єктів виду

````

       {
           "children": [
               {<child_category_id>: <child_category_name>}
               ...
               ],
           "category_id": <category_id>,
           "category_name": <category_name>,
           "products": [
               {<product_id>: <product_name>}
               ...
               ],
           "parent_category_id": <parent_category_id>
           "parent_category_name": <parent_category_name>
       }   
````

**Example:**

````

dw = datawiz.DW()
dw.get_category(categories = [51171, 51172])
   
 ````