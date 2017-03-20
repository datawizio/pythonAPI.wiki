<h3>name2id &#8211; returns identifier of categories or products.</h3>
</p><b>Parameters:</b></p>
<p><li><code>name_list: list [&#60;int&#62;, &#60;int&#62;, &#60;int&#62;, ...],</code></li></p>

<p>List of names.</p>
<p><li><code>typ: str ['category', 'products'], default: "category"</code></li></p>

<p>Type of names (for categories or products).</p>
<p><b>Returns:</b></p>
<p>Returns wordindex where names are keys and ids are values.</p>

       {'<category_name>': <category_id>
           ...
       }
       or
       {'<product_name>': <product_id>
       ...
       }