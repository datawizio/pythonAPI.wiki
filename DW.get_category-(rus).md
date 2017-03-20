<h3>get_category &#8211;  возвращает категорию или дерево категорий.</h3>
<p><i>Показывает название выбранной категории, список товаров, которые в нее входят, а также родительскую и дочернюю категории.</i></p>
<p><b>Parameters:</b></p>
    
<p><code>categories: int,list, default:None</code></p>
<p>id категории, или список категорий, которые выбираем. Если не задано, берется категория высшего уровня.</p>
<p><b>Returns:</b>   
возвращает объект категории или список объектов вида</p>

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
   
 