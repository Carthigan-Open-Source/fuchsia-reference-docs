[TOC]

# fuchsia.device.instancelifecycle.test


## **PROTOCOLS**

## InstanceDevice {#InstanceDevice}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=16)*


### RemoveDevice {#fuchsia.device.instancelifecycle.test/InstanceDevice.RemoveDevice}

<p>Request the asynchronous removal of the main device, rather than the instance devices.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SubscribeToLifecycle {#fuchsia.device.instancelifecycle.test/InstanceDevice.SubscribeToLifecycle}

<p>Get a stream of lifecycle events for this instance device</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lifecycle</code></td>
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
                <code><a class='link' href='#InstanceDevice_SubscribeToLifecycle_Result'>InstanceDevice_SubscribeToLifecycle_Result</a></code>
            </td>
        </tr></table>

## Lifecycle {#Lifecycle}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=24)*


### OnClose {#fuchsia.device.instancelifecycle.test/Lifecycle.OnClose}

<p>Sent when the Close hook is called.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnOpen {#fuchsia.device.instancelifecycle.test/Lifecycle.OnOpen}

<p>Sent when the Open hook is called.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnRelease {#fuchsia.device.instancelifecycle.test/Lifecycle.OnRelease}

<p>Sent when the Release hook is called.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnUnbind {#fuchsia.device.instancelifecycle.test/Lifecycle.OnUnbind}

<p>Sent when the Unbind hook is called.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=9)*


### CreateDevice {#fuchsia.device.instancelifecycle.test/TestDevice.CreateDevice}

<p>Creates a new device that will return instance devices on open().
|lifecycle| will provide a stream of lifecycle events for the device itself.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CreateDevice_Result'>TestDevice_CreateDevice_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### InstanceDevice_SubscribeToLifecycle_Response {#InstanceDevice_SubscribeToLifecycle_Response}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestDevice_CreateDevice_Response {#TestDevice_CreateDevice_Response}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### InstanceDevice_SubscribeToLifecycle_Result {#InstanceDevice_SubscribeToLifecycle_Result}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=18)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="InstanceDevice_SubscribeToLifecycle_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InstanceDevice_SubscribeToLifecycle_Response'>InstanceDevice_SubscribeToLifecycle_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="InstanceDevice_SubscribeToLifecycle_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_CreateDevice_Result {#TestDevice_CreateDevice_Result}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl;l=13)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_CreateDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CreateDevice_Response'>TestDevice_CreateDevice_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_CreateDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







