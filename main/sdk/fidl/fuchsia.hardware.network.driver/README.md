<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.network.driver

<p>Generic Network Device interface.</p>
<p>The definitions herein provide the API surface to expose a hardware device
as a network device interface to the system through the FIDL protocol
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a>. A network device interface is the
data-plane contract that allows the networking stack to send and receive
frames on a physical or virtual network. A device exposes this capability by
implementing the <code>NetworkDeviceImpl</code> protocol, which allows a middleware
implementation to bind to it and offer the FIDL protocol to applications.</p>
<p>The API contract is based on three key concepts:</p>
<ul>
<li>Frame Types</li>
<li>Receive and Transmit buffers</li>
<li>Memory layout</li>
</ul>
<p>Frame Types are the defined contract that is exposed to applications, which
convey the data type contained in a tx or rx buffer. The supported frame
types are defined in <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#FrameType'>FrameType</a>. Upon
initialization, the middleware implementation will fetch the supported frame
types from the device through the <code>GetInfo</code> call.</p>
<p>Receive and Transmit buffers are buffers that are headed to different
directions: a receive buffer is a piece of data that is received from the
network, and makes its way to the application layer. A transmit buffer
travels in the opposite direction: it originates in the application layer
and makes its way out into the network. The device implementation receives
buffers from the <a class='link' href='#NetworkDeviceIfc'>NetworkDeviceIfc</a>, which is offered by the middleware
implementation.</p>
<p>A receive buffer flows from <a class='link' href='#NetworkDeviceIfc'>NetworkDeviceIfc</a> into <a class='link' href='#NetworkDeviceImpl'>NetworkDeviceImpl</a>
through the <a class='link' href='#NetworkDeviceImpl.QueueRxSpace'>NetworkDeviceImpl.QueueRxSpace</a> method, which gives access to
receive buffers. The diagram below illustrates the mechanism:</p>
<pre><code class="language-text"> ++++++++++++++++++++                      +++++++++++++++++++++
 |       (1)        |  =&gt; RxSpaceBuffer =&gt; |       (2)         |
 | NetworkDeviceIfc |                      | NetworkDeviceImpl |
 |       (4)        |  &lt;=    RxBuffer   &lt;= |       (3)         |  &lt;= Network data
 ++++++++++++++++++++                      +++++++++++++++++++++
</code></pre>
<ul>
<li>(1) <code>NetworkDeviceIfc</code> pushes available rx buffer space to
<code>NetworkDeviceImpl</code> through <a class='link' href='#NetworkDeviceImpl.QueueRxSpace'>NetworkDeviceImpl.QueueRxSpace</a>.</li>
<li>(2) <code>NetworkDeviceImpl</code> retains the available space buffers until network
data comes in.</li>
<li>(3) <code>NetworkDeviceImpl</code> receives data from the network, stores it in one
of its available <a class='link' href='#RxSpaceBuffers'>RxSpaceBuffers</a>, making it a
<a class='link' href='#NetworkDeviceImpl.RxBuffer'>NetworkDeviceImpl.RxBuffer</a>.</li>
<li>(4) <code>NetworkDeviceImpl</code> sends the fulfilled <code>RxBuffer</code> to
<code>NetworkDeviceIfc</code> through <a class='link' href='#NetworkDeviceIfc.CompleteRx'>NetworkDeviceIfc.CompleteRx</a>, which, in turn,
sends that data over to applications.</li>
</ul>
<p>A transmit buffer flows from <code>NetworkDeviceIfc</code> into <code>NetworkDeviceImpl</code>
through the <a class='link' href='#NetworkDeviceImpl.QueueTx'>NetworkDeviceImpl.QueueTx</a> method, and it's returned to
<a class='link' href='#NetworkDeviceIfc'>NetworkDeviceIfc</a> as a <a class='link' href='#TxResult'>TxResult</a>. The diagram below illustrates the
mechanism:</p>
<pre><code class="language-text"> ++++++++++++++++++++                 +++++++++++++++++++++
 |       (1)        |  =&gt; TxBuffer =&gt; |       (2)         |
 | NetworkDeviceIfc |                 | NetworkDeviceImpl |
 |       (4)        |  &lt;= TxResult &lt;= |       (3)         |  =&gt; Network data
 ++++++++++++++++++++                 +++++++++++++++++++++
</code></pre>
<ul>
<li>(1) <code>NetworkDeviceIfc</code> receives a transmit buffer from applications filled
with data intended to be delivered to the network.</li>
<li>(2) <code>NetworkDeviceIfc</code> pushes the buffer into <code>NetworkDeviceImpl</code> through
the <a class='link' href='#NetworkDeviceImpl.QueueTx'>NetworkDeviceImpl.QueueTx</a> call.</li>
<li>(3) <code>NetworkDeviceImpl</code> sends the data contained in the buffer out into
the network.</li>
<li>(4) When the data is successfully transmitted, <code>NetworkDeviceImpl</code> marks
the transmission as complete referencing the buffer's identifier to
<a class='link' href='#NetworkDeviceIfc.CompleteTx'>NetworkDeviceIfc.CompleteTx</a>.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## MacAddr {#MacAddr}
*Defined in [fuchsia.hardware.network.driver/network-mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-mac.fidl;l=56)*


### GetAddress {#MacAddr.GetAddress}

<p>Gets this device's MAC address.</p>



#### Request {#MacAddr.GetAddress_Request}

&lt;EMPTY&gt;


#### Response {#MacAddr.GetAddress_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
        </tr>
</table>

### GetFeatures {#MacAddr.GetFeatures}

<p>Gets this device's features.</p>



#### Request {#MacAddr.GetFeatures_Request}

&lt;EMPTY&gt;


