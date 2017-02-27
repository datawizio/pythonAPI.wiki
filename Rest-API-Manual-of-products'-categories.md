<h2 id="5-categories-">5. Resource <code>/categories/</code> (Manual of products'  categories, Collections)</h2>
<p><em>Manual of products' categories</em> - is an hierarchical (treelike) list of products' categories. With the help of resource <code>/categories/</code> you can get the access to the list of products' categories, and also add new categories to the manual and delete the unnecessary ones. </p>
<h3 id="5-1-">5.1. Object's structure:</h3>
<table>
<thead>
<tr>
<th>Name of the field</th>
<th>Type of the field</th>
<th style="text-align:center">size</th>
<th style="text-align:center">Necessary</th>
<th>Only reading</th>
<th style="text-align:left">Note</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td>yes</td>
<td style="text-align:left">url of the object</td>
</tr>
<tr>
<td><code>category_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">should be unique and correspond to <code>id</code> of the product's category from the client's account program </td>
</tr>
<tr>
<td><code>parent_id</code></td>
<td>line</td>
<td style="text-align:center">50</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">identificator of the parent category or null (for the categories of the upper level). <code>parent_id</code> should correspond to <code>id</code> of the product's category from the client's account program</td>
</tr>
<tr>
<td><code>name</code></td>
<td>line</td>
<td style="text-align:center">100</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">name of the product's category</td>
</tr>
<tr>
<td><code>parent_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td>yes</td>
<td style="text-align:left">URL of the parent's category </td>
</tr>
</tbody>
</table>
<h3 id="5-2-">5.2. Available commands</h3>
<p>With resource <code>/categories/</code> following commands are performed: </p>
<ul>
<li><code>GET</code> - get one page of the collection </li>
<li><code>POST</code> - add new product's category or the list of categories to <em>Manual of products' categories</em> </li>
<li><code>OPTIONS</code> - meta-information on the object's structure</li>
<li><code>HEAD</code> - analog of <code>GET</code>, but returns only the title of the answer</li>
</ul>
<h4 id="5-2-1-get-categories-">5.2.1. <code>GET /categories/</code> - get one page of the collection.</h4>
<p>Type of the command: <code>GET http://api.datawiz.io/api/v1/categories/</code> </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - Get the answer from the server in JSON format </li>
<li><code>.api</code> - Get the answer from the server in HTML format (test platform) </li>
</ul>
<h5 id="-">Parameters:</h5>
<ul>
<li><code>format=json|api</code> - analog of the above suffixes </li>
<li><code>page_size={nn}</code> - set up the size of the page equal <code>{nn}</code> objects </li>
<li><code>page={n}</code> - load the page <code>{n}</code></li>
<li><code>parent_id={n}</code> - show only categories which belong to the parent category from <code>category id={n}</code></li>
<li><code>search = {substring}</code> - show only objects in whose field <code>name</code> fragment<em>&quot;{substring}&quot; was found </em></li>
<li><code>ordering=name</code> - sort in the field in alphabetical order (from smallest - to biggest) </li>
<li><code>ordering=-name</code> - sort in the field in alphabetical order </li>
</ul>
<h5 id="-">Answer from the server:</h5>
<p>Object &quot;collection&quot; from four fields (<code>count</code>,<code>next</code>, <code>previous</code>,<code>results</code>). </p>
<p>Sample of empty collection received after request: </p>
<p><code>GET http://api.datawiz.io/api/v1/categories/.json/?search=unknown-name</code> </p>
<pre><code>{
     &quot;count&quot;: 0, 
     &quot;next&quot;: null, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [] 
}
</code></pre><p>Sample of collection consisting of 2 elements received after request: &quot;return all &#39;children&#39; of the given category&quot;: 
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
</code></pre><h5 id="-">Error notification:</h5>
<p>In the case of the server error, the answer with the appropriate status returns, and also notification about the error posted in the key <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="5-2-2-post-categories-">5.2.2. <code>POST /categories/</code> - add one object to <em>Manual of products' categories</em></h4>
<p>Type of the command: <code>POST http://api.datawiz.io/api/v1/categories/?format=json</code> </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - Interact with the server in JSON format </li>
<li><code>.api</code> - Interact with the server in HTML format (test platform)</li>
</ul>
<h5 id="-">Parametres:</h5>
<ul>
<li><code>format=json</code> - Interact with the server in JSON format </li>
<li><code>format=api</code> - Interact with the server in HTML format (test platform) </li>
</ul>
<h5 id="-">Data request:</h5>
<p>In the request JSON-object e.g. <em>dictionary (dictionary)</em> is delivered, which describes the new category. All fields are important: <code>category_id</code>, <code>parent_id</code> and <code>name</code>. Field <code>parent_id</code> can be null, if the category does not have the parent category (upper-level category). The order of the fields is not fundamental.</p>
<p>Sample of request to add one new object to <em>Manual of products' categories</em>: 
<code>POST http://api.datawiz.io/api/v1/categories/.json</code> </p>
<pre><code>{
    &quot;category_id&quot;: &quot;124&quot;, 
    &quot;name&quot;: &quot;Bakery&quot;, 
    &quot;parent_id&quot;: &quot;2&quot;, 
}
</code></pre><h5 id="-">Answer of the server:</h5>
<p>If the request was processed properly, server returns the code of status 201 and status of the object's creation. </p>
<p>Sample of the answer of the server: </p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Location: http://api.datawiz.io/api/v1/categories/124/
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Terms and Constraints (Constraints):</h5>
<ul>
<li>If the object with the identificator <code>category_id</code> already exists on the server, then the given request replaces the object on the server (replace) without warning.</li>
<li>The object can not be added to the server if the parent category does not exist with the mentioned identificator <code>parent_id</code> </li>
<li>Field <code>name</code> can not be empty .</li>
</ul>
<h5 id="-">Error notification:</h5>
<p>In the case of the error server returns the answer with the corresponding status and the error notification noted opposite the name of the field with which this error is connected. If the error concerns not the certan field but the whole object, then the error notification will be noted opposite the key <code>non_field_errors</code>. </p>
<p>NOTE. Every error notification embodies <em>collection</em> (<em>file</em>) of lines of symbols. </p>
<p>Sample of the answer of the server if the error occurs (field <code>name</code> is empty): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{ 
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="5-2-3-post-categories-bulk-">5.2.3. <code>POST /categories/</code> - batch (<em>bulk</em>) object's addition to <em>Manual of products' categories</em></h4>
<p>Type of the command: <code>POST http://api.datawiz.io/api/v1/categories/?format=json</code> </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> -Interact with the server in JSON format </li>
<li><code>.api</code> - Interact with the server in HTML format (test platform)</li>
</ul>
<h5 id="-">Parametres:</h5>
<ul>
<li>`format=json - Interact with the server in JSON format </li>
<li>`format=api - Interact with the server in HTML format (test platform) </li>
</ul>
<h5 id="-">Data request:</h5>
<p>In the request JSON-object e.g. <em>list (list)</em> is delivered, which contains one or more objects which describe the new category. Transfer to the server not one by one but block-by-block allows to increase the data transfer rate.</p>
<p>Sample of the request to add three new objects to <em>Manual of products' categories</em>:
<code>POST http://api.datawiz.io/api/v1/categories/.json</code> </p>
<pre><code>[
    {
        &quot;category_id&quot;: &quot;124&quot;, 
        &quot;name&quot;: &quot;Bakery&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    },
    {
        &quot;category_id&quot;: &quot;125&quot;, 
        &quot;name&quot;: &quot;Dairy products&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    },
    {
        &quot;category_id&quot;: &quot;126&quot;, 
        &quot;name&quot;: &quot;Cookery&quot;, 
        &quot;parent_id&quot;: &quot;2&quot; 
    }
]
</code></pre><h5 id="-">Answer of the server:</h5>
<p>If the request was processed properly, server returns the code of status 201 and statistics of added/edited objects. </p>
<p>Sample of the answer of the server:</p>
<pre><code>HTTP 201 CREATED
Content-Type: application/json
Vary: Accept
Allow: GET, POST, HEAD, OPTIONS

{
    &quot;updated&quot;: 1, 
    &quot;inserted&quot;: 2
}
</code></pre><h5 id="-constraints-">Terms and constraints (Constraints):</h5>
<ul>
<li>If the object with the identificator <code>category_id</code> already exists on the server, then the given request replaces the object on the server (replace) without warning.</li>
<li>The object can not be added to the server if the parent category does not ALREADY exist with the mentioned identificator <code>parent_id</code> </li>
<li>Field <code>name</code> can not be empty.</li>
</ul>
<h5 id="-">Error notification:</h5>
<p>In the case of the error server returns the answer with the corresponding status and the error notification noted in the position of the object where the error happenned, opposite the name of the field with which this error is connected. If the error concerns not the certan field but the whole object, then the error notification will be noted opposite the key <code>non_field_errors</code>. </p>
<p>NOTE. Every error notification embodies <em>collection</em> (<em>file</em>) of lines of symbols. </p>
<p>Sample of the answer of the server if the error occurs (field <code>parent_id</code> of the first object is transfered incorrectly): </p>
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
</code></pre><p>Apparently the error occured in the first object in the field <code>parent_id</code>. Here the reason of the error is noted.</p>
<h4 id="5-2-4-options-categories-">5.2.4. <code>OPTIONS /categories/</code> - meta-information on the object's structure</h4>
<p>JSON-structure is returned when the given command is performed: </p>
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
</code></pre><h2 id="6-categories-id-">6. Resource <code>categories/{id}</code> - defined object from <em>Manual of products' categories</em></h2>
<p>When using resource <code>/categories/{id}</code> you can get from the server, modificate entirely or partly, and also delete the chosen object from <em>Manual of products' categories</em>. In order to choose the needed object you should change <code>{id}</code> in URL resource to the identificator from field <code>category_id</code> of the existing object. The list of the existing objects and their identificators you can get when using command &#39;GET /categories/&#39; (for more information see paragraph <em>&quot;[5. Resource <code>/categories/</code> (Manual of products' categories, Collection)]&quot;</em>) </p>
<h3 id="6-1-">6.1. Object's structure:</h3>
<table>
<thead>
<tr>
<th>Name of the field</th>
<th>Type of the field</th>
<th style="text-align:center">size</th>
<th style="text-align:center">Necessary</th>
<th>Only reading</th>
<th style="text-align:left">Note</th>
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
<td style="text-align:left">should be unique and correspond to <code>id</code> of the product's category from the client's account program</td>
</tr>
<tr>
<td><code>parent_id</code></td>
<td>рядок</td>
<td style="text-align:center">50</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">identificator of the parent category or null (for the categories of the upper level). <code>parent_id</code> should correspond to <code>id</code> of the product's category from the client's account program</td>
</tr>
<tr>
<td><code>name</code></td>
<td>line</td>
<td style="text-align:center">100</td>
<td style="text-align:center">yes</td>
<td>no</td>
<td style="text-align:left">name of the product's category</td>
</tr>
<tr>
<td><code>parent_url</code></td>
<td>URL</td>
<td style="text-align:center"></td>
<td style="text-align:center">no</td>
<td>yes</td>
<td style="text-align:left">URL of the parent's category</td>
</tr>
</tbody>
</table>
<h3 id="6-2-">6.2. Available commands:</h3>
<p>With resource <code>/categories/{id}</code> following commands are performed: </p>
<ul>
<li><code>GET</code> - get object from <code>category_id={id}</code></li>
<li><code>PUT</code> - <em>entirely</em> replace the objet on the server by a new one </li>
<li><code>PATCH</code> - change the meaning of <em>specific</em> firlds of the object </li>
<li><code>DELETE</code> - remove from <em>Manual of products' categories</em> object with <code>category_id={id}</code></li>
<li><code>OPTIONS</code> - meta-information on the object's structure </li>
<li><code>HEAD</code> - analog of <code>GET</code>, but returns only the title of the answer </li>
</ul>
<h4 id="6-2-1-get-category_id-id-">6.2.1. <code>GET</code> - get object from <code>category_id={id}</code></h4>
<p>Type of the command: <code>GET http://api.datawiz.io/api/v1/categories/1-1</code> - get object from <code>category_id=&quot;1-1&quot;</code> </p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - Get the answer from the server in JSON format </li>
<li><code>.api</code> - Get the answer from the server in HTML format (test platform) </li>
</ul>
<h5 id="-">Parametres:</h5>
<ul>
<li><code>format=json|api</code> - determine data format. Analog of the above suffixes </li>
</ul>
<h5 id="-">Answer from the server:</h5>
<p>When the command <code>GET /categories/{id}</code> is send to the server with the empty body request, server returns object of the stated structure in JSON format or the error notification. </p>
<p>Example, <code>GET http://api.datawiz.io/api/v1/categories/126/.json</code>: </p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH

