<h3>get_category &#8211;  повертає категорію або дерево категорій.</h3>
<p><i>Показує назву обраної категорії, список товарів, які до неї входять, а також батьківську та дочірню категорії.</i></p>
<p><b>Parameters:</b></p>
    
<p><code>category_id: int, default:None</code></p>
<p>id категорії, яку вибираємо. Якщо не заданий, береться категорія найвищого рівня.</p>
<p><b>Returns:</b></p>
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
<p><b>Example:</b></p>
<p><code>dw = datawiz.DW()</code></p>
<p><code>dw.get_category(51171)</code></p>
   
 