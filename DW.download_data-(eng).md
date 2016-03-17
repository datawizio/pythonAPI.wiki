##DW.download_data - start the downloading cliens data process 

####<b>Parameters</b>   
`path: str`   
Path, where will be create the current catalog with users data. If path not default, so gonna use the path placing  in the datawiz library

####<b>Returns</b>   
Create the  current catalog users data, which includes: shops, cash registers, cashiers, units, products, products left, prices and receipts.


####Examples
```
dw = datawiz.DW()
dw.download_data(path='/home/user/data/')