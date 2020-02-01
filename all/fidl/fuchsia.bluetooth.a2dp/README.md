[TOC]

# fuchsia.bluetooth.a2dp


## **PROTOCOLS**

## AudioMode {#AudioMode}
*Defined in [fuchsia.bluetooth.a2dp/audio_mode.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.bluetooth.a2dp/audio_mode.fidl#20)*

<p>A protocol for specifying which A2DP role this device should operate.</p>

### SetRole {#SetRole}

<p>Switch the device to act as the specified A2DP Role. If the device is already
set to the requested role, calling this method is a no-op.</p>
<p>When this method returns without error, a client can depend on the
following:</p>
<ol>
<li>If the role was switched, the previous profile has requested removal
from the hosts' SDP databases, and all L2CAP channels associated with
the previous profile have initiated or completed the process of closing.</li>
<li>The device is in the requested A2DP role.</li>
</ol>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='#Role'>Role</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AudioMode_SetRole_Result'>AudioMode_SetRole_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AudioMode_SetRole_Response {#AudioMode_SetRole_Response}
*Defined in [fuchsia.bluetooth.a2dp/audio_mode.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.bluetooth.a2dp/audio_mode.fidl#30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### Role {#Role}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.a2dp/audio_mode.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.bluetooth.a2dp/audio_mode.fidl#11)*

<p>Enum corresponding to the A2DP SRC/SNK roles as defined in the
A2DP v1.3.2 profile specification, section 2.2.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>SOURCE</code></td>
            <td><code>0</code></td>
            <td><p>Act as a source of digital audio streams, sending audio to peers.</p>
</td>
        </tr><tr>
            <td><code>SINK</code></td>
            <td><code>1</code></td>
            <td><p>Act as a sink of digital audio streams and play audio sent from peers.</p>
</td>
        </tr></table>





## **UNIONS**

### AudioMode_SetRole_Result {#AudioMode_SetRole_Result}
*Defined in [fuchsia.bluetooth.a2dp/audio_mode.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.bluetooth.a2dp/audio_mode.fidl#30)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AudioMode_SetRole_Response'>AudioMode_SetRole_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>









