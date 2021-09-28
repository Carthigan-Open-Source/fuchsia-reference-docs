<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.net.tun



## **PROTOCOLS**

## Control {#Control}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=404)*

<p>Control interface.</p>
<p><code>Control</code> allows creating an arbitrary number of <code>Device</code>s and
<code>DevicePair</code>s.</p>


### CreateDevice {#Control.CreateDevice}

<p>Creates a <code>Device</code> with given <code>config</code>.</p>
<ul>
<li>request <code>config</code> new device configuration.</li>
<li>request <code>device</code> grants control over the device. Closed with an
epitaph if <code>config</code> is not valid.</li>
</ul>


#### Request {#Control.CreateDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#DeviceConfig'>DeviceConfig</a></code>
            </td>
        </tr><tr>
            <td><code>device</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Device'>Device</a>&gt;</code>
            </td>
        </tr></table>



### CreatePair {#Control.CreatePair}

<p>Creates a <code>DevicePair</code> with given <code>config</code>.</p>
<p>If <code>config</code> is not valid or the device could not be created,
<code>device_pair</code> is closed with an error epitaph.</p>
<ul>
<li>request <code>config</code> new device pair configuration.</li>
<li>request <code>device_pair</code> grants control over the device pair. Closed with
an epitaph if <code>config</code> is not valid.</li>
</ul>


#### Request {#Control.CreatePair_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#DevicePairConfig'>DevicePairConfig</a></code>
            </td>
        </tr><tr>
            <td><code>device_pair</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DevicePair'>DevicePair</a>&gt;</code>
            </td>
        </tr></table>



## Device {#Device}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=286)*

<p>Provides control over the created device.</p>
<p>This protocol encodes the underlying object's lifetime in both directions;
the underlying object is alive iff both ends of the protocol are open. That
is:</p>
<ul>
<li>Closing the client end causes the object to be destroyed.</li>
<li>Observing a closure of the server end indicates the object no longer
exists.</li>
</ul>


### AddPort {#Device.AddPort}

<p>Creates a new port on this device.</p>
<ul>
<li>request <code>config</code> new port configuration.</li>
<li>request <code>port</code> grants control over the port. Closed with an epitaph if
<code>config</code> is not valid.</li>
</ul>


#### Request {#Device.AddPort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#DevicePortConfig'>DevicePortConfig</a></code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Port'>Port</a>&gt;</code>
            </td>
        </tr></table>



### GetDevice {#Device.GetDevice}

<p>Connects to the underlying device endpoint.</p>
<ul>
<li>request <code>device</code> device handle.</li>
</ul>


#### Request {#Device.GetDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a>&gt;</code>
            </td>
        </tr></table>



### GetSignals {#Device.GetSignals}

<p>Retrieves signals eventpair.</p>
<ul>
<li>response <code>signals</code> an eventpair that is signalled with
<code>SIGNAL_READABLE</code> and <code>SIGNAL_WRITABLE</code> when read and write buffers are
available, respectively.</li>
</ul>


#### Request {#Device.GetSignals_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetSignals_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>signals</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr></table>

### ReadFrame {#Device.ReadFrame}

<p>Gets the next frame from the device (data coming from host-end).</p>
<p>If the device was created with the
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#DeviceConfig.blocking'>DeviceConfig.blocking</a> option set to <code>true</code>, calls to
<code>ReadFrame</code> block until there is a frame available to be read.</p>
<ul>
<li>response <code>frame</code> outbound frame data and metadata.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_NO_RESOURCES</code> if more than
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#MAX_PENDING_OPERATIONS'>MAX_PENDING_OPERATIONS</a> calls to <code>ReadFrame</code> are
pending.</li>
<li>error <code>ZX_ERR_SHOULD_WAIT</code> if <code>blocking</code> is set to <code>false</code> and there
are no frames to be read.</li>
</ul>


