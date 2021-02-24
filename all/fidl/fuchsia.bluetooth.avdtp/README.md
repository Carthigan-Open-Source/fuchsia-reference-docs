[TOC]

# fuchsia.bluetooth.avdtp


## **PROTOCOLS**

## PeerController {#PeerController}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=34)*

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

### AbortStream {#fuchsia.bluetooth.avdtp/PeerController.AbortStream}

<p>Initiate an abort procedure on the current stream.
If the streaming channel doesn't exist, no action will be taken.</p>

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
                <code><a class='link' href='#PeerController_AbortStream_Result'>PeerController_AbortStream_Result</a></code>
            </td>
        </tr></table>

### EstablishStream {#fuchsia.bluetooth.avdtp/PeerController.EstablishStream}

<p>Initiate stream establishment with the peer.</p>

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
                <code><a class='link' href='#PeerController_EstablishStream_Result'>PeerController_EstablishStream_Result</a></code>
            </td>
        </tr></table>

### GetAllCapabilities {#fuchsia.bluetooth.avdtp/PeerController.GetAllCapabilities}

<p>Initiate a procedure to get the capabilities of the peer.
The result is discarded because PeerController only initiates the procedure.</p>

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
                <code><a class='link' href='#PeerController_GetAllCapabilities_Result'>PeerController_GetAllCapabilities_Result</a></code>
            </td>
        </tr></table>

### GetCapabilities {#fuchsia.bluetooth.avdtp/PeerController.GetCapabilities}

<p>Initiate a procedure to get the capabilities of the peer.
The result is discarded because PeerController only initiates the procedure.</p>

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
                <code><a class='link' href='#PeerController_GetCapabilities_Result'>PeerController_GetCapabilities_Result</a></code>
            </td>
        </tr></table>

### GetConfiguration {#fuchsia.bluetooth.avdtp/PeerController.GetConfiguration}

<p>Initiate a procedure to get the configuration information of the peer stream.
The result is discarded because PeerController only initiates the procedure.</p>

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
                <code><a class='link' href='#PeerController_GetConfiguration_Result'>PeerController_GetConfiguration_Result</a></code>
            </td>
        </tr></table>

### ReconfigureStream {#fuchsia.bluetooth.avdtp/PeerController.ReconfigureStream}

<p>Initiate a reconfiguration procedure for the current stream.
No configuration information is specified because a generic set of config
information will be used to initiate the procedure.</p>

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
                <code><a class='link' href='#PeerController_ReconfigureStream_Result'>PeerController_ReconfigureStream_Result</a></code>
            </td>
        </tr></table>

### ReleaseStream {#fuchsia.bluetooth.avdtp/PeerController.ReleaseStream}

<p>Release the current stream that is owned by the peer.
If the streaming channel doesn't exist, no action will be taken.</p>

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
                <code><a class='link' href='#PeerController_ReleaseStream_Result'>PeerController_ReleaseStream_Result</a></code>
            </td>
        </tr></table>

### SetConfiguration {#fuchsia.bluetooth.avdtp/PeerController.SetConfiguration}

<p>Initiate a stream configuration procedure.
No configuration information is specified because generic config information will
be used to initiate the procedure.</p>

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
                <code><a class='link' href='#PeerController_SetConfiguration_Result'>PeerController_SetConfiguration_Result</a></code>
            </td>
        </tr></table>

### StartStream {#fuchsia.bluetooth.avdtp/PeerController.StartStream}

<p>Start streaming media on the current stream that is owned by the peer.
If the streaming channel doesn't exist, no action will be taken.</p>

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
                <code><a class='link' href='#PeerController_StartStream_Result'>PeerController_StartStream_Result</a></code>
            </td>
        </tr></table>

### SuspendAndReconfigure {#fuchsia.bluetooth.avdtp/PeerController.SuspendAndReconfigure}

<p>A &quot;chained&quot; set of procedures on the current stream.
SuspendStream() followed by ReconfigureStream().
Reconfigure() configures the stream that is currently open.</p>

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
                <code><a class='link' href='#PeerController_SuspendAndReconfigure_Result'>PeerController_SuspendAndReconfigure_Result</a></code>
            </td>
        </tr></table>

### SuspendStream {#fuchsia.bluetooth.avdtp/PeerController.SuspendStream}

<p>Initiate a suspend request to the stream.
This command will not resume nor reconfigure the stream.</p>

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
                <code><a class='link' href='#PeerController_SuspendStream_Result'>PeerController_SuspendStream_Result</a></code>
            </td>
        </tr></table>

## PeerManager {#PeerManager}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=11)*

<p>Control service for an AVDTP Peer.</p>

