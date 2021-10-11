<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.device.mock



## **PROTOCOLS**

## MockDevice {#MockDevice}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=95)*

<p>Interface for controlling a mock device.  The test suite will implement this interface.
Any method that returns a list of actions is interpreted as requesting the corresponding hook
to perform that list of actions in order.</p>


### AddDeviceDone {#MockDevice.AddDeviceDone}

<p>Notification that the requested action was done</p>


#### Request {#MockDevice.AddDeviceDone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Bind {#MockDevice.Bind}

<p><code>record.device_id</code> corresponds to the parent here.</p>


#### Request {#MockDevice.Bind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Bind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Close {#MockDevice.Close}



#### Request {#MockDevice.Close_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockDevice.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### GetProtocol {#MockDevice.GetProtocol}



#### Request {#MockDevice.GetProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>protocol_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockDevice.GetProtocol_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### GetSize {#MockDevice.GetSize}



#### Request {#MockDevice.GetSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.GetSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Message {#MockDevice.Message}



#### Request {#MockDevice.Message_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Message_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Open {#MockDevice.Open}



#### Request {#MockDevice.Open_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockDevice.Open_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Read {#MockDevice.Read}



#### Request {#MockDevice.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>off</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#off'>off</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Release {#MockDevice.Release}



#### Request {#MockDevice.Release_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>



### Resume {#MockDevice.Resume}



#### Request {#MockDevice.Resume_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>requested_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockDevice.Resume_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### ResumeReplyDone {#MockDevice.ResumeReplyDone}



#### Request {#MockDevice.ResumeReplyDone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Rxrpc {#MockDevice.Rxrpc}



#### Request {#MockDevice.Rxrpc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Rxrpc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Suspend {#MockDevice.Suspend}



#### Request {#MockDevice.Suspend_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>requested_state</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>enable_wake</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>suspend_reason</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#MockDevice.Suspend_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### SuspendReplyDone {#MockDevice.SuspendReplyDone}



#### Request {#MockDevice.SuspendReplyDone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Unbind {#MockDevice.Unbind}



#### Request {#MockDevice.Unbind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Unbind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### UnbindReplyDone {#MockDevice.UnbindReplyDone}



#### Request {#MockDevice.UnbindReplyDone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Write {#MockDevice.Write}



#### Request {#MockDevice.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>buffer</code></td>
            <td>
                <code>vector&lt;uint8&gt;[16384]</code>
            </td>
        </tr><tr>
            <td><code>off</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#off'>off</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

## MockDevice {#MockDevice}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=95)*

<p>Interface for controlling a mock device.  The test suite will implement this interface.
Any method that returns a list of actions is interpreted as requesting the corresponding hook
to perform that list of actions in order.</p>


### AddDeviceDone {#MockDevice.AddDeviceDone}

<p>Notification that the requested action was done</p>


#### Request {#MockDevice.AddDeviceDone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Bind {#MockDevice.Bind}

<p><code>record.device_id</code> corresponds to the parent here.</p>


#### Request {#MockDevice.Bind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Bind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Close {#MockDevice.Close}



#### Request {#MockDevice.Close_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockDevice.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### GetProtocol {#MockDevice.GetProtocol}



#### Request {#MockDevice.GetProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>protocol_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockDevice.GetProtocol_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### GetSize {#MockDevice.GetSize}



#### Request {#MockDevice.GetSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.GetSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Message {#MockDevice.Message}



#### Request {#MockDevice.Message_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Message_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Open {#MockDevice.Open}



#### Request {#MockDevice.Open_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockDevice.Open_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Read {#MockDevice.Read}



#### Request {#MockDevice.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>off</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#off'>off</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Release {#MockDevice.Release}



#### Request {#MockDevice.Release_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>



### Resume {#MockDevice.Resume}



#### Request {#MockDevice.Resume_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>requested_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockDevice.Resume_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### ResumeReplyDone {#MockDevice.ResumeReplyDone}



#### Request {#MockDevice.ResumeReplyDone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Rxrpc {#MockDevice.Rxrpc}



#### Request {#MockDevice.Rxrpc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Rxrpc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Suspend {#MockDevice.Suspend}



