### List of problems that can occur while integrating with Datawiz.io:

1. When the sales do not match:
<ul>
<li>not all sales are sent (wholesale (mark in the receipt bulk=true) and retail);</li>
<li>retailer did not count the return (if it is return, put the mark in the receipt refund=true and the price should be negative).</li>
</ul>
2. When the income does not match or is negative:
<ul>
<li>the wrong prices of products were sent;</li>
<li>not all the prices of products were sent;</li>
<li>in the list of prices the sale price is lower than the purchase price.</li>
</ul>
3. When the remains and the price of remains do not match:
<ul>
<li>retailer sends negative remains;</li>
<li>the wrong prices of products are sent (if the retailer does not send the sum of remains).</li>
</ul>
4. When the sales of the parent category does not match with the sum in the child categories:
<ul>
<li>the retailer has products which are coppied from the parent category.</li>
</ul>


### List of rules for the correct work of service:

1. The product can not belong to two categories at the same time;
2. The product can not be coppied from the parent category;
3. If the remains are modified retroactively, then all the days of this product should be rebooted;
4. If some returns are done retroactively, then this day should be rebooted in the store where the modification was done;
5. All the receipts should state terminals and cashier;
6. To hurry up the process of data rebooting, upload only the rebooted and created records;
7. The remains can not be negative;
8. If the client takes stock of the lots and knows of which lot the product was sold, then he states the purchase price in the receipt;
9. For the correct work of the report Google Chrome should be used;
10. Removing of any records is impossible as Datawiz.io works with cash history;
11. For the correct work of service at least 3 months of data should be uploaded.