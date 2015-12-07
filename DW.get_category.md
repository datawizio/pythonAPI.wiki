<h3>get_category &#8211;  повертає категорію або дерево категорій.</h3>
<p><i>Показує назву обраної категорії, список товарів, які до неї входять, а також батьківську та дочірню категорії.</i></p>
<p><b>Parameters:</b></p>
    
<p><code>categories: int,list, default:None</code></p>
<p>id категорії, або список категорій, які вибираємо. Якщо не задано, береться категорія найвищого рівня.</p>
<p><b>Returns:</b>   
Повертає об’єкт категорії, або список об’єктів виду</p>
```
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
```
<p><b>Example:</b></p>
<pre><code>dw = datawiz.DW()
dw.get_category(categories = [51171, 51172])</code></pre>
   
 