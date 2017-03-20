<h3>Up_DW.upload_loyalty_client_info - uploads data about clients of loyalty programs to the server.</h3>

_Uploads information about clients of loyalty programs to the server._

Gets a list of objects of the client 

```
        [
            {
                   'loyalty_id': <loyalty_id>,
                   'cardno': <cardno>,
                   'client_name': <client_name>,
                   'client_birthday': <client_birthday>
            }
            ...
        ]
```
or a path to the file *.csv

<p><b>Parameters:</p></b>
<li><code>columns: list,</code></li>

```
 default: 
                          ['loyalty_id',
                           'cardno',
                           'shop_id',
                           'registration_date',
                           'first_name',
                           'last_name',
                           'sex',
                           'client_birthday',
                           'address',
                           'email'
                           ]
```  
Sorted list of columns in the table in the file *.csv.

<li><code>splitter: str, default: ";"</code>
<p>Splitter of data in the file *.csv.</p></li>

<li><code>skip_chunks: int, default: 0</code>
<p>Number of data blocks that have to be omitted.</p></li>

<p><b>Examples:</b></p>

```
dwup = datawiz_upload.Up_DW()
dwup.upload_loyalty_client_info('/home/user/clients.csv', skip_chunks=2)
```