#### Request {#Device.ReadFrame_Request}
&lt;EMPTY&gt;


#### Response {#Device.ReadFrame_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_ReadFrame_Result'>Device_ReadFrame_Result</a></code>
            </td>
        </tr></table>

### WriteFrame {#Device.WriteFrame}

<p>Writes a frame to the device (data coming from network-end).</p>
<p>If the device was created with the
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#DeviceConfig.blocking'>DeviceConfig.blocking</a> option set to <code>true</code>, calls to
<code>WriteFrame</code> block until there is one buffer available to fulfill the
request.</p>
<ul>
<li>request <code>frame</code> inbound frame data and metadata.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_NOT_FOUND</code> if <a class='link' href='#Frame.port'>Frame.port</a> references an unknown port.</li>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if <code>frame</code> is invalid.</li>
<li>error <code>ZX_ERR_BAD_STATE</code> if the device is offline.</li>
<li>error <code>ZX_ERR_BAD_STATE</code> if the device is offline.</li>
<li>error <code>ZX_ERR_NO_RESOURCES</code> if more than
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#MAX_PENDING_OPERATIONS'>MAX_PENDING_OPERATIONS</a> calls to <code>WriteFrame</code> are
pending.</li>
<li>error <code>ZX_ERR_SHOULD_WAIT</code> if <code>blocking</code> is set to <code>false</code> and there
are no buffers available to fulfill the request.</li>
</ul>


#### Request {#Device.WriteFrame_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#Frame'>Frame</a></code>
            </td>
        </tr></table>


#### Response {#Device.WriteFrame_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_WriteFrame_Result'>Device_WriteFrame_Result</a></code>
            </td>
        </tr></table>

## DevicePair {#DevicePair}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=367)*

<p>Provides control over a pair of network devices.</p>
<p>A <code>DevicePair</code> is a simpler version of <code>Device</code> that &quot;shorts&quot; two network
device interfaces, named its &quot;left&quot; and &quot;right&quot; ends. The internal state of
a <code>DevicePair</code> is not accessible, like it is for <code>Device</code> and it provides a
more streamlined (and considerably faster) pair of
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a>s. The transmit side of each port of the
left end is connected to the receive side of the port with the same
identifier on the right end, and vice-versa. A <code>DevicePair</code>'s port online
signal is handled internally (online if any of the ends has an active data
session). If MAC addresses are provided on creation, the only supported MAC
filtering mode is <code>PROMISCUOUS</code>.</p>
<p>This protocol encodes the underlying object's lifetime in both directions;
the underlying object is alive iff both ends of the protocol are open. That
is:</p>
<ul>
<li>Closing the client end causes the object to be destroyed.</li>
<li>Observing a closure of the server end indicates the object no longer
exists.</li>
</ul>


### AddPort {#DevicePair.AddPort}

<p>Adds a logical port to this device pair.</p>
<ul>
<li>request <code>config</code> port configuration.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if <code>config</code> is invalid.</li>
<li>error <code>ZX_ERR_ALREADY_EXISTS</code> if the provided port identifier is
already in use.</li>
</ul>


#### Request {#DevicePair.AddPort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#DevicePairPortConfig'>DevicePairPortConfig</a></code>
            </td>
        </tr></table>


#### Response {#DevicePair.AddPort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DevicePair_AddPort_Result'>DevicePair_AddPort_Result</a></code>
            </td>
        </tr></table>

### GetLeft {#DevicePair.GetLeft}

<p>Connects to the underlying left device endpoint.</p>
<ul>
<li>request <code>device</code> handle serve the left device endpoint on.</li>
</ul>


#### Request {#DevicePair.GetLeft_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a>&gt;</code>
            </td>
        </tr></table>



### GetRight {#DevicePair.GetRight}

<p>Connects to the underlying right device endpoint.</p>
<ul>
<li>request <code>device</code> handle serve the right device endpoint on.</li>
</ul>


