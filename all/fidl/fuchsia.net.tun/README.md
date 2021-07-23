<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.net.tun


## **PROTOCOLS**

## Control {#Control}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=290)*

<p>Control interface.
<code>Control</code> allows creating an arbitrary number of <code>Device</code>s and <code>DevicePair</code>s.</p>

### CreateDevice {#Control.CreateDevice}

<p>Creates a <code>Device</code> with given <code>config</code>.
If <code>config</code> is not valid or the device could not be created, <code>device</code> is closed with an
error epitaph.</p>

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

<p>Creates a <code>DevicePair</code> with given <code>config</code>.
If <code>config</code> is not valid or the device could not be created, <code>device_pair</code> is closed
with an error epitaph.</p>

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
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=205)*

<p>Provides control over the created device.</p>
<p>The lifetime of the device is tied to the channel over which this protocol is served; closing a
<code>Device</code> channel will trigger the destruction and deallocation of the underlying device, as well
as all associated ports and endpoints.</p>

### AddPort {#Device.AddPort}

<p>Creates a new port on this device.</p>
<p>If <code>config</code> is not valid, <code>port</code> is closed with an error epitaph.</p>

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

<p>Retrieves an eventpair that is signalled with <code>SIGNAL_READABLE</code> and <code>SIGNAL_WRITABLE</code> when
read and write buffers are available, respectively.</p>

#### Request {#Device.GetSignals_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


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
<p>If the device was created with the <a class='link' href='#DeviceConfig.blocking'>DeviceConfig.blocking</a> option set to
<code>true</code>, calls to <code>ReadFrame</code> will block until there is a frame available to be read. Up to
<a class='link' href='#MAX_PENDING_OPERATIONS'>MAX_PENDING_OPERATIONS</a> calls to <code>ReadFrame</code> may be enqueued in such a
way, after which <code>ZX_ERR_NO_RESOURCES</code> is returned.</p>
<p>Alternatively, if <code>blocking</code> is set to <code>false</code> calls to <code>ReadFrame</code> will return
<code>ZX_ERR_SHOULD_WAIT</code> if there are no frames to be read.</p>

#### Request {#Device.ReadFrame_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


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

<p>Writes a frame to the device (data coming from network-end).
Returns <code>ZX_ERR_BAD_STATE</code> if the device is offline.</p>
<p>If the device was created with the <a class='link' href='#DeviceConfig.blocking'>DeviceConfig.blocking</a> option set to
<code>true</code>, calls to <code>WriteFrame</code> will block until there is one buffer available to fulfill the
request. Up to <a class='link' href='#MAX_PENDING_OPERATIONS'>MAX_PENDING_OPERATIONS</a> calls to <code>WriteFrame</code> may be
enqueued in such a way, after which <code>ZX_ERR_NO_RESOURCES</code> is returned.</p>
<p>Alternatively, if <code>blocking</code> is set to <code>false</code> calls to <code>WriteFrame</code> will return
<code>ZX_ERR_SHOULD_WAIT</code> if there are no buffers available to fulfill the request.</p>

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
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=261)*

<p>Provides control over a pair of network devices.</p>
<p>A <code>DevicePair</code> is a simpler version of <code>Device</code> that &quot;shorts&quot; two network device interfaces,
named its &quot;left&quot; and &quot;right&quot; ends. The internal state of a <code>DevicePair</code> is not accessible, like
it is for <code>Device</code> and it provides a more streamlined (and considerably faster) pair of
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a>s. The transmit side of each port of the left end is
connected to the receive side of the port with the same identifier on the right end, and
vice-versa. A <code>DevicePair</code>'s port online signal is handled internally (online if any of the ends
has an active data session). If MAC addresses are provided on creation, the only supported MAC
filtering mode is <code>PROMISCUOUS</code>. The lifetime of the underlying devices is tied to the
<code>DevicePair</code> channel, closing a <code>DevicePair</code> channel will trigger the destruction and
deallocation of the underlying devices and their ports.</p>

### AddPort {#DevicePair.AddPort}

<p>Adds a logical port to this device pair.</p>
<ul>
<li>request <code>config</code> port configuration.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if <code>config</code> is invalid.</li>
<li>error <code>ZX_ERR_ALREADY_EXISTS</code> if the provided port identifier is already in use.</li>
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

