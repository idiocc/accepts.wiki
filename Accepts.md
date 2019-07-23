<strong><a name="type-_goaaccepts">`_goa.Accepts`</a></strong>: Higher-Level Content Negotiation.<table>
<thead><tr>
 <th>Name</th>
 <th>Type & Description</th>
</tr></thead>
<tr>
  <td><strong>types*</strong></td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Check if the given <code>type(s)</code> is acceptable, returning the best match when true, otherwise <code>false</code>, in which case you should respond with 406 "Not Acceptable".
      The <code>type</code> value may be a single mime type string such as "application/json", the extension name such as "json" or an array <code>["json", "html", "text/plain"]</code>. When a list or array is given the <em>best</em> match, if any is returned. When no types are given as arguments, returns all types accepted by the client in the preference order. <em>Examples</em>:
      <li>[Accept: text/html]</li>
      <code>this.types('html') =&gt; "html"</code>
      <li>[Accept: text/＊, application/json]</li>
      <code>this.types('html') => "html"</code>
      <code>this.types('text/html') => "text/html"</code>
      <code>this.types('json', 'text') => "json"</code>
      <code>this.types('application/json') => "application/json"</code>
      <li>[Accept: text/＊, application/json]</li>
      <code>this.types('image/png') => false</code>
      <code>this.types('png') => false</code>
      <li>[Accept: text/＊;q=.5, application/json]</li>
      <code>this.types(['html', 'json']) => "json"</code>
      <code>this.types('html', 'json') => "json"</code>
      <li>[Accept: application/＊;q=0.2, image/jpeg;q=0.8, text/html, text/plain]</li>
      <code>this.types() => ["text/html", "text/plain", "image/jpeg", "application/＊"]</code></td>
</tr>
 <tr>
  <td><strong>type*</strong></td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Check if the given <code>type(s)</code> is acceptable, returning the best match when true, otherwise <code>false</code>, in which case you should respond with 406 "Not Acceptable".
      The <code>type</code> value may be a single mime type string such as "application/json", the extension name such as "json" or an array <code>["json", "html", "text/plain"]</code>. When a list or array is given the <em>best</em> match, if any is returned. When no types are given as arguments, returns all types accepted by the client in the preference order. <em>Examples</em>:
      <li>[Accept: text/html]</li>
      <code>this.types('html') =&gt; "html"</code>
      <li>[Accept: text/＊, application/json]</li>
      <code>this.types('html') => "html"</code>
      <code>this.types('text/html') => "text/html"</code>
      <code>this.types('json', 'text') => "json"</code>
      <code>this.types('application/json') => "application/json"</code>
      <li>[Accept: text/＊, application/json]</li>
      <code>this.types('image/png') => false</code>
      <code>this.types('png') => false</code>
      <li>[Accept: text/＊;q=.5, application/json]</li>
      <code>this.types(['html', 'json']) => "json"</code>
      <code>this.types('html', 'json') => "json"</code>
      When no types are given as arguments, returns all types accepted by the client in the preference order. <em>For example</em>:
      <li>[Accept: application/＊;q=0.2, image/jpeg;q=0.8, text/html, text/plain]</li>
      <code>this.types() => ["text/html", "text/plain", "image/jpeg", "application/＊"]</code></td>
</tr>
 <tr>
  <td><strong>encodings*</strong></td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted encodings or best fit based on <code>encodings</code>. Given <code>Accept-Encoding: gzip, deflate</code> an array sorted by quality is returned: <code>['gzip', 'deflate']</code>.</td>
</tr>
 <tr>
  <td><strong>encoding*</strong></td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted encodings or best fit based on <code>encodings</code>. Given <code>Accept-Encoding: gzip, deflate</code> an array sorted by quality is returned: <code>['gzip', 'deflate']</code>.</td>
</tr>
 <tr>
  <td><strong>charsets*</strong></td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted charsets or best fit based on <code>charsets</code>. Given <code>Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5</code> an array sorted by quality is returned: <code>['utf-8', 'utf-7', 'iso-8859-1']</code>.</td>
</tr>
 <tr>
  <td><strong>charset*</strong></td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted charsets or best fit based on <code>charsets</code>. Given <code>Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5</code> an array sorted by quality is returned: <code>['utf-8', 'utf-7', 'iso-8859-1']</code>.</td>
</tr>
 <tr>
  <td><strong>languages*</strong></td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on <code>langs</code>. Given <code>Accept-Language: en;q=0.8, es, pt</code> an array sorted by quality is returned: <code>['es', 'pt', 'en']</code>.</td>
</tr>
 <tr>
  <td><strong>langs*</strong></td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on <code>langs</code>. Given <code>Accept-Language: en;q=0.8, es, pt</code> an array sorted by quality is returned: <code>['es', 'pt', 'en']</code>.</td>
</tr>
 <tr>
  <td><strong>lang*</strong></td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on <code>langs</code>. Given <code>Accept-Language: en;q=0.8, es, pt</code> an array sorted by quality is returned: <code>['es', 'pt', 'en']</code>.</td>
</tr>
 <tr>
  <td><strong>language*</strong></td>
  <td><em>function((string \| !Array&lt;string&gt;)=, ...string): (string \| !Array&lt;string&gt; \| boolean)</em><br>Return accepted languages or best fit based on <code>langs</code>. Given <code>Accept-Language: en;q=0.8, es, pt</code> an array sorted by quality is returned: <code>['es', 'pt', 'en']</code>.</td>
</tr>
</table>