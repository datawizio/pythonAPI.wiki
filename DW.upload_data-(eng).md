<h3.DW.upload_data - starts the process of uploading of a client's data to the server </h3>

<p><b>Parameters</b></p>
<li><code>path: str</code>
<p>Path where an archive with a client's data is located</p></li>

Names of data files:   
<li><code>shops.csv</code> - shops  </li>
<li><code>cashiers.csv</code> - cashiers  </li>
<li><code>units.csv</code> - units of measurement  </li>  
<li><code>categories.csv</code> - categories of products    </li>
<li><code>clients.csv</code> - clients of loyalty program    </li> 
<li><code>terminals.csv</code> - terminals   </li>
<li><code>products.csv</code> - products  </li>
<li><code>receipts.csv</code> - receipts  </li>
<li><code>prices.csv</code> - prices for products   </li>
<li><code>inventory.csv</code> - inventory  </li>

<p><b>Returns</b></p>
Uploads data to the service 


<p><b>Examples</b></p>

```
dw = datawiz.DW()
dw.upload_data(path='/home/user/data/')