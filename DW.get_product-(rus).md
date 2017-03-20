<h3>get_product &#8211; возвращает информацию о товаре.</h3>
<p><i>Возвращает информацию о товаре: название товара, штрих-код, код категории, единицы измерения.</i.</p>
<p><b>Parameters:</b></p>
<p><code>products: int, list</code></p>   
<p>ID товара или список id</p>    
<p><b>Returns:</b></p>
<p>Возвращает товар или список товаров в формате</p>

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