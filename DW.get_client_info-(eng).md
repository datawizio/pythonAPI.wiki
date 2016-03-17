<h3>get_client_info &#8211; get client info.</h3>
<p><i>Returns for data do
- clients name, 
- shops name in chain,
- the start receipt date  
- the last receipt date.</i></p>
<p><b>Returns:</b></p>
<p>returns information about client.</p>
       {
           "shops": [
                       {"<shop_id>": "<shop_name>"},
                       ...
                    ],
           "name": <client_name>,
           "date_from": <date_from>,
           "date_to": <date_to>
       }
   