#### Request {#MockDevice.Suspend_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>requested_state</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>enable_wake</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>suspend_reason</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#MockDevice.Suspend_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### SuspendReplyDone {#MockDevice.SuspendReplyDone}



#### Request {#MockDevice.SuspendReplyDone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Unbind {#MockDevice.Unbind}



#### Request {#MockDevice.Unbind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Unbind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### UnbindReplyDone {#MockDevice.UnbindReplyDone}



#### Request {#MockDevice.UnbindReplyDone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Write {#MockDevice.Write}



#### Request {#MockDevice.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr><tr>
            <td><code>buffer</code></td>
            <td>
                <code>vector&lt;uint8&gt;[16384]</code>
            </td>
        </tr><tr>
            <td><code>off</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#off'>off</a></code>
            </td>
        </tr></table>


#### Response {#MockDevice.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

## MockDeviceThread {#MockDeviceThread}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=191)*

<p>Interface for requesting a mock device thread do something.  The mock device implements
this interface.  Closing the interface causes the thread to exit.</p>


### AddDeviceDone {#MockDeviceThread.AddDeviceDone}

<p>Notification that the requested action was done</p>




#### Response {#MockDeviceThread.AddDeviceDone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### PerformActions {#MockDeviceThread.PerformActions}

<p>Perform the actions in the given list.  Threads may not create other threads.</p>


#### Request {#MockDeviceThread.PerformActions_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>



### ResumeReplyDone {#MockDeviceThread.ResumeReplyDone}





#### Response {#MockDeviceThread.ResumeReplyDone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### SuspendReplyDone {#MockDeviceThread.SuspendReplyDone}





#### Response {#MockDeviceThread.SuspendReplyDone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### UnbindReplyDone {#MockDeviceThread.UnbindReplyDone}





#### Response {#MockDeviceThread.UnbindReplyDone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## MockDeviceThread {#MockDeviceThread}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=191)*

<p>Interface for requesting a mock device thread do something.  The mock device implements
this interface.  Closing the interface causes the thread to exit.</p>


### AddDeviceDone {#MockDeviceThread.AddDeviceDone}

<p>Notification that the requested action was done</p>




#### Response {#MockDeviceThread.AddDeviceDone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### PerformActions {#MockDeviceThread.PerformActions}

<p>Perform the actions in the given list.  Threads may not create other threads.</p>


#### Request {#MockDeviceThread.PerformActions_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>



### ResumeReplyDone {#MockDeviceThread.ResumeReplyDone}





#### Response {#MockDeviceThread.ResumeReplyDone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### SuspendReplyDone {#MockDeviceThread.SuspendReplyDone}





#### Response {#MockDeviceThread.SuspendReplyDone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### UnbindReplyDone {#MockDeviceThread.UnbindReplyDone}





#### Response {#MockDeviceThread.UnbindReplyDone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



## **STRUCTS**

### AddDeviceAction [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AddDeviceAction data-text="AddDeviceAction"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=40)*

<p>Request to add a new child device</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddDeviceAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>

</td>
            <td>No default</td>
        </tr><tr id="AddDeviceAction.do_bind">
            <td><code>do_bind</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, will let the device go through the bind protocol.
Otherwise, will just create another mock device and skip binding.</p>

</td>
            <td>No default</td>
        </tr><tr id="AddDeviceAction.controller">
            <td><code>controller</code></td>
            <td>
                <code><a class='link' href='#MockDevice'>MockDevice</a>?</code>
            </td>
            <td><p>If creating a mock device, the service the new device will listen to.</p>

</td>
            <td>No default</td>
        </tr><tr id="AddDeviceAction.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>The name that should be given to the new device.  Used by devfs and
debug messages.</p>

</td>
            <td>No default</td>
        </tr><tr id="AddDeviceAction.properties">
            <td><code>properties</code></td>
            <td>
                <code>vector&lt;uint64&gt;[32]</code>
            </td>
            <td><p>The properties to attach the newly created device</p>

</td>
            <td>No default</td>
        </tr><tr id="AddDeviceAction.expect_status">
            <td><code>expect_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>The expected return status from device_add()</p>

</td>
            <td>No default</td>
        </tr>
