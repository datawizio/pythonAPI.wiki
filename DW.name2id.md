<h3>name2id &#8211; Повертає ідентифікатор категорій або товарів.</h3>
<p><b>Parameters:</b></p>
<p><li><code>name_list: list [&#60;int&#62;, &#60;int&#62;, &#60;int&#62;, ...],</code></li></p>

<p>Список імен.</p>
<p><li><code>typ: str ['category', 'products'], default: "category"</code></li></p>

<p>Тип імен (для категорій або імен).</p>
<p><b>Returns:</b></p>
<p>Повертає словник, в якому ключами є імена, а значеннями - id.</p>

````
       {'<category_name>': <category_id>
           ...
       }
       або
       {'<product_name>': <product_id>
       ...
       }