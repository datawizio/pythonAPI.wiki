##DW.download_data - launch process downloading cliens data

####<b>Parameters</b>   
`path: str`   
Way, where will be created the archive with users data. If it is unknown will be used the way by placing the library datawiz


####<b>Returns</b>   
Create the archive users data, which includes: shops, cash registers, cashiers, units, products, oddments, prices and checks.


####Examples
```
dw = datawiz.DW()
dw.download_data(path='/home/user/data/')