{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/categories/126/&quot;, 
    &quot;category_id&quot;: &quot;126&quot;, 
    &quot;name&quot;: &quot;Cookery&quot;, 
    &quot;parent_id&quot;: &quot;2&quot;, 
    &quot;parent_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/2/&quot;
}
</code></pre><h5 id="-">Error notification:</h5>
<p>In the case of the error, server returns the answer with the appropriate status, and also the error notification posted in the key <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="6-2-2-put-categories-id-">6.2.2. <code>PUT /categories/{id}/</code> - <em>entirely</em> replace the object on the server by a new one</h4>
<p>Practically this request works as two sequential requests: 
1 Delete the object with the old category_id = {id} (<code>DELETE</code>) 
2 Create new object with new <code>category_id</code> (<code>POST</code>) </p>
<p>Type of the command: <code>PUT http://api.datawiz.io/api/v1/categories/126/.json</code> - replace the object from category_id=&quot;126&quot; with another</p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - Interact with the server in JSON format </li>
<li><code>.api</code> - Interact with the server in HTML format (test platform)</li>
</ul>
<h5 id="-">Parametres:</h5>
<ul>
<li><code>format=json</code> - Interact with the server in JSON format</li>
<li><code>format=api</code> - Interact with the server in HTML format (test platform)</li>
</ul>
<h5 id="-">Data request:</h5>
<p>In the request JSON-object is transmitted with the new meaning of the object </p>
<p>All three fields are important: <code>category_id</code>, <code>parent_id</code> and <code>name</code>. Field <code>parent_id</code> can be null, if the category has no parent (upper-level category). The order of the fields is not fundamental.</p>
<p>Sample of request to replace object in <em>List of cashiers' terminals</em>: </p>
<p><code>PUT http://api.datawiz.io/api/v1/categories/126/.json</code> </p>
<pre><code>{
     &quot;category_id&quot;: &quot;126&quot;, 
     &quot;name&quot;: &quot;Cookery (new)&quot;,
     &quot;parent_id&quot;: &quot;3&quot;
}
</code></pre><p>Here fields <code>parent_id</code> and <code>name</code> are replaced. Notice that if the meaning of the key field is replaced (<code>identifier</code>, in our case - <code>category_id</code>), this field changes everywhere and all the connections will be saved.</p>
<h5 id="-">Answer of the server:</h5>
<p>If the request was processed properly, server returns the code of status 200 and status of the object's creation. </p>
<p>Sample of the answer of the server: </p>
<pre><code>HTTP 201 CREATED 
Content-Type: application/json 
Vary: Accept 
Location: http://api.datawiz.io/api/v1/categories/126/
Allow: GET, POST, HEAD, OPTIONS 

