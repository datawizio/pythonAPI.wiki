 get_category(self, category_id=None)
 |      Parameters:
 |      ------------
 |      category_id: int, default: None
 |      id категорії, яку вибираємо. Якщо не заданий, береться категорія найвищого рівня
 |      
 |      Returns
 |      ------------
 |      {
 |          "children": [
 |              {<child_category_id>: <child_category_name>}
 |              ...
 |              ],
 |          "category_id": <category_id>,
 |          "category_name": <category_name>,
 |          "products": [
 |              {<product_id>: <product_name>}
 |              ...
 |              ],
 |          "parent_category_id": <parent_category_id>
 |          "parent_category_name": <parent_category_name>
 |      }
 |      
 |      
 |      Examples
 |      -----------
 |      dw = datawiz.DW()
 |      dw.get_category(51171)
 |  
 |  get_client_info(self)
 |      Returns
 |      ----------
 |      Повертає інформацію про клієнта
 |      {
 |          "shops": [
 |                      {"<shop_id>": "<shop_name>"},
 |                      ...
 |                   ],
 |          "name": <client_name>,
 |          "date_from": <date_from>,
 |          "date_to": <date_to>
 |      }