<h3>get_client_info &#8211; returns information about a client.</h3>
<p><i>Shows the client's name, name of his chain store, date of the first and the last receipt of a customer in the chain.</i></p>
<p><b>Returns:</b></p>
<p>returns information about a client.</p>

       {
           "shops": [
                       {"<shop_id>": "<shop_name>"},
                       ...
                    ],
           "name": <client_name>,
           "date_from": <date_from>,
           "date_to": <date_to>
       }
   