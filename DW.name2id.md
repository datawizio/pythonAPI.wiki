<h3>name2id &#8211; повертає ідентифікатор категорій або товарів.</h3>
</p><b>Parameters:</b></p>

       name_list: list [<int>, <int>, <int>, ...]
       Список імен
       typ: str ['category', 'products'], default: "category"
       Тип імен (для категорій, чи продуктів)
<p><b>Returns:</b></p>
<p>Повертає словник, де ключами є імена, а значеннями id</p>
       {'<category_name>': <category_id>
           ...
       }
       або
       {'<product_name>': <product_id>
       ...
       }