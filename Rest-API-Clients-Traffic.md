<h2 id="35-people-traffic">35. Resource <code>/people-traffic/</code> (Clients Traffic, Collection)</h2>
<ul>
<li>Clients Traffic. With the help of <code>/people-traffic/</code> you can get access to the clients traffic at shop and also to add new traffic.</li>
</ul>
<h3 id="351">35.1. Clients Traffic structure</h3>
<h4 id="3511-people-traffic">35.1.1. Object structure <em>Loss Type</em> (<code>people-traffic</code>):</h4>
<table>
<thead>
<tr>
<th align="left">Field name</th>
<th align="left">Field type</th>
<th>Size</th>
<th>Required</th>
<th>Read only</th>
<th>Remark</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>url</code></td>
<td align="left">URL</td>
<td></td>
<td>no</td>
<td>yes</td>
<td>url of this object</td>
</tr>
<tr>
<td align="left"><code>traffic_id</code></td>
<td align="left">line</td>
<td>100</td>
<td>yes</td>
<td>no</td>
<td>clients traffic identifier</td>
</tr>
<tr>
<td align="left"><code>shop_id</code></td>
<td align="left">line</td>
<td>100</td>
<td>yes</td>
<td>no</td>
<td>shop identifier</td>
</tr>
<tr>
<td align="left"><code>date</code></td>
<td align="left">line</td>
<td></td>
<td>yes</td>
<td>no</td>
<td>date and time of shop visiting</td>
</tr>
</tbody>
</table>

<h3 id="352">35.2. Available commands</h3>
<p>To manage the <code>/people-traffic/</code> resource, the following commands are used: 

- <code>GET</code> - to receive one page on a collection

- <code>POST</code> - to load documents to relocate products

- <code>DELETE</code> - delete traffic

- <code>OPTIONS</code> - meta information about an object structure 

- <code>HEAD</code> - similar to <code>GET</code>, but you receive only a heading of a response </p>


<h4 id="3521-get-people-traffic-">35.2.1. <code>GET /loss-types/</code> - to receive one page of a collection.</h4>
<p>Command type: <code>GET http://api.datawiz.io/api/v1/people-traffic/</code> </p>
<h5 id="">Suffixes:</h5>
<ul>
<li><code>.json</code> - to receive a response from a server in JSON format </li>
<li><code>.api</code> - to receive a response from a server in HTML format (test platform)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_1">Parameters:</h5>
<ul>
<li><code>Format = json | api</code> - similar to the stated above suffixes </li>
<li><code>Page_size = nn</code> - to establish a page size equal to <code>nn</code> objects </li>
<li><code>Page = n</code> - to load a page <code>n</code> </li>
<li><code>Ordering = url | date | order_id</code> - to sort fields alphabetically (ascending)</li>
<li><code>Ordering = -url | -date | order_id</code> - to sort fields in the reverse order </li>
</ul>
<h5 id="_2">Server's response:</h5>
<p>The "collection" object consists of four fields (<code>count</code>, <code>next</code>, <code>previous</code>, <code>results</code>). </p>
<p>An example of an empty collection returned by server: </p>
<p><code>GET http://api.datawiz.io/api/v1/people-traffic/</code> </p>
<pre><code>{
&nbsp;&nbsp;&nbsp;&nbsp; "count": 0,
&nbsp;&nbsp;&nbsp;&nbsp; "next": null,
&nbsp;&nbsp;&nbsp;&nbsp; "previous": null,
&nbsp;&nbsp;&nbsp;&nbsp; "results": []
}
</code></pre>

<p>Example of a 2-element collection: 
<code>GET http://api.datawiz.io/api/v1/people-traffic/?format=json&amp;page_size=2</code>: </p>
<pre><code>HTTP 200 OK
Allow: GET, POST, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 3,
    "next": null,
    "previous": null,
    "results": [
        {
            "url": "https://api.datawiz.io/api/v1/people-traffic/123/",
            "traffic_id": "123",
            "shop_id": "157",
            "shop_url": "https://api.datawiz.io/api/v1/shops/157/",
            "date": "2018-04-11T01:00:00"
        },
        {
            "url": "https://api.datawiz.io/api/v1/people-traffic/124/",
            "traffic_id": "124",
            "shop_id": "157",
            "shop_url": "https://api.datawiz.io/api/v1/shops/157/",
            "date": "2018-04-11T01:00:00"
        },
        {
            "url": "https://api.datawiz.io/api/v1/people-traffic/125/",
            "traffic_id": "125",
            "shop_id": "157",
            "shop_url": "https://api.datawiz.io/api/v1/shops/157/",
            "date": "2018-04-11T01:00:00"
        }
    ]
}
</code></pre>

