<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.pkg.rewrite



## **PROTOCOLS**

## EditTransaction {#EditTransaction}
*Defined in [fuchsia.pkg.rewrite/rewrite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.rewrite/rewrite.fidl;l=132)*

<p>A unit of editing for rewrite rules.</p>


### Add {#EditTransaction.Add}

<p>Adds a rewrite rule with highest priority. If <code>rule</code> already exists, this
API will prioritize it over other rules.</p>
<ul>
<li>request <code>rule</code> the rewrite rule to persist.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code> if <code>url</code> is not a valid <code>fuchsia-pkg://</code>
URL. See <a class='link' href='#fuchsia-pkg URL'>fuchsia-pkg URL</a>.</li>
</ul>
</li>
</ul>
<p><a class='link' href='#fuchsia-pkg URL'>fuchsia-pkg URL</a>:
https://fuchsia.dev/fuchsia-src/concepts/storage/package_url</p>


#### Request {#EditTransaction.Add_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#Rule'>Rule</a></code>
            </td>
        </tr></table>


#### Response {#EditTransaction.Add_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#EditTransaction_Add_Result'>EditTransaction_Add_Result</a></code>
            </td>
        </tr></table>

### Commit {#EditTransaction.Commit}

<p>Commits this transaction, or detect another transaction that committed
before this one.</p>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_UNAVAILABLE</code> if another transaction committed before this one.</li>
<li><code>ZX_ERR_ACCESS_DENIED</code> if editing dynamic rewrite rules is permanently disabled.</li>
</ul>
</li>
</ul>


#### Request {#EditTransaction.Commit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#EditTransaction.Commit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#EditTransaction_Commit_Result'>EditTransaction_Commit_Result</a></code>
            </td>
        </tr></table>

### ListDynamic {#EditTransaction.ListDynamic}

<p>Returns an iterator over all dynamic (editable) rewrite rules. The
iterator will reflect any changes made to the rewrite rules so far in
this transaction.</p>
<ul>
<li>request <code>iterator</code> a request for an iterator.</li>
</ul>


#### Request {#EditTransaction.ListDynamic_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RuleIterator'>RuleIterator</a>&gt;</code>
            </td>
        </tr></table>



### ResetAll {#EditTransaction.ResetAll}

<p>Removes all dynamically configured rewrite rules, leaving only any
statically configured rules.</p>


#### Request {#EditTransaction.ResetAll_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Engine {#Engine}
*Defined in [fuchsia.pkg.rewrite/rewrite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.rewrite/rewrite.fidl;l=84)*

<p>This manages fuchsia-pkg:// rewrite rules.</p>
<p>When a package resolver is asked to resolve a fuchsia-pkg URL, it must first
iterate through its sequence of rewrite rules (given by <a class='link' href='#List'>List</a>). The
rewrite engine will rewrite the given URL with the first rule that:</p>
<ul>
<li>matches the given URL</li>
<li>produces a valid URL when applied to the given URL</li>
</ul>
<p>If no rules match, the URL is resolved as-is.</p>
<p>This is intended to be implemented by package resolver components,
and used by repository administration tools.</p>


### List {#Engine.List}

<p>Returns an iterator over all rewrite rules.</p>
<ul>
<li>request <code>iterator</code> a request for an iterator.</li>
</ul>


#### Request {#Engine.List_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RuleIterator'>RuleIterator</a>&gt;</code>
            </td>
        </tr></table>



### ListStatic {#Engine.ListStatic}

<p>Returns an iterator over all static (immutable) rewrite rules. These
rules are handled as lower priority than dynamic rules and cannot be
modified (although they can be overridden) by <a class='link' href='#EditTransaction'>EditTransaction</a>s.</p>
<ul>
<li>request <code>iterator</code> a request for an iterator.</li>
</ul>


#### Request {#Engine.ListStatic_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RuleIterator'>RuleIterator</a>&gt;</code>
            </td>
        </tr></table>



### StartEditTransaction {#Engine.StartEditTransaction}

<p>Begins a rule edit transaction.</p>
<ul>
<li>request <code>transaction</code> a request for an <a class='link' href='#EditTransaction'>EditTransaction</a>.</li>
</ul>


#### Request {#Engine.StartEditTransaction_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>transaction</code></td>
            <td>
                <code>request&lt;<a class='link' href='#EditTransaction'>EditTransaction</a>&gt;</code>
            </td>
        </tr></table>



### TestApply {#Engine.TestApply}

<p>Rewrites the given <code>url</code> with the current rewrite rule set, returning the
<code>rewritten</code> url.  If no rules match or a rule matches but performs an
identity transformation, this API returns <code>url</code> unchanged.</p>
<p>This API is intended only for reflecting on rule side effects. Using
this API to pre-apply the rules, then passing the result to
<a class='link' href='../fuchsia.pkg/'>fuchsia.pkg</a>/<a class='link' href='../fuchsia.pkg/#PackageResolver.Resolve'>PackageResolver.Resolve</a> would apply the rules twice.</p>
<ul>
<li>request <code>url</code> the url to rewrite.</li>
</ul>
<ul>
<li>response <code>rewritten</code> the rewritten url.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code> if <code>url</code> is not a valid <code>fuchsia-pkg://</code>
URL. See <a class='link' href='#fuchsia-pkg URL'>fuchsia-pkg URL</a>.</li>
</ul>
</li>
</ul>
<p><a class='link' href='#fuchsia-pkg URL'>fuchsia-pkg URL</a>:
https://fuchsia.dev/fuchsia-src/concepts/storage/package_url</p>