#### Response {#MacAddr.GetFeatures_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='#Features'>Features</a></code>
            </td>
        </tr>
</table>

### SetMode {#MacAddr.SetMode}

<p>Sets this device's operating mode.</p>
<p><code>mode</code> is one of the variants in <a class='link' href='#Mode'>Mode</a>, it's guaranteed to be one of
the reported modes in this device's reported features. <code>multicast_macs</code>
is only provided (though it can still be empty) when <code>mode</code> is
<code>MULTICAST_FILTER</code>. <code>multicast_macs</code> is always guaranteed to be at most
<code>multicast_filter_count</code> entries.</p>



#### Request {#MacAddr.SetMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#MacFilterMode'>MacFilterMode</a></code>
            </td>
        </tr>
        <tr>
            <td><code>multicast_macs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a>&gt;[64]</code>
            </td>
        </tr>
</table>


#### Response {#MacAddr.SetMode_Response}

&lt;EMPTY&gt;

## NetworkDeviceIfc {#NetworkDeviceIfc}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=328)*


### AddPort {#NetworkDeviceIfc.AddPort}

<p>Instantiates a new port with <code>id</code>.</p>
<p><code>id</code> must not be currently in use by any other ports. <code>id</code>s may be
reused once the provided port is destroyed by <a class='link' href='#NetworkPort.Removed'>NetworkPort.Removed</a>.</p>
<p>Port identifiers do not need to be stable across instantiations or
reboots. Port identifiers don't need to be allocated in any specific
order as long as <a class='link' href='#MAX_PORTS'>MAX_PORTS</a> is not exceeded.</p>
<ul>
<li>request <code>id</code> new port identifier.</li>
<li>request <code>port</code> handle to network port implementation.</li>
</ul>



#### Request {#NetworkDeviceIfc.AddPort_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#BasePortId'>BasePortId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>port</code></td>
            <td>
                <code><a class='link' href='#NetworkPort'>NetworkPort</a></code>
            </td>
        </tr>
</table>


#### Response {#NetworkDeviceIfc.AddPort_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### CompleteRx {#NetworkDeviceIfc.CompleteRx}

<p>Notifies interface of incoming rx data, contained in <a class='link' href='#RxBuffer'>RxBuffer</a>.</p>
<p>Callers should attempt to batch as many buffers as possible in a single
call. Number of buffers in a single call must be limited to the
<a class='link' href='#DeviceInfo.rx_depth'>DeviceInfo.rx_depth</a> reported by the <code>NetworkDeviceImpl</code> that is
returning the buffers.</p>
<p>Buffers with zero length are considered &quot;unfulfilled&quot;. They're not
reported to any sessions and the buffer space comprising them may be
reused. Devices should return any outstanding buffer space as
unfulfilled on stop. See <a class='link' href='#NetworkDeviceImpl.Stop'>NetworkDeviceImpl.Stop</a>.</p>
<p>By calling <code>CompleteRx</code> the caller relinquishes ownership of all buffers
that are being marked as complete.</p>
<ul>
<li>request <code>rx</code> buffers containing incoming data.</li>
</ul>



#### Request {#NetworkDeviceIfc.CompleteRx_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>rx</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RxBuffer'>RxBuffer</a>&gt;[629]</code>
            </td>
        </tr>
</table>


### CompleteTx {#NetworkDeviceIfc.CompleteTx}

<p>Notifies interface of complete transmit buffers.</p>
<p>Callers should attempt to batch as many buffers as possible in a single
call.</p>
<p>Number of buffers in a single call must be limited to the
<a class='link' href='#DeviceInfo.tx_depth'>DeviceInfo.tx_depth</a> reported by the <code>NetworkDeviceImpl</code> that is
returning the buffers.</p>
<p>By calling <code>CompleteTx</code> the caller relinquishes ownership of all buffers
that are being returned.</p>
<ul>
<li>request <code>tx</code> transmit results.</li>
</ul>



#### Request {#NetworkDeviceIfc.CompleteTx_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>tx</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TxResult'>TxResult</a>&gt;[8188]</code>
            </td>
        </tr>
</table>


### DelegateRxLease {#NetworkDeviceIfc.DelegateRxLease}

<p>Transfers a receive wake lease up to the application.</p>
<p>Devices that allow applications to fully deal with a frame after a wake
from network traffic may use this method as a &quot;lease baton passing&quot;
strategy. Applications that support wake handling hold on to the lease
until the rx traffic is fully processed.</p>
<p>Devices must keep track of the number of rx frames sent over
<a class='link' href='#NetworkDeviceIfc.CompleteRx'>NetworkDeviceIfc.CompleteRx</a> and use the latest issued frame number
as <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#DelegatedRxLease.hold_until_frame'>DelegatedRxLease.hold_until_frame</a> to
guarantee processing. <em>Every</em> frame successfully given to <code>CompleteRx</code>
should increase the rx frame count. Note that the frame number is
1-based, see <code>hold_until_frame</code> docs for details.</p>
<p>Note that this is a one-way method and flow-control is enforced via the
regular rx space -&gt; rx completion flow.</p>



#### Request {#NetworkDeviceIfc.DelegateRxLease_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>delegated</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#DelegatedRxLease'>DelegatedRxLease</a></code>
            </td>
        </tr>
</table>


### PortStatusChanged {#NetworkDeviceIfc.PortStatusChanged}

<p>Notifies the interface of status changes on port with <code>id</code>.</p>
<p>Port status changes must always be notified through <code>StatusChanged</code>. The
interface will not poll ports for status via <a class='link' href='#NetworkPort.GetStatus'>NetworkPort.GetStatus</a>.</p>
<ul>
<li>request <code>id</code> port identifier.</li>
<li>request <code>new_status</code> new port's status.</li>
</ul>