<h5 id="_3">Error report:</h5>
<p>In case of an error, server returns a response with a corresponding status and an error report in  <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
&nbsp;&nbsp;&nbsp;&nbsp; "detail": "Not found" 
} 
</code></pre>

<h4 id="3522-post-loss-types-">35.2.2. <code>POST /people-traffic/</code> - to add information about new traffic</h4>
<p>Command type: <code>POST http://api.datawiz.io/api/v1/people-traffic/?format=json</code> </p>
<h5 id="_4">Suffixes:</h5>
<ul>
<li><code>.json</code> - to receive a response from a server in JSON format </li>
<li><code>.api</code> - to receive a response from a server in HTML format (test platform)
&nbsp;&nbsp;</li>
</ul>
<h5 id="_5">Parameters:</h5>
<ul>
<li><code>Format = json</code> - to receive a response from a server in JSON format </li>
<li><code>Format = api</code> - to receive a response from a server in HTML format (test platform) </li>
</ul>
<h5 id="_6">Request data:</h5>
<p>A request contains a JSON-object that describing the traffic. Important three fields: <code>traffic_id</code>, <code>shop_id</code>,<code>date</code>. </p>
<p>Example of request to add new traffic: 
<code>POST http://api.datawiz.io/api/v1/people-traffic/?format=json</code>
<pre><code>{
    "traffic_id": "124",
    "shop_id": "157",
    "date": "2018-04-11T01:00:00"
}
</code></pre>


<h5 id="_7">Server's response::</h5>
<p>At a particular request processing the server returns 201 status code and object creation details.
</p>
<p>Example of a server's response:</p>
<pre><code>HTTP 201 CREATED 
Content-Type: application / json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/people-traffic/
Allow: GET, POST, HEAD, OPTIONS 
{
"created": 1,
"updated": 0
} 
</code></pre>

<h5 id="constraints">Conditions and constraints (Constraints):</h5>
<p>If an objects with <code>traffic_id</code>, <code>shop_id</code> already exists on the server, the request will replace the object on server without notification. </p>

<h5 id="_8">Error report:</h5>
<p>In case of an error, server returns a response with a corresponding status and an error report next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the key <code>non_field_errors</code>. </p>
<p>Example of server's response with an error (<code>traffic_id</code> field is empty): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
&nbsp;&nbsp;&nbsp;&nbsp; "traffic_id": [
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "This field is required." 
&nbsp;&nbsp;&nbsp;&nbsp; ] 
} 
</code></pre>

<h4 id="3523-options-reseipts-">35.2.3. <code>OPTIONS /people-traffic/</code> - meta information about an object structure</h4>
<p>The following JSON structure returns at this command: </p>
<p><code>OPTIONS /api/v1/people-traffic/</code> </p>

````
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "name": "People Traffic Instance",
    "description": "",
    "renders": [
        "application/json",
        "text/html"
    ],
    "parses": [
        "application/json",
        "application/x-www-form-urlencoded",
        "multipart/form-data"
    ],
    "actions": {
        "PUT": {
            "url": {
                "type": "string",
                "required": false,
                "read_only": true,
                "label": "Url"
            },
            "traffic_id": {
                "type": "string",
                "required": true,
                "read_only": false,
                "label": "Traffic id"
            },
            "shop_id": {
                "type": "integer",
                "required": true,
                "read_only": false,
                "label": "Shop id"
            },
            "shop_url": {
                "type": "integer",
                "required": false,
                "read_only": true,
                "label": "Shop url"
            },
            "date": {
                "type": "datetime",
                "required": true,
                "read_only": false,
                "label": "Date"
            }
        }
    }
}