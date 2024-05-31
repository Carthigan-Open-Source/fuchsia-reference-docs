<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.i2cimpl

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.i2cimpl/i2cimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=32)*
<p>Low-level protocol for i2c drivers.</p>


### GetMaxTransferSize {#Device.GetMaxTransferSize}




#### Request {#Device.GetMaxTransferSize_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetMaxTransferSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetMaxTransferSize_Result'>Device_GetMaxTransferSize_Result</a></code>
            </td>
        </tr>
</table>

### SetBitrate {#Device.SetBitrate}

<p>Sets the bitrate for the i2c bus in KHz units.</p>



#### Request {#Device.SetBitrate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>bitrate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetBitrate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetBitrate_Result'>Device_SetBitrate_Result</a></code>
            </td>
        </tr>
</table>

### Transact {#Device.Transact}

<p>|Transact| assumes that write ops write_data length are not zero.
|Transact| assumes that at least the last op has stop set to true.</p>
<p>For each read-transaction, there will be a corresponding ReadData
returned. Write-transactions produce no data result.</p>



#### Request {#Device.Transact_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>op</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#I2cImplOp'>I2cImplOp</a>&gt;[256]</code>
            </td>
        </tr>
</table>


#### Response {#Device.Transact_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Transact_Result'>Device_Transact_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_GetMaxTransferSize_Response  {#Device_GetMaxTransferSize_Response data-text="Device_GetMaxTransferSize_Response"}
*Defined in [fuchsia.hardware.i2cimpl/i2cimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=33)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetMaxTransferSize_Response.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_SetBitrate_Response  {#Device_SetBitrate_Response data-text="Device_SetBitrate_Response"}
*Defined in [fuchsia.hardware.i2cimpl/i2cimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=40)*

&lt;EMPTY&gt;

### Device_Transact_Response  {#Device_Transact_Response data-text="Device_Transact_Response"}
*Defined in [fuchsia.hardware.i2cimpl/i2cimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=49)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_Transact_Response.read">
            <td><code>read</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ReadData'>ReadData</a>&gt;[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### I2cImplOp  {#I2cImplOp data-text="I2cImplOp"}
*Defined in [fuchsia.hardware.i2cimpl/i2cimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=18)*
<p>See <code>Transact</code> below for usage.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="I2cImplOp.address">
            <td><code>address</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="I2cImplOp.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#I2cImplOpType'>I2cImplOpType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="I2cImplOp.stop">
            <td><code>stop</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ReadData  {#ReadData data-text="ReadData"}
*Defined in [fuchsia.hardware.i2cimpl/i2cimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=25)*
<p>The result of one read transaction.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ReadData.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32768]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### Device_GetMaxTransferSize_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetMaxTransferSize_Result data-text="Device_GetMaxTransferSize_Result"}
*Defined in [fuchsia.hardware.i2cimpl/i2cimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=33)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetMaxTransferSize_Result.response">
<td><h3 id="Device_GetMaxTransferSize_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetMaxTransferSize_Response'>Device_GetMaxTransferSize_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetMaxTransferSize_Result.err">
<td><h3 id="Device_GetMaxTransferSize_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetMaxTransferSize_Result.framework_err">
<td><h3 id="Device_GetMaxTransferSize_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetBitrate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetBitrate_Result data-text="Device_SetBitrate_Result"}
*Defined in [fuchsia.hardware.i2cimpl/i2cimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=40)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetBitrate_Result.response">
<td><h3 id="Device_SetBitrate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetBitrate_Response'>Device_SetBitrate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetBitrate_Result.err">
<td><h3 id="Device_SetBitrate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetBitrate_Result.framework_err">
<td><h3 id="Device_SetBitrate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Transact_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Transact_Result data-text="Device_Transact_Result"}
*Defined in [fuchsia.hardware.i2cimpl/i2cimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=49)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Transact_Result.response">
<td><h3 id="Device_Transact_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Transact_Response'>Device_Transact_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Transact_Result.err">
<td><h3 id="Device_Transact_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Transact_Result.framework_err">
<td><h3 id="Device_Transact_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### I2cImplOpType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#I2cImplOpType data-text="I2cImplOpType"}
*Defined in [fuchsia.hardware.i2cimpl/i2cimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=12)*
<p>If <code>read_size</code> is set: This is a read operation and <code>read_size</code> bytes will be read.
If <code>write_data</code> is set: This is a write operation and <code>write_data</code> will be written.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="I2cImplOpType.read_size">
<td><h3 id="I2cImplOpType.read_size" class="add-link hide-from-toc">1</h3></td>
            <td><code>read_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="I2cImplOpType.write_data">
<td><h3 id="I2cImplOpType.write_data" class="add-link hide-from-toc">2</h3></td>
            <td><code>write_data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32768]</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.i2cimpl/i2cimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=54)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2cimpl/i2cimpl.fidl;l=55">device</a></td>
            <td>
                <code>fuchsia.hardware.i2cimpl/Device</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
