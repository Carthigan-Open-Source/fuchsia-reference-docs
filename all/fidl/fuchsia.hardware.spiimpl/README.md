[TOC]

# fuchsia.hardware.spiimpl


## **PROTOCOLS**

## SpiImpl {#SpiImpl}
*Defined in [fuchsia.hardware.spiimpl/spi-impl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.spiimpl/spi-impl.banjo;l=17)*

<p>Low-level protocol for spi drivers.</p>

### Exchange {#fuchsia.hardware.spiimpl/SpiImpl.Exchange}

<p>Perform a SPI bus transaction of the specified length. Either txdata or rxdata may be
NULL, in which case the transaction will be half-duplex in the appropriate direction.
Regardless, both vectors must have the same length.</p>

#### Request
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
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### ExchangeVmo {#fuchsia.hardware.spiimpl/SpiImpl.ExchangeVmo}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetChipSelectCount {#fuchsia.hardware.spiimpl/SpiImpl.GetChipSelectCount}

<p>Returns the number of chip select lines available or provided by the driver instance.
To be used as a limit on the acceptable values for the `chip_select' field in the Exchange()
and ExchangeVmo() methods.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### ReceiveVmo {#fuchsia.hardware.spiimpl/SpiImpl.ReceiveVmo}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RegisterVmo {#fuchsia.hardware.spiimpl/SpiImpl.RegisterVmo}

<p>rights is a bit field containing SpiVmoRight values, and determines the read/write
permissions used by the implementation when pinning or mapping the VMO.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### TransmitVmo {#fuchsia.hardware.spiimpl/SpiImpl.TransmitVmo}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UnregisterVmo {#fuchsia.hardware.spiimpl/SpiImpl.UnregisterVmo}


#### Request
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



## **STRUCTS**



## **ENUMS**

### SpiVmoRight {#SpiVmoRight}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.spiimpl/spi-impl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.spiimpl/spi-impl.banjo;l=10)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SpiVmoRight.READ">
            <td><code>READ</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="SpiVmoRight.WRITE">
            <td><code>WRITE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>











