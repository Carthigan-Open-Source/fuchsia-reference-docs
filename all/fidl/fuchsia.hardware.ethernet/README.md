<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.ethernet



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl;l=77)*

<p>Operation</p>
<p>Packets are transmitted by writing data into the IO buffer and writing
a FifoEntry referencing that data (offset + length) into the tx fifo.
When the driver is done accessing the data, a FifoEntry with the same
cookie value (opaque to the driver) will be readable from the tx fifo.</p>
<p>Packets are received by writing a FifoEntry referencing an available
buffer (offset + length) in the IO buffer.  When a packet is received,
a FifoEntry with the same cookie value (opaque to the driver) will be
readable from the rx fifo.  The offset field will be the same as was
sent.  The length field will reflect the actual size of the received
packet.  The flags field will indicate success or a specific failure
condition.</p>
<p>IMPORTANT: The driver <em>will not</em> buffer response messages.  It is the
client's responsibility to ensure that there is space in the reply side
of each fifo for each outstanding tx or rx request.  The fifo sizes
are returned along with the fifo handles from GetFifos().</p>
<p>See //zircon/system/public/zircon/device/ethernet.h for fifo entry layout
and request / response message bits.</p>


### ConfigMulticastAddMac {#Device.ConfigMulticastAddMac}



#### Request {#Device.ConfigMulticastAddMac_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#MacAddress'>MacAddress</a></code>
            </td>
        </tr></table>


#### Response {#Device.ConfigMulticastAddMac_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigMulticastDeleteMac {#Device.ConfigMulticastDeleteMac}



#### Request {#Device.ConfigMulticastDeleteMac_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#MacAddress'>MacAddress</a></code>
            </td>
        </tr></table>


#### Response {#Device.ConfigMulticastDeleteMac_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigMulticastSetPromiscuousMode {#Device.ConfigMulticastSetPromiscuousMode}



#### Request {#Device.ConfigMulticastSetPromiscuousMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Device.ConfigMulticastSetPromiscuousMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigMulticastTestFilter {#Device.ConfigMulticastTestFilter}



#### Request {#Device.ConfigMulticastTestFilter_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.ConfigMulticastTestFilter_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DumpRegisters {#Device.DumpRegisters}



#### Request {#Device.DumpRegisters_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.DumpRegisters_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetFifos {#Device.GetFifos}

<p>Obtain a pair of fifos for queueing tx and rx operations</p>


#### Request {#Device.GetFifos_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetFifos_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#Fifos'>Fifos</a>?</code>
            </td>
        </tr></table>

### GetInfo {#Device.GetInfo}

<p>Obtain information about device</p>


#### Request {#Device.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#Info'>Info</a></code>
            </td>
        </tr></table>

### GetStatus {#Device.GetStatus}

<p>Obtain the device status bits
When these change, the signal SIGNAL_STATUS is asserted on the rx fifo.
When these are read, the signal is deasserted.</p>


#### Request {#Device.GetStatus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetStatus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_status</code></td>
            <td>
                <code><a class='link' href='#DeviceStatus'>DeviceStatus</a></code>
            </td>
        </tr></table>

### ListenStart {#Device.ListenStart}

<p>Start listening to the packets that we're transmitting
as well as the packets we're receiving.</p>


#### Request {#Device.ListenStart_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.ListenStart_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ListenStop {#Device.ListenStop}

<p>Stop listening to the packets that we're transmitting.</p>


#### Request {#Device.ListenStop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.ListenStop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetClientName {#Device.SetClientName}



#### Request {#Device.SetClientName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[16]</code>
            </td>
        </tr></table>


#### Response {#Device.SetClientName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetIOBuffer {#Device.SetIOBuffer}

<p>Set the IO Buffer that will provide the data buffers for tx and rx operations</p>


#### Request {#Device.SetIOBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#Device.SetIOBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetPromiscuousMode {#Device.SetPromiscuousMode}



#### Request {#Device.SetPromiscuousMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Device.SetPromiscuousMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Start {#Device.Start}

<p>Start transferring packets
Start will not succeed (ZX_ERR_BAD_STATE) until the fifos have been
obtained and an io buffer vmo has been registered.</p>


#### Request {#Device.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Stop {#Device.Stop}

<p>Stop transferring packets</p>


#### Request {#Device.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## EthernetIfc {#EthernetIfc}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=57)*



### Recv {#EthernetIfc.Recv}



#### Request {#EthernetIfc.Recv_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#EthernetIfc.Recv_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Status {#EthernetIfc.Status}

<p>Value with bits set from the |ETHERNET_STATUS_*| flags</p>


#### Request {#EthernetIfc.Status_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#EthernetIfc.Status_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## EthernetImpl {#EthernetImpl}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=105)*

