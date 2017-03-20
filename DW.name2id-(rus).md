<h3>name2id &#8211; возвращает идентификатор категорий или товаров.</h3>
</p><b>Parameters:</b></p>
<p><li><code>name_list: list [&#60;int&#62;, &#60;int&#62;, &#60;int&#62;, ...],</code></li></p>

<p>Список имен.</p>
<p><li><code>typ: str ['category', 'products'], default: "category"</code></li></p>

<p>Тип имен (для категорий или товаров).</p>
<p><b>Returns:</b></p>
<p>Возвращает словарь где ключами являются имена, а значениями id.</p>

````
       {'<category_name>': <category_id>
           ...
       }
       или
       {'<product_name>': <product_id>
       ...
       }