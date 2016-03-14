<h3>get_product &#8211; returns information about good.</h3>
<p><i>Returns information about good: goods name, identifier, category code, Повертає інформацію про товар: назву товару, штрих-код, код категорії, unit of measurement.</i.</p>
<p><b>Parameters:</b></p>
<p><code>products: int, list</code></p>   
<p>ID good or list id</p>    
<p><b>Returns:</b></p>
<p>Returns good or list of goods in format</p>
       {   "category_id": <category_id>,
           "category_name": <category_name>,
           "identifier": <product_identifier>,
           "product_id": <product_id>,
           "product_name": <product_name>,
           "unit_id": <unit_id>,
           "unit_name": <unit_name>
       }
<p><b>Examples:</b></p>
<pre><code>dw = datawiz.DW()
dw.get_product(products=[745645, 665765])<code></pre>