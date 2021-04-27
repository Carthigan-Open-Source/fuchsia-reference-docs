[TOC]

# fuchsia.hardware.test


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tests/fuchsia-hardware-test/test.fidl;l=10)*


### GetChannel {#fuchsia.hardware.test/Device.GetChannel}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ch</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>

## Test {#Test}
*Defined in [fuchsia.hardware.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.test/test.fidl;l=21)*


### Destroy {#fuchsia.hardware.test/Test.Destroy}

<p>Calls <code>device_remove()</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### GetChannel {#fuchsia.hardware.test/Test.GetChannel}

<p>Gets test channel.  This has per-test meaning.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>

### GetOutputSocket {#fuchsia.hardware.test/Test.GetOutputSocket}

<p>Gets test output socket.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>

### RunTests {#fuchsia.hardware.test/Test.RunTests}

<p>Run tests, calls the function set in |SetTestFunc|.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### SetOutputSocket {#fuchsia.hardware.test/Test.SetOutputSocket}

<p>Sets test output socket.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetTestFunc {#fuchsia.hardware.test/Test.SetTestFunc}

<p>Sets test function.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>func</code></td>
            <td>
                <code><a class='link' href='#TestFuncCallback'>TestFuncCallback</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## TestFuncCallback {#TestFuncCallback}
*Defined in [fuchsia.hardware.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.test/test.fidl;l=16)*


### Callback {#fuchsia.hardware.test/TestFuncCallback.Callback}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### TestReport {#TestReport}
*Defined in [fuchsia.hardware.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.test/test.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestReport.n_tests">
            <td><code>n_tests</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestReport.n_success">
            <td><code>n_success</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestReport.n_failed">
            <td><code>n_failed</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>













