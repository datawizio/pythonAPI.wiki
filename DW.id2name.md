<h3>id2name &#8211; повертає імена категорій або товарів. </h3>
<p><b>Parameters:</b></p>
<ul>
<p><li><code>id_list: list [&#60;int&#62;, &#60;int&#62;, &#60;int&#62;, ...]</code></li></p>
<br/>
<p>Список id.</p>
<p><li><code>typ: str {'category', 'products'}, default: "category"</code></li></p>
<br/>
<p>Тип id (для категорій, чи товарів).</p>
</ul>
<p><b>Returns:</b></p>
<p>Повертає словник, де ключами є id, а значеннями - імена.</p>

````
       {'<category_id>': <category_name>
           ...
       }
       або
       {'<product_id>': <product_name>}