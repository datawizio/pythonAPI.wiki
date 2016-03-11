# Upload Data via file Tutorial
---



###Step 1 - setup library datawiz   
```
git clone https://github.com/datawizio/pythonAPI.git
cd pythonAPI
pip install -r requirments.txt
```
###Step 2 - creating a new user 
```
python
from datawiz_upload import Up_DW
dw = Up_DW()
user = dw.register_user('<name>', '<email>', '<password>')
print user['API_KEY'], ':' , user['API_SECRET']
```
Save the pair email: key for next access API 
###Step 3 - downloading data
```
#Initializes an instance of the class
dw = Up_DW(API_KEY=user['API_KEY'], API_SECRET = user['API_SECRET'])

#Download data units
dw.upload_units('upload_file_tutorial/data/units.csv')

#Download data shops
dw.upload_shops('upload_file_tutorial/data/shops.csv')

#Download data category
dw.upload_categories('upload_file_tutorial/data/categories.csv')

#Download data terminals
dw.upload_terminals('upload_file_tutorial/data/terminals.csv')

#Download data cashiers
dw.upload_cashiers('upload_file_tutorial/data/cashiers.csv')

#Download data goods
dw.upload_products('upload_file_tutorial/data/products.csv')

#Download data client loyalty programs
dw.upload_loyalty_client_info('upload_file_tutorial/data/loyalty.csv')

#Download data checks
dw.upload_receipts('upload_file_tutorial/data/receipts.csv')

#Download data prices for goods
dw.upload_price('upload_file_tutorial/data/price.csv')

#Download data the balance of goods
dw.upload_inventory('upload_file_tutorial/data/inventory.csv')

#Start the process of indexing data. After it's completion
#get an email at the email address.
dw.upload_to_service('<email>')
```
After the caching get an email at the email address. Caching process can take from several minutes to several  hours
