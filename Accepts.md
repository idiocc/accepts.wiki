Different clients such as browser might support different features and come from different regions of the world. Clients usually send the _Accept_, _Accept-Charset_, _Accept-Encoding_ and _Accept-Language_ HTTP headers, which are set on the server request object. Read more on [Content-Negotiation on MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation).

An instance of _Accepts_ is created with the request object, and is used to check which types, _etc_ the client supports.

The main API consists of 4 main functions:

- types
- encodings
- charsets
- languages

The rest of the methods (e.g., `type`, `lang`) are just aliases to the public functions.

<strong><a name="type-_goaaccepts">`_goa.Accepts`</a></strong>: Higher-Level Content Negotiation.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>types*</strong><br><strong>type*</strong></td>
  <td><em>function((string | !Array&lt;string&gt;)=, ...string): (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
  

  Check if the given `type(s)` is acceptable, returning the best match when true, otherwise `false`, in which case you should respond with 406 "Not Acceptable".

  The `type` value may be a single mime type string such as "application/json", the extension name such as "json" or an array `["json", "html", "text/plain"]`. When a list or array is given the _best_ match, if any is returned. When no types are given as arguments, returns all types accepted by the client in the preference order.

  _Examples_:

  - Accept: text/html

      ```js
    this.types('html') => "html"
    ```
  - Accept: text/＊, application/json

      ```js
    this.types('html') => "html"
    this.types('text/html') => "text/html"
    this.types('json', 'text') => "json"
    this.types('application/json') => "application/json"
    ```
  - Accept: text/＊, application/json

      ```js
    this.types('image/png') => false
    this.types('png') => false
    ```
  - Accept: text/＊;q=.5, application/json

      ```js
    this.types(['html', 'json']) => "json"
    this.types('html', 'json') => "json"
    ```
  - Accept: application/＊;q=0.2, image/jpeg;q=0.8, text/html, text/plain

      ```js
    this.types() => ["text/html", "text/plain",
      "image/jpeg", "application/＊"]
    ```
    </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>encodings*</strong><br><strong>encoding*</strong></td>
  <td><em>function((string | !Array&lt;string&gt;)=, ...string): (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
  Return accepted encodings or best fit based on <code>encodings</code>. Given <code>Accept-Encoding: gzip, deflate</code> an array sorted by quality is returned: <code>['gzip', 'deflate']</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>charsets*</strong><br><strong>charset*</strong></td>
  <td><em>function((string | !Array&lt;string&gt;)=, ...string): (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
  Return accepted charsets or best fit based on <code>charsets</code>. Given <code>Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5</code> an array sorted by quality is returned: <code>['utf-8', 'utf-7', 'iso-8859-1']</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>languages*</strong><br><strong>language*</strong><br><strong>langs*</strong><br><strong>lang*</strong></td>
  <td><em>function((string | !Array&lt;string&gt;)=, ...string): (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
  Return accepted languages or best fit based on <code>langs</code>. Given <code>Accept-Language: en;q=0.8, es, pt</code> an array sorted by quality is returned: <code>['es', 'pt', 'en']</code>.</td>
 </tr>
</table>