<p>Removes a logical port created by <a class='link' href='#DevicePair.AddPort'>DevicePair.AddPort</a>.</p>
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
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=174)*

<p>A logical port attached to a <a class='link' href='#Device'>Device</a>.</p>
<p>The lifetime of the logical port is tied to the channel over which this protocol is served;
closing a <code>Port</code> channel will trigger the destruction of the associated
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Port'>Port</a>.</p>

### GetState {#Port.GetState}

<p>Gets a snapshot of the device's internal state.</p>

#### Request {#Port.GetState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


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
<p>The online status is visible through <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Port.GetStatus'>Port.GetStatus</a>. Once
<code>SetOnline</code> returns, the status reported through <code>GetStatus</code> is guaranteed to be the one
passed to <code>SetOnline</code>, no guarantees can be made otherwise due to the asynchronous nature of
multi-channel operations.</p>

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
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### WatchState {#Port.WatchState}

<p>Observes changes to internal state.</p>
<p>The first call will always return the current internal state, subsequent calls will block
until the internal state differs from the last one returned from a <code>WatchState</code> call.</p>
<p><code>WatchState</code> does not provide full history of internal state changes. It is possible that
intermediary internal state changes are missed in between <code>WatchState</code> calls.</p>

#### Request {#Port.WatchState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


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
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=269)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DevicePair_RemovePort_Response  {#DevicePair_RemovePort_Response data-text="DevicePair_RemovePort_Response"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=276)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_ReadFrame_Response  {#Device_ReadFrame_Response data-text="Device_ReadFrame_Response"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=228)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_ReadFrame_Response.frame">
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#Frame'>Frame</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_WriteFrame_Response  {#Device_WriteFrame_Response data-text="Device_WriteFrame_Response"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=218)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### FrameMetadata  {#FrameMetadata data-text="FrameMetadata"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=145)*

<p>Extra frame metadata.</p>
<p>This is an opaque holder for extra information that is associated with Network Device data
frames.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FrameMetadata.info_type">
            <td><code>info_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#InfoType'>InfoType</a></code>
            </td>
            <td><p>Additional frame information type.</p>
</td>
            <td>No default</td>
        </tr><tr id="FrameMetadata.info">
            <td><code>info</code></td>
            <td>
                <code>vector&lt;uint8&gt;[4096]</code>
            </td>
            <td><p>Additional frame information value.</p>
</td>
            <td>No default</td>
        </tr><tr id="FrameMetadata.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Frame flags. <code>RxFlags</code> for <code>WriteFrame</code> and <code>TxFlags</code> for <code>ReadFrame</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### BaseDeviceConfig  {#BaseDeviceConfig data-text="BaseDeviceConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=86)*

<p>Base device configuration.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BaseDeviceConfig.report_metadata">
            <td>1</td>
            <td><code>report_metadata</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Report frame metadata on receiving frames. Defaults to <code>false</code>.</p>
</td>
        </tr><tr id="BaseDeviceConfig.min_tx_buffer_length">
            <td>2</td>
            <td><code>min_tx_buffer_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum requested TX buffer length, in bytes. Defaults to zero.</p>
</td>
        </tr><tr id="BaseDeviceConfig.min_rx_buffer_length">
            <td>3</td>
            <td><code>min_rx_buffer_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum requested RX buffer length, in bytes. Defaults to zero.</p>
</td>
        </tr></table>

### BasePortConfig  {#BasePortConfig data-text="BasePortConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=40)*

<p>Logical device port configuration.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BasePortConfig.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#port_id'>port_id</a></code>
            </td>
            <td><p>Port identifier. Required.</p>
</td>
        </tr><tr id="BasePortConfig.mtu">
            <td>2</td>
            <td><code>mtu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Device MTU (maximum transmit unit).</p>
<p>If a value greater than <code>MAX_MTU</code> is provided, creating a port will fail.
Defaults to <code>MAX_MTU</code>.</p>
</td>
        </tr><tr id="BasePortConfig.rx_types">
            <td>3</td>
            <td><code>rx_types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#FrameType'>FrameType</a>&gt;[4]</code>
            </td>
            <td><p>Supported Rx frame types for port. Required.</p>
<p>Must be non-empty, otherwise creating the port will fail.</p>
</td>
        </tr><tr id="BasePortConfig.tx_types">
            <td>4</td>
            <td><code>tx_types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#FrameTypeSupport'>FrameTypeSupport</a>&gt;[4]</code>
            </td>
            <td><p>Supported Tx frame types on port. Required.</p>
