##DW.download_data - start the downloading cliens data process 

####<b>Parameters</b>   
`path: str`   
Way, where will be create the archive with users data. If it is not set, so by default server gonna use the placing in the library datawiz  


####<b>Returns</b>   
Create the archive users data, which includes: shops, cash registers, cashiers, units, products, oddments, prices and checks.


####Examples
```
dw = datawiz.DW()
dw.download_data(path='/home/user/data/')