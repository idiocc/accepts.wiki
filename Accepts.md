<strong><a name="type-_goaaccepts">`_goa.Accepts`</a></strong>: Higher-Level Content Negotiation.<table>
<thead><tr>
 <th><md2html>Name</md2html></th>
 <th><md2html>Type & Description</md2html></th>
</tr></thead>
<tr>
  <td><md2html>__types*__</md2html></td>
  <td><md2html><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Check if the given `type(s)` is acceptable, returning the best match when true, otherwise `false`, in which case you should respond with 406 "Not Acceptable".
      The `type` value may be a single mime type string such as "application/json", the extension name such as "json" or an array `["json", "html", "text/plain"]`. When a list or array is given the _best_ match, if any is returned. When no types are given as arguments, returns all types accepted by the client in the preference order. _Examples_:
      - [Accept: text/html]
      `this.types('html') =&gt; "html"`
      - [Accept: text/＊, application/json]
      `this.types('html') => "html"`
      `this.types('text/html') => "text/html"`
      `this.types('json', 'text') => "json"`
      `this.types('application/json') => "application/json"`
      - [Accept: text/＊, application/json]
      `this.types('image/png') => false`
      `this.types('png') => false`
      - [Accept: text/＊;q=.5, application/json]
      `this.types(['html', 'json']) => "json"`
      `this.types('html', 'json') => "json"`
      - [Accept: application/＊;q=0.2, image/jpeg;q=0.8, text/html, text/plain]
      `this.types() => ["text/html", "text/plain", "image/jpeg", "application/＊"]`</md2html></td>
</tr>
 <tr>
  <td><md2html>__type*__</md2html></td>
  <td><md2html><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Check if the given `type(s)` is acceptable, returning the best match when true, otherwise `false`, in which case you should respond with 406 "Not Acceptable".
      The `type` value may be a single mime type string such as "application/json", the extension name such as "json" or an array `["json", "html", "text/plain"]`. When a list or array is given the _best_ match, if any is returned. When no types are given as arguments, returns all types accepted by the client in the preference order. _Examples_:
      - [Accept: text/html]
      `this.types('html') =&gt; "html"`
      - [Accept: text/＊, application/json]
      `this.types('html') => "html"`
      `this.types('text/html') => "text/html"`
      `this.types('json', 'text') => "json"`
      `this.types('application/json') => "application/json"`
      - [Accept: text/＊, application/json]
      `this.types('image/png') => false`
      `this.types('png') => false`
      - [Accept: text/＊;q=.5, application/json]
      `this.types(['html', 'json']) => "json"`
      `this.types('html', 'json') => "json"`
      When no types are given as arguments, returns all types accepted by the client in the preference order. _For example_:
      - [Accept: application/＊;q=0.2, image/jpeg;q=0.8, text/html, text/plain]
      `this.types() => ["text/html", "text/plain", "image/jpeg", "application/＊"]`</md2html></td>
</tr>
 <tr>
  <td><md2html>__encodings*__</md2html></td>
  <td><md2html><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted encodings or best fit based on `encodings`. Given `Accept-Encoding: gzip, deflate` an array sorted by quality is returned: `['gzip', 'deflate']`.</md2html></td>
</tr>
 <tr>
  <td><md2html>__encoding*__</md2html></td>
  <td><md2html><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted encodings or best fit based on `encodings`. Given `Accept-Encoding: gzip, deflate` an array sorted by quality is returned: `['gzip', 'deflate']`.</md2html></td>
</tr>
 <tr>
  <td><md2html>__charsets*__</md2html></td>
  <td><md2html><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted charsets or best fit based on `charsets`. Given `Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5` an array sorted by quality is returned: `['utf-8', 'utf-7', 'iso-8859-1']`.</md2html></td>
</tr>
 <tr>
  <td><md2html>__charset*__</md2html></td>
  <td><md2html><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted charsets or best fit based on `charsets`. Given `Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5` an array sorted by quality is returned: `['utf-8', 'utf-7', 'iso-8859-1']`.</md2html></td>
</tr>
 <tr>
  <td><md2html>__languages*__</md2html></td>
  <td><md2html><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on `langs`. Given `Accept-Language: en;q=0.8, es, pt` an array sorted by quality is returned: `['es', 'pt', 'en']`.</md2html></td>
</tr>
 <tr>
  <td><md2html>__langs*__</md2html></td>
  <td><md2html><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on `langs`. Given `Accept-Language: en;q=0.8, es, pt` an array sorted by quality is returned: `['es', 'pt', 'en']`.</md2html></td>
</tr>
 <tr>
  <td><md2html>__lang*__</md2html></td>
  <td><md2html><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on `langs`. Given `Accept-Language: en;q=0.8, es, pt` an array sorted by quality is returned: `['es', 'pt', 'en']`.</md2html></td>
</tr>
 <tr>
  <td><md2html>__language*__</md2html></td>
  <td><md2html><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on `langs`. Given `Accept-Language: en;q=0.8, es, pt` an array sorted by quality is returned: `['es', 'pt', 'en']`.</md2html></td>
</tr>
</table>