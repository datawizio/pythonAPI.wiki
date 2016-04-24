### **DW.get_parent** - returns parent categories of a certain level.

**Parameters:**
* `categories: int, list`
<p>id of the category or a list of categories.</p>

* `level: int,default:1`
<p>level of the parent category.</p>


**Returns:**

Returns wordindex, where id of category is the key, and id of parent category is the value.   
`{
<category_id>: <parent_category_id>
...
}`


**Examples:**
```
dw = datawiz.DW() 
dw.get_parent([34555, 34556], level=2)
```
We have returned id of parent categories of 2nd level for categories 34555, 34556.