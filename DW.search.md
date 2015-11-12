<h3>search &#8211; пошук по назвах категорій або товарів.</h3>
<p><b>Parameters:</b></p>
<p><li><code>query: str</code></li></p>
<br/>
<p>Пошуковий запит.</p>
<p><li><code>by: str, {"category", "product",
                   default: "product"}</code></li></p>
<br/>
<p>Пошук по категоріям або по продуктам.</p>
<p><b>Returns:</b></p>
 Повертає список з результатами пошуку.
       
       [
           { <product_id>: <product_name> }
           { <product_id>: <product_name> }
           ...
       
       ]
       або
       [
           { <category_id>: <category_name> }
           { <category_id>: <category_name> }
           ...
       
       ]
   