[TOC]

# fuchsia.developer.bridge


## **PROTOCOLS**

## Daemon {#Daemon}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.bridge/daemon.fidl#15)*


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

### GetRemoteControl {#GetRemoteControl}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>remote</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#RemoteControl'>RemoteControl</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetRemoteControl_Result'>Daemon_GetRemoteControl_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Daemon_GetRemoteControl_Response {#Daemon_GetRemoteControl_Response}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.bridge/daemon.fidl#26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### DaemonError {#DaemonError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/daemon.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.bridge/daemon.fidl#8)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>TARGET_CACHE_ERROR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>TARGET_STATE_ERROR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>RCS_CONNECTION_ERROR</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Daemon_GetRemoteControl_Result {#Daemon_GetRemoteControl_Result}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.bridge/daemon.fidl#26)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetRemoteControl_Response'>Daemon_GetRemoteControl_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td></td>
        </tr></table>







