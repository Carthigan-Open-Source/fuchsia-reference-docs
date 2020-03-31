[TOC]

# fuchsia.device.instancelifecycle.test


## **PROTOCOLS**

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl#9)*


### CreateDevice {#CreateDevice}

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

## InstanceDevice {#InstanceDevice}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl#15)*


### SubscribeToLifecycle {#SubscribeToLifecycle}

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

### RemoveDevice {#RemoveDevice}

<p>Request the asynchronous removal of the main device, rather than the instance devices.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Lifecycle {#Lifecycle}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl#24)*


### OnOpen {#OnOpen}

<p>Sent when the Open hook is called.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnClose {#OnClose}

<p>Sent when the Close hook is called.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnUnbind {#OnUnbind}

<p>Sent when the Unbind hook is called.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnRelease {#OnRelease}

<p>Sent when the Release hook is called.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### TestDevice_CreateDevice_Response {#TestDevice_CreateDevice_Response}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl#12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### InstanceDevice_SubscribeToLifecycle_Response {#InstanceDevice_SubscribeToLifecycle_Response}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl#17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### TestDevice_CreateDevice_Result {#TestDevice_CreateDevice_Result}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl#12)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_CreateDevice_Response'>TestDevice_CreateDevice_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### InstanceDevice_SubscribeToLifecycle_Result {#InstanceDevice_SubscribeToLifecycle_Result}
*Defined in [fuchsia.device.instancelifecycle.test/instancelifecycle.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-instance-lifecycle-test/instancelifecycle.test.fidl#17)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InstanceDevice_SubscribeToLifecycle_Response'>InstanceDevice_SubscribeToLifecycle_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







