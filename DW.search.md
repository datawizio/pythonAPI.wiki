<h3>search &#8211; пошук по назвах категорій або товарів.</h3>
<p><b>Parameters:</b></p>
       query: str
<p>Пошуковий запит.</p>
       
       by: str, {"category", "product",
                   default: "product"}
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
   