{
    &quot;updated&quot;: 0, 
    &quot;inserted&quot;: 1
}
</code></pre><h5 id="-constraints-">Constraints(Constraints):</h5>
<ul>
<li>If the object with the identificator <code>category_id</code> already exists on the server, then the given request replaces the object on the server (replace) without warning.</li>
<li>The object can not be added to the server if the parent category does not ALREADY exist with the mentioned identificator <code>parent_id</code> </li>
<li>Field <code>name</code> can not be empty.</li>
</ul>
<h5 id="-">Error notification:</h5>
<p>In the case of the error server returns the answer with the corresponding status and the error notification noted opposite the name of the field with which this error is connected. If the error concerns not the certan field but the whole object, then the error notification will be noted opposite the key <code>non_field_errors</code>. </p>
<p>NOTE. Every error notification embodies <em>collection</em> (<em>file</em>) of lines of symbols. </p>
<p>Sample of the answer of the server if the error occurs (field <code>name</code> is empty): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="6-2-3-patch-categories-id-">6.2.3. <code>PATCH /categories/{id}/</code> - change the meaning of the <em>specific</em> fields of the object</h4>
<p>Command <code>PATCH</code> is used is specific fields of the object should be changed. Command <code>PATCH</code> is similar to command <code>PUT</code>, but here you can instruct not the entire object, but only those fields needed to be changed. </p>
<p>Type of command: <code>PATCH http://api.datawiz.io/api/v1/categories/1-100/.json</code> - change specific fields of the object from <code>category_id=1-100</code> to others</p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - Interact with the server in JSON format </li>
<li><code>.api</code> -  Interact with the server in HTML format (test platform)</li>
</ul>
<h5 id="-">Parametres:</h5>
<ul>
<li><code>format=json</code> - Interact with the server in JSON format</li>
<li><code>format=api</code> - Interact with the server in HTML format (test platform)</li>
</ul>
<h5 id="-">Data request:</h5>
<p>In the request JSON-object with the new meaning of <em>specific</em> fields of objects is delivered </p>
<p>All three fields are important: <code>category_id</code>, <code>shop_id</code> and <code>name</code>. </p>
<p>Sample of request to change the meaning of the field <code>name</code> for the object from <code>category_id=100</code> in <em>Manual of products' categories</em>: </p>
<p><code>PATCH http://api.datawiz.io/api/v1/categories/100/.json</code> </p>
<pre><code>{
     &quot;name&quot;: &quot;category #100&quot; 
}
</code></pre><h5 id="-">Answer of the server:</h5>
<p>If the request was processed properly, server returns the code of status 200 and the modified object with completed field <code>url</code>. </p>
<p>NOTE! If the field <code>category_id</code> was changed, then the field <code>url</code> also changes! </p>
<p>Sample of the answer of the server: </p>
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
</code></pre><h5 id="-constraints-">Constraints (Constraints):</h5>
<ul>
<li>If the object with the identificator <code>category_id</code> already exists on the server, then the given request replaces the object on the server (replace) without warning.</li>
<li>The object can not be added to the server if the parent category does not ALREADY exist with the mentioned identificator <code>parent_id</code> </li>
<li>Field <code>name</code> can not be empty.</li>
</ul>
<h5 id="-">Error notification:</h5>
<p>In the case of the error server returns the answer with the corresponding status and the error notification noted opposite the name of the field with which this error is connected.  If the error concerns not the certan field but the whole object, then the error notification will be noted opposite the key <code>non_field_errors</code>. </p>
<p>NOTE. Every error notification embodies <em>collection</em> (<em>file</em>) of lines of symbols. </p>
<p>Sample of the answer of the server if the error occurs (field <code>name</code> is empty): </p>
<pre><code>HTTP 400 BAD REQUEST 
Content-Type: application/json 
Vary: Accept 
Allow: GET, POST, HEAD, OPTIONS 
{
     &quot;name&quot;: [
         &quot;This field is required.&quot; 
     ] 
}
</code></pre><h4 id="6-2-4-delete-categories-id-">6.2.4. <code>DELETE /categories/{id}/</code> - delete from <em>Manual of products' categories</em></h4>
<p>Command <code>DELETE</code> is used to delete the certain object from <em>Manual of products' categories</em> </p>
<p>Type of command: <code>DELETE http://api.datawiz.io/api/v1/categories/100/</code> - delete object from category_id=<code>100</code></p>
<h5 id="-">Suffixes:</h5>
<ul>
<li><code>.json</code> - Interact with the server in JSON format </li>
<li><code>.api</code> - Interact with the server in HTML format (test platform)</li>
</ul>
<h5 id="-">Parametres:</h5>
<ul>
<li><code>format=json</code> - Interact with the server in JSON format</li>
<li><code>format=api</code> - Interact with the server in HTML format (test platform)</li>
</ul>
<h5 id="-">Data request:</h5>
<p>Nothing should be transmitted in the request. </p>
<h5 id="-">Answer of the server:</h5>
<p>If the request was processed properly, server returns the code of status <em>204 NO CONTENT</em>.</p>
<p>Sample of the answer of the server: </p>
<pre><code>HTTP 204 NO CONTENT 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
</code></pre><h5 id="-constraints-">Constraints(Constraints):</h5>
<ul>
<li>The category can not be deleted if it has &#39;children&#39; and/or objects from <em>Manual of nomenclature</em> (<em>Manual of products'</em>) are referred to it</li>
</ul>
<h5 id="-">Error notification:</h5>
<p>In the case of the error server returns the answer with the corresponding status and the error notification noted in the key <code>detail</code>: </p>
<pre><code>HTTP 404 NOT FOUND 
Content-Type: application/json 
Vary: Accept 
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH 

{
     &quot;detail&quot;: &quot;Not found&quot; 
}
</code></pre><h4 id="6-2-5-options-categories-id-">6.2.5.<code>OPTIONS /categories/{id}/</code> - meta-information on the object's structure</h4>
<p>When the command is performed the given JSON-structure is returned: </p>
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