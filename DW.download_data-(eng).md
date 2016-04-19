##DW.download_data - starts downloading of a user's data 

####<b>Parameters</b>   
`path: str`   
Path where archive with a user's data will be created. If it is not set, then path to Datawiz library will be used.


####<b>Returns</b>   
Creates archive with a user's data which includes shops, cash registers, cashiers, units of measurement, products, stock, prices and receipts.


####Examples
```
dw = datawiz.DW()
dw.download_data(path='/home/user/data/')