#### Request {#DevicePair.GetRight_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a>&gt;</code>
            </td>
        </tr></table>



### RemovePort {#DevicePair.RemovePort}

<p>Removes a logical port created by
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#DevicePair.AddPort'>DevicePair.AddPort</a>.</p>
<ul>
<li>request <code>id</code> identifier of the port to remove.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_NOT_FOUND</code> if <code>id</code> does not map to an existing port.</li>
</ul>


#### Request {#DevicePair.RemovePort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#port_id'>port_id</a></code>
            </td>
        </tr></table>


#### Response {#DevicePair.RemovePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DevicePair_RemovePort_Result'>DevicePair_RemovePort_Result</a></code>
            </td>
        </tr></table>

## Port {#Port}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=243)*

<p>A logical port attached to a <a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Device'>Device</a>.</p>
<p>This protocol encodes the underlying object's lifetime in both directions;
the underlying object is alive iff both ends of the protocol are open. That
is:</p>
<ul>
<li>Closing the client end causes the object to be destroyed.</li>
<li>Observing a closure of the server end indicates the object no longer
exists.</li>
</ul>


### GetState {#Port.GetState}

<p>Gets the port internal state.</p>
<ul>
<li>response <code>state</code> a snapshot of the port's internal state.</li>
</ul>


#### Request {#Port.GetState_Request}
&lt;EMPTY&gt;


#### Response {#Port.GetState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#InternalState'>InternalState</a></code>
            </td>
        </tr></table>

### SetOnline {#Port.SetOnline}

<p>Sets the port's online status.</p>
<p>The online status is visible through
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Port.GetStatus'>Port.GetStatus</a>. Once <code>SetOnline</code> returns,
the status reported through <code>GetStatus</code> is guaranteed to be the one
passed to <code>SetOnline</code>.</p>
<ul>
<li>request <code>online</code> desired port online state.</li>
</ul>


#### Request {#Port.SetOnline_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>online</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Port.SetOnline_Response}
&lt;EMPTY&gt;

### WatchState {#Port.WatchState}

<p>Observes changes to internal state.</p>
<p>The first call always returns the current internal state, subsequent
calls block until the internal state differs from the last one returned
from a <code>WatchState</code> call.</p>
<p><code>WatchState</code> does not provide full history of internal state changes. It
is possible that intermediary internal state changes are missed in
between <code>WatchState</code> calls.</p>
<ul>
<li>response <code>state</code> the latest observed port internal state.</li>
</ul>


#### Request {#Port.WatchState_Request}
&lt;EMPTY&gt;


#### Response {#Port.WatchState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#InternalState'>InternalState</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DevicePair_AddPort_Response  {#DevicePair_AddPort_Response data-text="DevicePair_AddPort_Response"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=376)*




&lt;EMPTY&gt;

### DevicePair_RemovePort_Response  {#DevicePair_RemovePort_Response data-text="DevicePair_RemovePort_Response"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=384)*




&lt;EMPTY&gt;

### Device_ReadFrame_Response  {#Device_ReadFrame_Response data-text="Device_ReadFrame_Response"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=319)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_ReadFrame_Response.frame">
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#Frame'>Frame</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_WriteFrame_Response  {#Device_WriteFrame_Response data-text="Device_WriteFrame_Response"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=306)*




&lt;EMPTY&gt;

### FrameMetadata  {#FrameMetadata data-text="FrameMetadata"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=192)*

<p>Extra frame metadata.</p>
<p>This is an opaque holder for extra information that is associated with
Network Device data frames.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FrameMetadata.info_type">
            <td><code>info_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#InfoType'>InfoType</a></code>
            </td>
            <td><p>Additional frame information type.</p>
<p>If not set, interpreted as
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#InfoType.NO_INFO'>InfoType.NO_INFO</a>.</p>