<p>Must be non-empty, otherwise creating the port will fail.</p>
</td>
        </tr></table>

### DeviceConfig  {#DeviceConfig data-text="DeviceConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=96)*

<p>Configuration used to create a <a class='link' href='#Device'>Device</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DeviceConfig.base">
            <td>1</td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BaseDeviceConfig'>BaseDeviceConfig</a></code>
            </td>
            <td><p>Base device configuration. Defaults to empty.</p>
</td>
        </tr><tr id="DeviceConfig.blocking">
            <td>2</td>
            <td><code>blocking</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If <code>true</code>, <a class='link' href='#Device.WriteFrame'>Device.WriteFrame</a> and <a class='link' href='#Device.ReadFrame'>Device.ReadFrame</a>
will block returning until the corresponding buffers are available to complete the call.
Defaults to <code>false</code>.</p>
</td>
        </tr></table>

### DevicePairConfig  {#DevicePairConfig data-text="DevicePairConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=106)*

<p>Configuration used to create a <a class='link' href='#DevicePair'>DevicePair</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DevicePairConfig.base">
            <td>1</td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BaseDeviceConfig'>BaseDeviceConfig</a></code>
            </td>
            <td><p>Base device configuration. Defaults to empty.</p>
</td>
        </tr><tr id="DevicePairConfig.fallible_transmit_left">
            <td>2</td>
            <td><code>fallible_transmit_left</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If <code>true</code>, transmit buffers on the left end will be dropped if no receive buffers are
available on the right end to receive it. Otherwise, transmit buffers will wait until a
receive buffer is available to copy them to. Defaults to <code>false</code>.</p>
</td>
        </tr><tr id="DevicePairConfig.fallible_transmit_right">
            <td>3</td>
            <td><code>fallible_transmit_right</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Like <code>fallible_transmit_left</code> but allows writes to the right end to be fallible.</p>
</td>
        </tr></table>

### DevicePairPortConfig  {#DevicePairPortConfig data-text="DevicePairPortConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=72)*

<p>Logical port configuration for <a class='link' href='#DevicePair'>DevicePair</a> ports.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DevicePairPortConfig.base">
            <td>1</td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BasePortConfig'>BasePortConfig</a></code>
            </td>
            <td><p>Base port configuration. Required.</p>
</td>
        </tr><tr id="DevicePairPortConfig.mac_left">
            <td>2</td>
            <td><code>mac_left</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>MAC address to report. If provided, left port provides a
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a> implementation through
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Port.GetMac'>Port.GetMac</a>.</p>
</td>
        </tr><tr id="DevicePairPortConfig.mac_right">
            <td>3</td>
            <td><code>mac_right</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>MAC address to report. If provided, right port provides a
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a> implementation through
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Port.GetMac'>Port.GetMac</a>.</p>
</td>
        </tr></table>

### DevicePortConfig  {#DevicePortConfig data-text="DevicePortConfig"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=60)*

<p>Logical port configuration for <a class='link' href='#Device'>Device</a> ports.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DevicePortConfig.base">
            <td>1</td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BasePortConfig'>BasePortConfig</a></code>
            </td>
            <td><p>Base port configuration. Required.</p>
</td>
        </tr><tr id="DevicePortConfig.online">
            <td>2</td>
            <td><code>online</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Start port with link online. Defaults to <code>false</code>.</p>
</td>
        </tr><tr id="DevicePortConfig.mac">
            <td>3</td>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>MAC address to report. If provided, the port provides a
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a> implementation through
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Port.GetMac'>Port.GetMac</a>.</p>
</td>
        </tr></table>

### Frame  {#Frame data-text="Frame"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=158)*

<p>A frame written to or read from a <a class='link' href='#Device'>Device</a>.</p>
<p>Required fields must always be provided to <a class='link' href='#Port.WriteFrame'>Port.WriteFrame</a> and are always
present when returned by <a class='link' href='#Port.ReadFrame'>Port.ReadFrame</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Frame.frame_type">
            <td>1</td>
            <td><code>frame_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#FrameType'>FrameType</a></code>
            </td>
            <td><p>The type identifying this frame's payload. Required.</p>
</td>
        </tr><tr id="Frame.data">
            <td>2</td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[16384]</code>
            </td>
            <td><p>The frame's payload. Required. Must be non-empty.</p>