#### Request {#Engine.TestApply_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#Engine.TestApply_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Engine_TestApply_Result'>Engine_TestApply_Result</a></code>
            </td>
        </tr></table>

## RuleIterator {#RuleIterator}
*Defined in [fuchsia.pkg.rewrite/rewrite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.rewrite/rewrite.fidl;l=170)*

<p>The iterator over all the rewrite rules defined in a <a class='link' href='#Engine'>Engine</a>.</p>


### Next {#RuleIterator.Next}

<p>Advances the iterator and returns the next batch of rules.</p>
<ul>
<li>response <code>rules</code> a vector of <a class='link' href='#Rule'>Rule</a> rules. Will return an empty
vector and then close the channel when there are no more rules.</li>
</ul>


#### Request {#RuleIterator.Next_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#RuleIterator.Next_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Rule'>Rule</a>&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### EditTransaction_Add_Response  {#EditTransaction_Add_Response data-text="EditTransaction_Add_Response"}
*Defined in [fuchsia.pkg.rewrite/rewrite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.rewrite/rewrite.fidl;l=158)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### EditTransaction_Commit_Response  {#EditTransaction_Commit_Response data-text="EditTransaction_Commit_Response"}
*Defined in [fuchsia.pkg.rewrite/rewrite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.rewrite/rewrite.fidl;l=166)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Engine_TestApply_Response  {#Engine_TestApply_Response data-text="Engine_TestApply_Response"}
*Defined in [fuchsia.pkg.rewrite/rewrite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.rewrite/rewrite.fidl;l=126)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Engine_TestApply_Response.rewritten">
            <td><code>rewritten</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### LiteralRule  {#LiteralRule data-text="LiteralRule"}
*Defined in [fuchsia.pkg.rewrite/rewrite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.rewrite/rewrite.fidl;l=33)*

<p>A literal match and replacement rule.</p>
<h1>Examples</h1>
<p>Replaces example.com with test.example.com for all packages</p>
<pre><code>{
    host_match: &quot;example.com&quot;
    host_replacement: &quot;test.example.com&quot;
    path_prefix_match: &quot;/&quot;
    path_prefix_replacement: &quot;/&quot;
}
</code></pre>
<p>Replaces example.com with test.example.com for
fuchsia-pkg://example.com/rolldice. A package called &quot;rolldice&quot; in another
repo would not be rewritten.</p>
<pre><code>{
    host_match: &quot;example.com&quot;
    host_replacement: &quot;test.example.com&quot;
    path_prefix_match: &quot;/rolldice&quot;
    path_prefix_replacement: &quot;/rolldice&quot;
}
</code></pre>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LiteralRule.host_match">
            <td><code>host_match</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The exact hostname to match.</p>

</td>
            <td>No default</td>
        </tr><tr id="LiteralRule.host_replacement">
            <td><code>host_replacement</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The new hostname to replace the matched <code>host_match</code> with.</p>

</td>
            <td>No default</td>
        </tr><tr id="LiteralRule.path_prefix_match">
            <td><code>path_prefix_match</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The absolute path to a package or directory to match against.</p>
<p>If <code>path_prefix_match</code> ends with '/', it will match any packages or
subdirectories below the matched path.
If <code>path_prefix_match</code> does not end with '/', it will be interpreted as
as an exact match.</p>
<h1>Examples</h1>
<p>&quot;/example&quot; only matches a package called &quot;example&quot; at the root of the
repo. &quot;/parent/examples&quot; and &quot;/examples&quot; would not match.</p>
<p>&quot;/example/&quot; would match any package under the &quot;example&quot; path at the root
of the repo.  For example, &quot;/example/&quot;, &quot;/example/package&quot; would both
match.</p>

</td>
            <td>No default</td>
        </tr><tr id="LiteralRule.path_prefix_replacement">
            <td><code>path_prefix_replacement</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The absolute path to a single package or a directory to replace the
matched <code>path_prefix_match</code> with.</p>
<p><code>path_prefix_match</code> and <code>path_prefix_replacement</code> must both match
directories or both match exact packages. Mixing the two forms is not
allowed.</p>

</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### EditTransaction_Add_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#EditTransaction_Add_Result data-text="EditTransaction_Add_Result"}
*Defined in [fuchsia.pkg.rewrite/rewrite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.rewrite/rewrite.fidl;l=158)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="EditTransaction_Add_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EditTransaction_Add_Response'>EditTransaction_Add_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="EditTransaction_Add_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### EditTransaction_Commit_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#EditTransaction_Commit_Result data-text="EditTransaction_Commit_Result"}
*Defined in [fuchsia.pkg.rewrite/rewrite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.rewrite/rewrite.fidl;l=166)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="EditTransaction_Commit_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EditTransaction_Commit_Response'>EditTransaction_Commit_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="EditTransaction_Commit_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Engine_TestApply_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Engine_TestApply_Result data-text="Engine_TestApply_Result"}
*Defined in [fuchsia.pkg.rewrite/rewrite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.rewrite/rewrite.fidl;l=126)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Engine_TestApply_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Engine_TestApply_Response'>Engine_TestApply_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Engine_TestApply_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Rule [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Rule data-text="Rule"}
*Defined in [fuchsia.pkg.rewrite/rewrite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.rewrite/rewrite.fidl;l=67)*

<p>A rewrite rule, represented as an xunion for future compatibility.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Rule.literal">
            <td><code>literal</code></td>
            <td>
                <code><a class='link' href='#LiteralRule'>LiteralRule</a></code>
            </td>
            <td>
</td>
        </tr></table>







