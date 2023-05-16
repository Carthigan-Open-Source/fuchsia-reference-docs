<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.inspect

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## InspectSink {#InspectSink}
*Defined in [fuchsia.inspect/inspect_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=11)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Publish {#InspectSink.Publish}

<p>Publishes a handle to the <code>fuchsia.inspect.Tree</code> protocol that the server can use to read
Inspect data, including lazy nodes.</p>



#### Request {#InspectSink.Publish_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InspectSinkPublishRequest'>InspectSinkPublishRequest</a></code>
            </td>
        </tr>
</table>


## Tree {#Tree}
*Defined in [fuchsia.inspect/tree.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=56)*
<p>The Tree protocol represents a hierarchy of Inspect VMOs.</p>
<p>Link values stored in an Inspect file contain references to new
named files that contain a continuation of the data for the overall
hierarchy. Protocol Tree allows clients to request these named files so
long as the hosting component is still alive.</p>
<p>Connecting to a particular tree keeps the content for that Tree resident
in memory. Clients are recommended to traverse the trees in depth-first
order to reduce memory usage. Serving components are free to deny
connections to avoid unbounded memory usage.</p>


### GetContent {#Tree.GetContent}

<p>Get the content for the Inspect VMO backing this tree.</p>
<p>So long as the Tree connection is still maintained, the contents
of the tree are guaranteed to still be live. Once the connection is
lost, the serving component is free to clear the contents of returned
shared buffers.</p>
<p>Serving components may return different buffers to GetContent
requests for the same Tree.</p>



#### Request {#Tree.GetContent_Request}

&lt;EMPTY&gt;


#### Response {#Tree.GetContent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>content</code></td>
            <td>
                <code><a class='link' href='#TreeContent'>TreeContent</a></code>
            </td>
        </tr>
</table>

### ListChildNames {#Tree.ListChildNames}

<p>Iterate over the names of Trees that are children of this Tree.</p>
<p>The underlying list of children may change in between calls to
ListChildNames and OpenChild.</p>



#### Request {#Tree.ListChildNames_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>tree_iterator</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#TreeNameIterator'>TreeNameIterator</a>&gt;</code>
            </td>
        </tr>
</table>


### OpenChild {#Tree.OpenChild}

<p>Open a child Tree by name.</p>
<p>If the child cannot be opened, the given request is closed.</p>



#### Request {#Tree.OpenChild_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>child_name</code></td>
            <td>
                <code><a class='link' href='#TreeName'>TreeName</a></code>
            </td>
        </tr>
        <tr>
            <td><code>tree</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#Tree'>Tree</a>&gt;</code>
            </td>
        </tr>
</table>


## TreeNameIterator {#TreeNameIterator}
*Defined in [fuchsia.inspect/tree.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=24)*
<p>Iterator protocol for listing the names of children of a particular Tree.</p>


### GetNext {#TreeNameIterator.GetNext}

<p>Get the next batch of names.</p>
<p>Returns an empty vector and closes the channel when no more names are present.
Implementors may eagerly close the channel after sending the last batch.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>



#### Request {#TreeNameIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#TreeNameIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr>
</table>




## **TABLES**

### InspectSinkPublishRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InspectSinkPublishRequest data-text="InspectSinkPublishRequest"}


*Defined in [fuchsia.inspect/inspect_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=14)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InspectSinkPublishRequest.tree">
<td><h3 id="InspectSinkPublishRequest.tree" class="add-link hide-from-toc">1</h3></td>
            <td><code>tree</code></td>
            <td>
                <code><a class='link' href='#Tree'>Tree</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="InspectSinkPublishRequest.name">
<td><h3 id="InspectSinkPublishRequest.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td></td>
        </tr>
</table>

### TreeContent [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TreeContent data-text="TreeContent"}


*Defined in [fuchsia.inspect/tree.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=18)*
<p>The content of a specific Inspect Tree.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TreeContent.buffer">
<td><h3 id="TreeContent.buffer" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>Buffer containing the bytes of a tree in Inspect format.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/inspect_sink.fidl;l=7">MAX_NAME_LENGTH</a></td>
                <td>
                    <code>4096</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_TREE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=9">MAX_TREE_NAME_LENGTH</a></td>
                <td>
                    <code>2040</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum length of an Inspect Tree, specified by the format.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TreeName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect/tree.fidl;l=15">TreeName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_TREE_NAME_LENGTH'>MAX_TREE_NAME_LENGTH</a></code>]</td>
            <td></td>
        </tr>
</table>
