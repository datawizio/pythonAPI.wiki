<h3>id2name &#8211; returns names of categories or goods. </h3>
<p><b>Parameters:</b></p>
<ul>
<p><li><code>id_list: list [&#60;int&#62;, &#60;int&#62;, &#60;int&#62;, ...]</code></li></p>
<br/>
<p>List id.</p>
<p><li><code>typ: str {'category', 'products'}, default: "category"</code></li></p>
<br/>
<p>Type id (for category or goods).</p>
</ul>
<p><b>Returns:</b></p>
<p>Returns dictionary where keys are id, meaning - name.</p>
       {'<category_id>': <category_name>
           ...
       }
       or
       {'<product_id>': <product_name>}