<h3>DW.get_parent - returns parent categories of a certain level.</h3>

<p><b>Parameters:</b></p>
<li><code>categories: int, list</code>
<p>id of the category or a list of categories.</p></li>
<li><code>level: int,default:1</code>
<p>level of the parent category.</p></li>


<p><b>Returns:</b></p>

Returns wordindex, where id of category is the key, and id of parent category is the value.   
`{
<category_id>: <parent_category_id>
...
}`


<p><b>Examples:</b></p>

```
dw = datawiz.DW() 
dw.get_parent([34555, 34556], level=2)
```
We have returned id of parent categories of 2nd level for categories 34555, 34556.