</td>
            <td>No default</td>
        </tr><tr id="FrameMetadata.info">
            <td><code>info</code></td>
            <td>
                <code>vector&lt;uint8&gt;[4096]</code>
            </td>
            <td><p>Additional frame information value.</p>
<p>If not set, interpreted as empty bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="FrameMetadata.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Frame flags. <code>RxFlags</code> for <code>WriteFrame</code> and <code>TxFlags</code> for <code>ReadFrame</code>.</p>
<p>If not set, interpreted as zero.</p>

</td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### BaseDeviceConfig  {#BaseDeviceConfig data-text="BaseDeviceConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=106)*

<p>Base device configuration.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BaseDeviceConfig.report_metadata">
            <td>1</td>
            <td><code>report_metadata</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Report frame metadata on receiving frames.</p>
<p>If not set, Interpreted as <code>false</code>.</p>

</td>
        </tr><tr id="BaseDeviceConfig.min_tx_buffer_length">
            <td>2</td>
            <td><code>min_tx_buffer_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum requested TX buffer length, in bytes.</p>
<p>If not set, interpreted as zero.</p>

</td>
        </tr><tr id="BaseDeviceConfig.min_rx_buffer_length">
            <td>3</td>
            <td><code>min_rx_buffer_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum requested RX buffer length, in bytes.</p>
<p>If not set, interpreted as zero.</p>

</td>
        </tr></table>

### BasePortConfig  {#BasePortConfig data-text="BasePortConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=44)*

<p>Logical device port configuration.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BasePortConfig.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#port_id'>port_id</a></code>
            </td>
            <td><p>Port identifier.</p>
<p>Required.</p>

</td>
        </tr><tr id="BasePortConfig.mtu">
            <td>2</td>
            <td><code>mtu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Device MTU (maximum transmit unit).</p>
<p>Valid iff less than or equal to <a class='link' href='#MAX_MTU'>MAX_MTU</a>.</p>
<p>If not set, interpreted as <a class='link' href='#MAX_MTU'>MAX_MTU</a>.</p>

</td>
        </tr><tr id="BasePortConfig.rx_types">
            <td>3</td>
            <td><code>rx_types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#FrameType'>FrameType</a>&gt;[4]</code>
            </td>
            <td><p>Supported Rx frame types for port.</p>
<p>Valid iff non-empty.</p>
<p>Required.</p>

</td>
        </tr><tr id="BasePortConfig.tx_types">
            <td>4</td>
            <td><code>tx_types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#FrameTypeSupport'>FrameTypeSupport</a>&gt;[4]</code>
            </td>
            <td><p>Supported Tx frame types on port.</p>
<p>Valid iff non-empty.</p>
<p>Required.</p>

</td>
        </tr></table>

### DeviceConfig  {#DeviceConfig data-text="DeviceConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=122)*

<p>Configuration used to create a <a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Device'>Device</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DeviceConfig.base">
            <td>1</td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BaseDeviceConfig'>BaseDeviceConfig</a></code>
            </td>
            <td><p>Base device configuration.</p>
<p>It not set, interpreted as an empty table.</p>

</td>
        </tr><tr id="DeviceConfig.blocking">
            <td>2</td>
            <td><code>blocking</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If <code>true</code>, <a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Device.WriteFrame'>Device.WriteFrame</a> and
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Device.ReadFrame'>Device.ReadFrame</a> blocks returning until the
corresponding buffers are available to complete the call.</p>
<p>It not set, interpreted as <code>false</code>.</p>

</td>
        </tr></table>

### DevicePairConfig  {#DevicePairConfig data-text="DevicePairConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=136)*

<p>Configuration used to create a <a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#DevicePair'>DevicePair</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DevicePairConfig.base">
            <td>1</td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BaseDeviceConfig'>BaseDeviceConfig</a></code>
            </td>
            <td><p>Base device configuration.</p>
<p>It not set, interpreted as an empty table.</p>

