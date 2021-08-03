<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.device.instancelifecycle.test



## **PROTOCOLS**

## InstanceDevice {#InstanceDevice}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=17)*



### RemoveDevice {#InstanceDevice.RemoveDevice}

<p>Request the asynchronous removal of the main device, rather than the instance devices.</p>


#### Request {#InstanceDevice.RemoveDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SubscribeToLifecycle {#InstanceDevice.SubscribeToLifecycle}

<p>Get a stream of lifecycle events for this instance device</p>


#### Request {#InstanceDevice.SubscribeToLifecycle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lifecycle</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Lifecycle'>Lifecycle</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#InstanceDevice.SubscribeToLifecycle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#InstanceDevice_SubscribeToLifecycle_Result'>InstanceDevice_SubscribeToLifecycle_Result</a></code>
            </td>
        </tr></table>

## Lifecycle {#Lifecycle}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=27)*



### OnClose {#Lifecycle.OnClose}

<p>Sent when the Close hook is called.</p>




#### Response {#Lifecycle.OnClose_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnOpen {#Lifecycle.OnOpen}

<p>Sent when the Open hook is called.</p>




#### Response {#Lifecycle.OnOpen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnRelease {#Lifecycle.OnRelease}

<p>Sent when the Release hook is called.</p>




#### Response {#Lifecycle.OnRelease_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnUnbind {#Lifecycle.OnUnbind}

<p>Sent when the Unbind hook is called.</p>




#### Response {#Lifecycle.OnUnbind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=8)*



### CreateDevice {#TestDevice.CreateDevice}

<p>Creates a new device that will return instance devices on open().
|lifecycle| will provide a stream of lifecycle events for the device itself.</p>


#### Request {#TestDevice.CreateDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lifecycle</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Lifecycle'>Lifecycle</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>client_remote</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
        </tr></table>


#### Response {#TestDevice.CreateDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CreateDevice_Result'>TestDevice_CreateDevice_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### InstanceDevice_SubscribeToLifecycle_Response  {#InstanceDevice_SubscribeToLifecycle_Response data-text="InstanceDevice_SubscribeToLifecycle_Response"}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=21)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestDevice_CreateDevice_Response  {#TestDevice_CreateDevice_Response data-text="TestDevice_CreateDevice_Response"}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### InstanceDevice_SubscribeToLifecycle_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#InstanceDevice_SubscribeToLifecycle_Result data-text="InstanceDevice_SubscribeToLifecycle_Result"}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="InstanceDevice_SubscribeToLifecycle_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InstanceDevice_SubscribeToLifecycle_Response'>InstanceDevice_SubscribeToLifecycle_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="InstanceDevice_SubscribeToLifecycle_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestDevice_CreateDevice_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestDevice_CreateDevice_Result data-text="TestDevice_CreateDevice_Result"}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_CreateDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CreateDevice_Response'>TestDevice_CreateDevice_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestDevice_CreateDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







