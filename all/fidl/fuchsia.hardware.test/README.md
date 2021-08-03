<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.test



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/fuchsia-hardware-test/test.fidl;l=9)*



### GetChannel {#Device.GetChannel}



#### Request {#Device.GetChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ch</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>

## Test {#Test}
*Defined in [fuchsia.hardware.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.test/test.fidl;l=25)*



### Destroy {#Test.Destroy}

<p>Calls <code>device_remove()</code>.</p>


#### Request {#Test.Destroy_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Test.Destroy_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### GetChannel {#Test.GetChannel}

<p>Gets test channel.  This has per-test meaning.</p>


#### Request {#Test.GetChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Test.GetChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>

### GetOutputSocket {#Test.GetOutputSocket}

<p>Gets test output socket.</p>


#### Request {#Test.GetOutputSocket_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Test.GetOutputSocket_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>

### RunTests {#Test.RunTests}

<p>Run tests, calls the function set in |SetTestFunc|.</p>


#### Request {#Test.RunTests_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Test.RunTests_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>report</code></td>
            <td>
                <code><a class='link' href='#TestReport'>TestReport</a></code>
            </td>
        </tr></table>

### SetOutputSocket {#Test.SetOutputSocket}

<p>Sets test output socket.</p>


#### Request {#Test.SetOutputSocket_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>


#### Response {#Test.SetOutputSocket_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetTestFunc {#Test.SetTestFunc}

<p>Sets test function.</p>


#### Request {#Test.SetTestFunc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>func</code></td>
            <td>
                <code><a class='link' href='#TestFuncCallback'>TestFuncCallback</a></code>
            </td>
        </tr></table>


#### Response {#Test.SetTestFunc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## TestFuncCallback {#TestFuncCallback}
*Defined in [fuchsia.hardware.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.test/test.fidl;l=16)*



### Callback {#TestFuncCallback.Callback}



#### Request {#TestFuncCallback.Callback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#TestFuncCallback.Callback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>report</code></td>
            <td>
                <code><a class='link' href='#TestReport'>TestReport</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TestReport  {#TestReport data-text="TestReport"}
*Defined in [fuchsia.hardware.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.test/test.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestReport.n_tests">
            <td><code>n_tests</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestReport.n_success">
            <td><code>n_success</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestReport.n_failed">
            <td><code>n_failed</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













