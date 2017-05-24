<h2 id="5-categories-">5. Resource <code>/categories/</code> (Catalog of product categories, Collection)</h2>
<p><em>Catalog of product categories</em> - is a hierarchic  (tree) list of product categories. With the help of  /categories/ resource one can get access to the list of product categories and can add new categories or delete not needed ones from the catalog. </p>
<h3 id="5-1-">5.1. Object structure:</h3>
<table>
<thead>
<tr>
<th>Field name</th>
<th>Field type</th>
<th style="text-align:center">size</th>
<th style="text-align:center">Required</th>
<th>Read only</th>
<th style="text-align:left">Remark</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td>yes</td>
<td style="text-align:left">url of this object</td>
</tr>
<tr>
<td><code>category_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">has to be unique and correspond to an <code>id</code> of the product category from a client's accounting application </td>
</tr>
<tr>
<td><code>parent_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">Parent category identifier or null (for superordinate category). <code>parent_id</code> has to correspond to an <code>id</code>of the product category from a client's accounting application</td>
</tr>
<tr>
<td><code>name</code></td>
<td>line</td>
<td style="text-align:center">100</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">product category name</td>
</tr>
<tr>
<td><code>parent_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td>yes</td>
<td style="text-align:left">URL of a parent category </td>
</tr>
</tbody>
</table>
<h3 id="5-2-">5.2. Available commands</h3>
<p>The following commands are used with the <code>/categories/</code> resource: </p>
<ul>
<li><code>GET</code> - to receive one page of a collection </li>
<li><code>POST</code> - to add new category or list of categories to the <em>Catalog of product categories</em> </li>
<li><code>OPTIONS</code> - meta information about an object structure</li>
<li><code>HEAD</code> - similar to <code>GET</code>, but you receive only a heading of an answer</li>
</ul>
<h4 id="5-2-1-get-categories-">5.2.1. <code>GET /categories/</code> - - to receive one page of a collection.</h4>
<p>Command type: <code>GET http://api.datawiz.io/api/v1/categories/</code> </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - - to receive a response from a server in JSON format </li>
<li><code>.api</code> - to receive a response from a server in HTML format (test platform) </li>
</ul>
<h5 id="-">Parameters:</h5>
<ul>
<li><code>format=json|api</code> - similar to the stated above suffixes </li>
<li><code>page_size={nn}</code> - to establish a page size equal to <code>{nn}</code> objects </li>
<li><code>page={n}</code> - to load a page <code>{n}</code></li>
<li><code>parent_id={n}</code> - to show only parent categories with <code>category id={n}</code></li>
<li><code>search = {substring}</code> - - to show only the objects, which  <code>name</code> contains <em>&quot;{substring}&quot;</em> </li>
<li><code>ordering=name</code> - to sort fields alphabetically (ascending) </li>
<li><code>ordering=-name</code> - to sort fields alphabetically </li>
</ul>
<h5 id="-">Server's response:</h5>
<p>The &quot;collection&quot; object consists of four fields  (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
<p>An example of an empty collection returned by server: </p>
<p><code>GET http://api.datawiz.io/api/v1/categories/.json/?search=unknown-name</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Example of a 2-element collection returned to a request:  &quot;to return all &#39;children&#39; to indicated category&quot;: 
<code>GET http://api.datawiz.io/api/v1/categories/?parent_id=2</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;count&quot;: 2, 
    &quot;next&quot;: null, 
    &quot;previous&quot;: null, 
    &quot;results&quot;: [
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/3/&quot;, 
            &quot;category_id&quot;: &quot;3&quot;, 
            &quot;name&quot;: &quot;cat1&quot;, 
            &quot;parent_id&quot;: &quot;2&quot;, 
            &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;
        }, 
        {
            &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/4/&quot;, 
            &quot;category_id&quot;: &quot;4&quot;, 
            &quot;name&quot;: &quot;cat2&quot;, 
            &quot;parent_id&quot;: &quot;2&quot;, 
            &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;
        }
    ]
}
</code></pre><h5 id="-">Error report:</h5>
<p>In case of an error, server returns a response with a corresponding status and an error report in <code>detail</code> key: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="5-2-2-post-categories-">5.2.2. <code>POST /categories/</code> - to add one object to the  <em>Catalog of product categories</em></h4>
<p>Command type: <code>POST http://api.datawiz.io/api/v1/categories/?format=json</code> </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - to interact with a server in JSON format </li>
<li><code>.api</code> - to interact with a server in HTML format (test platform)</li>
</ul>
<h5 id="-">Parameters:</h5>
<ul>
<li><code>format=json</code> - to interact with a server in JSON format </li>
<li><code>format=api</code> - to interact with a server in HTML format (test platform)</li>
</ul>
<h5 id="-">Request data:</h5>
<p>A request contains a JSON-object of  <em>dictionary</em> type, describing a new category. All the fields are important: <code>category_id</code>, <code>parent_id</code> and <code>name</code>. Field <code>parent_id</code> can have null value if the category doesn't have parent (superordinate category). The order of fields is not important.</p>
<p>Example of a request to add one new object to the <em>Catalog of product categories</em>: 
<code>POST http://api.datawiz.io/api/v1/categories/.json</code> </p>
<pre><code>{
    &quot;category_id&quot;: &quot;124&quot;, 
    &quot;name&quot;: &quot;Bakery products&quot;, 
    &quot;parent_id&quot;: &quot;2&quot;, 
}
</code></pre><h5 id="-">Server's response:</h5>
<p>At a particular request processing the server returns  201 status code and object creation details. </p>
<p>Example of a server's response: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/categories/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Conditions and constraints:</h5>
<ul>
<li>If an object with  <code>category_id</code> already exists on the server, the request will replace the object on server without notification.</li>
<li>•	One can not add to server an object if there is no parent category with an indicated <code>parent_id</code> </li>
<li>The <code>name</code> field can not be empty.</li>
</ul>
<h5 id="-">Error report:</h5>
<p>In case of an error, server returns a response with a corresponding status and an error report next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the <code>non_field_errors</code> key. </p>
<p>Example of server's response with an error (<code>name</code> field is empty): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="5-2-3-post-categories-bulk-">5.2.3. <code>POST /categories/</code> - п- bulk copying of objects to the  <em>Catalog of product categories</em></h4>
<p>Command type: <code>POST http://api.datawiz.io/api/v1/categories/?format=json</code> </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - to interact with a server in JSON format </li>
<li><code>.api</code> - to interact with a server in HTML format (test platform)</li>
</ul>
<h5 id="-">Parameters:</h5>
<ul>
<li>`format=json - to interact with a server in JSON format  </li>
<li>`format=api - to interact with a server in HTML format (test platform) </li>
</ul>
<h5 id="-">Request data:</h5>
<p>The request contains a JSON object of  <em>список (list)</em> type, with one or more objects describing new category. Sending list type objects to server increases the speed of work.</p>
<p>Example of request for bulk adding of three new objects to the  <em>Catalog of product categories</em>:
<code>POST http://api.datawiz.io/api/v1/categories/.json</code> </p>
<pre><code>[
    {
        &quot;category_id&quot;: &quot;124&quot;, 
        &quot;name&quot;: &quot;Bakery products&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    },
    {
        &quot;category_id&quot;: &quot;125&quot;, 
        &quot;name&quot;: &quot;Dairy products&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    },
    {
        &quot;category_id&quot;: &quot;126&quot;, 
        &quot;name&quot;: &quot;Gastronomy&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    }
]
</code></pre><h5 id="-">Server's response:</h5>
<p>At a particular request processing the server returns  201 status code and statistics of added/altered objects.</p>
<p>Example of a server's response:</p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 1, 
    &quot;inserted&quot;: 2
}
</code></pre><h5 id="-constraints-">Conditions and constraints:/h5>
<ul>
<li>If an object with  <code>category_id</code> already exists on the server, the request will replace the object on server without notification.</li>
<li>•	One can not add to server an object if there is already no parent category with an indicated <code>parent_id</code> </li>
<li><code>name</code> field can not be empty.</li>
</ul>
<h5 id="-">Error report:</h5>
<p>In case of an error, server returns a response with a corresponding status and an error report in the object next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the key <code>non_field_errors</code>. </p>
<p>Example of server's response with an error  ( <code>parent_id</code> field of the first object has a mistake): </p>
<pre><code>HTTP 400 BAD REQUEST
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

