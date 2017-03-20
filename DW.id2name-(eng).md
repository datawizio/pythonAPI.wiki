<h3>id2name &#8211; returns names of categories or products. </h3>
<p><b>Parameters:</b></p>
<ul>
<p><li><code>id_list: list [&#60;int&#62;, &#60;int&#62;, &#60;int&#62;, ...]</code></li></p>
<br/>
<p>List of ids.</p>
<p><li><code>typ: str {'category', 'products'}, default: "category"</code></li></p>
<br/>
<p>Type of id (for categories or products).</p>
</ul>
<p><b>Returns:</b></p>
<p>Returns wordindex where keys are ids and values are names.</p>

       {'<category_id>': <category_name>
           ...
       }
       or
       {'<product_id>': <product_name>}