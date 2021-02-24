[TOC]

# fuchsia.device.lifecycle.test


## **PROTOCOLS**

## Lifecycle {#Lifecycle}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=33)*


### OnChildPreRelease {#fuchsia.device.lifecycle.test/Lifecycle.OnChildPreRelease}

<p>Sent when the ChildPreRelease hook is called.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=9)*


### AddChild {#fuchsia.device.lifecycle.test/TestDevice.AddChild}

<p>Adds a child device and returns a unique |id| for the created device.
|complete_init| specifies whether the init hook should be replied to immediately,
or completed later by the caller with |CompleteChildInit|.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AddChild_Result'>TestDevice_AddChild_Result</a></code>
            </td>
        </tr></table>

### AsyncRemoveChild {#fuchsia.device.lifecycle.test/TestDevice.AsyncRemoveChild}

<p>Asynchronously removes a child device.
The remove must be completed with CompleteUnbind.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AsyncRemoveChild_Result'>TestDevice_AsyncRemoveChild_Result</a></code>
            </td>
        </tr></table>

### CompleteChildInit {#fuchsia.device.lifecycle.test/TestDevice.CompleteChildInit}

<p>Replies to the child init hook.
Returns an error if the child has no pending init.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CompleteChildInit_Result'>TestDevice_CompleteChildInit_Result</a></code>
            </td>
        </tr></table>

### CompleteUnbind {#fuchsia.device.lifecycle.test/TestDevice.CompleteUnbind}

<p>Finishes an unbind started by AsyncRemoveChild.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CompleteUnbind_Result'>TestDevice_CompleteUnbind_Result</a></code>
            </td>
        </tr></table>

### RemoveChild {#fuchsia.device.lifecycle.test/TestDevice.RemoveChild}

<p>Removes the child device of the given |id|.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_RemoveChild_Result'>TestDevice_RemoveChild_Result</a></code>
            </td>
        </tr></table>

### SubscribeToLifecycle {#fuchsia.device.lifecycle.test/TestDevice.SubscribeToLifecycle}

<p>Registers the client for device lifecycle events.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>client</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Lifecycle'>Lifecycle</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_SubscribeToLifecycle_Result'>TestDevice_SubscribeToLifecycle_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TestDevice_AddChild_Response {#TestDevice_AddChild_Response}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestDevice_AddChild_Response.child_id">
            <td><code>child_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestDevice_AsyncRemoveChild_Response {#TestDevice_AsyncRemoveChild_Response}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=20)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestDevice_CompleteChildInit_Response {#TestDevice_CompleteChildInit_Response}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=24)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestDevice_CompleteUnbind_Response {#TestDevice_CompleteUnbind_Response}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestDevice_RemoveChild_Response {#TestDevice_RemoveChild_Response}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestDevice_SubscribeToLifecycle_Response {#TestDevice_SubscribeToLifecycle_Response}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### TestDevice_AddChild_Result {#TestDevice_AddChild_Result}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=13)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_AddChild_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AddChild_Response'>TestDevice_AddChild_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_AddChild_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_AsyncRemoveChild_Result {#TestDevice_AsyncRemoveChild_Result}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=20)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_AsyncRemoveChild_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_AsyncRemoveChild_Response'>TestDevice_AsyncRemoveChild_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_AsyncRemoveChild_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_CompleteChildInit_Result {#TestDevice_CompleteChildInit_Result}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=24)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_CompleteChildInit_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CompleteChildInit_Response'>TestDevice_CompleteChildInit_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_CompleteChildInit_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_CompleteUnbind_Result {#TestDevice_CompleteUnbind_Result}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=30)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_CompleteUnbind_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CompleteUnbind_Response'>TestDevice_CompleteUnbind_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_CompleteUnbind_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_RemoveChild_Result {#TestDevice_RemoveChild_Result}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=16)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_RemoveChild_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_RemoveChild_Response'>TestDevice_RemoveChild_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_RemoveChild_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_SubscribeToLifecycle_Result {#TestDevice_SubscribeToLifecycle_Result}
*Defined in [fuchsia.device.lifecycle.test/lifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-lifecycle/lifecycle.test.fidl;l=27)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_SubscribeToLifecycle_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_SubscribeToLifecycle_Response'>TestDevice_SubscribeToLifecycle_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_SubscribeToLifecycle_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