</td>
        </tr><tr id="DevicePairConfig.fallible_transmit_left">
            <td>2</td>
            <td><code>fallible_transmit_left</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If <code>true</code>, transmit buffers on the left end are dropped if no receive
buffers are available on the right end to receive it. Otherwise,
transmit buffers wait until a receive buffer is available to copy them
to.</p>
<p>It not set, interpreted as <code>false</code>.</p>

</td>
        </tr><tr id="DevicePairConfig.fallible_transmit_right">
            <td>3</td>
            <td><code>fallible_transmit_right</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Like <code>fallible_transmit_left</code> but allows writes to the right end to be
fallible.</p>
<p>It not set, interpreted as <code>false</code>.</p>

</td>
        </tr></table>

### DevicePairPortConfig  {#DevicePairPortConfig data-text="DevicePairPortConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=88)*

<p>Logical port configuration for <a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#DevicePair'>DevicePair</a> ports.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DevicePairPortConfig.base">
            <td>1</td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BasePortConfig'>BasePortConfig</a></code>
            </td>
            <td><p>Base port configuration.</p>
<p>Required.</p>

</td>
        </tr><tr id="DevicePairPortConfig.mac_left">
            <td>2</td>
            <td><code>mac_left</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>MAC address to report.</p>
<p>If set, left port provides a <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a>
implementation through <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Port.GetMac'>Port.GetMac</a>.</p>

</td>
        </tr><tr id="DevicePairPortConfig.mac_right">
            <td>3</td>
            <td><code>mac_right</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>MAC address to report.</p>
<p>If set, right port provides a <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a>
implementation through <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Port.GetMac'>Port.GetMac</a>.</p>

</td>
        </tr></table>

### DevicePortConfig  {#DevicePortConfig data-text="DevicePortConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=71)*

<p>Logical port configuration for <a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Device'>Device</a> ports.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DevicePortConfig.base">
            <td>1</td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BasePortConfig'>BasePortConfig</a></code>
            </td>
            <td><p>Base port configuration.</p>
<p>Required.</p>

</td>
        </tr><tr id="DevicePortConfig.online">
            <td>2</td>
            <td><code>online</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Start port with link online.</p>
<p>If not set, interpreted as <code>false</code>.</p>

</td>
        </tr><tr id="DevicePortConfig.mac">
            <td>3</td>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>MAC address to report.</p>
<p>If set, the port provides a <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a>
implementation through <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Port.GetMac'>Port.GetMac</a>.</p>

</td>
        </tr></table>

### Frame  {#Frame data-text="Frame"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=213)*

<p>A frame written to or read from a <a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Device'>Device</a>.</p>
<p>Required fields must always be provided to
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Port.WriteFrame'>Port.WriteFrame</a> and are always present when returned by
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Port.ReadFrame'>Port.ReadFrame</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Frame.frame_type">
            <td>1</td>
            <td><code>frame_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#FrameType'>FrameType</a></code>
            </td>
            <td><p>The type identifying this frame's payload.</p>
<p>Required.</p>

</td>
        </tr><tr id="Frame.data">
            <td>2</td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[16384]</code>
            </td>
            <td><p>The frame's payload.</p>
<p>Valid iff non-empty.</p>
<p>Required.</p>

</td>
        </tr><tr id="Frame.meta">
            <td>3</td>
            <td><code>meta</code></td>
            <td>
                <code><a class='link' href='#FrameMetadata'>FrameMetadata</a></code>
            </td>
            <td><p>Metadata associated with the frame.</p>
<p>If not set, interpreted as empty <a class='link' href='#FrameMetadata'>FrameMetadata</a>.</p>

</td>
        </tr><tr id="Frame.port">
            <td>4</td>
            <td><code>port</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#port_id'>port_id</a></code>
            </td>
            <td><p>Frame's destination or source port identifier.</p>
<p>Required.</p>

</td>
        </tr></table>

