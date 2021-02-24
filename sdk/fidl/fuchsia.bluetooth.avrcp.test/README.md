[TOC]

# fuchsia.bluetooth.avrcp.test


## **PROTOCOLS**

## ControllerExt {#ControllerExt}
*Defined in [fuchsia.bluetooth.avrcp.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avrcp.test/test.fidl;l=26)*

<p>Provides additional methods not in <code>Controller</code> that are strictly for testing and debug.</p>

### Connect {#fuchsia.bluetooth.avrcp.test/ControllerExt.Connect}

<p>Explicitly attempt to connect to the remote peer.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Disconnect {#fuchsia.bluetooth.avrcp.test/ControllerExt.Disconnect}

<p>Explicitly disconnect any L2CAP channels, if any, to the remote peer.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetEventsSupported {#fuchsia.bluetooth.avrcp.test/ControllerExt.GetEventsSupported}

<p>Queries the target and returns what events are supported for notification.
Sends GetCapabilties(0x03 (<code>EVENTS_SUPPORTED</code>)) command for all events supported by
the negoitated version of AVRCP.</p>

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
                <code><a class='link' href='#ControllerExt_GetEventsSupported_Result'>ControllerExt_GetEventsSupported_Result</a></code>
            </td>
        </tr></table>

### IsConnected {#fuchsia.bluetooth.avrcp.test/ControllerExt.IsConnected}

<p>Returns whether there is an underlying connection open with the remote device currently.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### SendRawVendorDependentCommand {#fuchsia.bluetooth.avrcp.test/ControllerExt.SendRawVendorDependentCommand}

<p>Send raw vendor depedent &quot;Control&quot; command packet to a specific PDU on the remote peer.
Returns the entire response packet including the headers or error if the remote endpoint
disconnects or does not return a response in set amount of time.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pdu_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>command</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ControllerExt_SendRawVendorDependentCommand_Result'>ControllerExt_SendRawVendorDependentCommand_Result</a></code>
            </td>
        </tr></table>

## PeerManagerExt {#PeerManagerExt}
*Defined in [fuchsia.bluetooth.avrcp.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avrcp.test/test.fidl;l=12)*


### GetControllerForTarget {#fuchsia.bluetooth.avrcp.test/PeerManagerExt.GetControllerForTarget}

<p>Returns a test controller client to a remote target service at the peer specified by
<code>peer_id</code>. This client is to be used alongside the primary controller client.
The test protocol provides additional methods not exposed by primary controller protocol
that are designed to be used for PTS qualification testing and debugging purposes only.
WARNING: This test controller can cause breaking side-effects for other controller clients
connected to this the same peer. Use with caution and avoid having additional primary
controller clients interacting with the same remote peer while using the test controller.
TODO (fxbug.dev/898): change peer_id to fuchsia.bluetooth.PeerId type after BrEdr profile service
switches.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerIdString'>PeerIdString</a></code>
            </td>
        </tr><tr>
            <td><code>client</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ControllerExt'>ControllerExt</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerManagerExt_GetControllerForTarget_Result'>PeerManagerExt_GetControllerForTarget_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ControllerExt_GetEventsSupported_Response {#ControllerExt_GetEventsSupported_Response}
*Defined in [fuchsia.bluetooth.avrcp.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avrcp.test/test.fidl;l=33)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ControllerExt_GetEventsSupported_Response.events_supported">
            <td><code>events_supported</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth.avrcp/'>fuchsia.bluetooth.avrcp</a>/<a class='link' href='../fuchsia.bluetooth.avrcp/#NotificationEvent'>NotificationEvent</a>&gt;[255]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ControllerExt_SendRawVendorDependentCommand_Response {#ControllerExt_SendRawVendorDependentCommand_Response}
*Defined in [fuchsia.bluetooth.avrcp.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avrcp.test/test.fidl;l=44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ControllerExt_SendRawVendorDependentCommand_Response.response">
            <td><code>response</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PeerManagerExt_GetControllerForTarget_Response {#PeerManagerExt_GetControllerForTarget_Response}
*Defined in [fuchsia.bluetooth.avrcp.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avrcp.test/test.fidl;l=22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### ControllerExt_GetEventsSupported_Result {#ControllerExt_GetEventsSupported_Result}
*Defined in [fuchsia.bluetooth.avrcp.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avrcp.test/test.fidl;l=33)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ControllerExt_GetEventsSupported_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ControllerExt_GetEventsSupported_Response'>ControllerExt_GetEventsSupported_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="ControllerExt_GetEventsSupported_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.avrcp/'>fuchsia.bluetooth.avrcp</a>/<a class='link' href='../fuchsia.bluetooth.avrcp/#ControllerError'>ControllerError</a></code>
            </td>
            <td></td>
        </tr></table>

### ControllerExt_SendRawVendorDependentCommand_Result {#ControllerExt_SendRawVendorDependentCommand_Result}
*Defined in [fuchsia.bluetooth.avrcp.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avrcp.test/test.fidl;l=44)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ControllerExt_SendRawVendorDependentCommand_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ControllerExt_SendRawVendorDependentCommand_Response'>ControllerExt_SendRawVendorDependentCommand_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="ControllerExt_SendRawVendorDependentCommand_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.avrcp/'>fuchsia.bluetooth.avrcp</a>/<a class='link' href='../fuchsia.bluetooth.avrcp/#ControllerError'>ControllerError</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerManagerExt_GetControllerForTarget_Result {#PeerManagerExt_GetControllerForTarget_Result}
*Defined in [fuchsia.bluetooth.avrcp.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avrcp.test/test.fidl;l=22)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerManagerExt_GetControllerForTarget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerManagerExt_GetControllerForTarget_Response'>PeerManagerExt_GetControllerForTarget_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerManagerExt_GetControllerForTarget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