</td>
        </tr><tr id="Frame.meta">
            <td>3</td>
            <td><code>meta</code></td>
            <td>
                <code><a class='link' href='#FrameMetadata'>FrameMetadata</a></code>
            </td>
            <td><p>Metadata associated with the frame.</p>
</td>
        </tr><tr id="Frame.port">
            <td>4</td>
            <td><code>port</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#port_id'>port_id</a></code>
            </td>
            <td><p>Frame's destination or source port identifier. Required.</p>
</td>
        </tr></table>

### InternalState  {#InternalState data-text="InternalState"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=130)*

<p>Internal device state.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="InternalState.mac">
            <td>1</td>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='#MacState'>MacState</a></code>
            </td>
            <td><p>Mac addressing state. Will only be provided if <code>mac</code> is provided in the <a class='link' href='#DevicePortConfig'>DevicePortConfig</a>
or <a class='link' href='#DevicePairPortConfig'>DevicePairPortConfig</a> structures upon creation of the port.</p>
</td>
        </tr><tr id="InternalState.has_session">
            <td>2</td>
            <td><code>has_session</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p><code>true</code> if there is a session currently opened and running with the <code>Port</code>.</p>
</td>
        </tr></table>

### MacState  {#MacState data-text="MacState"}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=122)*

<p>State associated with Mac Address filtering.</p>
<p>Devices never perform any MAC address filtering, but they implement the
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a> interface and store the values to be retrieved
through the <a class='link' href='#InternalState'>InternalState</a> structure.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MacState.mode">
            <td>1</td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacFilterMode'>MacFilterMode</a></code>
            </td>
            <td><p>The currently configured MAC Address filtering mode.</p>
</td>
        </tr><tr id="MacState.multicast_filters">
            <td>2</td>
            <td><code>multicast_filters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a>&gt;[64]</code>
            </td>
            <td><p>The full list of configured multicast address filtering.</p>
</td>
        </tr></table>



## **UNIONS**

### DevicePair_AddPort_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DevicePair_AddPort_Result data-text="DevicePair_AddPort_Result"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=269)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DevicePair_AddPort_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DevicePair_AddPort_Response'>DevicePair_AddPort_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DevicePair_AddPort_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### DevicePair_RemovePort_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DevicePair_RemovePort_Result data-text="DevicePair_RemovePort_Result"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=276)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DevicePair_RemovePort_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DevicePair_RemovePort_Response'>DevicePair_RemovePort_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DevicePair_RemovePort_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_ReadFrame_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadFrame_Result data-text="Device_ReadFrame_Result"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=228)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_ReadFrame_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadFrame_Response'>Device_ReadFrame_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_ReadFrame_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_WriteFrame_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_WriteFrame_Result data-text="Device_WriteFrame_Result"}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=218)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_WriteFrame_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WriteFrame_Response'>Device_WriteFrame_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_WriteFrame_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### Signals [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Signals}
Type: <code>uint32</code>

*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=23)*

<p>Signals set in the <code>eventpair</code> returned by <a class='link' href='#Device.GetSignals'>Device.GetSignals</a>.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Signals.WRITABLE">
            <td>WRITABLE</td>
            <td>16777216</td>
            <td><p>Indicates that write buffers are available to be used through
<a class='link' href='#Device.WriteFrame'>Device.WriteFrame</a>.</p>
</td>
        </tr><tr id="Signals.READABLE">
            <td>READABLE</td>
            <td>33554432</td>
            <td><p>Indicates that read buffers are available to be used through
<a class='link' href='#Device.ReadFrame'>Device.ReadFrame</a>.</p>
</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_MTU">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=37">MAX_MTU</a></td>
            <td>
                    <code>16384</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum supported MTU.</p>
</td>
        </tr>
    <tr id="MAX_MULTICAST_FILTERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=14">MAX_MULTICAST_FILTERS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of multicast filters that a device will hold in <code>MacState</code>.</p>
</td>
        </tr>
    <tr id="MAX_PENDING_OPERATIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tun/tun.fidl;l=20">MAX_PENDING_OPERATIONS</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of pending <a class='link' href='#Device.WriteFrame'>Device.WriteFrame</a> or
<a class='link' href='#Device.ReadFrame'>Device.ReadFrame</a> that are allowed.</p>
</td>
        </tr>
    
</table>