### InternalState  {#InternalState data-text="InternalState"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=172)*

<p>Internal device state.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="InternalState.mac">
            <td>1</td>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='#MacState'>MacState</a></code>
            </td>
            <td><p>Mac addressing state.</p>
<p>Set iff <code>mac</code> is provided in the <a class='link' href='#DevicePortConfig'>DevicePortConfig</a> or
<a class='link' href='#DevicePairPortConfig'>DevicePairPortConfig</a> structures upon creation of the port.</p>

</td>
        </tr><tr id="InternalState.has_session">
            <td>2</td>
            <td><code>has_session</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether there is a session currently opened and running with the <code>Port</code>.</p>
<p>Required.</p>

</td>
        </tr></table>

### MacState  {#MacState data-text="MacState"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=160)*

<p>State associated with Mac Address filtering.</p>
<p>Devices never perform any MAC address filtering, but they implement the
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a> interface and store the values to
be retrieved through the <a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#InternalState'>InternalState</a> structure.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MacState.mode">
            <td>1</td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacFilterMode'>MacFilterMode</a></code>
            </td>
            <td><p>The currently configured MAC Address filtering mode.</p>
<p>Required.</p>

</td>
        </tr><tr id="MacState.multicast_filters">
            <td>2</td>
            <td><code>multicast_filters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a>&gt;[64]</code>
            </td>
            <td><p>The full list of configured multicast address filtering.</p>
<p>Required.</p>

</td>
        </tr></table>



## **UNIONS**

### DevicePair_AddPort_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DevicePair_AddPort_Result data-text="DevicePair_AddPort_Result"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=376)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DevicePair_AddPort_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DevicePair_AddPort_Response'>DevicePair_AddPort_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DevicePair_AddPort_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DevicePair_RemovePort_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DevicePair_RemovePort_Result data-text="DevicePair_RemovePort_Result"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=384)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DevicePair_RemovePort_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DevicePair_RemovePort_Response'>DevicePair_RemovePort_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DevicePair_RemovePort_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_ReadFrame_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadFrame_Result data-text="Device_ReadFrame_Result"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=319)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_ReadFrame_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadFrame_Response'>Device_ReadFrame_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_ReadFrame_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_WriteFrame_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_WriteFrame_Result data-text="Device_WriteFrame_Result"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=306)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_WriteFrame_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WriteFrame_Response'>Device_WriteFrame_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_WriteFrame_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### Signals [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Signals}
Type: <code>uint32</code>

*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=25)*

<p>Signals set in the <code>eventpair</code> returned by
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Device.GetSignals'>Device.GetSignals</a>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Signals.WRITABLE">
            <td>WRITABLE</td>
            <td>16777216</td>
            <td><p>Indicates that write buffers are available to be used through
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Device.WriteFrame'>Device.WriteFrame</a>.</p>

</td>
        </tr><tr id="Signals.READABLE">
            <td>READABLE</td>
            <td>33554432</td>
            <td><p>Indicates that read buffers are available to be used through
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Device.ReadFrame'>Device.ReadFrame</a>.</p>

</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_MTU">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=41">MAX_MTU</a></td>
            <td>
                    <code>16384</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum supported MTU.</p>

</td>
        </tr>
    <tr id="MAX_MULTICAST_FILTERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=15">MAX_MULTICAST_FILTERS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of multicast filters that a device holds in <code>MacState</code>.</p>

</td>
        </tr>
    <tr id="MAX_PENDING_OPERATIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=21">MAX_PENDING_OPERATIONS</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of pending <a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Device.WriteFrame'>Device.WriteFrame</a> or
<a class='link' href='../fuchsia.net.tun/'>fuchsia.net.tun</a>/<a class='link' href='../fuchsia.net.tun/#Device.ReadFrame'>Device.ReadFrame</a> that are allowed.</p>

</td>
        </tr>
    
</table>



