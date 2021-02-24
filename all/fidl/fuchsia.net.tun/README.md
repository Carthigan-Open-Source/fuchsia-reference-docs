[TOC]

# fuchsia.net.tun


## **PROTOCOLS**

## Control {#Control}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=237)*

<p>Control interface.
<code>Control</code> allows creating an arbitrary number of <code>Device</code>s and <code>DevicePair</code>s.</p>

### CreateDevice {#fuchsia.net.tun/Control.CreateDevice}

<p>Creates a <code>Device</code> with given <code>config</code>.
If <code>config</code> is not valid or the device could not be created, <code>device</code> is closed with an
error epitaph.</p>

#### Request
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



### CreatePair {#fuchsia.net.tun/Control.CreatePair}

<p>Creates a <code>DevicePair</code> with given <code>config</code>.
If <code>config</code> is not valid or the device could not be created, <code>device_pair</code> is closed
with an error epitaph.</p>

#### Request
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
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=161)*

<p>Provides control over the created device.</p>
<p>The lifetime of the device is tied to the channel over which this protocol is served; closing a
<code>Device</code> channel will trigger the destruction and deallocation of the underlying device, as well
as all associated endpoints.</p>

### ConnectProtocols {#fuchsia.net.tun/Device.ConnectProtocols}

<p>Connects to the requested protocols for this <code>Device</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>protos</code></td>
            <td>
                <code><a class='link' href='#Protocols'>Protocols</a></code>
            </td>
        </tr></table>



### GetSignals {#fuchsia.net.tun/Device.GetSignals}

<p>Retrieves an eventpair that is signalled with <code>SIGNAL_READABLE</code> and <code>SIGNAL_WRITABLE</code> when
read and write buffers are available, respectively.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>signals</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr></table>

### GetState {#fuchsia.net.tun/Device.GetState}

<p>Gets a snapshot of the device's internal state.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#InternalState'>InternalState</a></code>
            </td>
        </tr></table>

### ReadFrame {#fuchsia.net.tun/Device.ReadFrame}

<p>Gets the next frame from the device (data coming from host-end).</p>
<p>If the device was created with the <a class='link' href='#DeviceConfig.blocking'>DeviceConfig.blocking</a> option set to
<code>true</code>, calls to <code>ReadFrame</code> will block until there is a frame available to be read. Up to
<a class='link' href='#MAX_PENDING_OPERATIONS'>MAX_PENDING_OPERATIONS</a> calls to <code>ReadFrame</code> may be enqueued in such a
way, after which <code>ZX_ERR_NO_RESOURCES</code> is returned.</p>
<p>Alternatively, if <code>blocking</code> is set to <code>false</code> calls to <code>ReadFrame</code> will return
<code>ZX_ERR_SHOULD_WAIT</code> if there are no frames to be read.</p>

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
                <code><a class='link' href='#Device_ReadFrame_Result'>Device_ReadFrame_Result</a></code>
            </td>
        </tr></table>

### SetOnline {#fuchsia.net.tun/Device.SetOnline}

<p>Sets the device's online status.</p>
<p>The online status is visible through <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device.GetStatus'>Device.GetStatus</a>. Once
<code>SetOnline</code> returns, the status reported through <code>GetStatus</code> is guaranteed to be the one
passed to <code>SetOnline</code>, no guarantees can be made otherwise due to the asynchronous nature of
multi-channel operations.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>online</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### WatchState {#fuchsia.net.tun/Device.WatchState}

<p>Observes changes to internal state.</p>
<p>The first call will always return the current internal state, subsequent calls will block
until the internal state differs from the last one returned from a <code>WatchState</code> call.</p>
<p><code>WatchState</code> does not provide full history of internal state changes. It is possible that
intermediary internal state changes are missed in between <code>WatchState</code> calls.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#InternalState'>InternalState</a></code>
            </td>
        </tr></table>

### WriteFrame {#fuchsia.net.tun/Device.WriteFrame}

