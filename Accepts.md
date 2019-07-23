<strong><a name="type-_goaaccepts">`_goa.Accepts`</a></strong>: Higher-Level Content Negotiation.<table>
<thead><tr>
 <th>Name</th>
 <th>Type & Description</th>
</tr></thead>
<tr>
  <td>__types*__</td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Check if the given `type(s)` is acceptable, returning the best match when true, otherwise `false`, in which case you should respond with 406 "Not Acceptable".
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
      `this.types() => ["text/html", "text/plain", "image/jpeg", "application/＊"]`</td>
</tr>
 <tr>
  <td>__type*__</td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Check if the given `type(s)` is acceptable, returning the best match when true, otherwise `false`, in which case you should respond with 406 "Not Acceptable".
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
      `this.types() => ["text/html", "text/plain", "image/jpeg", "application/＊"]`</td>
</tr>
 <tr>
  <td>__encodings*__</td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted encodings or best fit based on `encodings`. Given `Accept-Encoding: gzip, deflate` an array sorted by quality is returned: `['gzip', 'deflate']`.</td>
</tr>
 <tr>
  <td>__encoding*__</td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted encodings or best fit based on `encodings`. Given `Accept-Encoding: gzip, deflate` an array sorted by quality is returned: `['gzip', 'deflate']`.</td>
</tr>
 <tr>
  <td>__charsets*__</td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted charsets or best fit based on `charsets`. Given `Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5` an array sorted by quality is returned: `['utf-8', 'utf-7', 'iso-8859-1']`.</td>
</tr>
 <tr>
  <td>__charset*__</td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted charsets or best fit based on `charsets`. Given `Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5` an array sorted by quality is returned: `['utf-8', 'utf-7', 'iso-8859-1']`.</td>
</tr>
 <tr>
  <td>__languages*__</td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on `langs`. Given `Accept-Language: en;q=0.8, es, pt` an array sorted by quality is returned: `['es', 'pt', 'en']`.</td>
</tr>
 <tr>
  <td>__langs*__</td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on `langs`. Given `Accept-Language: en;q=0.8, es, pt` an array sorted by quality is returned: `['es', 'pt', 'en']`.</td>
</tr>
 <tr>
  <td>__lang*__</td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on `langs`. Given `Accept-Language: en;q=0.8, es, pt` an array sorted by quality is returned: `['es', 'pt', 'en']`.</td>
</tr>
 <tr>
  <td>__language*__</td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on `langs`. Given `Accept-Language: en;q=0.8, es, pt` an array sorted by quality is returned: `['es', 'pt', 'en']`.</td>
</tr>
</table>