#### Request {#NetworkDeviceIfc.PortStatusChanged_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#BasePortId'>BasePortId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>new_status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#PortStatus'>PortStatus</a></code>
            </td>
        </tr>
</table>


### RemovePort {#NetworkDeviceIfc.RemovePort}

<p>Destroys port with <code>id</code>.</p>
<p>NOTE: Resources associated with the port must not be freed until
<a class='link' href='#NetworkPort.Removed'>NetworkPort.Removed</a> is called.</p>
<ul>
<li>request <code>id</code> removed port identifier.</li>
</ul>



#### Request {#NetworkDeviceIfc.RemovePort_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#BasePortId'>BasePortId</a></code>
            </td>
        </tr>
</table>


### Snoop {#NetworkDeviceIfc.Snoop}

<p>Notifies interface of a snooped tx frame.</p>
<p>Typically used by implementations that have the
<a class='link' href='#FEATURE_NO_AUTO_SNOOP'>FEATURE_NO_AUTO_SNOOP</a> bit set in <a class='link' href='#DeviceInfo.device_features'>DeviceInfo.device_features</a>.
Implementations that generate transmit traffic internally should use
<code>Snoop</code> regardless of <code>FEATURE_NO_AUTO_SNOOP</code> being set.</p>
<p>Snooped frames are <em>ALWAYS</em> outbound frames that are being fed back into
the interface for traffic snooping. Device implementations need to call
<a class='link' href='#NetworkDeviceIfc.Snoop'>NetworkDeviceIfc.Snoop</a> ONLY if <a class='link' href='#NetworkDeviceImpl.SetSnoop'>NetworkDeviceImpl.SetSnoop</a> was
set to <code>true</code> by the interface, otherwise any buffers in <code>Snoop</code> will be
ignored.</p>
<ul>
<li>request <code>rx</code> snooped transmit frames to be looped back as incoming
data.</li>
</ul>



#### Request {#NetworkDeviceIfc.Snoop_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>rx</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RxBuffer'>RxBuffer</a>&gt;[629]</code>
            </td>
        </tr>
</table>


## NetworkDeviceImpl {#NetworkDeviceImpl}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=553)*


### GetInfo {#NetworkDeviceImpl.GetInfo}

<p>Gets information about the device.</p>
<p>Device information must not change over the course of the lifetime of
the device.</p>
<ul>
<li>response <code>info</code> device information.</li>
</ul>



#### Request {#NetworkDeviceImpl.GetInfo_Request}

&lt;EMPTY&gt;


#### Response {#NetworkDeviceImpl.GetInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#DeviceImplInfo'>DeviceImplInfo</a></code>
            </td>
        </tr>
</table>

### Init {#NetworkDeviceImpl.Init}

<p>Initializes the network device.</p>
<p><code>Init</code> is only called once during the lifetime of the device to register
<code>iface</code> as the callback target for the Network Device implementation.</p>
<p>Upon initialization, the device is expected to be in the &quot;Stopped&quot;
state, the <code>Start</code> method will be called once the data path needs to be
opened.</p>
<ul>
<li>request <code>iface</code> handle to the device interface.</li>
</ul>
<ul>
<li>response <code>s</code> initialization status. A value other than <code>ZX_OK</code> will
cause the device to unbind.</li>
</ul>



#### Request {#NetworkDeviceImpl.Init_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iface</code></td>
            <td>
                <code><a class='link' href='#NetworkDeviceIfc'>NetworkDeviceIfc</a></code>
            </td>
        </tr>
</table>


#### Response {#NetworkDeviceImpl.Init_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### PrepareVmo {#NetworkDeviceImpl.PrepareVmo}

<p>Informs device that a new VMO is being used to store frame data.</p>
<p>Implementers must store the VMO handle referenced by <code>id</code> until
<a class='link' href='#NetworkDeviceImpl.ReleaseVmo'>NetworkDeviceImpl.ReleaseVmo</a> is called with the same <code>id</code>.</p>
<ul>
<li>request <code>id</code> identifier used to reference this VMO.</li>
<li>request <code>vmo</code> VMO where frame data will be stored.</li>
</ul>
<ul>
<li>response <code>s</code> vmo registration status. <code>ZX_OK</code> indicates a successful
VMO preparation. Any other status value indicates an implementation
specific error and causes the client session which owns the VMO to be
closed.</li>
</ul>



#### Request {#NetworkDeviceImpl.PrepareVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#VmoId'>VmoId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
</table>


#### Response {#NetworkDeviceImpl.PrepareVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### QueueRxSpace {#NetworkDeviceImpl.QueueRxSpace}

<p>Enqueues a list of rx buffer space on the network device.</p>
<p>The driver takes ownership of the buffer and must complete the
transaction (once network data arrives) using
<a class='link' href='#NetworkDeviceIfc.CompleteRx'>NetworkDeviceIfc.CompleteRx</a>.</p>
<p>The total number of outstanding rx buffers given to a device will never
exceed the reported <a class='link' href='#DeviceInfo.rx_depth'>DeviceInfo.rx_depth</a> value. Which also means that
no more than <code>rx_depth</code> buffers are going to be informed at once in a
single call to <code>QueueRxSpace</code>.</p>
<p>Buffers enqueued while the device in is the stopped state must be
returned with a zero length.</p>
<ul>
<li>request <code>buffers</code> rx space buffers to be filled with network data when
it arrives.</li>
</ul>



#### Request {#NetworkDeviceImpl.QueueRxSpace_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>buffers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RxSpaceBuffer'>RxSpaceBuffer</a>&gt;[2047]</code>
            </td>
        </tr>