<p>Writes a frame to the device (data coming from network-end).
Returns <code>ZX_ERR_BAD_STATE</code> if the device is offline.</p>
<p>If the device was created with the <a class='link' href='#DeviceConfig.blocking'>DeviceConfig.blocking</a> option set to
<code>true</code>, calls to <code>WriteFrame</code> will block until there is one buffer available to fulfill the
request. Up to <a class='link' href='#MAX_PENDING_OPERATIONS'>MAX_PENDING_OPERATIONS</a> calls to <code>WriteFrame</code> may be
enqueued in such a way, after which <code>ZX_ERR_NO_RESOURCES</code> is returned.</p>
<p>Alternatively, if <code>blocking</code> is set to <code>false</code> calls to <code>WriteFrame</code> will return
<code>ZX_ERR_SHOULD_WAIT</code> if there are no buffers available to fulfill the request.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#Frame'>Frame</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_WriteFrame_Result'>Device_WriteFrame_Result</a></code>
            </td>
        </tr></table>

## DevicePair {#DevicePair}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=229)*

<p>Provides control over a pair of network devices.</p>
<p>A <code>DevicePair</code> is a simpler version of <code>Device</code> that &quot;shorts&quot; two network device interfaces,
named its &quot;left&quot; and &quot;right&quot; ends. The internal state of a <code>DevicePair</code> is not accessible, like
it is for <code>Device</code> and it provides a more streamlined (and considerably faster) pair of
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a>s  (and optionally
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a>s). The transmit side of the left end is connected to
the receive side of the right end, and vice-versa. A <code>DevicePair</code>'s online signal is handled
internally (online if any of the ends has an active data session), and if MAC addresses are
provided on creation, the only supported MAC filtering mode is <code>PROMISCUOUS</code>. The lifetime of
the underlying devices is tied to the <code>DevicePair</code> channel, closing a <code>DevicePair</code> channel will
trigger the destruction and deallocation of the underlying devices.</p>

### ConnectProtocols {#fuchsia.net.tun/DevicePair.ConnectProtocols}

<p>Connects to the requested protocols of this <code>DevicePair</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requests</code></td>
            <td>
                <code><a class='link' href='#DevicePairEnds'>DevicePairEnds</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### Device_ReadFrame_Response {#Device_ReadFrame_Response}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=182)*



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

### Device_WriteFrame_Response {#Device_WriteFrame_Response}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=172)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### FrameMetadata {#FrameMetadata}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=122)*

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

### BaseConfig {#BaseConfig}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=41)*

<p>Common configuration used to create a <code>Device</code> or <code>DevicePair</code>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BaseConfig.mtu">
            <td>1</td>
            <td><code>mtu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Device MTU (maximum transmit unit).</p>
<p>If a value greater than <code>MAX_MTU</code> is provided, creating a device will fail.
Defaults to <code>MAX_MTU</code>.</p>
</td>
        </tr><tr id="BaseConfig.rx_types">
            <td>2</td>
            <td><code>rx_types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#FrameType'>FrameType</a>&gt;[4]</code>
            </td>
            <td><p>Supported Rx frame types for device. Required.</p>
<p>Must be non-empty, otherwise creating the device will fail.</p>
</td>
        </tr><tr id="BaseConfig.tx_types">
            <td>3</td>
            <td><code>tx_types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#FrameTypeSupport'>FrameTypeSupport</a>&gt;[4]</code>
            </td>
            <td><p>Supported Tx frame types on device. Required.</p>
<p>Must be non-empty, otherwise creating the device will fail.</p>
</td>
        </tr><tr id="BaseConfig.report_metadata">
            <td>4</td>
            <td><code>report_metadata</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Report frame metadata on receiving frames. Defaults to <code>false</code>.</p>
</td>
        </tr><tr id="BaseConfig.min_tx_buffer_length">
            <td>5</td>
            <td><code>min_tx_buffer_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum requested TX buffer length, in bytes. Defaults to zero.</p>
</td>
        </tr></table>

### DeviceConfig {#DeviceConfig}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=62)*

<p>Configuration used to create a <a class='link' href='#Device'>Device</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DeviceConfig.base">
            <td>1</td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BaseConfig'>BaseConfig</a></code>
            </td>
            <td><p>Common configuration. Required.</p>
</td>
        </tr><tr id="DeviceConfig.online">
            <td>2</td>
            <td><code>online</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Start device with link online. Defaults to <code>false</code>.</p>
</td>
        </tr><tr id="DeviceConfig.blocking">
            <td>3</td>
            <td><code>blocking</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If <code>true</code>, <a class='link' href='#Device.WriteFrame'>Device.WriteFrame</a> and <a class='link' href='#Device.ReadFrame'>Device.ReadFrame</a>
