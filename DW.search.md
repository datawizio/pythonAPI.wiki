<h3>search &#8211; пошук по назвах категорій або товарів.</h3>
<p><b>Parameters:</b></p>
<p><li><code>query: str</code></p>
<p>Пошуковий запит.</p></li>
<p><li><code>level: int</code></p>
<p>фільтрування по рівню категорії (тільки для <code>by="category"</code>).</p></li>
<p><li><code>by: str, {"category", "product", "both",
                   default: "product"}</code></p>

<p>Пошук по категоріях або по товарах. Якщо пошуковий запит не заданий, будуть повернені всі категорії (у випадку коли <code>by=category</code>)</p></li>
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
   