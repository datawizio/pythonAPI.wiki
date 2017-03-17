<h3>DW.get_parent - повертає батьківські категорії певного рівня.</h3>

<p><b>Parameters:</b></p>
<ul>
<li><code>categories: int, list</code><p>id категорії або список категорій.</p></li>
<li><code>level: int,default:1</code><p>рівень батьківської категорії.</p></li>
</ul>

<p><b>Returns:</b></p>

Повертає словник, де ключами є id категорії, а значеннями - id батьківської категорії.   
`{
<category_id>: <parent_category_id>
...
}`


<p><b>Examples:</b></p>

```
dw = datawiz.DW() 
dw.get_parent([34555, 34556], level=2)
```

Отримали id батьківських категорій 2-го рівня для категорій 34555, 34556.