<h3>search &#8211; поиск по названиям категорий или товаров.</h3>
<p><b>Parameters:</b></p>
<p><li><code>query: str</code></p>
<p>Поисковый запрос.</p></li>
<p><li><code>by: str, {"category", "product",
                   default: "product"}</code></p>

<p>Поиск по категориям или по товарам.</p></li>
<p><b>Returns:</b></p>
 Возвращает список с результатами поиска.
       
       [
           { <product_id>: <product_name> }
           { <product_id>: <product_name> }
           ...
       
       ]
       или
       [
           { <category_id>: <category_name> }
           { <category_id>: <category_name> }
           ...
       
       ]
   