<h3>get_category &#8211;  returns the category or category tree.</h3>
<p><i>Returns for given category information such as: the name of category, the goods list, the parent and subsidiary categories.</i></p>
<p><b>Parameters:</b></p>
    
<p><code>categories: int,list, default:None</code></p>
<p>id category or categories list which we choose. If category not set, so default server gonna use the highest category level.</p>
<p><b>Returns:</b>   
returns category object or list of objects types </p>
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
   
 