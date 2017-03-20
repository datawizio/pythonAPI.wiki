<h3>get_receipt &#8211; returns information about the receipt.</h3>
<p><i> Shows the list of products in the receipt, name and cost of every product, total cost of purchasing and time of its making.</i></p>
<p><b>Parameters:</b></p>
<p><code>receipt_id: int</code></p>
<p><b>Returns:</b></p>
<p>Returns wordindex in the format 'json'.</p>
 <pre><code>
{
     "date": &#60;receipt_date&#62;,
          "cartitems": [{
                         "product_id": &#60;product_id&#62,
                         "product_name": &#60;product_name&#62;,
                         "price": &#60;price&#62;,
                         "qty":&#60;qty&#62;,
                         "category_id":&#60;category_id&#62;,
                         "category_name":&#60;category_name&#62;
                         }],
        "total_price":&#60;total_price&#62;,
        "receipt_id":&#60;receipt_id&#62;,
        "loyalty_id":&#60;loyalty_id&#62;
 }</code></pre>
<p><b>Examples:</b></p>

````
          dw = datawiz.DW()
          dw.get_receipt(19623631)