</table>


### QueueTx {#NetworkDeviceImpl.QueueTx}

<p>Enqueues a list of buffers for transmission on the network device.</p>
<p>The driver takes ownership of the buffer and must complete the tx
transaction by using <a class='link' href='#NetworkDeviceIfc.CompleteTx'>NetworkDeviceIfc.CompleteTx</a> operations once it
is done with each buffer in <code>buffers</code>.</p>
<p>The total number of outstanding tx buffers given to a device will never
exceed the reported <a class='link' href='#DeviceInfo.tx_depth'>DeviceInfo.tx_depth</a> value. Which also means that
no more than <code>tx_depth</code> buffers are going to be informed at once in a
single call to <code>QueueTx</code>.</p>
<p>Buffers enqueued while the device in is the stopped state must be
returned with an appropriate error. See <a class='link' href='#TxResult.status'>TxResult.status</a> for specific
error codes.</p>
<ul>
<li>request <code>buffers</code> tx buffers to enqueue for sending.</li>
</ul>



#### Request {#NetworkDeviceImpl.QueueTx_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>buffers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TxBuffer'>TxBuffer</a>&gt;[389]</code>
            </td>
        </tr>
</table>


### ReleaseVmo {#NetworkDeviceImpl.ReleaseVmo}

<p>Device may dispose of all references to the VMO referenced by <code>id</code>.</p>
<p>No more buffers will be sent with this <code>id</code>.</p>
<p><code>ReleaseVmo</code> is guaranteed to only be called when the implementation
holds no buffers that reference that <code>id</code>.</p>
<ul>
<li>request <code>id</code> VMO identifier.</li>
</ul>



#### Request {#NetworkDeviceImpl.ReleaseVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#VmoId'>VmoId</a></code>
            </td>
        </tr>
</table>


#### Response {#NetworkDeviceImpl.ReleaseVmo_Response}

&lt;EMPTY&gt;

### SetSnoop {#NetworkDeviceImpl.SetSnoop}

<p>Informs the device that it should start or stop reporting snooped
transmit frames through <a class='link' href='#NetworkDeviceIfc.Snoop'>NetworkDeviceIfc.Snoop</a>.</p>
<ul>
<li>request <code>snoop</code> if <code>true</code> device should start reporting snooping
frames. If <code>false</code> device should stop reporting snooped frames. Upon
initialization, device assumes <code>snop</code> is <code>false</code>.</li>
</ul>



#### Request {#NetworkDeviceImpl.SetSnoop_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>snoop</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


### Start {#NetworkDeviceImpl.Start}

<p>Starts the device's data path.</p>
<p><code>start</code> signals to the device implementation that it should bring up its
data path and be ready to receive tx frames and <code>iface</code> will start
accepting rx frames.</p>
<p>The device is only considered started once <code>Start</code> returns successfully.
Until then, the contract guarantees that no other data-path calls will
be made to the device (<code>QueueTx</code>, <code>RxAvailable</code>, <code>Stop</code>, or a second
call to <code>Start</code>), so implementers can safely assume or assert that this
contract is upheld.</p>
<ul>
<li>response <code>s</code> start status. <code>ZX_OK</code> indicates a successful start.
<code>ZX_ERR_ALREADY_BOUND</code> indicates that the device has already been
successfully started. Any other status value indicates an implementation
specific error.</li>
</ul>



#### Request {#NetworkDeviceImpl.Start_Request}

&lt;EMPTY&gt;


#### Response {#NetworkDeviceImpl.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### Stop {#NetworkDeviceImpl.Stop}

<p>Stops the network device.</p>
<p>The device implementation must return all outstanding Tx and Rx buffers
upon receiving this call. Any new buffers received in the stopped state
must be returned with an appropriate error (tx) or unfulfilled (rx). See
<a class='link' href='#NetworkDeviceIfc.CompleteTx'>NetworkDeviceIfc.CompleteTx</a> and <a class='link' href='#NetworkDeviceIfc.CompleteRx'>NetworkDeviceIfc.CompleteRx</a> for
details.</p>
<p>The device implementation may perform any power saving measures after
observing stop.</p>



#### Request {#NetworkDeviceImpl.Stop_Request}

&lt;EMPTY&gt;


#### Response {#NetworkDeviceImpl.Stop_Response}

&lt;EMPTY&gt;

## NetworkPort {#NetworkPort}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=250)*


### GetInfo {#NetworkPort.GetInfo}

<p>Gets information about the port.</p>
<p>Port information must not change over the port's lifetime.</p>
<ul>
<li>response <code>info</code> port information.</li>
</ul>



#### Request {#NetworkPort.GetInfo_Request}

&lt;EMPTY&gt;


#### Response {#NetworkPort.GetInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#PortBaseInfo'>PortBaseInfo</a></code>
            </td>
        </tr>
</table>

### GetMac {#NetworkPort.GetMac}

<p>Gets an interface to the MAC addressing layer of the port.</p>
<p>Ports that do not support MAC addressing must return an empty interface.
That means the generated-banjo bindings <code>ctx</code> and <code>ops</code> fields must both
be null.</p>
<ul>
<li>response <code>mac_ifc</code> mac addressing handle.</li>
</ul>



#### Request {#NetworkPort.GetMac_Request}

&lt;EMPTY&gt;


#### Response {#NetworkPort.GetMac_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>mac_ifc</code></td>
            <td>
                <code><a class='link' href='#MacAddr'>MacAddr</a>?</code>
            </td>
        </tr>
</table>

### GetStatus {#NetworkPort.GetStatus}

