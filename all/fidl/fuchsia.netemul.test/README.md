<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.netemul.test



## **PROTOCOLS**

## Counter {#Counter}
*Defined in [fuchsia.netemul.test/counter.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/test-support/counter.test.fidl;l=11)*

<p>Sample interface that keeps a stateful integer counter starting at zero.</p>


### ConnectToProtocol {#Counter.ConnectToProtocol}

<p>Connects <code>request</code> to a protocol in the <code>/svc</code> directory named
<code>protocol_name</code>.</p>


#### Request {#Counter.ConnectToProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>protocol_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Increment {#Counter.Increment}

<p>Increments internal counter by one and returns new counter value.</p>


#### Request {#Counter.Increment_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Counter.Increment_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OpenInNamespace {#Counter.OpenInNamespace}

<p>Opens the node found at <code>path</code> in the component's namespace with
<code>flags</code>, and connects <code>request</code>.</p>
<p>This is essentially a wrapper around <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory.Open'>Directory.Open</a>,
which always opens in an implementation-defined mode.</p>
<ul>
<li>request <code>path</code> the absolute path from the root of the server's
namespace.</li>
<li>request <code>flags</code> the rights with which to open the node.</li>
<li>request <code>request</code> the server end channel to the node.</li>
</ul>


#### Request {#Counter.OpenInNamespace_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### TryOpenDirectory {#Counter.TryOpenDirectory}

<p>Opens the directory found at <code>path</code>.</p>
<ul>
<li>request <code>path</code> the absolute path from the server's namespace.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_NOT_FOUND</code> if the directory at <code>path</code> is not in the server's namespace.</li>
<li>error <code>ZX_ERR_IO</code> if there is some other unspecified error during I/O.</li>
</ul>


#### Request {#Counter.TryOpenDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response {#Counter.TryOpenDirectory_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Counter_TryOpenDirectory_Result'>Counter_TryOpenDirectory_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Counter_TryOpenDirectory_Response  {#Counter_TryOpenDirectory_Response data-text="Counter_TryOpenDirectory_Response"}
*Defined in [fuchsia.netemul.test/counter.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/test-support/counter.test.fidl;l=44)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### Counter_TryOpenDirectory_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Counter_TryOpenDirectory_Result data-text="Counter_TryOpenDirectory_Result"}
*Defined in [fuchsia.netemul.test/counter.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/test-support/counter.test.fidl;l=44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Counter_TryOpenDirectory_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Counter_TryOpenDirectory_Response'>Counter_TryOpenDirectory_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Counter_TryOpenDirectory_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







