

<h1 id="datawiz-business-intelligent-application-program-interface-v-1">Datawiz Business Intelligent Application Program Interface v.1</h1>
<p>Datawiz BI is an Internet based service for analysis of retail-data provided by company's clients. To start using the service simply upload source data (receipts and some information) covering a significant time span (a year or more) and update it every day. Application Program Interface will help you with that  - <a href="https://ru.wikipedia.org/wiki/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F_%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B9">API</a> -  &quot;Datawiz BI API v.1.&quot; </p>
<p>The interaction between Datawiz BI and a client is a typical client-server pattern, where Datawiz BI is the server and clients' software is the client. Based on this, we can easily figure out the key elements of their interaction:</p>
<ol>
<li>Client addresses a server and establishes a connection </li>
<li>Client sends a request to a server</li>
<li>Server returns information or an error code</li>
<li>Connection stops</li>
</ol>
<p>About the realization. Datawiz BI API v.1 uses [REST] technology (<a href="http://uk.wikipedia.org/wiki/REST">http://uk.wikipedia.org/wiki/REST</a>), that simplifies the interaction between client and server. Hereinafter Datawiz BI API is shortened to  REST API and lets get acquainted with its main elements:</p>
<h2 id="-rest-api-">Short description of REST API:</h2>
<h3 id="-">Resources</h3>
<p>To provide a server - client interaction REST API uses a standard HTTP protocol. According to this protocol, all information in the network is referred to as <code>resources</code>. Each <code>resource</code> has its unique  <em>Unified Resource Locator</em> - [URL] (<a href="http://uk.wikipedia.org/wiki/URL">http://uk.wikipedia.org/wiki/URL</a>)) - address that helps to identify a resource. </p>
<p>An example of a resource: <a href="http://api.datawiz.io/api/v1/">http://api.datawiz.io/api/v1/</a> - shows a root entry of REST API v.1 service [datawiz BI] (<a href="http://api.datawiz.io">http://api.datawiz.io</a>) </p>
<p>As you see, the resource looks like a file system path, indicating an object inside. If you take a closer look you may notice:  root directory - <code>//</code>; first level - domen name (<code>api.datawiz.io</code>); then there is a root directory name (<code>api</code>) on the server, next level - its specification (<code>v1</code>) and so on...</p>
<h3 id="-">Commands</h3>
<p>Client - server interaction within HTTP protocol starts with a client's request to the server. The client sends a request header and body to the server, stating <code>command</code> and all other necessary parameters in the header and the body contains a level (in JSON format) that has to be added or replaced on the server. A result of the client - server interaction is a server's response (header and body) with HTTP-code of the answer and data (in JSON format). The cycle of client - server interaction repeats. </p>
<p>A standard set of HTTP protocol commands is used for the resource management: </p>
<table>
<thead>
<tr>
<th>Command</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>GET</code></td>
<td>to receive information from server</td>
</tr>
<tr>
<td><code>POST</code></td>
<td>to add information to server</td>
</tr>
<tr>
<td><code>PUT</code></td>
<td>to change (modify) information on server</td>
</tr>
<tr>
<td><code>PATCH</code></td>
<td>to change particular information (for example, not the whole object but some particular components)</td>
</tr>
<tr>
<td><code>DELETE</code></td>
<td>to delete information from server</td>
</tr>
<tr>
<td><code>OPTIONS</code></td>
<td>to receive meta data about recourse</td>
</tr>
<tr>
<td><code>HEAD</code></td>
<td>analogue of <code>GET</code>, but you receive only header without a body</td>
</tr>
</tbody>
</table>
<h3 id="-">Data format</h3>
<p>Objects in the request body are provided in a certain format. The most popular formats for structural information presentation REST API are [JSON] (<a href="http://uk.wikipedia.org/wiki/JSON">http://uk.wikipedia.org/wiki/JSON</a>), [XML] (<a href="http://uk.wikipedia.org/wiki/XML">http://uk.wikipedia.org/wiki/XML</a>), [HTML] (<a href="http://uk.wikipedia.org/wiki/HTML">http://uk.wikipedia.org/wiki/HTML</a>). Datawiz BI API v.1 uses JSON format for interaction between application and HTML for presentation of API  at the address: <a href="http://api.datawiz.io/api/">http://api.datawiz.io/api/</a>. </p>
<p>Example of a server response in JSON format to a client request <code>GET http://api.datawiz.io/api/.json</code>: </p>
<pre><code>{
     &quot;v1&quot;: &quot;http://api.datawiz.io/api/v1/&quot;, 
     &quot;v2&quot;: &quot;not available yet&quot; 
}
</code></pre><p>The client can choose a data format. It can be done in several ways (presented in the descending order of their priority): </p>
<ol>
<li>Data format can be stated as URL suffix:  <code>.json</code> (JSON) чи <code>.api</code> (HTML). See previous example. </li>
<li>Data format can be stated as additional parameter <code>format</code>:<code>?Format=json</code> чи <code>?Format=api</code>. When suffix and parameter are stated at the same time, the suffix has a priority. Example: <code>http://api.datawiz.io/api/?Format=api</code>. </li>
<li>3.	Data format can be stated in the HTTP heading <code>Content-Type</code> indicating <code>application/json</code> or <code>application/html</code>. This method of selecting format works only in case when all other ways of stating a format are absent.</li>
<li>4.	If none of the presented methods in not used, <code>JSON</code> format is chosen by  default. </li>
</ol>
<h2 id="-rest-api-">REST API RESOURCES:</h2>
<p>There are 2 types of REST API resources: </p>
<ul>
<li>collections</li>
<li>objects </li>
</ul>
<h3 id="-">Collections</h3>
<p>Collections- are object lists. Collections are represented as JSON arrays and used to send requests to server or to receive from server several objects at one request. <em>Endpoint</em> of the collection is always a <em>recourse </em> name. </p>
<p>Examples of &quot;collection &quot;type endpoints: </p>
<ul>
<li><code>/Products/</code> - to receive the first 10 elements form an item master data or to send to the server a certain amount of items indicated by a client.</li>
<li><code>/Receipts/</code> - to receive form the server the first 10 receipts or to send to the server a certain amount of receipts indicated by a client.</li>
<li><code>/Receipts/1-1_20141120195527_297/cartitems/</code> - to receive a list (collection) of all purchases on the receipt with id=1-1_20141120195527_297</li>
</ul>
<h4 id="-">Control parameters of collections received from server</h4>
<p>Collections can contain from zero to several dozens or hundreds thousands of elements.  Receiving all these elements at once may overload a server, network and client's software, thus there is a need to limit the  information coming from server. </p>
<p>It can be done with the help  &quot;<em>pagination</em>&quot;  of collection (<em>pagenating</em>). &quot;<em>Pagination </em>&quot; means dividing collections into pages and loading only one page per one request. </p>
<p>To manage collection &quot;pagination&quot; additional URL parameters are used: </p>
<table>
<thead>
<tr>
<th>Parameters</th>
<th>Help</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>page_size</code></td>
<td><em>size of a page</em>. By default, if the parameter is not stated, the size is  - <code>10</code> elements) </td>
</tr>
<tr>
<td><code>page</code></td>
<td><em>page number</em>. By default, if the parameter is not stated, the first <code>page_size</code> elementsare loaded, which is - <code>page = 1</code>. </td>
</tr>
</tbody>
</table>
<h4 id="-">Structure of the collection</h4>
<p>For easy management of the collection (including &quot;<em>pagination </em>&quot;management) each collection returns a client JSON-dictionary with 4 parameters: </p>
<ul>
<li><code>Count</code> - overall number of objects in the collection </li>
<li><code>Next</code> - indicator (url) to the next &quot;page&quot;  of the collection  </li>
<li><code>Previous</code> - - indicator (url) to the previous &quot;page&quot; of the collection</li>
<li><code>Results</code> - array of all obects on the page. Number of the elements in the array is always smaller or equal to  <code>page_size</code>. </li>
</ul>
<p>Example of server response to a request:  &quot;to return a collection of 2 items form master data in json&quot;:format  </p>
<p><code>GET http://api.datawiz.io/api/v1/products/?Format=json&amp;page_size=2</code>: </p>
<pre><code>{
     &quot;count&quot;: 24880, 
     &quot;next&quot;: &quot;http://api.datawiz.io/api/v1/products/?page=2&amp;page_size=2&amp;format=json&quot;, 
     &quot;previous&quot;: null, 
     &quot;results&quot;: [
         {
             &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/17786/&quot;, 
             &quot;product_id&quot;: &quot;17786&quot;, 
             &quot;name&quot;: &quot;\&quot; La Festa \ &quot;Капучіно GV 12,5 * 10 * 8шт (нат/розч) (вершки&quot; 
         } 
         {
             &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/17785/&quot;, 
             &quot;product_id&quot;: &quot;17785&quot;, 
             &quot;name&quot;: &quot;\&quot; La Festa \ &quot;Капучіно GV 12,5х10х8шт (нат/розч) горіх&quot; 
         } 
     ] 
}
</code></pre><h4 id="-">Management of collections sent to the server</h4>
<p>The client manages object collections sent to the server. He can also choose a way of transferring data to the server - as singe objects or as a list. The following has to be emphasized: transferring single objects is a slow process and it is used when one or two objects have to be added of changed, while transferring a list significantly speeds up the process but makes management of separate objects more complicated. Moreover, the server has a limitation of transfered data size (approximately 200 Kb ~ 2000 objects), thus sometimes data has to be transfered to the server in segments.</p>
<h3 id="-">Objects</h3>
<p>Objects  - are data structures in the form of JSON dictionaries where key words (keys) are strings, and data - values of strings. Strings may indicate included structures (dictionaries and arrays), buinding a complex structure of the object. To receive information about the structure of the object, you can send an OPTIONS request to the server.. The <code>endpoint</code> of the object is a resource <em>identifier</em> </p>
<p>Examples of &quot;object &quot;type resources: </p>
<ul>
<li><code>/Products/*12345*</code> - - to interact with a particular element form item master data with id = 12345 </li>
<li><code>/Receipts/*12345*</code> - to get access to the receipt with id=12345 </li>
<li><code>/Receipts/*12345*/cartitems/*1*</code> - - to read the first line in the receipt with id = 12345 </li>
</ul>
<p>Example of server response to the request: &quot;to return an article form items master data with id=77087-24316 в форматі json&quot;: 
<code>GET http://api.datawiz.io/api/v1/products/77087-24316/.json</code>: </p>
<pre><code>{
    &quot;url&quot;: &quot;http://api.datawiz.io/api/v1/products/77087-24316/&quot;, 
    &quot;product_id&quot;: &quot;77087-24316&quot;, 
    &quot;name&quot;: &quot;. баликова н/к 1с. (ш/о/б) вак . (кг)&quot;, 
    &quot;category_id&quot;: &quot;79&quot;, 
    &quot;category_url&quot;: &quot;http://api.datawiz.io/api/v1/categories/79/&quot;, 
    &quot;unit_id&quot;: &quot;3-1-0&quot;, 
    &quot;unit_url&quot;: &quot;http://api.datawiz.io/api/v1/units/3-1-0/&quot;
}
</code></pre><p>If to state GET instead of OPTIONS to the same request, we will receive a description of the request structure: </p>
<p><code>OPTIONS http://api.datawiz.io/api/v1/products/77087-24316/.json</code></p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, PUT, DELETE, HEAD, OPTIONS, PATCH
{
    &quot;name&quot;: &quot;Product Instance&quot;, 
    &quot;description&quot;: &quot;Об'єкт &#39;Товар&#39; призначений для зберігання інформації про товар&quot;, 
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
            &quot;product_id&quot;: {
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
            &quot;category_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 100
            }, 
            &quot;category_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }, 
            &quot;unit_id&quot;: {
                &quot;type&quot;: &quot;string&quot;, 
                &quot;required&quot;: true, 
                &quot;read_only&quot;: false, 
                &quot;max_length&quot;: 50
            }, 
            &quot;unit_url&quot;: {
                &quot;type&quot;: &quot;field&quot;, 
                &quot;required&quot;: false, 
                &quot;read_only&quot;: true
            }
        }
    }
}
</code></pre><p>Description of the structure, received at <code>OPTIONS</code> request,helps to understand what data can be taken from the server and what data has to be prepared for alteration at the server. For example, when analyzing parameters <code>required</code> and <code>read_only</code> it is clear, what strings can be modified and which of then it is necessary to fill. </p>
<p>From presented above result of <code>OPTIONS</code> <code>command</code> we can see that in order to register a new item in master data you need to fill only 4 required strings:  <code>product_id</code>, <code>name</code>, <code>category_id</code> і <code>unit_id</code>. It is easy to guess, that category_id та unit_id strings are are identifiers form master data of &quot;Categories of items&quot; and &quot;Measurement units&quot;.</p>
<h3 id="-url-">Resource identifiers (<code>url</code> strings)</h3>
<p>Resource identifiers are used for reliable resource identification and their linkage. Object identifier is URL written in <code>url</code> string. Sometimes to load data from a linked object it is enough to read the <code>url</code> string and to use it in a GET request.  <code>url</code> strings are &quot;read only&quot; strings, thus is it not necessary to fill them when transferring objects to the server. </p>
<h3 id="-sandbox-">Test platform</h3>
<p>To get a better insight into REST API structure and commands it provides, you can use our <em>test platform</em> at <a href="http://api.datawiz.io/api/">http://api.datawiz.io/api/</a>. To receive an access just  use the same client name and password  you use for login into the resource web-interface  <a href="http://api.datawiz.io">http://api.datawiz.io</a></p>
<h3 id="-">Access authentication</h3>
<p>At the moment, REST API uses 2 models of authentication:</p>
<ol>
<li><a href="http://tools.ietf.org/html/rfc6749"><code>OAuth v2</code></a> - with the help of name and password</li>
<li>Signature authentication  (<a href="https://datatracker.ietf.org/doc/draft-cavage-http-signatures/"><code>HTTP Signature Authentication</code></a>) </li>
</ol>
<h1 id="-rest-api">REST API resource guide</h1>
<p>Now, let's get acquainted with REST API resources. In general, REST API provides access to 8 resources:</p>
<ol>
<li><code>Shops</code> - - list of client's shops (read only)</li>
<li><code>Terminals</code> - list of point-of-sale terminals for each shop</li>
<li><code>Categories</code> - hierarchic list of items categories</li>
<li><code>Units</code> - measurement units</li>
<li><code>Products</code> - list of items (goods)</li>
<li><code>Loyalty</code> - customer loyalty program</li>
<li><code>Cashiers</code> - list of cashiers</li>
<li><code>Receipts</code>/<code>Cartitems</code> - receipts</li>
</ol>
<p>Resources 1 - 7 are items master data and they are necessary for receiving correct information about point 8 Receipts.</p>
<p>All resources are related to each other. Here is a short description of relations:</p>
<ol>
<li>A service user  (<code>Client</code>) may change several shops (<code>Client-&gt;Shops</code>). But not less that one. &quot;One to many&quot; relation</li>
<li>A shop (<code>Shop</code>)may have several point-of-sale terminals (<code>Shop-&gt;Terminals</code>). But not less that one. &quot;One to many&quot; relation</li>
<li>List of categories (<code>Categories</code>) - - is a hierarchic structure. Hierarchy is created with the help of  <code>parent_id</code>,
string, where an identifier of a parent category is written . There is one primary element of the hierarchy, where
<code>parent_id</code> is not defined (empty) and contains a user's name in &quot;Category name&quot; string (the first level of hierarchy);
categories of the second level are top hierarchy  categories  of items.</li>
<li>Measurement units  (<code>Units</code>) can be whole (can be counted) (<code>pieces</code>) and fractional (can be divided into parts) (<code>kilos</code>).
Packages can also be measurement units (<code>box 12 pieces</code>)</li>
<li>List of items  (<code>Products</code>) contains product names. Each item is related (1:1 relation ) to a measurement unit (<code>Product-&gt;Unit</code>)
and to a category (<code>Product-&gt;Category</code>) (1:1 relation).In both cases, the relations have to be defined.</li>
<li>Loyalty program  (<code>Loyalty</code>) - is data about the client - participant of an loyalty program (identification card, name, birthday...)</li>
<li>List of cashiers  (<code>Cashiers</code>) - - is a global list (not related to one particular shop) of all cashiers (identifier, name)</li>
<li>Receipts . (<code>Receipts</code>) -- list of receipts. The central element of the structure. Each receipt is identified by a total of strings: 
&quot;receipt date&quot; (<code>date</code>)  + &quot;point-of-sale terminal&quot; (<code>terminal</code>) + &quot;receipt id&quot; (<code>check_id</code>) and has the following relations:</li>
</ol>
<ul>
<li><code>Receipt-&gt;Shop</code> (1:1 relation) - receipt linked to a shop. The relation has to be defined</li>
<li><code>Receipt-&gt;Terminal</code> (1:1 relation) - receipt is linked to a particular terminal. The relation has to be defined</li>
<li><code>Receipt-&gt;Cashier</code> (1:1 relation) - - receipt CAN BE linked to a cashier. The relation <strong> CAN</strong> be<strong>NOT DEFINED</strong></li>
<li><code>Receipt-&gt;Loyalty</code> (1:1 relation) - receipt CAN BE linked to a loyalty program (indicating a client making purchase) The relation <strong> CAN</strong> be<strong>NOT DEFINED</strong></li>
<li><code>Receipt-&gt;Cartitems</code> (1:N relation) - - receipt contains 0 or more  &quot;units of goods&quot; (<code>Cartitems</code>).
Each unit (<code>Cartitem</code>) indicates an item from the &quot;list of items&quot; (<code>Product</code>) (1:1 relation) (the relation has to be defined),contains a price per one item, quantity and overall price of the unit. Remark:  <code>Cartitems</code> is viewed not like separate resource, but like a part of <code>Receipt</code>.</li>
</ul>
<p>The list of main REST API resources can be found at <a href="http://api.datawiz.io/api/v1/">http://api.datawiz.io/api/v1/</a>. A request to this resource returns the following JSON object of <code>dictionary</code> type: 
Request: <code>GET http://api.datawiz.io/api/v1</code></p>
<pre><code>HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS

{
    &quot;terminals&quot;: &quot;http://api.datawiz.io/api/v1/terminals/&quot;, 
    &quot;products&quot;: &quot;http://api.datawiz.io/api/v1/products/&quot;, 
    &quot;cashiers&quot;: &quot;http://api.datawiz.io/api/v1/cashiers/&quot;, 
    &quot;units&quot;: &quot;http://api.datawiz.io/api/v1/units/&quot;, 
    &quot;shops&quot;: &quot;http://api.datawiz.io/api/v1/shops&quot;, 
    &quot;loyalty&quot;: &quot;http://api.datawiz.io/api/v1/loyalty/&quot;, 
    &quot;categories&quot;: &quot;http://api.datawiz.io/api/v1/categories/&quot;, 
    &quot;receipts&quot;: &quot;http://api.datawiz.io/api/v1/receipts/&quot;
}
</code></pre>