[
    {
        &quot;parent_id&quot;: [
            &quot;Parent category with id=122 does not exist&quot;
        ]
    }, 
    {}
]
</code></pre><p>Як видно, помилка відбулась в першому об'єкті, в полі <code>parent_id</code>. An error reason is also included.</p>
<h4 id="5-2-4-options-categories-">5.2.4. <code>OPTIONS /categories/</code> - meta information about an object structure</h4>
<p>The following JSON structure returns at this command: </p>
<p><code>OPTIONS /api/v1/categories/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;name&quot;: &quot;Category List&quot;, 
    &quot;description&quot;: &quot;Categories&quot;, 
    &quot;renders&quot;: [
        &quot;application/json&quot;, 
        &quot;text/html&quot;
    ], 
    &quot;parses&quot;: [
        &quot;application/json&quot;, 
        &quot;application/x-www-form-urlencoded&quot;, 
        &quot;multipart/form-data&quot;
    ], 
    &quot;actions&quot;: {
        &quot;POST&quot;: {
            &quot;url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }, 
            &quot;category_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;name&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;name&quot;, 
                &quot;max_length&quot;: 200
            }, 
            &quot;parent_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;parent_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }
        }
    }
}
</code></pre><h2 id="6-categories-id-">6. Resource <code>categories/{id}</code> - particular object from the <em>Catalog of product categories</em></h2>
<p>With the help of <code>/categories/{id}</code> resource  you can get from server, fully or partially modify, or delete a particular object from the <em>Catalog of product categories</em>. To chose a particular object, one should change an <code>{id}</code> in the resource URL URL into an identifier of existing object form <code>category_id</code> field. The list of available objects and their identifiers can be received using  &#39;GET /categories/&#39; (for more details see chapter <em>&quot;[5. Resource <code>/categories/</code> (Catalog of product categories, Collection)]&quot;</em>) </p>
<h3 id="6-1-">6.1. Object structure:</h3>
<table>
<thead>
<tr>
<th>Field name</th>
<th>Field type</th>
<th style="text-align:center">size</th>
<th style="text-align:center">Required</th>
<th>Read only</th>
<th style="text-align:left">Remark</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td>yes</td>
<td style="text-align:left">url of this object</td>
</tr>
<tr>
<td><code>category_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">has to be unique and correspond to an <code>id</code> of the product category from a client's accounting application</td>
</tr>
<tr>
<td><code>parent_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">так</td>
<td>ні</td>
<td style="text-align:left">Parent category identifier or null (for superordinate category). <code>parent_id</code> has to correspond to an <code>id</code> of the product category from a client's accounting application</td>
</tr>
<tr>
<td><code>name</code></td>
<td>line</td>
<td style="text-align:center">100</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">product category name</td>
</tr>
<tr>
<td><code>parent_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">ні</td>
<td>так</td>
<td style="text-align:left"> parent categoryURL </td>
</tr>
</tbody>
</table>
<h3 id="6-2-">6.2. Available commands:</h3>
<p>The following commands are used with the <code>/categories/{id}</code> resource: </p>
<ul>
<li><code>GET</code> - to get an object with  <code>category_id={id}</code></li>
<li><code>PUT</code> - to replace an object on server with a new object </li>
<li><code>PATCH</code> - to change the value of <em>particular</em>  fields of an object </li>
<li><code>DELETE</code> - to delete from the <em>Catalog of product categories</em> an object with <code>category_id={id}</code></li>
<li><code>OPTIONS</code> - meta information about an object structure </li>
<li><code>HEAD</code> - similar to <code>GET</code>, but you receive only a heading of an answer </li>
</ul>
<h4 id="6-2-1-get-category_id-id-">6.2.1. <code>GET</code> - to get an object with <code>category_id={id}</code></h4>
<p>Command type: <code>GET http://api.datawiz.io/api/v1/categories/1-1</code> - to receive an object with <code>category_id=&quot;1-1&quot;</code> </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - to receive a response from a server in JSON format </li>
<li><code>.api</code> - to receive a response from a server in HTML format (test platform) </li>
</ul>
<h5 id="-">Parameters:</h5>
<ul>
<li><code>format=json|api</code> - to set a data format. Similar to stated above suffixes </li>
</ul>
<h5 id="-">Server's response:</h5>
<p>If one sends to server <code>GET /categories/{id}</code> command with an empty body, the server returns an object of a requested structure in JSON format or an error report. </p>
<p>For example, <code>GET http://api.datawiz.io/api/v1/categories/126/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/126/&quot;, 
    &quot;category_id&quot;: &quot;126&quot;, 
    &quot;name&quot;: &quot;Gastronomy&quot;, 
    &quot;parent_id&quot;: &quot;2&quot;, 
    &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;
}
</code></pre><h5 id="-">Error report:</h5>
<p>In case of an error, server returns a response with a corresponding status and an error report in  <code>detail</code> key: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="6-2-2-put-categories-id-">6.2.2. <code>PUT /categories/{id}/</code> - to replace an object on server with a new object</h4>
<p>This request works as two sequential requests: 
1 to delete an object with old  category_id = {id} (<code>DELETE</code>) 
2 to create a new object with new  <code>category_id</code> (<code>POST</code>) </p>
<p>Command type: <code>PUT http://api.datawiz.io/api/v1/categories/126/.json</code> - to replace the object with  category_id=&quot;126&quot; into another one</p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - to interact with a server in JSON format </li>
<li><code>.api</code> - to interact with a server in HTML format (test platform)</li>
</ul>
<h5 id="-">Parameters:</h5>
<ul>
<li><code>format=json</code> - to interact with a server in JSON format</li>
<li><code>format=api</code> - to interact with a server in HTML format (test platform)</li>
</ul>
<h5 id="-">Request data:</h5>
<p>Request contains JSON object with new value of an object</p>
<p>All three fields are important: <code>category_id</code>, <code>parent_id</code> and <code>name</code>. <code>parent_id</code> field can have null value if the category doesn't have parent (superordinate category). The order of fields is not important.</p>
<p>Example of a request to replace an object in the <em>list of point-of-sale terminals</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/categories/126/.json</code> </p>
<pre><code>{
     &quot;category_id&quot;: &quot;126&quot;, 
     &quot;name&quot;: &quot;Gastronomy(new)&quot;,
     &quot;parent_id&quot;: &quot;3&quot;
}
</code></pre><p>Here fields <code>parent_id</code> and <code>name</code> are replaced. It should be stated that when changing the value of a key field (<code>identifier</code>, in this case- <code>category_id</code>), ) the  field will change everywhere and all relations will be saved.</p>
<h5 id="-">Server's response:</h5>
<p>At a particular request processing the server returns  200 status code and object creation details.  </p>
<p>Example of a server's response: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/categories/126/
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Constraints:</h5>
<ul>
<li>If an object with <code>category_id</code> already exists on the server, the request will replace the object on server without notification.</li>
<li>•	One can not add to server an object if there is already no parent category with an indicated <code>parent_id</code> </li>
<li>The <code>name</code> field can not be empty.</li>
</ul>
<h5 id="-">Error report:</h5>
<p>In case of an error, server returns a response with a corresponding status and an error report next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the  <code>non_field_errors</code> key. </p>
<p>Example of server's response with an error  (<code>name</code> field is empty): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="6-2-3-patch-categories-id-">6.2.3. <code>PATCH /categories/{id}/</code> - to change the value of <em>particular </em> fields of an object</h4>
<p>Command<code>PATCH</code> is used to change particular fields of an object. Command <code>PATCH</code> is similar to  <code>PUT</code>, but here you can state not only an entire object, but only fields that have to be changed.</p>
<p>Command type: <code>PATCH http://api.datawiz.io/api/v1/categories/1-100/.json</code> - to remove particular fields of the object with <code>category_id=1-100</code> to another ones </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - to interact with a server in JSON format </li>
<li><code>.api</code> - to interact with a server in HTML format (test platform)</li>
</ul>
<h5 id="-">Parameters:</h5>
<ul>
<li><code>format=json</code> - to interact with a server in JSON format</li>
<li><code>format=api</code> - to interact with a server in HTML format (test platform)</li>
</ul>
<h5 id="-">Request data:</h5>
<p>Request contains JSON object with new value of particular field of an object </p>
<p>All three fields are important: <code>category_id</code>, <code>shop_id</code> and <code>name</code>. </p>
<p>Example of a request to change the value of  <code>name</code> field for an object with <code>category_id=100</code> in the <em>Catalog of product categories</em>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/categories/100/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;category #100&quot; 
}
</code></pre><h5 id="-">Server's response:</h5>
<p>At a particular request processing the server returns  200 status code and a changed object with filled <code>url</code> field. </p>
<p>Remark! If the <code>category_id</code>field was changed, the <code>url</code> field will change as well! </p>
<p>Example of a server's response: </p>
<pre><code>HTTP 200 OK 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/100/&quot;, 
    &quot;category_id&quot;: &quot;100&quot;, 
    &quot;name&quot;: &quot;category #100&quot;, 
    &quot;parent_id&quot;: &quot;3&quot;, 
    &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/3/&quot;
}
</code></pre><h5 id="-constraints-">Constraints:</h5>
<ul>
<li>If an object with  <code>category_id</code> already exists on the server, the request will replace the object on server without notification.</li>
<li>•	One can not add to server an object if there is already no parent category with an indicated <code>parent_id</code> </li>
<li>The <code>name</code> field can not be empty.</li>
</ul>
<h5 id="-">Error report:</h5>
<p>In case of an error, server returns a response with a corresponding status and an error report next to the field, related to that error. If an error is not only about one field, but the whole object, the report will appear next to the key <code>non_field_errors</code>. </p>
<p>Example of server's response with an error (<code>name</code> field is empty): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="6-2-4-delete-categories-id-">6.2.4. <code>DELETE /categories/{id}/</code> - delete from the  <em>Catalog of product categories</em></h4>
<p>Command <code>DELETE</code> is used to extract a particular object from the <em>Catalog of product categories</em> </p>
<p>Command type: <code>DELETE http://api.datawiz.io/api/v1/categories/100/</code> - delete the object with category_id=<code>100</code></p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - to interact with a server in JSON format </li>
<li><code>.api</code> - to interact with a server in HTML format (test platform)</li>
</ul>
<h5 id="-">Параметри:</h5>
<ul>
<li><code>format=json</code> - to interact with a server in JSON format</li>
<li><code>format=api</code> - to interact with a server in HTML format (test platform)</li>
</ul>
<h5 id="-">Request data:</h5>
<p>The request doesn't have to contain anything. </p>
<h5 id="-">Server's response:</h5>
<p>At a particular request processing the server returns <em>204 NO CONTENT</em>.</p>
<p>Example of a server's response: </p>
<pre><code>HTTP 204 NO CONTENT 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
</code></pre><h5 id="-constraints-">Constraints:</h5>
<ul>
<li>•	You can not delete a category if it has &#39;children&#39; or some objects from the Catalog of products refer to it. </li>
</ul>
<h5 id="-">Error report:</h5>
<p>In case of an error, server returns a response with a corresponding status and an error report in <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="6-2-5-options-categories-id-">6.2.5.<code>OPTIONS /categories/{id}/</code> - meta information about an object structure</h4>
<p>The following JSON structure returns at this command: </p>
<p><code>OPTIONS /api/v1/categories/100/</code> </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;name&quot;: &quot;Category Instance&quot;, 
    &quot;description&quot;: &quot;Categories&quot;, 
    &quot;renders&quot;: [
        &quot;application/json&quot;, 
        &quot;text/html&quot;
    ], 
    &quot;parses&quot;: [
        &quot;application/json&quot;, 
        &quot;application/x-www-form-urlencoded&quot;, 
        &quot;multipart/form-data&quot;
    ], 
    &quot;actions&quot;: {
        &quot;PUT&quot;: {
            &quot;url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }, 
            &quot;category_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;name&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;label&quot;: &quot;name&quot;, 
                &quot;max_length&quot;: 200
            }, 
            &quot;parent_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;parent_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }
        }
    }
}
</code></pre>