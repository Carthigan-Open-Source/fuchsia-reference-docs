[TOC]

# fuchsia.developer.bridge


## **PROTOCOLS**

## Daemon {#Daemon}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.bridge/daemon.fidl#9)*


### StartComponent {#StartComponent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>component_url</code></td>
            <td>
                <code>string[2083]</code>
            </td>
        </tr><tr>
            <td><code>args</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr><tr>
            <td><code>component_stdout</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr><tr>
            <td><code>component_stderr</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#ComponentController'>ComponentController</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#RemoteControl_StartComponent_Result'>RemoteControl_StartComponent_Result</a></code>
            </td>
        </tr></table>

### IdentifyHost {#IdentifyHost}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#RemoteControl_IdentifyHost_Result'>RemoteControl_IdentifyHost_Result</a></code>
            </td>
        </tr></table>

### RebootDevice {#RebootDevice}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reboot_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#RebootType'>RebootType</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### LaunchSuite {#LaunchSuite}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr><tr>
            <td><code>suite</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.test/'>fuchsia.test</a>/<a class='link' href='../fuchsia.test/#Suite'>Suite</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.test.manager/'>fuchsia.test.manager</a>/<a class='link' href='../fuchsia.test.manager/#SuiteController'>SuiteController</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#RemoteControl_LaunchSuite_Result'>RemoteControl_LaunchSuite_Result</a></code>
            </td>
        </tr></table>

### EchoString {#EchoString}

<p>Returns the input.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>

### ListTargets {#ListTargets}

<p>Lists targets by nodename. TODO(awdavies) respond with an actual
structure here.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>

### Quit {#Quit}

<p>Make the daemon exit.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



## **STRUCTS**













