<h3>id2name &#8211; возвращает имена категорий или товаров. </h3>
<p><b>Parameters:</b></p>
<ul>
<p><li><code>id_list: list [&#60;int&#62;, &#60;int&#62;, &#60;int&#62;, ...]</code></li></p>
<br/>
<p>Список id.</p>
<p><li><code>typ: str {'category', 'products'}, default: "category"</code></li></p>
<br/>
<p>Тип id (для категорий или товаров).</p>
</ul>
<p><b>Returns:</b></p>
<p>Возвращает словарь, где ключами является id, а значениями - имена.</p>

````
       {'<category_id>': <category_name>
           ...
       }
       или
       {'<product_id>': <product_name>}