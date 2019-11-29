<h2><code>/sales-plan/</code> - return sales plan information</h2>
<p>Request Example: </p>
<pre><code>{
    "category" : 68805,
    "shops" : [1,2,3,4,5],
    "date" : "2018-03"
}</code></pre>
<p>Response Example: </p>
<pre><code>
{
    "results": [
        {
            "shop": "1",
            "shop_name": "Магазин №31",
            "real": 2735261.1,
            "predicted": 3785583.6,
            "diff": -1050322.5,
            "diff_percent": -27.74,
            "estimate": 90.32
        },
        {
            "shop": "2",
            "shop_name": "Магазин №30",
            "real": 1638406.27,
            "predicted": 2075303.59,
            "diff": -436897.32,
            "diff_percent": -21.05,
            "estimate": 98.68
        },
        {
            "shop": "3",
            "shop_name": "Магазин №1",
            "real": 1506582.64,
            "predicted": 2120741.96,
            "diff": -614159.32,
            "diff_percent": -28.96,
            "estimate": 88.8
        },
        {
            "shop": "4",
            "shop_name": "Магазин №2",
            "real": 1202171.12,
            "predicted": 1793900.22,
            "diff": -591729.1,
            "diff_percent": -32.99,
            "estimate": 83.77
        },
        {
            "shop": "5",
            "shop_name": "Магазин №3",
            "real": 1290992.37,
            "predicted": 2001510.08,
            "diff": -710517.71,
            "diff_percent": -35.5,
            "estimate": 80.63
        },
        {
            "shop": "total",
            "shop_name": "total",
            "real": 8373413.5,
            "predicted": 11777039.45,
            "diff": -3403625.96,
            "diff_percent": -28.9,
            "estimate": 88.87
        }
    ]
}</code></pre>
<p>Request for a sales plan for the category '68805' for the period 'March 2018' for shops '[1,2,3,4,5]'.</p>
<h3>HTTP Request</h3>
<code>POST http://api.datawiz.io/api/v1/sales-plan/</code>
<h3>Request POST-parameters <code>/sales-plan/</code></h3>
<table>
<thead>
<tr>
<th>Parameter Name</th>
<th>Parameter Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>date</td>
<td>DateTime, String {"%Y-%m"}</td>
<td>Period for which data should be returned</td>
</tr>
<tr>
<td>category</td>
<td>int</td>
<td>Category ID for which data should be returned</td>
</tr>
<tr>
<td>shops</td>
<td>int, List</td>
<td>Shop ID or list of shop IDs, for which data should be returned</td>
</tr>
<tr>
<td>by</td>
<td>String</td>
<td>Type of returned table</td>
</tr>
<tr>
<td>show</td>
<td>String</td>
<td>Output type for named columns</td>
</tr>
<tr>
<td>on</td>
<td>String</td>
<td>Determines how to group results (by category or shop)</td>
</tr>
<tr>
<td>group_level</td>
<td>int(0-2)</td>
<td>Plan level, where 0 - without separation, 1 - by groups of shops, 2 - by shops</td>
</tr>
</tbody>
</table>
<h4>Parameter <code>date</code> is required!</h4>
<h3>Response parameters <code>/sales-plan/</code></h3>
<table>
<thead>
<th>Parameter</th>
<th>Content</th>
</thead>
<tbody>
<tr>
<td>shop</td>
<td>Shop ID</td>
</tr>
<tr>
<td>shop_name</td>
<td>Shop Name</td>
</tr>
<tr>
<td>real</td>
<td>Real result</td>
</tr>
<tr>
<td>predicted</td>
<td>Expected result</td>
</tr>
<tr>
<td>diff</td>
<td>Difference between expected and real results</td>
</tr>
<tr>
<td>diff_percent</td>
<td>Percentage Difference</td>
</tr>
<tr>
<td>estimate</td>
<td>Expected execution percentage</td>
</tr>
<tbody>
</table>
<h3>Parameters Content</h3>
<table>
<thead>
<th>Parameter</th>
<th>Content</th>
<th>Description</th>
</thead>
<tbody>
<tr>
<td>by</td>
<td>"qty", "turnover", "receipts_qty"</td>
<td>number of sales, turnover, number of receipts</td>
</tr>
<tr>
<td>show</td>
<td>"id", "name", "both"</td>
<td>by ID, by Name, Both</td>
</tr>
<tr>
<td>on</td>
<td>"category", "shops"</td>
<td>by categories, by shops</td>
</tr>
</tbody>
</table>
<h3>Returns Object DataFrame in format: </h3>
<h4>For <code>on="shops"</code></h4>
<table>
<tr><td>diff</td><td>diff_percent</td><td>estimate</td><td>predicted</td><td>real</td><td>shop</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>...</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr></table>
<h4>For <code>on="category"</code></h4>
<table>
<tr><td>category</td><td>diff</td><td>diff_percent</td><td>estimate</td><td>predicted</td><td>real</td><td>shop</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr>
<tr><td>...</td></tr>
<tr><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td><td>&lt;data&gt;</td></tr></table>