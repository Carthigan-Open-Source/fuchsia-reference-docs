<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.testing.harness

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


## **PROTOCOLS**

## RealmProxy {#RealmProxy}
*Defined in [fuchsia.testing.harness/realm_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.testing.harness/realm_proxy.fidl;l=34)*
<p>This protocol mediates a test suite's access to a component under test.</p>
<p>A RealmProxy is a test harness which allows some test suite to create instances
of the component(s) under test on demand. Most importantly, the test suite
does not have to know which components are created or how they are created;
It is only required to know which capabilities the components expose.</p>
<p>For example, a generic test suite for Fuchsia filesystems can use the RealmProxy
protocol to spawn components that serve protocols from the fuchsia.io FIDL
library. The test suite doesn't need to know which filesystem it's testing
or how the filesystem is initialized. It just needs to call
[ConnectToNamedProtocol] with the name of a fuchsia.io protocol and start
testing. By running this test suite with different proxies that initialize
different filesystems, we can use the same suite to validate each system.</p>
<p>Prefer to connect to RealmFactory instead to obtain an instance of RealmProxy;
in the future RealmProxy will no longer be discoverable TODO(https://fxbug.dev/42077343).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### ConnectToNamedProtocol {#RealmProxy.ConnectToNamedProtocol}

<p>Connects [server_end] to the [protocol] from this proxy's namespace.</p>



#### Request {#RealmProxy.ConnectToNamedProtocol_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#RealmProxy.ConnectToNamedProtocol_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmProxy_ConnectToNamedProtocol_Result'>RealmProxy_ConnectToNamedProtocol_Result</a></code>
            </td>
        </tr>
</table>

### ConnectToServiceInstance {#RealmProxy.ConnectToServiceInstance}

<p>Connects [server_end] to the [service]/[instance] from this proxy's namespace.</p>



#### Request {#RealmProxy.ConnectToServiceInstance_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#RealmProxy.ConnectToServiceInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmProxy_ConnectToServiceInstance_Result'>RealmProxy_ConnectToServiceInstance_Result</a></code>
            </td>
        </tr>
</table>

### OpenService {#RealmProxy.OpenService}

<p>Connects [server_end] to the [service] directory from this proxy's namespace.</p>



#### Request {#RealmProxy.OpenService_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#RealmProxy.OpenService_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmProxy_OpenService_Result'>RealmProxy_OpenService_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### RealmProxy_ConnectToNamedProtocol_Response  {#RealmProxy_ConnectToNamedProtocol_Response data-text="RealmProxy_ConnectToNamedProtocol_Response"}
*Defined in [fuchsia.testing.harness/realm_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.testing.harness/realm_proxy.fidl;l=39)*

&lt;EMPTY&gt;

### RealmProxy_ConnectToServiceInstance_Response  {#RealmProxy_ConnectToServiceInstance_Response data-text="RealmProxy_ConnectToServiceInstance_Response"}
*Defined in [fuchsia.testing.harness/realm_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.testing.harness/realm_proxy.fidl;l=52)*

&lt;EMPTY&gt;

### RealmProxy_OpenService_Response  {#RealmProxy_OpenService_Response data-text="RealmProxy_OpenService_Response"}
*Defined in [fuchsia.testing.harness/realm_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.testing.harness/realm_proxy.fidl;l=45)*

&lt;EMPTY&gt;


## **ENUMS**

### OperationError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#OperationError data-text="OperationError"}
Type: <code>uint32</code>

*Defined in [fuchsia.testing.harness/errors.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.testing.harness/errors.fidl;l=10)*
<p>Fuchsia test harness operation error type.</p>
<p>A harness is responsible for maintaining the state for a particular test run.
This type is returned when an operation fails.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="OperationError.INVALID">
<td><h3 id="OperationError.INVALID" class="add-link hide-from-toc">INVALID</h3></td>
            <td><code>0</code></td>
            <td><p>The requested operation is invalid.</p>
<p>This is returned when a test case asked the harness to do
something incompatible with the harness' current state. This
error signifies a bug in the test code itself.</p>
<p>Returning this value MUST fail the corresponding test.</p>
<p>Example: Test asked for the size of a file before it was created.</p>
</td>
        </tr>
        <tr id="OperationError.FAILED">
<td><h3 id="OperationError.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>1</code></td>
            <td><p>The requested operation failed.</p>
<p>This is returned when the test harness failed to complete
an operation, even though the current state should have permitted
the operation to work. This error signifies a bug in a
dependency of the harness.</p>
<p>Returning this value MUST fail the corresponding test.</p>
<p>Example: Test asked for the size of a file after it was
created, but the query failed.</p>
</td>
        </tr>
        <tr id="OperationError.UNSUPPORTED">
<td><h3 id="OperationError.UNSUPPORTED" class="add-link hide-from-toc">UNSUPPORTED</h3></td>
            <td><code>2</code></td>
            <td><p>The requested operation is not supported by this harness.</p>
<p>This is returned when the test harness does not support the
requested operation. This is not necessarily a fatal error, it
is used to signify that the harness has knowledge of what was
requested, but it does not implement the behavior.</p>
<p>Returning this value MAY fail the corresponding test, but
it does not need to. This return value is useful to determine
compatibility with different feature sets or versions.</p>
<p>Example: Test asked for the size of a file, but the ability
to check file sizes was removed in the previous component
version.</p>
</td>
        </tr>
</table>



## **UNIONS**

### RealmProxy_ConnectToNamedProtocol_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmProxy_ConnectToNamedProtocol_Result data-text="RealmProxy_ConnectToNamedProtocol_Result"}
*Defined in [fuchsia.testing.harness/realm_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.testing.harness/realm_proxy.fidl;l=39)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmProxy_ConnectToNamedProtocol_Result.response">
<td><h3 id="RealmProxy_ConnectToNamedProtocol_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmProxy_ConnectToNamedProtocol_Response'>RealmProxy_ConnectToNamedProtocol_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmProxy_ConnectToNamedProtocol_Result.err">
<td><h3 id="RealmProxy_ConnectToNamedProtocol_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#OperationError'>OperationError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmProxy_ConnectToServiceInstance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmProxy_ConnectToServiceInstance_Result data-text="RealmProxy_ConnectToServiceInstance_Result"}
*Defined in [fuchsia.testing.harness/realm_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.testing.harness/realm_proxy.fidl;l=52)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmProxy_ConnectToServiceInstance_Result.response">
<td><h3 id="RealmProxy_ConnectToServiceInstance_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmProxy_ConnectToServiceInstance_Response'>RealmProxy_ConnectToServiceInstance_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmProxy_ConnectToServiceInstance_Result.err">
<td><h3 id="RealmProxy_ConnectToServiceInstance_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#OperationError'>OperationError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmProxy_OpenService_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmProxy_OpenService_Result data-text="RealmProxy_OpenService_Result"}
*Defined in [fuchsia.testing.harness/realm_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.testing.harness/realm_proxy.fidl;l=45)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmProxy_OpenService_Result.response">
<td><h3 id="RealmProxy_OpenService_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmProxy_OpenService_Response'>RealmProxy_OpenService_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmProxy_OpenService_Result.err">
<td><h3 id="RealmProxy_OpenService_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#OperationError'>OperationError</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_PROTOCOL_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.testing.harness/realm_proxy.fidl;l=13">MAX_PROTOCOL_LEN</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of characters allowed in a FIDL protocol name.
This is set to the maximum length of filesystem node name because
we generally use the filesystem for protocol discovery.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
