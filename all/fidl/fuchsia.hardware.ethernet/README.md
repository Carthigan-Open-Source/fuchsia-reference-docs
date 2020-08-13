[TOC]

# fuchsia.hardware.ethernet


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#96)*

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

### ConfigMulticastAddMac {#fuchsia.hardware.ethernet/Device.ConfigMulticastAddMac}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#MacAddress'>MacAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigMulticastDeleteMac {#fuchsia.hardware.ethernet/Device.ConfigMulticastDeleteMac}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#MacAddress'>MacAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigMulticastSetPromiscuousMode {#fuchsia.hardware.ethernet/Device.ConfigMulticastSetPromiscuousMode}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigMulticastTestFilter {#fuchsia.hardware.ethernet/Device.ConfigMulticastTestFilter}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DumpRegisters {#fuchsia.hardware.ethernet/Device.DumpRegisters}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetFifos {#fuchsia.hardware.ethernet/Device.GetFifos}

<p>Obtain a pair of fifos for queueing tx and rx operations</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### GetInfo {#fuchsia.hardware.ethernet/Device.GetInfo}

<p>Obtain information about device</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#Info'>Info</a></code>
            </td>
        </tr></table>

### GetStatus {#fuchsia.hardware.ethernet/Device.GetStatus}

<p>Obtain the device status bits
When these change, the signal SIGNAL_STATUS is asserted on the rx fifo.
When these are read, the signal is deasserted.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_status</code></td>
            <td>
                <code><a class='link' href='#DeviceStatus'>DeviceStatus</a></code>
            </td>
        </tr></table>

### ListenStart {#fuchsia.hardware.ethernet/Device.ListenStart}

<p>Start listening to the packets that we're transmitting
as well as the packets we're receiving.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ListenStop {#fuchsia.hardware.ethernet/Device.ListenStop}

<p>Stop listening to the packets that we're transmitting.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetClientName {#fuchsia.hardware.ethernet/Device.SetClientName}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[16]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetIOBuffer {#fuchsia.hardware.ethernet/Device.SetIOBuffer}

<p>Set the IO Buffer that will provide the data buffers for tx and rx operations</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetPromiscuousMode {#fuchsia.hardware.ethernet/Device.SetPromiscuousMode}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Start {#fuchsia.hardware.ethernet/Device.Start}

<p>Start transferring packets
Start will not succeed (ZX_ERR_BAD_STATE) until the fifos have been
obtained and an io buffer vmo has been registered.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Stop {#fuchsia.hardware.ethernet/Device.Stop}

<p>Stop transferring packets</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### Fifos {#Fifos}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#47)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>rx</code></td>
            <td>
                <code>handle&lt;fifo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>tx</code></td>
            <td>
                <code>handle&lt;fifo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>rx_depth</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>tx_depth</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Info {#Info}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='#Features'>Features</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>mtu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='#MacAddress'>MacAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MacAddress {#MacAddress}
*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>octets</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>









## **BITS**

### DeviceStatus {#DeviceStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#62)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>ONLINE</td>
            <td>1</td>
            <td></td>
        </tr></table>

### Features {#Features}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.ethernet/ethernet.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#15)*

<p>Features distinguishes between NICs with different features.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>WLAN</td>
            <td>1</td>
            <td></td>
        </tr><tr>
            <td>SYNTHETIC</td>
            <td>2</td>
            <td></td>
        </tr><tr>
            <td>LOOPBACK</td>
            <td>4</td>
            <td></td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="INFO_FEATURE_LOOPBACK">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#37">INFO_FEATURE_LOOPBACK</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="INFO_FEATURE_SYNTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#36">INFO_FEATURE_SYNTH</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="INFO_FEATURE_WLAN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#35">INFO_FEATURE_WLAN</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_CLIENT_NAME_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#67">MAX_CLIENT_NAME_LEN</a></td>
            <td>
                    <code>15</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Max client name length</p>
</td>
        </tr>
    <tr id="SET_CLIENT_NAME_MAX_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#71">SET_CLIENT_NAME_MAX_LEN</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>For compatibility with a past revision, allow one extra byte for an optional
null-terminator.</p>
</td>
        </tr>
    <tr id="SIGNAL_STATUS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.ethernet/ethernet.fidl#60">SIGNAL_STATUS</a></td>
            <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that is asserted on the RX fifo whenever the Device has a status
change.  This is ZX_USER_SIGNAL_0.</p>
</td>
        </tr>
    
</table>



