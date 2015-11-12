<h3>get_product &#8211; повертає інформацію про.</h3>
<p><i>Повертає інформацію про товар: назву товару, артикул, штрих-код, код категорії, одиниці вимірювання.</i.</p>
<p><b>Parameters:</b></p>
<p><code>product_id: int</code></p>    
<p><b>Returns:</b></p>
<p>Повертає словник в форматі json.</p>
<ul>{   <p>"category_id": &#60;category_id&#62;,</p>
<p>"category_name": &#60;category_name&#62,</p>
<p>"identifier": &#60;product_identifier&#62;,</p>
<p>"product_id": &#60;product_id&#62;,</p>
<p>"product_name":&#60;product_name&#62;,</p>
<p>"unit_id": &#60;unit_id&#62;,</p>
<p>"unit_name": &#60;unit_name&#62;</p>
 <p>}</p>
</ul> 
<p><b>Examples:</b></p>
<p>dw = datawiz.DW()</p>
<p>dw.get_product(2280001)</p>