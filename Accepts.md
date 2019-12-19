Different clients such as browser might support different features and come from different regions of the world. Clients usually send the _Accept_, _Accept-Charset_, _Accept-Encoding_ and _Accept-Language_ HTTP headers, which are set on the server request object. Read more on [Content-Negotiation on MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation).

An instance of _Accepts_ is created with the request object, and is used to check which types, _etc_ the client supports.

The main API consists of 4 main functions:

- types
- encodings
- charsets
- languages

The rest of the methods (e.g., `type`, `lang`) are just aliases to the public functions.

__<a name="type-accepts">`Accepts`</a>__: Higher-Level Content Negotiation.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td><em>new (req: <a href="https://nodejs.org/api/http.html#http_class_http_incomingmessage" title="A readable stream that receives data from the client in chunks. The first argument of the http.Server.on(&quot;request&quot;) event.">!http.IncomingMessage</a>) => <a href="#type-accepts" title="Higher-Level Content Negotiation.">Accepts</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Create a new Accepts object for the given request from a client.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>types</ins><br><ins>type</ins><sup><em>alias</em></sup></td>
  <td><em>(type?: (!Array&lt;string&gt; | string), ...types: string[]) => (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Check if the given `type(s)` is acceptable, returning the best match when true, otherwise `false`, in which case you should respond with 406 "Not Acceptable".

The `type` value may be a single mime type string such as "application/json", the extension name such as "json" or an array `["json", "html", "text/plain"]`. When a list or array is given the _best_ match, if any is returned. When no types are given as arguments, returns all types accepted by the client in the preference order.
_Examples:_
- Accept: text/html
```js
ctx.request.accepts('html')
// => "html"
```
- Accept: text/*, application/json
```js
ctx.request.accepts('html')
// => "html"
ctx.request.accepts('text/html')
// => "text/html"
ctx.request.accepts('json', 'text')
// => "json"
ctx.request.accepts('application/json')
// => "application/json"
```
- Accept: text/*, application/json
```js
ctx.request.accepts('image/png')
// => false
ctx.request.accepts('png')
// => false
```
- Accept: text/*;q=.5, application/json
```js
ctx.request.accepts(['html', 'json'])
// => "json"
ctx.request.accepts('html', 'json')
// => "json"
```
- Accept: application/*;q=0.2, image/jpeg;q=0.8, text/html, text/plain
```js
ctx.request.accepts([
  "text/html", "text/plain",
  "image/jpeg", "application/*",
])
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>encoding</ins><br><ins>encodings</ins><sup><em>alias</em></sup></td>
  <td><em>(encoding?: (!Array&lt;string&gt; | string), ...encodings: string[]) => (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return accepted encodings or best fit based on <code>encodings</code>. Given <code>Accept-Encoding: gzip, deflate</code> an array sorted by quality is returned: <code>['gzip', 'deflate']</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>charset</ins><br><ins>charsets</ins><sup><em>alias</em></sup></td>
  <td><em>(charset?: (!Array&lt;string&gt; | string), ...charsets: string[]) => (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return accepted charsets or best fit based on <code>charsets</code>. Given <code>Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5</code> an array sorted by quality is returned: <code>['utf-8', 'utf-7', 'iso-8859-1']</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>language</ins><br><ins>languages</ins><sup><em>alias</em></sup><br><ins>langs</ins><sup><em>alias</em></sup><br><ins>lang</ins><sup><em>alias</em></sup></td>
  <td><em>(language?: (!Array&lt;string&gt; | string), ...languages: string[]) => (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return accepted languages or best fit based on <code>langs</code>. Given <code>Accept-Language: en;q=0.8, es, pt</code> an array sorted by quality is returned: <code>['es', 'pt', 'en']</code>.
  </td>
 </tr>
</table>