### ConnectedPeers {#fuchsia.bluetooth.avdtp/PeerManager.ConnectedPeers}

<p>Returns the <code>bt.PeerId</code> of each currently connected peer.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_ids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a>&gt;[8]</code>
            </td>
        </tr></table>

### GetPeer {#fuchsia.bluetooth.avdtp/PeerManager.GetPeer}

<p>Connects to the server specified by a <code>peer_id</code>.
On success, <code>handle</code> will be used for initiating PeerController procedures.
On peer disconnect, the handle will be dropped and closed on the server side.</p>

#### Request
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



### OnPeerConnected {#fuchsia.bluetooth.avdtp/PeerManager.OnPeerConnected}

<p>Incoming connection events from the AVDTP peer.
Returns the <a class='link' href='#fuchsia.bluetooth..PeerId'>fuchsia.bluetooth..PeerId</a> of the newly connected peer.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### PeerController_AbortStream_Response {#PeerController_AbortStream_Response}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=62)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_EstablishStream_Response {#PeerController_EstablishStream_Response}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=54)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_GetAllCapabilities_Response {#PeerController_GetAllCapabilities_Response}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=79)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_GetCapabilities_Response {#PeerController_GetCapabilities_Response}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=75)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_GetConfiguration_Response {#PeerController_GetConfiguration_Response}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=42)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_ReconfigureStream_Response {#PeerController_ReconfigureStream_Response}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=71)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_ReleaseStream_Response {#PeerController_ReleaseStream_Response}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=58)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_SetConfiguration_Response {#PeerController_SetConfiguration_Response}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=38)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_StartStream_Response {#PeerController_StartStream_Response}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=66)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_SuspendAndReconfigure_Response {#PeerController_SuspendAndReconfigure_Response}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=51)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerController_SuspendStream_Response {#PeerController_SuspendStream_Response}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=46)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### PeerError {#PeerError}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.avdtp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/types.fidl;l=12)*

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

### PeerController_AbortStream_Result {#PeerController_AbortStream_Result}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=62)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_AbortStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_AbortStream_Response'>PeerController_AbortStream_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerController_AbortStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerController_EstablishStream_Result {#PeerController_EstablishStream_Result}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=54)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_EstablishStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_EstablishStream_Response'>PeerController_EstablishStream_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerController_EstablishStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerController_GetAllCapabilities_Result {#PeerController_GetAllCapabilities_Result}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=79)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_GetAllCapabilities_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_GetAllCapabilities_Response'>PeerController_GetAllCapabilities_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerController_GetAllCapabilities_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerController_GetCapabilities_Result {#PeerController_GetCapabilities_Result}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=75)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_GetCapabilities_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_GetCapabilities_Response'>PeerController_GetCapabilities_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerController_GetCapabilities_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerController_GetConfiguration_Result {#PeerController_GetConfiguration_Result}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=42)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_GetConfiguration_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_GetConfiguration_Response'>PeerController_GetConfiguration_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerController_GetConfiguration_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerController_ReconfigureStream_Result {#PeerController_ReconfigureStream_Result}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=71)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_ReconfigureStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_ReconfigureStream_Response'>PeerController_ReconfigureStream_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerController_ReconfigureStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerController_ReleaseStream_Result {#PeerController_ReleaseStream_Result}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=58)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_ReleaseStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_ReleaseStream_Response'>PeerController_ReleaseStream_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerController_ReleaseStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerController_SetConfiguration_Result {#PeerController_SetConfiguration_Result}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=38)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_SetConfiguration_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_SetConfiguration_Response'>PeerController_SetConfiguration_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerController_SetConfiguration_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerController_StartStream_Result {#PeerController_StartStream_Result}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=66)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_StartStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_StartStream_Response'>PeerController_StartStream_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerController_StartStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerController_SuspendAndReconfigure_Result {#PeerController_SuspendAndReconfigure_Result}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=51)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_SuspendAndReconfigure_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_SuspendAndReconfigure_Response'>PeerController_SuspendAndReconfigure_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerController_SuspendAndReconfigure_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerController_SuspendStream_Result {#PeerController_SuspendStream_Result}
*Defined in [fuchsia.bluetooth.avdtp/avdtp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/avdtp.fidl;l=46)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerController_SuspendStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerController_SuspendStream_Response'>PeerController_SuspendStream_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerController_SuspendStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PeerError'>PeerError</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_PICONET_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.avdtp/types.fidl;l=9">MAX_PICONET_SIZE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum number of peers that can be connected to a node.
(Core Spec 5.0, Vol 2, Part B, Section 1)</p>
</td>
        </tr>
    
</table>



