<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.spiimpl

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## SpiImpl {#SpiImpl}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=18)*
<p>Low-level protocol for spi drivers.</p>


### ExchangeVector {#SpiImpl.ExchangeVector}

<p>Full-duplex SPI transaction. Received data will exactly equal the length of the transmit
buffer.</p>



#### Request {#SpiImpl.ExchangeVector_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>txdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#SpiImpl.ExchangeVector_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_ExchangeVector_Result'>SpiImpl_ExchangeVector_Result</a></code>
            </td>
        </tr>
</table>

### ExchangeVmo {#SpiImpl.ExchangeVmo}




#### Request {#SpiImpl.ExchangeVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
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


#### Response {#SpiImpl.ExchangeVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_ExchangeVmo_Result'>SpiImpl_ExchangeVmo_Result</a></code>
            </td>
        </tr>
</table>

### GetChipSelectCount {#SpiImpl.GetChipSelectCount}

<p>Returns the number of chip select lines available or provided by the driver instance.
To be used as a limit on the acceptable values for the `chip_select' field in the Exchange()
and ExchangeVmo() methods.</p>



#### Request {#SpiImpl.GetChipSelectCount_Request}

&lt;EMPTY&gt;


#### Response {#SpiImpl.GetChipSelectCount_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>

### LockBus {#SpiImpl.LockBus}

<p>Lock the bus.</p>



#### Request {#SpiImpl.LockBus_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#SpiImpl.LockBus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_LockBus_Result'>SpiImpl_LockBus_Result</a></code>
            </td>
        </tr>
</table>

### ReceiveVector {#SpiImpl.ReceiveVector}

<p>Half-duplex receive data from a SPI device; always reads the full size requested.</p>



#### Request {#SpiImpl.ReceiveVector_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#SpiImpl.ReceiveVector_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_ReceiveVector_Result'>SpiImpl_ReceiveVector_Result</a></code>
            </td>
        </tr>
</table>

### ReceiveVmo {#SpiImpl.ReceiveVmo}




#### Request {#SpiImpl.ReceiveVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr>
</table>


#### Response {#SpiImpl.ReceiveVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_ReceiveVmo_Result'>SpiImpl_ReceiveVmo_Result</a></code>
            </td>
        </tr>
</table>

### RegisterVmo {#SpiImpl.RegisterVmo}

<p>rights is a bit field containing SpiVmoRight values, and determines the read/write
permissions used by the implementation when pinning or mapping the VMO.</p>



#### Request {#SpiImpl.RegisterVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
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


#### Response {#SpiImpl.RegisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_RegisterVmo_Result'>SpiImpl_RegisterVmo_Result</a></code>
            </td>
        </tr>
</table>

### ReleaseRegisteredVmos {#SpiImpl.ReleaseRegisteredVmos}

<p>Release all VMOs registered to this chip_select. Called by the core driver after the client
has disconnected and the VMOs are no longer needed.</p>



#### Request {#SpiImpl.ReleaseRegisteredVmos_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


### TransmitVector {#SpiImpl.TransmitVector}

<p>Half-duplex transmit data to a SPI device; always transmits the entire buffer on success.</p>



#### Request {#SpiImpl.TransmitVector_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#SpiImpl.TransmitVector_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_TransmitVector_Result'>SpiImpl_TransmitVector_Result</a></code>
            </td>
        </tr>
</table>

### TransmitVmo {#SpiImpl.TransmitVmo}




#### Request {#SpiImpl.TransmitVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sharedmemory/'>fuchsia.hardware.sharedmemory</a>/<a class='link' href='../fuchsia.hardware.sharedmemory/#SharedVmoBuffer'>SharedVmoBuffer</a></code>
            </td>
        </tr>
</table>


#### Response {#SpiImpl.TransmitVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_TransmitVmo_Result'>SpiImpl_TransmitVmo_Result</a></code>
            </td>
        </tr>
</table>

### UnlockBus {#SpiImpl.UnlockBus}

<p>Unlock the bus.</p>



#### Request {#SpiImpl.UnlockBus_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#SpiImpl.UnlockBus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_UnlockBus_Result'>SpiImpl_UnlockBus_Result</a></code>
            </td>
        </tr>
</table>

### UnregisterVmo {#SpiImpl.UnregisterVmo}




#### Request {#SpiImpl.UnregisterVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#SpiImpl.UnregisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_UnregisterVmo_Result'>SpiImpl_UnregisterVmo_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### SpiImpl_ExchangeVector_Response  {#SpiImpl_ExchangeVector_Response data-text="SpiImpl_ExchangeVector_Response"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=45)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SpiImpl_ExchangeVector_Response.rxdata">
            <td><code>rxdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SpiImpl_ExchangeVmo_Response  {#SpiImpl_ExchangeVmo_Response data-text="SpiImpl_ExchangeVmo_Response"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=95)*

&lt;EMPTY&gt;

### SpiImpl_LockBus_Response  {#SpiImpl_LockBus_Response data-text="SpiImpl_LockBus_Response"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=52)*

&lt;EMPTY&gt;

### SpiImpl_ReceiveVector_Response  {#SpiImpl_ReceiveVector_Response data-text="SpiImpl_ReceiveVector_Response"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=36)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SpiImpl_ReceiveVector_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SpiImpl_ReceiveVmo_Response  {#SpiImpl_ReceiveVmo_Response data-text="SpiImpl_ReceiveVmo_Response"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=89)*

&lt;EMPTY&gt;

### SpiImpl_RegisterVmo_Response  {#SpiImpl_RegisterVmo_Response data-text="SpiImpl_RegisterVmo_Response"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=66)*

&lt;EMPTY&gt;

### SpiImpl_TransmitVector_Response  {#SpiImpl_TransmitVector_Response data-text="SpiImpl_TransmitVector_Response"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=30)*

&lt;EMPTY&gt;

### SpiImpl_TransmitVmo_Response  {#SpiImpl_TransmitVmo_Response data-text="SpiImpl_TransmitVmo_Response"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=84)*

&lt;EMPTY&gt;

### SpiImpl_UnlockBus_Response  {#SpiImpl_UnlockBus_Response data-text="SpiImpl_UnlockBus_Response"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=57)*

&lt;EMPTY&gt;

### SpiImpl_UnregisterVmo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SpiImpl_UnregisterVmo_Response data-text="SpiImpl_UnregisterVmo_Response"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=71)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SpiImpl_UnregisterVmo_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### SpiImpl_ExchangeVector_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SpiImpl_ExchangeVector_Result data-text="SpiImpl_ExchangeVector_Result"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=45)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiImpl_ExchangeVector_Result.response">
<td><h3 id="SpiImpl_ExchangeVector_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_ExchangeVector_Response'>SpiImpl_ExchangeVector_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SpiImpl_ExchangeVector_Result.err">
<td><h3 id="SpiImpl_ExchangeVector_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SpiImpl_ExchangeVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SpiImpl_ExchangeVmo_Result data-text="SpiImpl_ExchangeVmo_Result"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=95)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiImpl_ExchangeVmo_Result.response">
<td><h3 id="SpiImpl_ExchangeVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_ExchangeVmo_Response'>SpiImpl_ExchangeVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SpiImpl_ExchangeVmo_Result.err">
<td><h3 id="SpiImpl_ExchangeVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SpiImpl_LockBus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SpiImpl_LockBus_Result data-text="SpiImpl_LockBus_Result"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=52)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiImpl_LockBus_Result.response">
<td><h3 id="SpiImpl_LockBus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_LockBus_Response'>SpiImpl_LockBus_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SpiImpl_LockBus_Result.err">
<td><h3 id="SpiImpl_LockBus_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SpiImpl_ReceiveVector_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SpiImpl_ReceiveVector_Result data-text="SpiImpl_ReceiveVector_Result"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=36)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiImpl_ReceiveVector_Result.response">
<td><h3 id="SpiImpl_ReceiveVector_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_ReceiveVector_Response'>SpiImpl_ReceiveVector_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SpiImpl_ReceiveVector_Result.err">
<td><h3 id="SpiImpl_ReceiveVector_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SpiImpl_ReceiveVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SpiImpl_ReceiveVmo_Result data-text="SpiImpl_ReceiveVmo_Result"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=89)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiImpl_ReceiveVmo_Result.response">
<td><h3 id="SpiImpl_ReceiveVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_ReceiveVmo_Response'>SpiImpl_ReceiveVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SpiImpl_ReceiveVmo_Result.err">
<td><h3 id="SpiImpl_ReceiveVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SpiImpl_RegisterVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SpiImpl_RegisterVmo_Result data-text="SpiImpl_RegisterVmo_Result"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=66)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiImpl_RegisterVmo_Result.response">
<td><h3 id="SpiImpl_RegisterVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_RegisterVmo_Response'>SpiImpl_RegisterVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SpiImpl_RegisterVmo_Result.err">
<td><h3 id="SpiImpl_RegisterVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SpiImpl_TransmitVector_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SpiImpl_TransmitVector_Result data-text="SpiImpl_TransmitVector_Result"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=30)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiImpl_TransmitVector_Result.response">
<td><h3 id="SpiImpl_TransmitVector_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_TransmitVector_Response'>SpiImpl_TransmitVector_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SpiImpl_TransmitVector_Result.err">
<td><h3 id="SpiImpl_TransmitVector_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SpiImpl_TransmitVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SpiImpl_TransmitVmo_Result data-text="SpiImpl_TransmitVmo_Result"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=84)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiImpl_TransmitVmo_Result.response">
<td><h3 id="SpiImpl_TransmitVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_TransmitVmo_Response'>SpiImpl_TransmitVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SpiImpl_TransmitVmo_Result.err">
<td><h3 id="SpiImpl_TransmitVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SpiImpl_UnlockBus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SpiImpl_UnlockBus_Result data-text="SpiImpl_UnlockBus_Result"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=57)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiImpl_UnlockBus_Result.response">
<td><h3 id="SpiImpl_UnlockBus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_UnlockBus_Response'>SpiImpl_UnlockBus_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SpiImpl_UnlockBus_Result.err">
<td><h3 id="SpiImpl_UnlockBus_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SpiImpl_UnregisterVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SpiImpl_UnregisterVmo_Result data-text="SpiImpl_UnregisterVmo_Result"}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=71)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiImpl_UnregisterVmo_Result.response">
<td><h3 id="SpiImpl_UnregisterVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SpiImpl_UnregisterVmo_Response'>SpiImpl_UnregisterVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SpiImpl_UnregisterVmo_Result.err">
<td><h3 id="SpiImpl_UnregisterVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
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
        <tr id="LOOPBACK_CHIP_SELECT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=13">LOOPBACK_CHIP_SELECT</a></td>
                <td>
                    <code>4294967295</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>If chip select is set to this value, the SPI driver should enable loopback mode for this
request.</p>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=98)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spiimpl/spi-impl.fidl;l=99">device</a></td>
            <td>
                <code>fuchsia.hardware.spiimpl/SpiImpl</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
