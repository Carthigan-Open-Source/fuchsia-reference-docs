<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.i2cimpl



## **PROTOCOLS**

## I2cImpl {#I2cImpl}
*Defined in [fuchsia.hardware.i2cimpl/i2c-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.i2cimpl/i2c-impl.fidl;l=21)*

<p>Low-level protocol for i2c drivers.</p>


### GetBusBase {#I2cImpl.GetBusBase}

<p>First bus ID that this I2cImpl controls, zero-indexed.</p>


#### Request {#I2cImpl.GetBusBase_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#I2cImpl.GetBusBase_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>base</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetBusCount {#I2cImpl.GetBusCount}

<p>Number of buses that this I2cImpl supports.</p>


#### Request {#I2cImpl.GetBusCount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#I2cImpl.GetBusCount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetMaxTransferSize {#I2cImpl.GetMaxTransferSize}



#### Request {#I2cImpl.GetMaxTransferSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bus_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#I2cImpl.GetMaxTransferSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### SetBitrate {#I2cImpl.SetBitrate}

<p>Sets the bitrate for the i2c bus in KHz units.</p>


#### Request {#I2cImpl.SetBitrate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bus_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>bitrate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#I2cImpl.SetBitrate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Transact {#I2cImpl.Transact}

<p>|Transact| assumes that all ops buf are not null.
|Transact| assumes that all ops length are not zero.
|Transact| assumes that at least the last op has stop set to true.</p>


#### Request {#I2cImpl.Transact_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bus_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>op</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#I2cImplOp'>I2cImplOp</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#I2cImpl.Transact_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### I2cImplOp  {#I2cImplOp data-text="I2cImplOp"}
*Defined in [fuchsia.hardware.i2cimpl/i2c-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.i2cimpl/i2c-impl.fidl;l=9)*

<p>See <code>Transact</code> below for usage.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="I2cImplOp.address">
            <td><code>address</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="I2cImplOp.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="I2cImplOp.is_read">
            <td><code>is_read</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="I2cImplOp.stop">
            <td><code>stop</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













