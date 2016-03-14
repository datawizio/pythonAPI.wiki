<h3>get_category &#8211;  returns the category or category tree.</h3>
<p><i>Shows the name of category, goods list that it includes, parent and subsidiary categories.</i></p>
<p><b>Parameters:</b></p>
    
<p><code>categories: int,list, default:None</code></p>
<p>id categories or category list that it is to choose. If it is unknown will be used the highest level category.</p>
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
   
 