<h3>get_category &#8211;  returns a category or a category tree.</h3>
<p><i>Shows the name of a chosen category, list of products belonging to it, and also parent and child category.</i></p>
<p><b>Parameters:</b></p>
    
<p><code>categories: int,list, default:None</code></p>
<p>id of the category or a list of chosen categories. If it is not set, then the category of the highest level will be used.</p>
<p><b>Returns:</b>   
returns object of the category or a list of object of a certain type</p>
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
   
 