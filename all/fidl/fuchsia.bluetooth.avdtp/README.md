<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.bluetooth.avdtp



## **PROTOCOLS**

## PeerController {#PeerController}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=40)*

<p>PeerController is an indirect control protocol used for driving the AVDTP library.
This protocol provides the client with an interface for initiating AVDTP commands
out of band. To drive end-to-end functionality of AVDTP see
<a href="//src/connectivity/bluetooth/profiles">bt-profiles</a>.</p>
<ul>
<li><code>error PeerError</code> indicates a procedure failure.
The current Get(), Set() methods can be interpreted as only initiating an AVDTP procedure.
The implementation of Get() and Set() methods use generic capabilities and stream information.
TODO(fxbug.dev/36563): Add arguments and responses for Get() and Set() methods to allow the
client to specify and receive the results of the procedures.</li>
</ul>


### AbortStream {#PeerController.AbortStream}

<p>Initiate an abort procedure on the current stream.
If the streaming channel doesn't exist, no action will be taken.</p>


#### Request {#PeerController.AbortStream_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerController.AbortStream_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerController_AbortStream_Result'>PeerController_AbortStream_Result</a></code>
            </td>
        </tr></table>

### EstablishStream {#PeerController.EstablishStream}

<p>Initiate stream establishment with the peer.</p>


#### Request {#PeerController.EstablishStream_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerController.EstablishStream_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerController_EstablishStream_Result'>PeerController_EstablishStream_Result</a></code>
            </td>
        </tr></table>

### GetAllCapabilities {#PeerController.GetAllCapabilities}

<p>Initiate a procedure to get the capabilities of the peer.
The result is discarded because PeerController only initiates the procedure.</p>


#### Request {#PeerController.GetAllCapabilities_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerController.GetAllCapabilities_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerController_GetAllCapabilities_Result'>PeerController_GetAllCapabilities_Result</a></code>
            </td>
        </tr></table>

### GetCapabilities {#PeerController.GetCapabilities}

<p>Initiate a procedure to get the capabilities of the peer.
The result is discarded because PeerController only initiates the procedure.</p>


#### Request {#PeerController.GetCapabilities_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerController.GetCapabilities_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerController_GetCapabilities_Result'>PeerController_GetCapabilities_Result</a></code>
            </td>
        </tr></table>

### GetConfiguration {#PeerController.GetConfiguration}

<p>Initiate a procedure to get the configuration information of the peer stream.
The result is discarded because PeerController only initiates the procedure.</p>


#### Request {#PeerController.GetConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerController.GetConfiguration_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerController_GetConfiguration_Result'>PeerController_GetConfiguration_Result</a></code>
            </td>
        </tr></table>

### ReconfigureStream {#PeerController.ReconfigureStream}

<p>Initiate a reconfiguration procedure for the current stream.
No configuration information is specified because a generic set of config
information will be used to initiate the procedure.</p>


#### Request {#PeerController.ReconfigureStream_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerController.ReconfigureStream_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerController_ReconfigureStream_Result'>PeerController_ReconfigureStream_Result</a></code>
            </td>
        </tr></table>

### ReleaseStream {#PeerController.ReleaseStream}

<p>Release the current stream that is owned by the peer.
If the streaming channel doesn't exist, no action will be taken.</p>


#### Request {#PeerController.ReleaseStream_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerController.ReleaseStream_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerController_ReleaseStream_Result'>PeerController_ReleaseStream_Result</a></code>
            </td>
        </tr></table>

### SetConfiguration {#PeerController.SetConfiguration}

<p>Initiate a stream configuration procedure.
No configuration information is specified because generic config information will
be used to initiate the procedure.</p>


#### Request {#PeerController.SetConfiguration_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerController.SetConfiguration_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerController_SetConfiguration_Result'>PeerController_SetConfiguration_Result</a></code>
            </td>
        </tr></table>

### StartStream {#PeerController.StartStream}

<p>Start streaming media on the current stream that is owned by the peer.
If the streaming channel doesn't exist, no action will be taken.</p>


#### Request {#PeerController.StartStream_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerController.StartStream_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerController_StartStream_Result'>PeerController_StartStream_Result</a></code>
            </td>
        </tr></table>

### SuspendAndReconfigure {#PeerController.SuspendAndReconfigure}

<p>A &quot;chained&quot; set of procedures on the current stream.
SuspendStream() followed by ReconfigureStream().
Reconfigure() configures the stream that is currently open.</p>


#### Request {#PeerController.SuspendAndReconfigure_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerController.SuspendAndReconfigure_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerController_SuspendAndReconfigure_Result'>PeerController_SuspendAndReconfigure_Result</a></code>
            </td>
        </tr></table>

### SuspendStream {#PeerController.SuspendStream}

<p>Initiate a suspend request to the stream.
This command will not resume nor reconfigure the stream.</p>


#### Request {#PeerController.SuspendStream_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerController.SuspendStream_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerController_SuspendStream_Result'>PeerController_SuspendStream_Result</a></code>
            </td>
        </tr></table>

## PeerManager {#PeerManager}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=10)*

<p>Control service for an AVDTP Peer.</p>


### ConnectedPeers {#PeerManager.ConnectedPeers}

<p>Returns the <code>bt.PeerId</code> of each currently connected peer.</p>


#### Request {#PeerManager.ConnectedPeers_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PeerManager.ConnectedPeers_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_ids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a>&gt;[8]</code>
            </td>
        </tr></table>

### GetPeer {#PeerManager.GetPeer}

<p>Connects to the server specified by a <code>peer_id</code>.
On success, <code>handle</code> will be used for initiating PeerController procedures.
On peer disconnect, the handle will be dropped and closed on the server side.</p>