<p>Gets operational status of the port.</p>
<p>Changes to operational status must be reported via
<a class='link' href='#NetworkDeviceIfc.StatusChanged'>NetworkDeviceIfc.StatusChanged</a></p>
<ul>
<li>response <code>status</code> snapshot of port's operational status.</li>
</ul>



#### Request {#NetworkPort.GetStatus_Request}

&lt;EMPTY&gt;


#### Response {#NetworkPort.GetStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#PortStatus'>PortStatus</a></code>
            </td>
        </tr>
</table>

### Removed {#NetworkPort.Removed}

<p>Notifies this port has been removed from the interface.</p>
<p>Resources associated with the port must only be freed upon receiving the
<code>Removed</code> call. Note that Removed will ONLY be called if AddPort has
returned and indicated success. If AddPort fails this will not be called,
check the return status of AddPort instead.</p>



#### Request {#NetworkPort.Removed_Request}

&lt;EMPTY&gt;


### SetActive {#NetworkPort.SetActive}

<p>Notifies the port that there are sessions interested in it.</p>
<p>An active port has sessions attached to it. Implementations may employ
power saving or other strategies on disabled ports. Implementations that
do employ such strategies:</p>
<ul>
<li>should not report inbound frames for inactive ports;</li>
<li>must return errors for outbound frames destined to inactive ports.</li>
</ul>
<p>All ports are inactive on creation.</p>
<ul>
<li>request <code>active</code> <code>true</code> if port has sessions attached to it, <code>false</code>
otherwise.</li>
</ul>



#### Request {#NetworkPort.SetActive_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>active</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>



## **STRUCTS**

### BufferMetadata  {#BufferMetadata data-text="BufferMetadata"}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=151)*
<p>Metadata associated with a <a class='link' href='#TxBuffer'>TxBuffer</a> or an <a class='link' href='#RxBuffer'>RxBuffer</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BufferMetadata.port">
            <td><code>port</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#BasePortId'>BasePortId</a></code>
            </td>
            <td><p>Destination or source port identifier for this buffer.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BufferMetadata.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FrameInfo'>FrameInfo</a></code>
            </td>
            <td><p>Extra frame metadata information. The type of the
<a class='link' href='#FrameInfo'>FrameInfo</a> union is defined by the value in <code>info_type</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BufferMetadata.info_type">
            <td><code>info_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#InfoType'>InfoType</a></code>
            </td>
            <td><p>Type of data in <code>info</code>, as defined in
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#InfoType'>InfoType</a>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BufferMetadata.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Frame tx or rx flags, as defined in
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#RxFlags'>RxFlags</a>,
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#TxFlags'>TxFlags</a>, and
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#TxReturnFlags'>TxReturnFlags</a>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BufferMetadata.frame_type">
            <td><code>frame_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#FrameType'>FrameType</a></code>
            </td>
            <td><p>Type of frame contained in this buffer, as defined in
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#FrameType'>FrameType</a>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### BufferRegion  {#BufferRegion data-text="BufferRegion"}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=126)*
<p>A contiguous memory region in a VMO.</p>
<p>Note that a <code>BufferRegion</code> is only contiguous in terms of the VMO it
references, it does not necessarily translate into contiguous physical
memory.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BufferRegion.vmo">
            <td><code>vmo</code></td>
            <td>
                <code><a class='link' href='#VmoId'>VmoId</a></code>
            </td>
            <td><p>VMO backing this region.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BufferRegion.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset, in bytes, of data chunk in VMO.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BufferRegion.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Length, in bytes, of data chunk in VMO.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### NoInfo  {#NoInfo data-text="NoInfo"}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=137)*
