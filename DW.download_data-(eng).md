<h3>DW.download_data - starts downloading of a client's data</h3>

<p><b>Parameters</b></p>  
<li><code>path: str</code>
<p>Path where an archive with a user's data will be created. If it is not set, then the path to Datawiz library will be used.</p>


<p><b>Returns</b></p>   
Creates an archive with a user's data which includes shops, POS, cashiers, units of measurement, products, stock, prices and receipts.


<p><b>Examples</b></p>

```
dw = datawiz.DW()
dw.download_data(path='/home/user/data/')