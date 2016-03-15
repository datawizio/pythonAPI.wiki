<h3>name2id &#8211; returns inditificatore of category or goods.</h3>
</p><b>Parameters:</b></p>
<p><li><code>name_list: list [&#60;int&#62;, &#60;int&#62;, &#60;int&#62;, ...],</code></li></p>

<p>name list.</p>
<p><li><code>typ: str ['category', 'products'], default: "category"</code></li></p>

<p>Names type (for categories or goods).</p>
<p><b>Returns:</b></p>
<p>Returns dictionary where the name is keys, the meaning is id.</p>
       {'<category_name>': <category_id>
           ...
       }
       or
       {'<product_name>': <product_id>
       ...
       }