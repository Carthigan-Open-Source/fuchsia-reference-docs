<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.spiimpl



## **PROTOCOLS**

## SpiImpl {#SpiImpl}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.spiimpl/spi-impl.fidl;l=17)*

<p>Low-level protocol for spi drivers.</p>


### Exchange {#SpiImpl.Exchange}

<p>Perform a SPI bus transaction of the specified length. Either txdata or rxdata may be
NULL, in which case the transaction will be half-duplex in the appropriate direction.
Regardless, both vectors must have the same length.</p>


#### Request {#SpiImpl.Exchange_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>txdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#SpiImpl.Exchange_Response}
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

### ExchangeVmo {#SpiImpl.ExchangeVmo}



#### Request {#SpiImpl.ExchangeVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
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


#### Response {#SpiImpl.ExchangeVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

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
        </tr></table>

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
        </tr></table>


#### Response {#SpiImpl.LockBus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ReceiveVmo {#SpiImpl.ReceiveVmo}



#### Request {#SpiImpl.ReceiveVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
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


#### Response {#SpiImpl.ReceiveVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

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
        </tr><tr>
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
        </tr><tr>
            <td><code>rights</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#SpiImpl.RegisterVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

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
        </tr></table>



### TransmitVmo {#SpiImpl.TransmitVmo}



#### Request {#SpiImpl.TransmitVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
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


#### Response {#SpiImpl.TransmitVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#SpiImpl.UnlockBus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UnregisterVmo {#SpiImpl.UnregisterVmo}



#### Request {#SpiImpl.UnregisterVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>chip_select</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#SpiImpl.UnregisterVmo_Response}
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



## **STRUCTS**



## **ENUMS**

### SpiVmoRight [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SpiVmoRight}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.spiimpl/spi-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.spiimpl/spi-impl.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SpiVmoRight.READ">
            <td><code>READ</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SpiVmoRight.WRITE">
            <td><code>WRITE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>