<p>The ethernet midlayer will never call ethermac_protocol
methods from multiple threads simultaneously, but it
can call send() methods at the same time as non-send
methods.</p>


### GetBti {#EthernetImpl.GetBti}

<p>Get the BTI handle (needed to pin DMA memory) for this device.
This method is only valid on devices that advertise ETHERNET_FEATURE_DMA
The caller takes ownership of the BTI handle.</p>


#### Request {#EthernetImpl.GetBti_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#EthernetImpl.GetBti_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bti</code></td>
            <td>
                <code>handle&lt;bti&gt;</code>
            </td>
        </tr></table>

### Query {#EthernetImpl.Query}

<p>Obtain information about the ethermac device and supported features
Safe to call at any time.</p>


#### Request {#EthernetImpl.Query_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#EthernetImpl.Query_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#EthernetInfo'>EthernetInfo</a></code>
            </td>
        </tr></table>

### QueueTx {#EthernetImpl.QueueTx}

<p>Request transmission of the packet in netbuf. The driver takes ownership of the netbuf and
must call the completion callback passed in to return it once the enqueue is complete.
The callback may be used to return the packet before transmission itself completes, and may
called from within the queue_tx() implementation itself.</p>
<p>|QueueTx| may be called at any time after start() is called including from multiple threads
simultaneously.</p>
<p>Return status indicates queue state:
ZX_OK: Packet has been enqueued.
Other: Packet could not be enqueued.
Upon a return of ZX_OK, the packet has been enqueued, but no information is returned as to
the completion state of the transmission itself.</p>


#### Request {#EthernetImpl.QueueTx_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>netbuf</code></td>
            <td>
                <code><a class='link' href='#EthernetNetbuf'>EthernetNetbuf</a></code>
            </td>
        </tr></table>


#### Response {#EthernetImpl.QueueTx_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>netbuf</code></td>
            <td>
                <code><a class='link' href='#EthernetNetbuf'>EthernetNetbuf</a></code>
            </td>
        </tr></table>

### SetParam {#EthernetImpl.SetParam}

<p>Request a settings change for the driver. Return status indicates disposition:
ZX_OK: Request has been handled.
ZX_ERR_NOT_SUPPORTED: Driver does not support this setting.
Other: Error trying to support this request.</p>
<p>|value| and |data| usage are defined for each |param|; see comments above.</p>
<p>set_param() may be called at any time after start() is called including from multiple threads
simultaneously.</p>


#### Request {#EthernetImpl.SetParam_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>param</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#EthernetImpl.SetParam_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Start {#EthernetImpl.Start}

<p>Start ethermac running with ifc_virt
Callbacks on ifc may be invoked from now until stop() is called</p>


#### Request {#EthernetImpl.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ifc</code></td>
            <td>
                <code><a class='link' href='#EthernetIfc'>EthernetIfc</a></code>
            </td>
        </tr></table>


#### Response {#EthernetImpl.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Stop {#EthernetImpl.Stop}

<p>Shut down a running ethermac
Safe to call if the ethermac is already stopped.</p>


#### Request {#EthernetImpl.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#EthernetImpl.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### EthDevMetadata  {#EthDevMetadata data-text="EthDevMetadata"}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=70)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EthDevMetadata.vid">
            <td><code>vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EthDevMetadata.pid">
            <td><code>pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EthDevMetadata.did">
            <td><code>did</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### EthernetInfo  {#EthernetInfo data-text="EthernetInfo"}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=34)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EthernetInfo.features">
            <td><code>features</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EthernetInfo.mtu">
            <td><code>mtu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EthernetInfo.mac">
            <td><code>mac</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EthernetInfo.reserved0">
            <td><code>reserved0</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EthernetInfo.netbuf_size">
            <td><code>netbuf_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EthernetInfo.reserved1">
            <td><code>reserved1</code></td>
            <td>
                <code>uint32[2]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### EthernetNetbuf  {#EthernetNetbuf data-text="EthernetNetbuf"}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=45)*

<p>Note that this struct may have a private section encoded after it. Allocator much call parent
device's |Query| to get the correct size.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EthernetNetbuf.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Provided by the generic ethernet driver.</p>

</td>
            <td>No default</td>
        </tr><tr id="EthernetNetbuf.phys">
            <td><code>phys</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#paddr'>paddr</a></code>
            </td>
            <td><p>Only used if ETHERNET_FEATURE_DMA is available.</p>

