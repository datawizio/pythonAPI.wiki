<h2> Resource <code> /olap-report/ POST </code> </h2>
<p><em>Data for selected documents.</em> Using the resource <code>/olap-report/</code> you can get data on selected documents (receipts, inventory, purchases, receives, relocates from shop to shop/store, supplier refunds, stocktaking, incoming, losses), group the result by date, products, stores (shop_sender and shop_receiver for relocates document), brands, categories, suppliers and filter by date and shops.</p>
<h3>POST-parameters:</h3>
<table>
<thead>
<tr>
<th>Parameters Name</th>
<th>Parametrs Type</th>
<th>Available Values</th>
<th>Default Values</th>
<th style="text-align:left">Description</th>
<th>Required Parameter</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>format</code></td>
<td>String</td>
<td>"json", "api"</td>
<td>"json"</td>
<td style="text-align:center">Server Response format</td>
<td>No</td>
</tr>
<td><code>documents</code></td>
<td>String</td>
<td>"doc_type", "group_by", "agg"</td>
<td>-</td>
<td style="text-align:center">The name of the document on which to display data</td>
<td>Yes</td>
</tr>
<tr>
<td><code>shops</code></td>
<td>ID or List of ID</td>
<td>-</td>
<td>All Shops</td>
<td style="text-align:left">ID of the shops that will be selected</td>
<td>No</td>
</tr>
<tr>
<td><code>date_from</code></td>
<td>DateTime, String {%Y-%m-%d}</td>
<td>-</td>
<td>Client last upload date - 30 days</td>
<td style="text-align:left">Sampling start date</td>
<td>No</td>
</tr>
<tr>
<td><code>date_to</code></td>
<td>DateTime, String {%Y-%m-%d}</td>
<td>-</td>
<td>Client last upload date</td>
<td style="text-align:left">Sampling end date</td>
<td>No</td>
</tr>
<tr>
<td><code>join</code></td>
<td>Boolean</td>
<td>-</td>
<td>False</td>
<td style="text-align:left">Join tables into one</td>
<td>No</td>
</tr>
</tbody>
</table>
<h3>Documents fields parameters:</h3>
<table>
<thead>
<tr>
<th>Parameters Name</th>
<th>Parameters Type</th>
<th>Available Value</th>
<th>Default Value</th>
<th style="text-align:left">Description</th>
<th>Required Parameter</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>group_by</code></td>
<td>String or List of Strings</td>
<td>"date", "shop", "product", "product_name", "product_brand_id", "product_brand_name", "product_producer_name", "product_producer_id", "product_category_name", "product_category_id", "shop-cid"</td>
<td>-</td>
<td style="text-align:center">Paramater by which data will be grouped</td>
<td>Yes</td>
</tr>
<tr>
<td><code>agg</code></td>
<td>"Key" : "Value"</td>
<td>"agg_column" : "agg_func"</td>
<td>-</td>
<td style="text-align:left">Data Aggregator</td>
<td>Yes</td>
</tr>
<tr>
<td><code>agg_column</code></td>
<td>String</td>
<td>"qty (stock_qty and fact_qty for stocktaking)", "price (original_price for inventory)", "total_price (stock_total_price for inventory)", "margin_price_total(for receipts)"</td>
<td>-</td>
<td style="text-align:left">"Key" parameters for data aggregator</td>
<td>Yes</td>
</tr>
<tr>
<td><code>agg_func</code></td>
<td>String</td>
<td>"sum", "mean", "max", "min", "count"</td>
<td>-</td>
<td style="text-align:left">"Value" parameters for data aggregator</td>
<td>Yes</td>
</tr>
</tbody>
</table>
<h3> Response Parameters: </h3>
<table>
<thead>
<tr>
<th>Field Name</th>
<th>Field Type</th>
<th>Must be in the answer</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>receipts</code></td>
<td>List</td>
<td>No</td>
<td style="text-align:left">Sampled Document</td>
</tr>
<tr>
<td><code>date</code></td>
<td>String</td>
<td>No</td>
<td style="text-align:left">Date for which the selection was made</td>
</tr>
<tr>
<td><code>receipts_qty</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Receipts quantity</td>
</tr>
<td><code>receipts_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>receipts_margin_price_total</code></td>
<td>String</td>
<td>No</td>
<td style="text-align:left">profit on receipts</td>
</tr>
<tr>
<td><code>shop</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Shop ID for which the selection was made</td>
</tr>
<tr>
<td><code>receipt</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Receipt number</td>
</tr>
<tr>
<td><code>receipts_total_price</code></td>
<td>String</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>receipts_receipts_qty</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>receipts_original_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>product__name</code></td>
<td>String</td>
<td>No</td>
<td style="text-align:left">Product Name</td>
</tr>
<tr>
<td><code>product__brand__name</code></td>
<td>String</td>
<td>No</td>
<td style="text-align:left">Brand Name</td>
</tr>
<tr>
<td><code>product</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>product__brand__id</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Brand ID</td>
</tr>
<tr>
<td><code>product__producer__id</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Producer ID</td>
</tr>
<tr>
<td><code>product__producer__name</code></td>
<td>String</td>
<td>No</td>
<td style="text-align:left">Producer Name</td>
</tr>
<tr>
<td><code>product__category__id</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Product category ID</td>
</tr>
<tr>
<td><code>product__category__name</code></td>
<td>String</td>
<td>No</td>
<td style="text-align:left">Product category name</td>
</tr>
<tr>
<td><code>shop_cid</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>inventory</code></td>
<td>List</td>
<td>No</td>
<td style="text-align:left">Sampled Document</td>
</tr>
<tr>
<td><code>inventory_qty</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Inventory quantity</td>
</tr>
</tbody>
<tr>
<td><code>inventory_stock_total_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Inventory stock total price</td>
</tr>
<tr>
<td><code>inventory_original_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Inventory original price</td>
</tr>
<tr>
<td><code>purchases</code></td>
<td>List</td>
<td>No</td>
<td style="text-align:left">Sampled Document</td>
</tr>
<tr>
<td><code>purchases_qty</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Purchases quantity</td>
</tr>
<tr>
<td><code>purchases_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Purchases price</td>
</tr>
<tr>
<td><code>purchases_total_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>receives</code></td>
<td>List</td>
<td>No</td>
<td style="text-align:left">Sampled Document</td>
</tr>
<tr>
<td><code>receives_qty</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Receives quantity</td>
</tr>
<tr>
<td><code>receives_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Receives price</td>
</tr>
<tr>
<td><code>receives_total_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Receives total price</td>
</tr>
<tr>
<td><code>relocates</code></td>
<td>List</td>
<td>No</td>
<td style="text-align:left">Sampled Document</td>
</tr>
<tr>
<td><code>shop_receiver</code></td>
<td>String</td>
<td>No</td>
<td style="text-align:left">Shop receiver</td>
</tr>
<tr>
<td><code>relocates_qty</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>relocates_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>relocates_total_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>supplier_refunds</code></td>
<td>List</td>
<td>No</td>
<td style="text-align:left">Sampled Document</td>
</tr>
<tr>
<td><code>supplier_refunds_qty</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">Supplier refunds quantity</td>
</tr>
<tr>
<td><code>supplier_refunds_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>supplier_refunds_total_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>stocktaking</code></td>
<td>List</td>
<td>No</td>
<td style="text-align:left">Sampled Document</td>
</tr>
<tr>
<td><code>stocktaking_stock_qty</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>stocktaking_fact_qty</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>incoming</code></td>
<td>List</td>
<td>No</td>
<td style="text-align:left">Sampled Document</td>
</tr>
<tr>
<td><code>incoming_qty</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>incoming_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>incoming_total_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>losses</code></td>
<td>List</td>
<td>No</td>
<td style="text-align:left">Sampled Document</td>
</tr>
<tr>
<td><code>losses_qty</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>losses_price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
<tr>
<td><code>losses_total-price</code></td>
<td>Number</td>
<td>No</td>
<td style="text-align:left">-</td>
</tr>
</table>
<h3>Object Structure <code>/olap_report/</code> : </h3>
<pre><code>{
    documents: {
      "doc_type": {
        "group_by": ["group_by_column", ..],
          "agg": {
            "agg_column": "agg_func",
            ...,
          },
      ...
    }
}</code></pre>
<h3> Resource example</h3>
<p>Command: <code>POST https://api.datawiz.io/api/v1/olap-report/</code> </p>
<h5>Suffixes ( analog parameter <code>format</code> ) :</h5>
<ul>
<li><code>.json</code> - get response in JSON format </li>
<li><code>.api</code> - get response in HTML format (test platform) </li>
</ul>
<h5> POST-parameters example : </h5>
<pre><code>{
  "receipts": {
    "group_by": ["date"],
    "agg": {
      "qty": "sum",
      "price": "sum",
      "total_price": "sum",
      "profit": "sum"
    }
  },
  "shops": [1,2,3],
  "date_from": "2018-03-23",
  "date_to": "2018-03-25"
}</code></pre>
<h5>Server Response: </h5>
<pre><code>
HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: POST, OPTIONS
{
    "results": {
        "receipts": [
            {
                "date": "2018-03-25",
                "receipts_qty": 11438.692,
                "receipts_price": 274991.0998,
                "receipts_total_price": 200185.3836
            },
            {
                "date": "2018-03-23",
                "receipts_qty": 13341.864,
                "receipts_price": 334983.9234,
                "receipts_total_price": 239404.1748
            },
            {
                "date": "2018-03-24",
                "receipts_qty": 13530.844,
                "receipts_price": 335788.225,
                "receipts_total_price": 257349.3462
            }
        ]
    }
}</code></pre>