<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.spi

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=57)*


### OpenSession {#Controller.OpenSession}

<p>Opens a new session on the device.</p>
<p>At most one session is permitted at one time; the server end will be
closed with <code>ZX_ERR_ALREADY_BOUND</code> if a session already exists.</p>



#### Request {#Controller.OpenSession_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>session</code></td>
            <td>
                <code>server_end:<a class='link' href='#Device'>Device</a></code>
            </td>
        </tr>
</table>


## Device {#Device}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=13)*


### AssertCs {#Device.AssertCs}

<p>Assert CS for this device.
Returns ZX_ERR_NOT_SUPPORTED if there is more than one device on the bus.</p>



#### Request {#Device.AssertCs_Request}

&lt;EMPTY&gt;


#### Response {#Device.AssertCs_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>

### CanAssertCs {#Device.CanAssertCs}

<p>Returns true if the device can call |AssertCs()| and |DeassertCs()|.</p>



#### Request {#Device.CanAssertCs_Request}

&lt;EMPTY&gt;


#### Response {#Device.CanAssertCs_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>can</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>

### DeassertCs {#Device.DeassertCs}

<p>Deassert CS for this device.
Returns ZX_ERR_BAD_STATE if CS is already deasserted.
Returns ZX_ERR_NOT_SUPPORTED if there is more than one device on the bus.</p>



#### Request {#Device.DeassertCs_Request}

&lt;EMPTY&gt;


#### Response {#Device.DeassertCs_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
        <tr>
            <td><code>rx_buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.Exchange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoIo_Exchange_Result'>SharedVmoIo_Exchange_Result</a></code>
            </td>
        </tr>
</table>

### ExchangeVector {#Device.ExchangeVector}

<p>Full-duplex SPI transaction. Received data will exactly equal the length of the transmit
buffer.</p>



#### Request {#Device.ExchangeVector_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>txdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;:8196</code>
            </td>
        </tr>
</table>


#### Response {#Device.ExchangeVector_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
        <tr>
            <td><code>rxdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;:8196</code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Device.Receive_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoIo_Receive_Result'>SharedVmoIo_Receive_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Device.ReceiveVector_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:8196</code>
            </td>
        </tr>
</table>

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
        </tr>
        <tr>
            <td><code>vmo</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
            </td>
        </tr>
        <tr>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoRight'>SharedVmoRight</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.RegisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoRegister_RegisterVmo_Result'>SharedVmoRegister_RegisterVmo_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Device.Transmit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoIo_Transmit_Result'>SharedVmoIo_Transmit_Result</a></code>
            </td>
        </tr>
</table>

### TransmitVector {#Device.TransmitVector}

<p>Half-duplex transmit data to a SPI device; always transmits the entire buffer on success.</p>



#### Request {#Device.TransmitVector_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:8196</code>
            </td>
        </tr>
</table>


#### Response {#Device.TransmitVector_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Device.UnregisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoRegister_UnregisterVmo_Result'>SharedVmoRegister_UnregisterVmo_Result</a></code>
            </td>
        </tr>
</table>

## Test {#Test}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=75)*


### ConnectSpiLoopback {#Test.ConnectSpiLoopback}

<p>Opens a connection to a SPI device in loopback mode, to be used for testing.</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if debugging is not enabled in this build.</p>
<p>If the SPI implementation driver itself does not support loopback mode, this call will
succeed, but calls to the Device will fail with ZX_ERR_NOT_SUPPORTED instead.</p>



#### Request {#Test.ConnectSpiLoopback_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>server</code></td>
            <td>
                <code>server_end:<a class='link' href='#Device'>Device</a></code>
            </td>
        </tr>
</table>


#### Response {#Test.ConnectSpiLoopback_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Test_ConnectSpiLoopback_Result'>Test_ConnectSpiLoopback_Result</a></code>
            </td>
        </tr>
</table>

### Get {#Test.Get}




#### Request {#Test.Get_Request}

&lt;EMPTY&gt;


#### Response {#Test.Get_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.token/'>fuchsia.driver.token</a>/<a class='link' href='../fuchsia.driver.token/#NodeToken_Get_Result'>NodeToken_Get_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Test_ConnectSpiLoopback_Response  {#Test_ConnectSpiLoopback_Response data-text="Test_ConnectSpiLoopback_Response"}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=84)*

&lt;EMPTY&gt;




## **UNIONS**

### Test_ConnectSpiLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Test_ConnectSpiLoopback_Result data-text="Test_ConnectSpiLoopback_Result"}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=84)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Test_ConnectSpiLoopback_Result.response">
<td><h3 id="Test_ConnectSpiLoopback_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Test_ConnectSpiLoopback_Response'>Test_ConnectSpiLoopback_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Test_ConnectSpiLoopback_Result.err">
<td><h3 id="Test_ConnectSpiLoopback_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_TRANSFER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=11">MAX_TRANSFER_SIZE</a></td>
                <td>
                    <code>8196</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### ControllerService {#ControllerService data-text="ControllerService"}

*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=71)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=72">device</a></td>
            <td>
                <code>fuchsia.hardware.spi/Controller</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=67)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=68">device</a></td>
            <td>
                <code>fuchsia.hardware.spi/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### TestService {#TestService data-text="TestService"}

*Defined in [fuchsia.hardware.spi/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=89)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="test">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi/spi.fidl;l=90">test</a></td>
            <td>
                <code>fuchsia.hardware.spi/Test</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