</td>
            <td>No default</td>
        </tr><tr id="EthernetNetbuf.reserved">
            <td><code>reserved</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EthernetNetbuf.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Fifos [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Fifos data-text="Fifos"}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl;l=28)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Fifos.rx">
            <td><code>rx</code></td>
            <td>
                <code>handle&lt;fifo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Fifos.tx">
            <td><code>tx</code></td>
            <td>
                <code>handle&lt;fifo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Fifos.rx_depth">
            <td><code>rx_depth</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Fifos.tx_depth">
            <td><code>tx_depth</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Info  {#Info data-text="Info"}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl;l=21)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Info.features">
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='#Features'>Features</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.mtu">
            <td><code>mtu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.mac">
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='#MacAddress'>MacAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MacAddress  {#MacAddress data-text="MacAddress"}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MacAddress.octets">
            <td><code>octets</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### EthernetFeature [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EthernetFeature}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=26)*

<p>The ethernet interface supports both synchronous and asynchronous transmissions using the
proto-&gt;queue_tx() and ifc-&gt;complete_tx() methods.</p>
<p>Receive operations are supported with the ifc-&gt;recv() interface.</p>
<p>The FEATURE_WLAN flag indicates a device that supports wlan operations.</p>
<p>The FEATURE_SYNTH flag indicates a device that is not backed by hardware.</p>
<p>The FEATURE_DMA flag indicates that the device can copy the buffer data using DMA and will ensure
that physical addresses are provided in netbufs.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EthernetFeature.WLAN">
            <td><code>WLAN</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="EthernetFeature.SYNTH">
            <td><code>SYNTH</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="EthernetFeature.DMA">
            <td><code>DMA</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>







## **BITS**

### DeviceStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DeviceStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl;l=43)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DeviceStatus.ONLINE">
            <td>ONLINE</td>
            <td>1</td>
            <td>
</td>
        </tr></table>

### Features [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Features}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl;l=14)*

<p>Features distinguishes between NICs with different features.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Features.WLAN">
            <td>WLAN</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="Features.SYNTHETIC">
            <td>SYNTHETIC</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="Features.LOOPBACK">
            <td>LOOPBACK</td>
            <td>4</td>
            <td>
</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="ETHERNET_MULTICAST_FILTER_OVERFLOW">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=90">ETHERNET_MULTICAST_FILTER_OVERFLOW</a></td>
            <td>
                    <code>-1</code>
                </td>
                <td><code>int32</code></td>
            <td>
</td>
        </tr>
    <tr id="ETHERNET_SETPARAM_DUMP_REGS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=97">ETHERNET_SETPARAM_DUMP_REGS</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="ETHERNET_SETPARAM_MULTICAST_FILTER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=95">ETHERNET_SETPARAM_MULTICAST_FILTER</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>|value| is number of addresses, or ETHERNET_MULTICAST_FILTER_OVERFLOW for &quot;too many to count.&quot;
|data| is |value|*6 bytes of MAC addresses. Caller retains ownership.
If |value| is _OVERFLOW, |data| is ignored.</p>

</td>
        </tr>
    <tr id="ETHERNET_SETPARAM_MULTICAST_PROMISC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=88">ETHERNET_SETPARAM_MULTICAST_PROMISC</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>|value| is bool. |data| is unused.</p>

</td>
        </tr>
    <tr id="ETHERNET_SETPARAM_PROMISC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=85">ETHERNET_SETPARAM_PROMISC</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>SETPARAM_ values identify the parameter to set. Each call to set_param()
takes an int32_t |value| and uint8_t* |data| which have meaning specific to
the parameter being set.</p>
<p>|value| is bool. |data| is unused.</p>

</td>
        </tr>
    <tr id="ETHERNET_STATUS_ONLINE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=32">ETHERNET_STATUS_ONLINE</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="ETHERNET_TX_OPT_MORE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=78">ETHERNET_TX_OPT_MORE</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Indicates that additional data is available to be sent after this call finishes. Allows an ethernet
driver to batch tx to hardware if possible.</p>

</td>
        </tr>
    <tr id="ETH_FRAME_MAX_HDR_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=10">ETH_FRAME_MAX_HDR_SIZE</a></td>
            <td>
                    <code>18</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="ETH_FRAME_MAX_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=11">ETH_FRAME_MAX_SIZE</a></td>
            <td>
                    <code>1518</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="ETH_MAC_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=8">ETH_MAC_SIZE</a></td>
            <td>
                    <code>6</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="ETH_MTU_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet/ethernet.fidl;l=9">ETH_MTU_SIZE</a></td>
            <td>
                    <code>1500</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_CLIENT_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl;l=48">MAX_CLIENT_NAME_LEN</a></td>
            <td>
                    <code>15</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Max client name length</p>

</td>
        </tr>
    <tr id="SET_CLIENT_NAME_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl;l=52">SET_CLIENT_NAME_MAX_LEN</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>For compatibility with a past revision, allow one extra byte for an optional
null-terminator.</p>

</td>
        </tr>
    <tr id="SIGNAL_STATUS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl;l=41">SIGNAL_STATUS</a></td>
            <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that is asserted on the RX fifo whenever the Device has a status
change.  This is ZX_USER_SIGNAL_0.</p>

</td>
        </tr>
    
</table>