</table>

### AddDeviceAction [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AddDeviceAction data-text="AddDeviceAction"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=40)*

<p>Request to add a new child device</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddDeviceAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>

</td>
            <td>No default</td>
        </tr><tr id="AddDeviceAction.do_bind">
            <td><code>do_bind</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, will let the device go through the bind protocol.
Otherwise, will just create another mock device and skip binding.</p>

</td>
            <td>No default</td>
        </tr><tr id="AddDeviceAction.controller">
            <td><code>controller</code></td>
            <td>
                <code><a class='link' href='#MockDevice'>MockDevice</a>?</code>
            </td>
            <td><p>If creating a mock device, the service the new device will listen to.</p>

</td>
            <td>No default</td>
        </tr><tr id="AddDeviceAction.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>The name that should be given to the new device.  Used by devfs and
debug messages.</p>

</td>
            <td>No default</td>
        </tr><tr id="AddDeviceAction.properties">
            <td><code>properties</code></td>
            <td>
                <code>vector&lt;uint64&gt;[32]</code>
            </td>
            <td><p>The properties to attach the newly created device</p>

</td>
            <td>No default</td>
        </tr><tr id="AddDeviceAction.expect_status">
            <td><code>expect_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>The expected return status from device_add()</p>

</td>
            <td>No default</td>
        </tr>
</table>

### HookInvocation  {#HookInvocation data-text="HookInvocation"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=9)*

<p>A record of the invocation of a hook</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HookInvocation.process_koid">
            <td><code>process_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td><p>Process that the hook was invoked in</p>

</td>
            <td>No default</td>
        </tr><tr id="HookInvocation.thread_koid">
            <td><code>thread_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td><p>Thread that the hook was invoked on</p>

</td>
            <td>No default</td>
        </tr><tr id="HookInvocation.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>An opaque identifier identifying a specific device</p>

</td>
            <td>No default</td>
        </tr>
</table>

### HookInvocation  {#HookInvocation data-text="HookInvocation"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=9)*

<p>A record of the invocation of a hook</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HookInvocation.process_koid">
            <td><code>process_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td><p>Process that the hook was invoked in</p>

</td>
            <td>No default</td>
        </tr><tr id="HookInvocation.thread_koid">
            <td><code>thread_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td><p>Thread that the hook was invoked on</p>

</td>
            <td>No default</td>
        </tr><tr id="HookInvocation.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>An opaque identifier identifying a specific device</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ResumeReplyAction  {#ResumeReplyAction data-text="ResumeReplyAction"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=31)*

