<h3>get_product &#8211; returns information about the product.</h3>
<p><i>Returns information about a product: name of the product, stock-keeping unit, bar-code, code of the category, units of measurement.</i.</p>
<p><b>Parameters:</b></p>
<p><code>products: int, list</code></p>   
<p>ID of the product or a list of ids</p>    
<p><b>Returns:</b></p>
<p>Returns the product or a list of products in the format</p>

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