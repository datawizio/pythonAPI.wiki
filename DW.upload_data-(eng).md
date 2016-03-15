##DW.upload_data - starts the process uploading the service of users data 

####<b>Parameters</b>   
`path: str`   
The way where the files set with users data   

The names of data files:   
`shops.csv` - shops
`cashiers.csv` - cashiers   
`units.csv` - units 
`categories.csv` - goods categories 
`clients.csv` - clients loyalty program   
`terminals.csv` - terminals   
`products.csv` - goods 
`receipts.csv` - checks
`prices.csv` - prices of goods
`inventory.csv` - stock of goods 

####<b>Returns</b>   
Downloads data on service


####Examples
```
dw = datawiz.DW()
dw.upload_data(path='/home/user/data/')