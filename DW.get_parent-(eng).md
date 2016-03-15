### **DW.get_parent** - returns parent categories to certain level.

**Parameters:**
* `categories: int, list`
<p>id categoriy or list of categories.</p>

* `level: int,default:1`
<p>level parent category.</p>


**Returns:**

Returns dictionary where the keys is id catecories, meaning - id parent category.
`{
<category_id>: <parent_category_id>
...
}`


**Examples:**
```
dw = datawiz.DW() 
dw.get_parent([34555, 34556], level=2)
```
Gets id parent categories 2 level for categories 34555, 34556.