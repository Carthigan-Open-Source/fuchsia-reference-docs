[TOC]

# fuchsia.hardware.spi


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#13)*


### Exchange {#fuchsia.hardware.spi/Device.Exchange}

<p>Full-duplex SPI transaction. Received data will exactly equal the length of the transmit
buffer.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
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
        </tr><tr>
            <td><code>rxdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
            </td>
        </tr></table>

### ExchangeNew {#fuchsia.hardware.spi/Device.ExchangeNew}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_ExchangeNew_Result'>Device_ExchangeNew_Result</a></code>
            </td>
        </tr></table>

### ExchangeVector {#fuchsia.hardware.spi/Device.ExchangeVector}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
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
        </tr><tr>
            <td><code>rxdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
            </td>
        </tr></table>

### ExchangeVmo {#fuchsia.hardware.spi/Device.ExchangeVmo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>tx_vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>tx_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>rx_vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>rx_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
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

### Receive {#fuchsia.hardware.spi/Device.Receive}

<p>Half-duplex receive data from a SPI device; always reads the full size requested.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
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
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
            </td>
        </tr></table>

### ReceiveNew {#fuchsia.hardware.spi/Device.ReceiveNew}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_ReceiveNew_Result'>Device_ReceiveNew_Result</a></code>
            </td>
        </tr></table>

### ReceiveVector {#fuchsia.hardware.spi/Device.ReceiveVector}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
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
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
            </td>
        </tr></table>

### ReceiveVmo {#fuchsia.hardware.spi/Device.ReceiveVmo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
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

### RegisterVmo {#fuchsia.hardware.spi/Device.RegisterVmo}


#### Request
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
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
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

### RegisterVmoNew {#fuchsia.hardware.spi/Device.RegisterVmoNew}

<p>See fuchsisa.hardware.sharedmemory.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterVmoNew_Result'>Device_RegisterVmoNew_Result</a></code>
            </td>
        </tr></table>

### Transmit {#fuchsia.hardware.spi/Device.Transmit}

<p>Half-duplex transmit data to a SPI device; always transmits the entire buffer on success.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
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

### TransmitNew {#fuchsia.hardware.spi/Device.TransmitNew}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_TransmitNew_Result'>Device_TransmitNew_Result</a></code>
            </td>
        </tr></table>

### TransmitVector {#fuchsia.hardware.spi/Device.TransmitVector}

<p>New names for the above methods.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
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

### TransmitVmo {#fuchsia.hardware.spi/Device.TransmitVmo}

<p>See Transmit(), Receive(), and Exchange() above.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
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

### UnregisterVmo {#fuchsia.hardware.spi/Device.UnregisterVmo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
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
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>

### UnregisterVmoNew {#fuchsia.hardware.spi/Device.UnregisterVmoNew}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_UnregisterVmoNew_Result'>Device_UnregisterVmoNew_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_ExchangeNew_Response {#Device_ExchangeNew_Response}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_ReceiveNew_Response {#Device_ReceiveNew_Response}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#47)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_RegisterVmoNew_Response {#Device_RegisterVmoNew_Response}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#43)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_TransmitNew_Response {#Device_TransmitNew_Response}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#46)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_UnregisterVmoNew_Response {#Device_UnregisterVmoNew_Response}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_UnregisterVmoNew_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Device_ExchangeNew_Result {#Device_ExchangeNew_Result}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#49)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_ExchangeNew_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ExchangeNew_Response'>Device_ExchangeNew_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_ExchangeNew_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_ReceiveNew_Result {#Device_ReceiveNew_Result}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#47)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_ReceiveNew_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReceiveNew_Response'>Device_ReceiveNew_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_ReceiveNew_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_RegisterVmoNew_Result {#Device_RegisterVmoNew_Result}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#43)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_RegisterVmoNew_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterVmoNew_Response'>Device_RegisterVmoNew_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_RegisterVmoNew_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_TransmitNew_Result {#Device_TransmitNew_Result}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#46)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_TransmitNew_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_TransmitNew_Response'>Device_TransmitNew_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_TransmitNew_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_UnregisterVmoNew_Result {#Device_UnregisterVmoNew_Result}
*Defined in [fuchsia.hardware.spi/spi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#44)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_UnregisterVmoNew_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_UnregisterVmoNew_Response'>Device_UnregisterVmoNew_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_UnregisterVmoNew_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_TRANSFER_SIZE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.spi/spi.fidl#11">MAX_TRANSFER_SIZE</a></td>
            <td>
                    <code>8196</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



