<h3>search &#8211; searching by names of categories or products.</h3>
<p><b>Parameters:</b></p>
<p><li><code>query: str</code></p>
<p>Search query.</p></li>
<p><li><code>level: int</code></p>
<p>filter by level (only when <code>by="category"</code> chosen).</p></li>
<p><li><code>by: str, {"category", "product", "both",
                   default: "product"}</code></p>

<p>Searching by categories or by products. If search query is empty, then returns all categories (only when <code>by="category"</code> chosen)</p></li>
<p><b>Returns:</b></p>
 Returns a list with searching results.
       
       [
           { <product_id>: <product_name> }
           { <product_id>: <product_name> }
           ...
       
       ]
       or
       [
           { <category_id>: <category_name> }
           { <category_id>: <category_name> }
           ...
       
       ]
   