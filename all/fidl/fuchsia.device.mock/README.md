[TOC]

# fuchsia.device.mock


## **PROTOCOLS**

## MockDevice {#MockDevice}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=96)*

<p>Interface for controlling a mock device.  The test suite will implement this interface.
Any method that returns a list of actions is interpreted as requesting the corresponding hook
to perform that list of actions in order.</p>

### AddDeviceDone {#fuchsia.device.mock/MockDevice.AddDeviceDone}

<p>Notification that the requested action was done</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Bind {#fuchsia.device.mock/MockDevice.Bind}

<p><code>record.device_id</code> corresponds to the parent here.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Close {#fuchsia.device.mock/MockDevice.Close}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### GetProtocol {#fuchsia.device.mock/MockDevice.GetProtocol}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### GetSize {#fuchsia.device.mock/MockDevice.GetSize}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Message {#fuchsia.device.mock/MockDevice.Message}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Open {#fuchsia.device.mock/MockDevice.Open}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Read {#fuchsia.device.mock/MockDevice.Read}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Release {#fuchsia.device.mock/MockDevice.Release}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>



### Resume {#fuchsia.device.mock/MockDevice.Resume}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### ResumeReplyDone {#fuchsia.device.mock/MockDevice.ResumeReplyDone}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Rxrpc {#fuchsia.device.mock/MockDevice.Rxrpc}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Suspend {#fuchsia.device.mock/MockDevice.Suspend}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### SuspendReplyDone {#fuchsia.device.mock/MockDevice.SuspendReplyDone}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Unbind {#fuchsia.device.mock/MockDevice.Unbind}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### UnbindReplyDone {#fuchsia.device.mock/MockDevice.UnbindReplyDone}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Write {#fuchsia.device.mock/MockDevice.Write}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

## MockDevice {#MockDevice}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=96)*

<p>Interface for controlling a mock device.  The test suite will implement this interface.
Any method that returns a list of actions is interpreted as requesting the corresponding hook
to perform that list of actions in order.</p>

### AddDeviceDone {#fuchsia.device.mock/MockDevice.AddDeviceDone}

<p>Notification that the requested action was done</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Bind {#fuchsia.device.mock/MockDevice.Bind}

<p><code>record.device_id</code> corresponds to the parent here.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Close {#fuchsia.device.mock/MockDevice.Close}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### GetProtocol {#fuchsia.device.mock/MockDevice.GetProtocol}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### GetSize {#fuchsia.device.mock/MockDevice.GetSize}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Message {#fuchsia.device.mock/MockDevice.Message}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Open {#fuchsia.device.mock/MockDevice.Open}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Read {#fuchsia.device.mock/MockDevice.Read}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Release {#fuchsia.device.mock/MockDevice.Release}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>



### Resume {#fuchsia.device.mock/MockDevice.Resume}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### ResumeReplyDone {#fuchsia.device.mock/MockDevice.ResumeReplyDone}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Rxrpc {#fuchsia.device.mock/MockDevice.Rxrpc}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### Suspend {#fuchsia.device.mock/MockDevice.Suspend}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### SuspendReplyDone {#fuchsia.device.mock/MockDevice.SuspendReplyDone}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Unbind {#fuchsia.device.mock/MockDevice.Unbind}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#HookInvocation'>HookInvocation</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

### UnbindReplyDone {#fuchsia.device.mock/MockDevice.UnbindReplyDone}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### Write {#fuchsia.device.mock/MockDevice.Write}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>

## MockDeviceThread {#MockDeviceThread}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=123)*

<p>Interface for requesting a mock device thread do something.  The mock device implements
this interface.  Closing the interface causes the thread to exit.</p>

### AddDeviceDone {#fuchsia.device.mock/MockDeviceThread.AddDeviceDone}

<p>Notification that the requested action was done</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### PerformActions {#fuchsia.device.mock/MockDeviceThread.PerformActions}

<p>Perform the actions in the given list.  Threads may not create other threads.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>



### ResumeReplyDone {#fuchsia.device.mock/MockDeviceThread.ResumeReplyDone}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### SuspendReplyDone {#fuchsia.device.mock/MockDeviceThread.SuspendReplyDone}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### UnbindReplyDone {#fuchsia.device.mock/MockDeviceThread.UnbindReplyDone}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## MockDeviceThread {#MockDeviceThread}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=123)*

<p>Interface for requesting a mock device thread do something.  The mock device implements
this interface.  Closing the interface causes the thread to exit.</p>

### AddDeviceDone {#fuchsia.device.mock/MockDeviceThread.AddDeviceDone}

<p>Notification that the requested action was done</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### PerformActions {#fuchsia.device.mock/MockDeviceThread.PerformActions}

<p>Perform the actions in the given list.  Threads may not create other threads.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;[10]</code>
            </td>
        </tr></table>



### ResumeReplyDone {#fuchsia.device.mock/MockDeviceThread.ResumeReplyDone}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### SuspendReplyDone {#fuchsia.device.mock/MockDeviceThread.SuspendReplyDone}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### UnbindReplyDone {#fuchsia.device.mock/MockDeviceThread.UnbindReplyDone}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



## **STRUCTS**

### AddDeviceAction {#AddDeviceAction}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=41)*

<p>Request to add a new child device</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddDeviceAction.action_id">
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

### AddDeviceAction {#AddDeviceAction}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=41)*

<p>Request to add a new child device</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddDeviceAction.action_id">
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

### HookInvocation {#HookInvocation}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=10)*

<p>A record of the invocation of a hook</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HookInvocation.process_koid">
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

### HookInvocation {#HookInvocation}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=10)*

<p>A record of the invocation of a hook</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HookInvocation.process_koid">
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

### ResumeReplyAction {#ResumeReplyAction}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=32)*

<p>Marker struct for resume reply action</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ResumeReplyAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ResumeReplyAction {#ResumeReplyAction}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=32)*

<p>Marker struct for resume reply action</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ResumeReplyAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SuspendReplyAction {#SuspendReplyAction}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=26)*

<p>Marker struct for suspend reply action</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SuspendReplyAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SuspendReplyAction {#SuspendReplyAction}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=26)*

<p>Marker struct for suspend reply action</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SuspendReplyAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>
</td>
            <td>No default</td>
        </tr>
</table>

### UnbindReplyAction {#UnbindReplyAction}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=20)*

<p>Marker struct for unbind reply action</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UnbindReplyAction.action_id">
            <td><code>action_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Value that will be echoed back in the completion message</p>
</td>
            <td>No default</td>
        </tr>
</table>

### UnbindReplyAction {#UnbindReplyAction}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=20)*

<p>Marker struct for unbind reply action</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UnbindReplyAction.action_id">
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

### Action {#Action}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=64)*

<p>What a hook should do.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Action.return_status">
            <td><code>return_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Return this status.</p>
</td>
        </tr><tr id="Action.write">
            <td><code>write</code></td>
            <td>
                <code>vector&lt;uint8&gt;[16384]</code>
            </td>
            <td><p>Write these bytes to the buffer associated with the hook.</p>
</td>
        </tr><tr id="Action.create_thread">
            <td><code>create_thread</code></td>
            <td>
                <code>request&lt;<a class='link' href='#MockDeviceThread'>MockDeviceThread</a>&gt;</code>
            </td>
            <td><p>Create a new thread with a processing loop.</p>
</td>
        </tr><tr id="Action.async_remove_device">
            <td><code>async_remove_device</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Invoke device_async_remove() on our device.</p>
</td>
        </tr><tr id="Action.unbind_reply">
            <td><code>unbind_reply</code></td>
            <td>
                <code><a class='link' href='#UnbindReplyAction'>UnbindReplyAction</a></code>
            </td>
            <td><p>Signal that the unbind has completed.</p>
</td>
        </tr><tr id="Action.add_device">
            <td><code>add_device</code></td>
            <td>
                <code><a class='link' href='#AddDeviceAction'>AddDeviceAction</a></code>
            </td>
            <td><p>Create a new child device</p>
</td>
        </tr><tr id="Action.suspend_reply">
            <td><code>suspend_reply</code></td>
            <td>
                <code><a class='link' href='#SuspendReplyAction'>SuspendReplyAction</a></code>
            </td>
            <td><p>Signal that the suspend has completed.</p>
</td>
        </tr><tr id="Action.resume_reply">
            <td><code>resume_reply</code></td>
            <td>
                <code><a class='link' href='#ResumeReplyAction'>ResumeReplyAction</a></code>
            </td>
            <td></td>
        </tr></table>

### Action {#Action}
*Defined in [fuchsia.device.mock/mock-device.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=64)*

<p>What a hook should do.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Action.return_status">
            <td><code>return_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Return this status.</p>
</td>
        </tr><tr id="Action.write">
            <td><code>write</code></td>
            <td>
                <code>vector&lt;uint8&gt;[16384]</code>
            </td>
            <td><p>Write these bytes to the buffer associated with the hook.</p>
</td>
        </tr><tr id="Action.create_thread">
            <td><code>create_thread</code></td>
            <td>
                <code>request&lt;<a class='link' href='#MockDeviceThread'>MockDeviceThread</a>&gt;</code>
            </td>
            <td><p>Create a new thread with a processing loop.</p>
</td>
        </tr><tr id="Action.async_remove_device">
            <td><code>async_remove_device</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Invoke device_async_remove() on our device.</p>
</td>
        </tr><tr id="Action.unbind_reply">
            <td><code>unbind_reply</code></td>
            <td>
                <code><a class='link' href='#UnbindReplyAction'>UnbindReplyAction</a></code>
            </td>
            <td><p>Signal that the unbind has completed.</p>
</td>
        </tr><tr id="Action.add_device">
            <td><code>add_device</code></td>
            <td>
                <code><a class='link' href='#AddDeviceAction'>AddDeviceAction</a></code>
            </td>
            <td><p>Create a new child device</p>
</td>
        </tr><tr id="Action.suspend_reply">
            <td><code>suspend_reply</code></td>
            <td>
                <code><a class='link' href='#SuspendReplyAction'>SuspendReplyAction</a></code>
            </td>
            <td><p>Signal that the suspend has completed.</p>
</td>
        </tr><tr id="Action.resume_reply">
            <td><code>resume_reply</code></td>
            <td>
                <code><a class='link' href='#ResumeReplyAction'>ResumeReplyAction</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ACTIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=90">MAX_ACTIONS</a></td>
            <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_ACTIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=90">MAX_ACTIONS</a></td>
            <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=38">MAX_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=38">MAX_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_PROPERTIES_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=37">MAX_PROPERTIES_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_PROPERTIES_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=37">MAX_PROPERTIES_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_WRITE_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=91">MAX_WRITE_BYTES</a></td>
            <td>
                    <code>16384</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_WRITE_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/mock-device/mock-device.test.fidl;l=91">MAX_WRITE_BYTES</a></td>
            <td>
                    <code>16384</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



