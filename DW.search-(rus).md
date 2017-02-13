<h3>search &#8211; поиск по названиям категорий или товаров.</h3>
<p><b>Parameters:</b></p>
<p><li><code>query: str</code></p>
<p>Поисковый запрос.</p></li>
<p><li><code>level: int</code></p>
<p>фильтр по уровню категории (только для <code>by="category"</code>).</p></li>
<p><li><code>by: str, {"category", "product", "both",
                   default: "product"}</code></p>

<p>Поиск по категориям или по товарам. Если поисковый запрос не задан, возвращает все категории (для <code>by="category"</code>)</p></li>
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
   