will block returning until the corresponding buffers are available to complete the call.
Defaults to <code>false</code>.</p>
</td>
        </tr><tr id="DeviceConfig.mac">
            <td>4</td>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>MAC address to report. If provided, device will support the
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a> protocol through <code>ConnectProtocols</code>.</p>
</td>
        </tr></table>

### DevicePairConfig {#DevicePairConfig}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=77)*

<p>Configuration used to create a <a class='link' href='#DevicePair'>DevicePair</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DevicePairConfig.base">
            <td>1</td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BaseConfig'>BaseConfig</a></code>
            </td>
            <td><p>Common configuration. Required.</p>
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
        </tr><tr id="DevicePairConfig.mac_left">
            <td>4</td>
            <td><code>mac_left</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>MAC address to report on the left side of the pair. If provided, the left device will
support the <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a> protocol through <code>ConnectProtocols</code>.</p>
</td>
        </tr><tr id="DevicePairConfig.mac_right">
            <td>5</td>
            <td><code>mac_right</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>Same as <code>mac_left</code>, but for the right side of the pair.</p>
</td>
        </tr></table>

### DevicePairEnds {#DevicePairEnds}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=210)*

<p>A collection of connection requests to ends of a <a class='link' href='#DevicePair'>DevicePair</a>.</p>
<p>Used to connect to a <code>DevicePair</code> through <a class='link' href='#DevicePair.ConnectProtocols'>DevicePair.ConnectProtocols</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DevicePairEnds.left">
            <td>1</td>
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#Protocols'>Protocols</a></code>
            </td>
            <td><p>Connection request to protocols on the left end.</p>
</td>
        </tr><tr id="DevicePairEnds.right">
            <td>2</td>
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#Protocols'>Protocols</a></code>
            </td>
            <td><p>Connection request to protocols on the right end.</p>
</td>
        </tr></table>

### Frame {#Frame}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=147)*

<p>A frame written to or read from a <a class='link' href='#Device'>Device</a>.</p>
<p>Required fields must always be provided to <a class='link' href='#Device.WriteFrame'>Device.WriteFrame</a> and are always
present when returned by <a class='link' href='#Device.ReadFrame'>Device.ReadFrame</a>.</p>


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
        </tr></table>

### InternalState {#InternalState}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=106)*

<p>Internal device state.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="InternalState.mac">
            <td>1</td>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='#MacState'>MacState</a></code>
            </td>
            <td><p>Mac addressing state. Will only be provided if <code>mac</code> is provided in the <code>Config</code>
structure upon creation of the device.</p>
</td>
        </tr><tr id="InternalState.has_session">
            <td>2</td>
            <td><code>has_session</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p><code>true</code> if there is a session currently opened and running with the <code>Device</code>'s network device
endpoint.</p>
</td>
        </tr></table>

### MacState {#MacState}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=98)*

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

### Protocols {#Protocols}


*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=132)*

<p>Collection of request protocols that tun devices can offer.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Protocols.network_device">
            <td>1</td>
            <td><code>network_device</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a>&gt;</code>
            </td>
            <td><p>Connection request to the <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a> protocol.</p>
<p>The request is always fulfilled.</p>
</td>
        </tr><tr id="Protocols.mac_addressing">
            <td>2</td>
            <td><code>mac_addressing</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a>&gt;</code>
            </td>
            <td><p>Connection request to the <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacAddressing'>MacAddressing</a> protocol.</p>
<p>The request will be immediately closed if the device was not created with a MAC address.</p>
</td>
        </tr></table>



## **UNIONS**

### Device_ReadFrame_Result {#Device_ReadFrame_Result}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=182)*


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

### Device_WriteFrame_Result {#Device_WriteFrame_Result}
*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=172)*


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

### Signals {#Signals}
Type: <code>uint32</code>

*Defined in [fuchsia.net.tun/tun.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=24)*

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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=38">MAX_MTU</a></td>
            <td>
                    <code>16384</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum supported MTU.</p>
</td>
        </tr>
    <tr id="MAX_MULTICAST_FILTERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=15">MAX_MULTICAST_FILTERS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of multicast filters that a device will hold in <code>MacState</code>.</p>
</td>
        </tr>
    <tr id="MAX_PENDING_OPERATIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.tun/tun.fidl;l=21">MAX_PENDING_OPERATIONS</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of pending <a class='link' href='#Device.WriteFrame'>Device.WriteFrame</a> or
<a class='link' href='#Device.ReadFrame'>Device.ReadFrame</a> that are allowed.</p>
</td>
        </tr>
    
</table>