<p>Marker struct for resume reply action</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ResumeReplyAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ResumeReplyAction  {#ResumeReplyAction data-text="ResumeReplyAction"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=31)*

<p>Marker struct for resume reply action</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ResumeReplyAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>

</td>
            <td>No default</td>
        </tr>
</table>

### SuspendReplyAction  {#SuspendReplyAction data-text="SuspendReplyAction"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=25)*

<p>Marker struct for suspend reply action</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SuspendReplyAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>

</td>
            <td>No default</td>
        </tr>
</table>

### SuspendReplyAction  {#SuspendReplyAction data-text="SuspendReplyAction"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=25)*

<p>Marker struct for suspend reply action</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SuspendReplyAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>

</td>
            <td>No default</td>
        </tr>
</table>

### UnbindReplyAction  {#UnbindReplyAction data-text="UnbindReplyAction"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=19)*

<p>Marker struct for unbind reply action</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UnbindReplyAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>

</td>
            <td>No default</td>
        </tr>
</table>

### UnbindReplyAction  {#UnbindReplyAction data-text="UnbindReplyAction"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=19)*

<p>Marker struct for unbind reply action</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UnbindReplyAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>

</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Action [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Action data-text="Action"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=63)*

<p>What a hook should do.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Action.return_status">
            <td>1</td>
            <td><code>return_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Return this status.</p>

</td>
        </tr><tr id="Action.write">
            <td>2</td>
            <td><code>write</code></td>
            <td>
                <code>vector&lt;uint8&gt;[16384]</code>
            </td>
            <td><p>Write these bytes to the buffer associated with the hook.</p>

</td>
        </tr><tr id="Action.create_thread">
            <td>3</td>
            <td><code>create_thread</code></td>
            <td>
                <code>request&lt;<a class='link' href='#MockDeviceThread'>MockDeviceThread</a>&gt;</code>
            </td>
            <td><p>Create a new thread with a processing loop.</p>

</td>
        </tr><tr id="Action.async_remove_device">
            <td>4</td>
            <td><code>async_remove_device</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Invoke device_async_remove() on our device.</p>

</td>
        </tr><tr id="Action.unbind_reply">
            <td>5</td>
            <td><code>unbind_reply</code></td>
            <td>
                <code><a class='link' href='#UnbindReplyAction'>UnbindReplyAction</a></code>
            </td>
            <td><p>Signal that the unbind has completed.</p>

</td>
        </tr><tr id="Action.add_device">
            <td>6</td>
            <td><code>add_device</code></td>
            <td>
                <code><a class='link' href='#AddDeviceAction'>AddDeviceAction</a></code>
            </td>
            <td><p>Create a new child device</p>

</td>
        </tr><tr id="Action.suspend_reply">
            <td>7</td>
            <td><code>suspend_reply</code></td>
            <td>
                <code><a class='link' href='#SuspendReplyAction'>SuspendReplyAction</a></code>
            </td>
            <td><p>Signal that the suspend has completed.</p>

</td>
        </tr><tr id="Action.resume_reply">
            <td>8</td>
            <td><code>resume_reply</code></td>
            <td>
                <code><a class='link' href='#ResumeReplyAction'>ResumeReplyAction</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Action [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Action data-text="Action"}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=63)*

<p>What a hook should do.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Action.return_status">
            <td>1</td>
            <td><code>return_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Return this status.</p>

</td>
        </tr><tr id="Action.write">
            <td>2</td>
            <td><code>write</code></td>
            <td>
                <code>vector&lt;uint8&gt;[16384]</code>
            </td>
            <td><p>Write these bytes to the buffer associated with the hook.</p>

</td>
        </tr><tr id="Action.create_thread">
            <td>3</td>
            <td><code>create_thread</code></td>
            <td>
                <code>request&lt;<a class='link' href='#MockDeviceThread'>MockDeviceThread</a>&gt;</code>
            </td>
            <td><p>Create a new thread with a processing loop.</p>

</td>
        </tr><tr id="Action.async_remove_device">
            <td>4</td>
            <td><code>async_remove_device</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Invoke device_async_remove() on our device.</p>

</td>
        </tr><tr id="Action.unbind_reply">
            <td>5</td>
            <td><code>unbind_reply</code></td>
            <td>
                <code><a class='link' href='#UnbindReplyAction'>UnbindReplyAction</a></code>
            </td>
            <td><p>Signal that the unbind has completed.</p>

</td>
        </tr><tr id="Action.add_device">
            <td>6</td>
            <td><code>add_device</code></td>
            <td>
                <code><a class='link' href='#AddDeviceAction'>AddDeviceAction</a></code>
            </td>
            <td><p>Create a new child device</p>

</td>
        </tr><tr id="Action.suspend_reply">
            <td>7</td>
            <td><code>suspend_reply</code></td>
            <td>
                <code><a class='link' href='#SuspendReplyAction'>SuspendReplyAction</a></code>
            </td>
            <td><p>Signal that the suspend has completed.</p>

</td>
        </tr><tr id="Action.resume_reply">
            <td>8</td>
            <td><code>resume_reply</code></td>
            <td>
                <code><a class='link' href='#ResumeReplyAction'>ResumeReplyAction</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ACTIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=89">MAX_ACTIONS</a></td>
            <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_ACTIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=89">MAX_ACTIONS</a></td>
            <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=37">MAX_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=37">MAX_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_PROPERTIES_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=36">MAX_PROPERTIES_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_PROPERTIES_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=36">MAX_PROPERTIES_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_WRITE_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=90">MAX_WRITE_BYTES</a></td>
            <td>
                    <code>16384</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_WRITE_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/mock-device/mock-device.test.fidl;l=90">MAX_WRITE_BYTES</a></td>
            <td>
                    <code>16384</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



