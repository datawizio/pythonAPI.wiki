<h3> get_category &#8211;  Повертає категорію або дерево категорій.</h3>
<p><i>Показує назву обраної категорії, список товарів, які до неї входять, а також батьківську та дочірню категорії.</i></p>
<p><b>Parameters:</b></p>
    
<p><code>category_id: int, default:None</code></p>
<p>id категорії, яку вибираємо. Якщо не заданий, береться категорія найвищого рівня.</p>
<p><b>Returns:</b></p>
<p><code>{
          "children": [{&#60;child_category_id&#62;: &#60;child_category_name&#62;}</code>
             <p><code> ...</code>
              ],
<p><code>"category_id": &#60;category_id &gt;,</code>
<p><code>"category_name": &#60;category_name&#62;,</code>
<p><code>"products": [</code>
<p><code>{&#60;product_id&#62;: &#60;product_name&#62;}</code>
<p><code>  ... ],</code>
<p><code> "parent_category_id": &#60;parent_category_id&#62;</code>
<p><code> "parent_category_name": &#60;parent_category_name&#62;}</code></p>
<p><b>Example:</b></p>
<p><code>dw = datawiz.DW()</code></p>
<p><code>dw.get_category(51171)</code></p>
   
 