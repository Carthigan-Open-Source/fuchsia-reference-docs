<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.spi



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=49)*



### AssertCs {#Device.AssertCs}

<p>Assert CS for this device.
Returns ZX_ERR_NOT_SUPPORTED if there is more than one device on the bus.</p>


#### Request {#Device.AssertCs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.AssertCs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### CanAssertCs {#Device.CanAssertCs}

<p>Returns true if the device can call |AssertCs()| and |DeassertCs()|.</p>


#### Request {#Device.CanAssertCs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.CanAssertCs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>can</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### DeassertCs {#Device.DeassertCs}

<p>Deassert CS for this device.
Returns ZX_ERR_BAD_STATE if CS is already deasserted.
Returns ZX_ERR_NOT_SUPPORTED if there is more than one device on the bus.</p>


#### Request {#Device.DeassertCs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.DeassertCs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Exchange {#Device.Exchange}

<p>Simultaneously transmits and receives data. The size fields of tx_buffer and rx_buffer must
be the same.</p>


#### Request {#Device.Exchange_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>tx_buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr><tr>
            <td><code>rx_buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr></table>


#### Response {#Device.Exchange_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoIo_Exchange_Result'>SharedVmoIo_Exchange_Result</a></code>
            </td>
        </tr></table>

### ExchangeVector {#Device.ExchangeVector}

<p>Full-duplex SPI transaction. Received data will exactly equal the length of the transmit
buffer.</p>


#### Request {#Device.ExchangeVector_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
            </td>
        </tr></table>


#### Response {#Device.ExchangeVector_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>rxdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
            </td>
        </tr></table>

### Receive {#Device.Receive}

<p>Receives data from the device into buffer.</p>


#### Request {#Device.Receive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr></table>


#### Response {#Device.Receive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoIo_Receive_Result'>SharedVmoIo_Receive_Result</a></code>
            </td>
        </tr></table>

### ReceiveVector {#Device.ReceiveVector}

<p>Half-duplex receive data from a SPI device; always reads the full size requested.</p>


#### Request {#Device.ReceiveVector_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Device.ReceiveVector_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
            </td>
        </tr></table>

### RegisterVmo {#Device.RegisterVmo}

<p>Registers a VMO and transfers ownership to the driver.
vmo_id: The ID chosen by the client that will be used in operations on this VMO.
vmo: The handle, offset, and size of this VMO. IO operations on this VMO will be relative to
the offset and size specified here.
rights: A bit field of SharedVmoRight values indicating how this VMO may be used. Callers
should assume that the driver will map and/or pin the VMO using these rights.</p>


#### Request {#Device.RegisterVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
            </td>
        </tr><tr>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoRight'>SharedVmoRight</a></code>
            </td>
        </tr></table>


#### Response {#Device.RegisterVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoRegister_RegisterVmo_Result'>SharedVmoRegister_RegisterVmo_Result</a></code>
            </td>
        </tr></table>

### Transmit {#Device.Transmit}

<p>Sends the data in buffer to the device.</p>


#### Request {#Device.Transmit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr></table>


#### Response {#Device.Transmit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoIo_Transmit_Result'>SharedVmoIo_Transmit_Result</a></code>
            </td>
        </tr></table>

### TransmitVector {#Device.TransmitVector}

<p>Half-duplex transmit data to a SPI device; always transmits the entire buffer on success.</p>


#### Request {#Device.TransmitVector_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
            </td>
        </tr></table>


#### Response {#Device.TransmitVector_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UnregisterVmo {#Device.UnregisterVmo}

<p>Unmaps and/or unpins the VMO and returns the handle to the caller.</p>


#### Request {#Device.UnregisterVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Device.UnregisterVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoRegister_UnregisterVmo_Result'>SharedVmoRegister_UnregisterVmo_Result</a></code>
            </td>
        </tr></table>

## Spi {#Spi}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.spi/spi.fidl;l=10)*



### ConnectServer {#Spi.ConnectServer}

<p>Tells the SPI driver to start listening for fuchsia.hardware.spi messages on server.
See sdk/fidl/fuchsia.hardware.spi/spi.fidl.</p>


#### Request {#Spi.ConnectServer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Spi.ConnectServer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Exchange {#Spi.Exchange}

<p>Full-duplex SPI transaction. Received data will exactly equal the length of the transmit
buffer.</p>


#### Request {#Spi.Exchange_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#Spi.Exchange_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>rxdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### Receive {#Spi.Receive}

<p>Half-duplex receive data from a SPI device; always reads the full size requested.</p>


#### Request {#Spi.Receive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Spi.Receive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>rxdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### Transmit {#Spi.Transmit}

<p>Half-duplex transmit data to a SPI device; always transmits the entire buffer on success.</p>


#### Request {#Spi.Transmit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#Spi.Transmit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### SpiClockPhase [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SpiClockPhase}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=11)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SpiClockPhase.CLOCK_PHASE_FIRST">
            <td><code>CLOCK_PHASE_FIRST</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="SpiClockPhase.CLOCK_PHASE_SECOND">
            <td><code>CLOCK_PHASE_SECOND</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### SpiBusMetadata  {#SpiBusMetadata data-text="SpiBusMetadata"}


*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=45)*

<p>Passed to the spi driver in metadata as DEVICE_METADATA_SPI_CHANNELS.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SpiBusMetadata.channels">
            <td>1</td>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SpiChannel'>SpiChannel</a>&gt;[32]</code>
            </td>
            <td>
</td>
        </tr></table>

### SpiChannel  {#SpiChannel data-text="SpiChannel"}


*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=17)*

<p>Represents a single device on a SPI bus.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SpiChannel.bus_id">
            <td>1</td>
            <td><code>bus_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>ID of the bus that this device is on.</p>

</td>
        </tr><tr id="SpiChannel.cs">
            <td>2</td>
            <td><code>cs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Chip select number for the device.</p>

</td>
        </tr><tr id="SpiChannel.vid">
            <td>3</td>
            <td><code>vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Vendor ID. Used when binding via platform bus device IDs.</p>

</td>
        </tr><tr id="SpiChannel.pid">
            <td>4</td>
            <td><code>pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Product ID. Used when binding via platform bus device IDs.</p>

</td>
        </tr><tr id="SpiChannel.did">
            <td>5</td>
            <td><code>did</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Device ID. Used when binding via platform bus device IDs.</p>

</td>
        </tr><tr id="SpiChannel.cs_polarity_high">
            <td>6</td>
            <td><code>cs_polarity_high</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Chip select polarity: true == high, false == low.</p>

</td>
        </tr><tr id="SpiChannel.word_length_bits">
            <td>7</td>
            <td><code>word_length_bits</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Size in bits of a single word on the SPI bus.</p>

</td>
        </tr><tr id="SpiChannel.is_bus_controller">
            <td>8</td>
            <td><code>is_bus_controller</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Are we in charge of the bus?</p>

</td>
        </tr><tr id="SpiChannel.clock_polarity_high">
            <td>9</td>
            <td><code>clock_polarity_high</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Clock polarity. true == high, false == low.</p>

</td>
        </tr><tr id="SpiChannel.clock_phase">
            <td>10</td>
            <td><code>clock_phase</code></td>
            <td>
                <code><a class='link' href='#SpiClockPhase'>SpiClockPhase</a></code>
            </td>
            <td><p>Clock phase.</p>

</td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_SPI_CHANNEL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=10">MAX_SPI_CHANNEL</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_TRANSFER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=9">MAX_TRANSFER_SIZE</a></td>
            <td>
                    <code>8196</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



