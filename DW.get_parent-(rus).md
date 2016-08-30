<h3>**DW.get_parent** - возвращает родительские категории определенного уровня.</h3>

<p><b>Parameters:</b></p>
<li><code>categories: int, list</code>
<p>id категории или список категорий.</p></li>

<li><code>level: int,default:1</code>
<p>уровень родительской категории.</p></li>


<p><b>Returns:</b></p>

Возвращает словарь, где ключами являются id категории, а значениями - id родительской категории.
`{
<category_id>: <parent_category_id>
...
}`


<p><b>Examples:</b></p>
```
dw = datawiz.DW() 
dw.get_parent([34555, 34556], level=2)
```
Получили id родительских категорий 2-го уровня для категорий 34555, 34556.