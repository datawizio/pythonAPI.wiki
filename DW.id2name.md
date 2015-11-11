<h3>id2name &#8211; Повертає імена категорій або продуктів </h3>
<p><b>Parameters:</b></p>

       id_list: list [<int>, <int>, <int>, ...]
       Список id
       typ: str {'category', 'products'}, default: "category"
       Тип id (для категорій, чи продуктів)
       
<p><b>Returns:</b></p>
<p>Повертає словник, де ключами є id, а значеннями імена.</p>
       {'<category_id>': <category_name>
           ...
       }
       або
       {'<product_id>': <product_name>}