<p>No extra frame metadata, <a class='link' href='#FrameInfo.info_type'>FrameInfo.info_type</a> must be
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#InfoType.NO_INFO'>InfoType.NO_INFO</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NoInfo.nothing">
            <td><code>nothing</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RxBuffer  {#RxBuffer data-text="RxBuffer"}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=217)*
<p>A buffer containing a single frame received by the device.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RxBuffer.meta">
            <td><code>meta</code></td>
            <td>
                <code><a class='link' href='#BufferMetadata'>BufferMetadata</a></code>
            </td>
            <td><p>Metadata associated with buffer.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RxBuffer.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RxBufferPart'>RxBufferPart</a>&gt;[4]</code>
            </td>
            <td><p>Fulfilled rx buffer space comprising this frame.</p>
<p>Must have at least one part.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RxBufferPart  {#RxBufferPart data-text="RxBufferPart"}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=201)*
<p>A single contiguous part of an <a class='link' href='#RxBuffer'>RxBuffer</a>, created from an
<a class='link' href='#RxSpaceBuffer'>RxSpaceBuffer</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RxBufferPart.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BufferId'>BufferId</a></code>
            </td>
            <td><p>The buffer identifier informed in the <a class='link' href='#RxSpaceBuffer'>RxSpaceBuffer</a> that originated
this <code>RxBuffer</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RxBufferPart.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Offset in bytes from <a class='link' href='#RxSpaceBuffer'>RxSpaceBuffer</a>'s start where inbound data
begins.</p>
<p>This is a relative offset within the region defined by the originating
space, not an absolute offset in the space's VMO.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RxBufferPart.length">
            <td><code>length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The total length in bytes written in the <a class='link' href='#RxSpaceBuffer'>RxSpaceBuffer</a> referenced by
<code>id</code>, excluding any <code>offset</code> bytes.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RxSpaceBuffer  {#RxSpaceBuffer data-text="RxSpaceBuffer"}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=192)*
<p>A buffer with allocated space to receive frames in. An <code>RxSpaceBuffer</code> must
always be returned as an <a class='link' href='#RxBufferPart'>RxBufferPart</a> within an <a class='link' href='#RxBuffer'>RxBuffer</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RxSpaceBuffer.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BufferId'>BufferId</a></code>
            </td>
            <td><p>Unique buffer identifier.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RxSpaceBuffer.region">
            <td><code>region</code></td>
            <td>
                <code><a class='link' href='#BufferRegion'>BufferRegion</a></code>
            </td>
            <td><p>VMO region where buffer space is located.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### TxBuffer  {#TxBuffer data-text="TxBuffer"}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=171)*
<p>A transmit buffer containing a single frame.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TxBuffer.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BufferId'>BufferId</a></code>
            </td>
            <td><p>Unique buffer identifier.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TxBuffer.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BufferRegion'>BufferRegion</a>&gt;[4]</code>
            </td>
            <td><p>Regions of VMO holding frame data.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TxBuffer.meta">
            <td><code>meta</code></td>
            <td>
                <code><a class='link' href='#BufferMetadata'>BufferMetadata</a></code>
            </td>
            <td><p>Metadata associated with this buffer.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TxBuffer.head_length">
            <td><code>head_length</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Length of header bytes in the data contained in this buffer.</p>
<p>Will always be either 0 or the requested <a class='link' href='#DeviceInfo.tx_head_length'>DeviceInfo.tx_head_length</a>
value. The head bytes are always at the beginning of the buffer.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TxBuffer.tail_length">
            <td><code>tail_length</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Length of tail bytes in the data contained in this buffer.</p>
<p>Will always be either 0 or the requested <a class='link' href='#DeviceInfo.tx_tail_length'>DeviceInfo.tx_tail_length</a>
value. The tail bytes are always at the end of the buffer.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### TxResult  {#TxResult data-text="TxResult"}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=228)*
<p>The result of a tx operation, reported to <a class='link' href='#NetworkDeviceIfc'>NetworkDeviceIfc</a> through
<a class='link' href='#NetworkDeviceIfc.CompleteTx'>NetworkDeviceIfc.CompleteTx</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TxResult.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BufferId'>BufferId</a></code>
            </td>
            <td><p>The buffer identifier informed in the <a class='link' href='#TxBuffer'>TxBuffer</a> that originated this
<code>TxResult</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TxResult.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td><p>The result status to report.</p>
<p>Error results map to their equivalents in
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#TxReturnFlags'>TxReturnFlags</a>.</p>
<ul>
<li><code>ZX_OK</code> if the frame was sent successfully.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code> if any of the frame's flags are not supported.</li>
<li><code>ZX_ERR_NO_RESOURCES</code> if the transmit failed to allocate space in its
output queue for the frame.</li>
<li><code>ZX_ERR_UNAVAILABLE</code> if the device is offline (or went offline before
getting a confirmation that the frame was sent) or stopped.</li>
<li><code>ZX_ERR_INTERNAL</code> or any other unlisted errors will be reported as a
generic <a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#TxReturnFlags.TX_RET_ERROR'>TxReturnFlags.TX_RET_ERROR</a>.</li>
</ul>
</td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### DeviceImplInfo  {#DeviceImplInfo data-text="DeviceImplInfo"}


*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=444)*
<p>Static device information.
<code>DeviceImplInfo</code> must not change for the entire lifetime of a device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceImplInfo.device_features">
<td><h3 id="DeviceImplInfo.device_features" class="add-link hide-from-toc">1</h3></td>
            <td><code>device_features</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Device features
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.tx_depth">
<td><h3 id="DeviceImplInfo.tx_depth" class="add-link hide-from-toc">2</h3></td>
            <td><code>tx_depth</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum depth of tx frames in device's outgoing queue.
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.rx_depth">
<td><h3 id="DeviceImplInfo.rx_depth" class="add-link hide-from-toc">3</h3></td>
            <td><code>rx_depth</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum number of rx frames in a device's incoming queue.
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.rx_threshold">
<td><h3 id="DeviceImplInfo.rx_threshold" class="add-link hide-from-toc">4</h3></td>
            <td><code>rx_threshold</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Rx depth threshold at which the device should be fed new rx buffers.</p>
<p>New buffer notifications from <a class='link' href='#NetworkDeviceIfc'>NetworkDeviceIfc</a> may be skipped while
the number of rx buffers held by the implementation is larger than
<code>rx_threshold</code>. It is invalid to provide a value larger than <code>rx_depth</code>.
<code>rx_threshold = rx_depth</code> is functionally equivalent to <code>rx_threshold = rx_depth - 1</code>.</p>
<p>A large value (close to <code>rx_depth</code>) may cause considerable CPU thrash
for small rx completion transaction sizes, while a small value may cause
the implementation to be starved of buffers. The typical choice of value
is <code>rx_depth / 2</code>.
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.max_buffer_parts">
<td><h3 id="DeviceImplInfo.max_buffer_parts" class="add-link hide-from-toc">5</h3></td>
            <td><code>max_buffer_parts</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Maximum virtual discontiguous buffer parts accepted by the device.</p>
<p>Devices that can't perform scatter-gather operations must set
<code>max_buffer_parts</code> to 1.</p>
<p>Must be in the range [1, <code>MAX_BUFFER_PARTS</code>].
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.max_buffer_length">
<td><h3 id="DeviceImplInfo.max_buffer_length" class="add-link hide-from-toc">6</h3></td>
            <td><code>max_buffer_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum total length of buffers. May be set to zero for no maximum.</p>
<p>Devices that do not support scatter-gather DMA may set this to a value
smaller than a page size to guarantee compatibility.
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.buffer_alignment">
<td><h3 id="DeviceImplInfo.buffer_alignment" class="add-link hide-from-toc">7</h3></td>
            <td><code>buffer_alignment</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Alignment requirement for buffers relative to the start of VMOs.</p>
<p>Must be greater than zero.
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.min_rx_buffer_length">
<td><h3 id="DeviceImplInfo.min_rx_buffer_length" class="add-link hide-from-toc">8</h3></td>
            <td><code>min_rx_buffer_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The minimum rx buffer length for correct operation, in bytes.
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.min_tx_buffer_length">
<td><h3 id="DeviceImplInfo.min_tx_buffer_length" class="add-link hide-from-toc">9</h3></td>
            <td><code>min_tx_buffer_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The minimum tx buffer length for correct operation, in bytes.</p>
<p>This length accounts only for the buffer's body, and should not account
for <code>tx_head_length</code> or <code>tx_tail_length</code>.
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.tx_head_length">
<td><h3 id="DeviceImplInfo.tx_head_length" class="add-link hide-from-toc">10</h3></td>
            <td><code>tx_head_length</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Number of bytes requested as header bytes on tx buffers.</p>
<p>If set to zero, tx buffers will never contain header space. Otherwise,
tx buffers will start at the beginning of the header space, and the
header region will be informed.
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.tx_tail_length">
<td><h3 id="DeviceImplInfo.tx_tail_length" class="add-link hide-from-toc">11</h3></td>
            <td><code>tx_tail_length</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Number of bytes requested as tail bytes on tx buffers.</p>
<p>If set to zero, tx buffers will never contain tail space. Otherwise, tx
buffers will end at the end of the tail space, and the tail region will
be informed.
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.rx_accel">
<td><h3 id="DeviceImplInfo.rx_accel" class="add-link hide-from-toc">12</h3></td>
            <td><code>rx_accel</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#RxAcceleration'>RxAcceleration</a>&gt;</code>
            </td>
            <td><p>Available Rx acceleration flags for this device, as defined in
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#RxAcceleration'>RxAcceleration</a>.</p>
<p><code>rx_accel</code> maps the <code>RX_ACCEL_*</code> flags in the frame descriptors with
semantic acceleration features described by <code>RxAcceleration</code>. Position
<code>n</code> of <code>rx_accel</code> conveys the meaning of the <code>RX_ACCEL_n</code> flag.
Required.</p>
</td>
        </tr>
        <tr id="DeviceImplInfo.tx_accel">
<td><h3 id="DeviceImplInfo.tx_accel" class="add-link hide-from-toc">13</h3></td>
            <td><code>tx_accel</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#TxAcceleration'>TxAcceleration</a>&gt;</code>
            </td>
            <td><p>Available tx acceleration flags for this device, as defined in
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#TxAcceleration'>TxAcceleration</a>.</p>
<p><code>tx_accel</code> maps the <code>TX_ACCEL_*</code> flags in the frame descriptors with
semantic acceleration features described by <code>TxAcceleration</code>. Position
<code>n</code> of <code>tx_accel</code> conveys the meaning of the <code>TX_ACCEL_n</code> flag.
Required.</p>
</td>
        </tr>
</table>

### Features  {#Features data-text="Features"}


*Defined in [fuchsia.hardware.network.driver/network-mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-mac.fidl;l=38)*
<p>Device features reported by <a class='link' href='#MacAddr.GetFeatures'>MacAddr.GetFeatures</a>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Features.multicast_filter_count">
<td><h3 id="Features.multicast_filter_count" class="add-link hide-from-toc">1</h3></td>
            <td><code>multicast_filter_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum number of multicast filtering entries available on this
device.</p>
<p>Implementations must set 0 if multicast filtering is not supported.
Values will always be saturated to <a class='link' href='#MAX_MAC_FILTER'>MAX_MAC_FILTER</a>.
Optional, interpreted as zero if absent.</p>
</td>
        </tr>
        <tr id="Features.supported_modes">
<td><h3 id="Features.supported_modes" class="add-link hide-from-toc">2</h3></td>
            <td><code>supported_modes</code></td>
            <td>
                <code><a class='link' href='#SupportedMacFilterMode'>SupportedMacFilterMode</a></code>
            </td>
            <td><p>The filtering operating modes supported by this device.</p>
<p>Bitfield of possible <a class='link' href='#SupportedMacFilterMode'>SupportedMacFilterMode</a> values that can be passed to
<a class='link' href='#MacAddr.SetMode'>MacAddr.SetMode</a>.</p>
</td>
        </tr>
</table>


## **UNIONS**

### FrameInfo [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FrameInfo data-text="FrameInfo"}
*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=145)*
<p>Extra frame sidecar metadata stored in <a class='link' href='#BufferMetadata'>BufferMetadata</a>.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FrameInfo.no_info">
<td><h3 id="FrameInfo.no_info" class="add-link hide-from-toc">1</h3></td>
            <td><code>no_info</code></td>
            <td>
                <code><a class='link' href='#NoInfo'>NoInfo</a></code>
            </td>
            <td><p>No extra frame metadata.</p>
</td>
        </tr>
</table>


## **BITS**

### SupportedMacFilterMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SupportedMacFilterMode data-text="SupportedMacFilterMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.network.driver/network-mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-mac.fidl;l=25)*
<p>Device MAC filtering modes supported.</p>
<p>The variants of this type should match
fuchsia.hardware.network.MacFilterMode.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SupportedMacFilterMode.MULTICAST_FILTER">
<td><h3 id="SupportedMacFilterMode.MULTICAST_FILTER" class="add-link hide-from-toc">MULTICAST_FILTER</h3></td>
            <td>1</td>
            <td><p>Device accepts only unicast frames addressed to its own unicast address,
or multicast frames that are part of the multicast address filter list.</p>
</td>
        </tr>
        <tr id="SupportedMacFilterMode.MULTICAST_PROMISCUOUS">
<td><h3 id="SupportedMacFilterMode.MULTICAST_PROMISCUOUS" class="add-link hide-from-toc">MULTICAST_PROMISCUOUS</h3></td>
            <td>2</td>
            <td><p>Device accepts unicast frames addressed to its own unicast address, or
any multicast frames.</p>
</td>
        </tr>
        <tr id="SupportedMacFilterMode.PROMISCUOUS">
<td><h3 id="SupportedMacFilterMode.PROMISCUOUS" class="add-link hide-from-toc">PROMISCUOUS</h3></td>
            <td>4</td>
            <td><p>Device accepts all frames.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="FEATURE_NO_AUTO_SNOOP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=91">FEATURE_NO_AUTO_SNOOP</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Disables automatic snooping for the device.</p>
<p>The generic NetworkDevice layer typically automatically copies all tx
traffic to any snooping clients. Devices may turn off that behavior by
setting the <code>FEATURE_NO_AUTO_SNOOP</code> flag.</p>
<p>Devices that disable auto-snooping SHOULD use the <a class='link' href='#NetworkDeviceIfc.Snoop'>NetworkDeviceIfc.Snoop</a>
interface method to expose any tx frames they receive.</p>
</td>
        </tr>
        <tr id="MAC_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-mac.fidl;l=10">MAC_SIZE</a></td>
                <td>
                    <code>6</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The length of an IEEE 802 MAC Address, in bytes.</p>
</td>
        </tr>
        <tr id="MAX_BUFFER_PARTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=97">MAX_BUFFER_PARTS</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of disjoint parts a buffer may have.</p>
</td>
        </tr>
        <tr id="MAX_MAC_FILTER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-mac.fidl;l=18">MAX_MAC_FILTER</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of multicast MAC addresses set to filter.</p>
</td>
        </tr>
        <tr id="MAX_RX_BUFFERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=324">MAX_RX_BUFFERS</a></td>
                <td>
                    <code>629</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of <code>RxBuffer</code> structs that could be sent in a single FIDL
message while staying within the maximum message size enforced by the
bindings.</p>
<p>At the time of writing, FIDL messages are limited to 65 KiB. In the current
FIDL wire format, the maximum size of an <code>RxBuffer</code> is 104 bytes, and the
fixed overhead of the <code>CompleteRx</code> and <code>Snoop</code> requests is 32 bytes (16 for
the FIDL message header + 16 for the vector), so we selected the maximum N
where 32 + N * 104 &lt;= 65 KiB.</p>
</td>
        </tr>
        <tr id="MAX_RX_SPACE_BUFFERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=548">MAX_RX_SPACE_BUFFERS</a></td>
                <td>
                    <code>2047</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of <code>RxSpaceBuffer</code> structs that could be sent in a single
FIDL message while staying within the maximum message size enforced by the
bindings.</p>
<p>At the time of writing, FIDL messages are limited to 65 KiB. In the current
FIDL wire format, the maximum size of an <code>RxSpaceBuffer</code> is 32 bytes, and
the fixed overhead of the <code>QueueRxSpace</code> request is 32 bytes (16 for the
FIDL message header + 16 for the vector), so we selected the maximum N where
32 + N * 32 &lt;= 65 KiB.</p>
</td>
        </tr>
        <tr id="MAX_TX_BUFFERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=537">MAX_TX_BUFFERS</a></td>
                <td>
                    <code>389</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of <code>TxBuffer</code> structs that could be sent in a single FIDL
message while staying within the maximum message size enforced by the
bindings.</p>
<p>At the time of writing, FIDL messages are limited to 65 KiB. In the current
FIDL wire format, the maximum size of a <code>TxBuffer</code> is 168 bytes, and the
fixed overhead of the <code>QueueTx</code> request is 32 bytes (16 for the FIDL message
header + 16 for the vector), so we selected the maximum N where
32 + N * 168 &lt;= 65 KiB.</p>
</td>
        </tr>
        <tr id="MAX_TX_RESULTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=313">MAX_TX_RESULTS</a></td>
                <td>
                    <code>8188</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of <code>TxResult</code> structs that could be sent in a single FIDL
message while staying within the maximum message size enforced by the
bindings.</p>
<p>At the time of writing, FIDL messages are limited to 65 KiB. In the current
FIDL wire format, the size of each <code>TxResult</code> is 8 bytes, and the fixed
overhead of the <code>CompleteTx</code> request is 32 bytes (16 for the FIDL message
header + 16 for the vector), so we selected the maximum N where
32 + N * 8 &lt;= 65 KiB.</p>
</td>
        </tr>
        <tr id="MAX_VMOS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=105">MAX_VMOS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The maximum number of concurrent shared VMOs that may exist.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BufferId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=119">BufferId</a></td>
            <td>
                <code>uint32</code></td>
            <td><p>Buffer identifier.</p>
<p>Rx space buffers and tx buffers are identified by these when exchanged
between interface and implementation.</p>
</td>
        </tr>
        <tr id="VmoId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=113">VmoId</a></td>
            <td>
                <code>uint8</code></td>
            <td><p>VMO identifier.</p>
<p>VMO identifiers are always in the range [0, <a class='link' href='#MAX_VMOS'>MAX_VMOS</a>).</p>
<p>VMO identifiers are reported to devices through
<a class='link' href='#NetworkDeviceImpl.PrepareVmo'>NetworkDeviceImpl.PrepareVmo</a>.</p>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.network.driver/network-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=692)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="network_device_impl">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.network.driver/network-device.fidl;l=693">network_device_impl</a></td>
            <td>
                <code>fuchsia.hardware.network.driver/NetworkDeviceImpl</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
