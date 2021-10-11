<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.device.lifecycle.test



## **PROTOCOLS**

## Lifecycle {#Lifecycle}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=47)*



### OnChildPreRelease {#Lifecycle.OnChildPreRelease}

<p>Sent when the ChildPreRelease hook is called.</p>




#### Response {#Lifecycle.OnChildPreRelease_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=8)*



### AddChild {#TestDevice.AddChild}

<p>Adds a child device and returns a unique |id| for the created device.
|complete_init| specifies whether the init hook should be replied to immediately,
or completed later by the caller with |CompleteChildInit|.</p>


#### Request {#TestDevice.AddChild_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>init_complete</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>init_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>


#### Response {#TestDevice.AddChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AddChild_Result'>TestDevice_AddChild_Result</a></code>
            </td>
        </tr></table>

### AsyncRemoveChild {#TestDevice.AsyncRemoveChild}

<p>Asynchronously removes a child device.
The remove must be completed with CompleteUnbind.</p>


#### Request {#TestDevice.AsyncRemoveChild_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#TestDevice.AsyncRemoveChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AsyncRemoveChild_Result'>TestDevice_AsyncRemoveChild_Result</a></code>
            </td>
        </tr></table>

### CompleteChildInit {#TestDevice.CompleteChildInit}

<p>Replies to the child init hook.
Returns an error if the child has no pending init.</p>


#### Request {#TestDevice.CompleteChildInit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#TestDevice.CompleteChildInit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CompleteChildInit_Result'>TestDevice_CompleteChildInit_Result</a></code>
            </td>
        </tr></table>

### CompleteUnbind {#TestDevice.CompleteUnbind}

<p>Finishes an unbind started by AsyncRemoveChild.</p>


#### Request {#TestDevice.CompleteUnbind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#TestDevice.CompleteUnbind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CompleteUnbind_Result'>TestDevice_CompleteUnbind_Result</a></code>
            </td>
        </tr></table>

### RemoveChild {#TestDevice.RemoveChild}

<p>Removes the child device of the given |id|.</p>


#### Request {#TestDevice.RemoveChild_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#TestDevice.RemoveChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_RemoveChild_Result'>TestDevice_RemoveChild_Result</a></code>
            </td>
        </tr></table>

### SubscribeToLifecycle {#TestDevice.SubscribeToLifecycle}

<p>Registers the client for device lifecycle events.</p>


#### Request {#TestDevice.SubscribeToLifecycle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>client</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Lifecycle'>Lifecycle</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#TestDevice.SubscribeToLifecycle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_SubscribeToLifecycle_Result'>TestDevice_SubscribeToLifecycle_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TestDevice_AddChild_Response  {#TestDevice_AddChild_Response data-text="TestDevice_AddChild_Response"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=15)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestDevice_AddChild_Response.child_id">
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestDevice_AsyncRemoveChild_Response  {#TestDevice_AsyncRemoveChild_Response data-text="TestDevice_AsyncRemoveChild_Response"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=28)*




&lt;EMPTY&gt;

### TestDevice_CompleteChildInit_Response  {#TestDevice_CompleteChildInit_Response data-text="TestDevice_CompleteChildInit_Response"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=34)*




&lt;EMPTY&gt;

### TestDevice_CompleteUnbind_Response  {#TestDevice_CompleteUnbind_Response data-text="TestDevice_CompleteUnbind_Response"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=44)*




&lt;EMPTY&gt;

### TestDevice_RemoveChild_Response  {#TestDevice_RemoveChild_Response data-text="TestDevice_RemoveChild_Response"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=22)*




&lt;EMPTY&gt;

### TestDevice_SubscribeToLifecycle_Response  {#TestDevice_SubscribeToLifecycle_Response data-text="TestDevice_SubscribeToLifecycle_Response"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=39)*




&lt;EMPTY&gt;







## **UNIONS**

### TestDevice_AddChild_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestDevice_AddChild_Result data-text="TestDevice_AddChild_Result"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=15)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_AddChild_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AddChild_Response'>TestDevice_AddChild_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestDevice_AddChild_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestDevice_AsyncRemoveChild_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestDevice_AsyncRemoveChild_Result data-text="TestDevice_AsyncRemoveChild_Result"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=28)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_AsyncRemoveChild_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AsyncRemoveChild_Response'>TestDevice_AsyncRemoveChild_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestDevice_AsyncRemoveChild_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestDevice_CompleteChildInit_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestDevice_CompleteChildInit_Result data-text="TestDevice_CompleteChildInit_Result"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=34)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_CompleteChildInit_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CompleteChildInit_Response'>TestDevice_CompleteChildInit_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestDevice_CompleteChildInit_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestDevice_CompleteUnbind_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestDevice_CompleteUnbind_Result data-text="TestDevice_CompleteUnbind_Result"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=44)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_CompleteUnbind_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CompleteUnbind_Response'>TestDevice_CompleteUnbind_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestDevice_CompleteUnbind_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestDevice_RemoveChild_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestDevice_RemoveChild_Result data-text="TestDevice_RemoveChild_Result"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=22)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_RemoveChild_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_RemoveChild_Response'>TestDevice_RemoveChild_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestDevice_RemoveChild_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestDevice_SubscribeToLifecycle_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestDevice_SubscribeToLifecycle_Result data-text="TestDevice_SubscribeToLifecycle_Result"}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=39)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_SubscribeToLifecycle_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_SubscribeToLifecycle_Response'>TestDevice_SubscribeToLifecycle_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestDevice_SubscribeToLifecycle_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