#### Request {#PeerManager.GetPeer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>handle</code></td>
            <td>
                <code>request&lt;<a class='link' href='#PeerController'>PeerController</a>&gt;</code>
            </td>
        </tr></table>



### OnPeerConnected {#PeerManager.OnPeerConnected}

<p>Incoming connection events from the AVDTP peer.
Returns the <a class='link' href='#fuchsia.bluetooth..PeerId'>fuchsia.bluetooth..PeerId</a> of the newly connected peer.</p>




#### Response {#PeerManager.OnPeerConnected_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### PeerController_AbortStream_Response  {#PeerController_AbortStream_Response data-text="PeerController_AbortStream_Response"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=68)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_EstablishStream_Response  {#PeerController_EstablishStream_Response data-text="PeerController_EstablishStream_Response"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=60)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_GetAllCapabilities_Response  {#PeerController_GetAllCapabilities_Response data-text="PeerController_GetAllCapabilities_Response"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=85)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_GetCapabilities_Response  {#PeerController_GetCapabilities_Response data-text="PeerController_GetCapabilities_Response"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=81)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_GetConfiguration_Response  {#PeerController_GetConfiguration_Response data-text="PeerController_GetConfiguration_Response"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=48)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_ReconfigureStream_Response  {#PeerController_ReconfigureStream_Response data-text="PeerController_ReconfigureStream_Response"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=77)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_ReleaseStream_Response  {#PeerController_ReleaseStream_Response data-text="PeerController_ReleaseStream_Response"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=64)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_SetConfiguration_Response  {#PeerController_SetConfiguration_Response data-text="PeerController_SetConfiguration_Response"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=44)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_StartStream_Response  {#PeerController_StartStream_Response data-text="PeerController_StartStream_Response"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=72)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_SuspendAndReconfigure_Response  {#PeerController_SuspendAndReconfigure_Response data-text="PeerController_SuspendAndReconfigure_Response"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=57)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_SuspendStream_Response  {#PeerController_SuspendStream_Response data-text="PeerController_SuspendStream_Response"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=52)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### PeerError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PeerError}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.avdtp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/types.fidl;l=11)*

<p>Represents the return status of a <a class='link' href='#fuchsia.bluetooth.avdtp.Peer'>fuchsia.bluetooth.avdtp.Peer</a> method</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PeerError.UNKNOWN_FAILURE">
            <td><code>UNKNOWN_FAILURE</code></td>
            <td><code>1</code></td>
            <td><p>Failure reason is not known</p>

</td>
        </tr><tr id="PeerError.PROTOCOL_ERROR">
            <td><code>PROTOCOL_ERROR</code></td>
            <td><code>2</code></td>
            <td><p>The peer is unable to perform the request</p>

</td>
        </tr></table>





## **UNIONS**

### PeerController_AbortStream_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerController_AbortStream_Result data-text="PeerController_AbortStream_Result"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=68)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_AbortStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_AbortStream_Response'>PeerController_AbortStream_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerController_AbortStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerController_EstablishStream_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerController_EstablishStream_Result data-text="PeerController_EstablishStream_Result"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=60)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_EstablishStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_EstablishStream_Response'>PeerController_EstablishStream_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerController_EstablishStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerController_GetAllCapabilities_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerController_GetAllCapabilities_Result data-text="PeerController_GetAllCapabilities_Result"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=85)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_GetAllCapabilities_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_GetAllCapabilities_Response'>PeerController_GetAllCapabilities_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerController_GetAllCapabilities_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerController_GetCapabilities_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerController_GetCapabilities_Result data-text="PeerController_GetCapabilities_Result"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=81)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_GetCapabilities_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_GetCapabilities_Response'>PeerController_GetCapabilities_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerController_GetCapabilities_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerController_GetConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerController_GetConfiguration_Result data-text="PeerController_GetConfiguration_Result"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=48)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_GetConfiguration_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_GetConfiguration_Response'>PeerController_GetConfiguration_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerController_GetConfiguration_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerController_ReconfigureStream_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerController_ReconfigureStream_Result data-text="PeerController_ReconfigureStream_Result"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=77)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_ReconfigureStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_ReconfigureStream_Response'>PeerController_ReconfigureStream_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerController_ReconfigureStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerController_ReleaseStream_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerController_ReleaseStream_Result data-text="PeerController_ReleaseStream_Result"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=64)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_ReleaseStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_ReleaseStream_Response'>PeerController_ReleaseStream_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerController_ReleaseStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerController_SetConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerController_SetConfiguration_Result data-text="PeerController_SetConfiguration_Result"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_SetConfiguration_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_SetConfiguration_Response'>PeerController_SetConfiguration_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerController_SetConfiguration_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerController_StartStream_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerController_StartStream_Result data-text="PeerController_StartStream_Result"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=72)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_StartStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_StartStream_Response'>PeerController_StartStream_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerController_StartStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerController_SuspendAndReconfigure_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerController_SuspendAndReconfigure_Result data-text="PeerController_SuspendAndReconfigure_Result"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=57)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_SuspendAndReconfigure_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_SuspendAndReconfigure_Response'>PeerController_SuspendAndReconfigure_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerController_SuspendAndReconfigure_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerController_SuspendStream_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerController_SuspendStream_Result data-text="PeerController_SuspendStream_Result"}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=52)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_SuspendStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_SuspendStream_Response'>PeerController_SuspendStream_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerController_SuspendStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_PICONET_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avdtp/types.fidl;l=8">MAX_PICONET_SIZE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum number of peers that can be connected to a node.
(Core Spec 5.0, Vol 2, Part B, Section 1)</p>

</td>
        </tr>
    
</table>



