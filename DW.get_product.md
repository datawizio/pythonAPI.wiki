<h3>get_product &#8211; повертає інформацію про товар.</h3>
<p><i>Повертає інформацію про товар: назву товару, штрих-код, код категорії, одиниці вимірювання.</i.</p>
<p><b>Parameters:</b></p>
<p><code>products: int, list</code></p>   
<p>ID товару, або список id</p>    
<p><b>Returns:</b></p>
<p>Повертає товар, або список товарів в форматі</p>
      
````
 {   "category_id": <category_id>,
           "category_name": <category_name>,
           "identifier": <product_identifier>,
           "product_id": <product_id>,
           "product_name": <product_name>,
           "unit_id": <unit_id>,
           "unit_name": <unit_name>
       }
````
<p><b>Examples:</b></p>
<pre><code>dw = datawiz.DW()
dw.get_product(products=[745645, 665765])<code></pre>