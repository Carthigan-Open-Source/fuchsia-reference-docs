<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.serialimpl

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=40)*


### CancelAll {#Device.CancelAll}

<p>Immediately cancels all outstanding asynchronous I/O</p>



#### Request {#Device.CancelAll_Request}

&lt;EMPTY&gt;


#### Response {#Device.CancelAll_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_CancelAll_Result'>Device_CancelAll_Result</a></code>
            </td>
        </tr>
</table>

### Config {#Device.Config}

<p>Configures the given serial port.
Values of <code>flags</code> are defined in the constants above.</p>
<ul>
<li>error one of the following values:</li>
<li>
<pre><code>`ZX_ERR_IO_NOT_PRESENT`: The serial controller is in a low-power state or is
</code></pre>
</li>
<li>
<pre><code>                         transitioning to a low-power state.
</code></pre>
</li>
<li>
<pre><code>Other values may be returned for driver- or device-specific errors.
</code></pre>
</li>
</ul>



#### Request {#Device.Config_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>baud_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.Config_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Config_Result'>Device_Config_Result</a></code>
            </td>
        </tr>
</table>

### Enable {#Device.Enable}

<p>Enable or disable the device.
If already enabled and <code>enable</code> is true, this is a no-op and returns successfully.
If already disabled and <code>enable</code> is false, this is a no-op and returns successfully.</p>
<ul>
<li>request <code>enable</code> true to enable the device, or false to disable it.</li>
</ul>
<ul>
<li>error one of the following values:</li>
<li>
<pre><code>`ZX_ERR_BAD_STATE`: `enable` was false, and a `Read()` or `Write()` call was pending.
</code></pre>
</li>
<li>
<pre><code>`ZX_ERR_IO_NOT_PRESENT`: The serial controller is in a low-power state or is
</code></pre>
</li>
<li>
<pre><code>                         transitioning to a low-power state.
</code></pre>
</li>
</ul>



#### Request {#Device.Enable_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Device.Enable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Enable_Result'>Device_Enable_Result</a></code>
            </td>
        </tr>
</table>

### GetInfo {#Device.GetInfo}




#### Request {#Device.GetInfo_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetInfo_Result'>Device_GetInfo_Result</a></code>
            </td>
        </tr>
</table>

### Read {#Device.Read}

<p>Perform a read operation. Returns immediately if data has been received since the last call;
otherwise the request is completed the next time data is received (clients can use the
hanging-get pattern to be notified of new data).</p>
<ul>
<li>response <code>data</code> the bytes read from the device.</li>
</ul>
<ul>
<li>error one of the following values:</li>
<li>
<pre><code>`ZX_ERR_BAD_STATE`: The device was not enabled.
</code></pre>
</li>
<li>
<pre><code>`ZX_ERR_CANCELED`: The call was canceled by `CancelAll()`.
</code></pre>
</li>
<li>
<pre><code>`ZX_ERR_ALREADY_BOUND`: Another `Read()` call was already pending.
</code></pre>
</li>
<li>
<pre><code>`ZX_ERR_IO_NOT_PRESENT`: The serial controller is in a low-power state or is
</code></pre>
</li>
<li>
<pre><code>                         transitioning to a low-power state.
</code></pre>
</li>
<li>
<pre><code>Other values may be returned for driver- or device-specific errors.
</code></pre>
</li>
</ul>



#### Request {#Device.Read_Request}

&lt;EMPTY&gt;


#### Response {#Device.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Read_Result'>Device_Read_Result</a></code>
            </td>
        </tr>
</table>

### Write {#Device.Write}

<p>Perform a write operation. Returns when all bytes have been written, or when an error is
encountered.</p>
<ul>
<li>request <code>data</code> the bytes to write to the device.</li>
</ul>
<ul>
<li>error one of the following values:</li>
<li>
<pre><code>`ZX_ERR_BAD_STATE`: The device was not enabled.
</code></pre>
</li>
<li>
<pre><code>`ZX_ERR_CANCELED`: The call was canceled by `CancelAll()`.
</code></pre>
</li>
<li>
<pre><code>`ZX_ERR_ALREADY_BOUND`: Another `Write()` call was already pending.
</code></pre>
</li>
<li>
<pre><code>`ZX_ERR_IO_NOT_PRESENT`: The serial controller is in a low-power state or is
</code></pre>
</li>
<li>
<pre><code>                         transitioning to a low-power state.
</code></pre>
</li>
<li>
<pre><code>Other values may be returned for driver- or device-specific errors.
</code></pre>
</li>
</ul>



#### Request {#Device.Write_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Device.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Write_Result'>Device_Write_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_CancelAll_Response  {#Device_CancelAll_Response data-text="Device_CancelAll_Response"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=102)*

&lt;EMPTY&gt;

### Device_Config_Response  {#Device_Config_Response data-text="Device_Config_Response"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=55)*

&lt;EMPTY&gt;

### Device_Enable_Response  {#Device_Enable_Response data-text="Device_Enable_Response"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=68)*

&lt;EMPTY&gt;

### Device_GetInfo_Response  {#Device_GetInfo_Response data-text="Device_GetInfo_Response"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=41)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.serial/'>fuchsia.hardware.serial</a>/<a class='link' href='../fuchsia.hardware.serial/#SerialPortInfo'>SerialPortInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_Read_Response  {#Device_Read_Response data-text="Device_Read_Response"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=82)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_Read_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_Write_Response  {#Device_Write_Response data-text="Device_Write_Response"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=99)*

&lt;EMPTY&gt;




## **UNIONS**

### Device_CancelAll_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_CancelAll_Result data-text="Device_CancelAll_Result"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=102)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_CancelAll_Result.response">
<td><h3 id="Device_CancelAll_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_CancelAll_Response'>Device_CancelAll_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_CancelAll_Result.framework_err">
<td><h3 id="Device_CancelAll_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Config_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Config_Result data-text="Device_Config_Result"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=55)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Config_Result.response">
<td><h3 id="Device_Config_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Config_Response'>Device_Config_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Config_Result.err">
<td><h3 id="Device_Config_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Config_Result.framework_err">
<td><h3 id="Device_Config_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Enable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Enable_Result data-text="Device_Enable_Result"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=68)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Enable_Result.response">
<td><h3 id="Device_Enable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Enable_Response'>Device_Enable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Enable_Result.err">
<td><h3 id="Device_Enable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Enable_Result.framework_err">
<td><h3 id="Device_Enable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetInfo_Result data-text="Device_GetInfo_Result"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=41)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetInfo_Result.response">
<td><h3 id="Device_GetInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetInfo_Response'>Device_GetInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetInfo_Result.err">
<td><h3 id="Device_GetInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetInfo_Result.framework_err">
<td><h3 id="Device_GetInfo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Read_Result data-text="Device_Read_Result"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=82)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Read_Result.response">
<td><h3 id="Device_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Read_Response'>Device_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Read_Result.err">
<td><h3 id="Device_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Read_Result.framework_err">
<td><h3 id="Device_Read_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Write_Result data-text="Device_Write_Result"}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=99)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Write_Result.response">
<td><h3 id="Device_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Write_Response'>Device_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Write_Result.err">
<td><h3 id="Device_Write_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Write_Result.framework_err">
<td><h3 id="Device_Write_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="SERIAL_DATA_BITS_5">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=13">SERIAL_DATA_BITS_5</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_DATA_BITS_6">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=14">SERIAL_DATA_BITS_6</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_DATA_BITS_7">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=15">SERIAL_DATA_BITS_7</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_DATA_BITS_8">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=16">SERIAL_DATA_BITS_8</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_DATA_BITS_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=17">SERIAL_DATA_BITS_MASK</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_FLOW_CTRL_CTS_RTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=32">SERIAL_FLOW_CTRL_CTS_RTS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_FLOW_CTRL_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=33">SERIAL_FLOW_CTRL_MASK</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_FLOW_CTRL_NONE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=31">SERIAL_FLOW_CTRL_NONE</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_PARITY_EVEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=26">SERIAL_PARITY_EVEN</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_PARITY_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=28">SERIAL_PARITY_MASK</a></td>
                <td>
                    <code>24</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_PARITY_NONE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=25">SERIAL_PARITY_NONE</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_PARITY_ODD">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=27">SERIAL_PARITY_ODD</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_SET_BAUD_RATE_ONLY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=36">SERIAL_SET_BAUD_RATE_ONLY</a></td>
                <td>
                    <code>2147483648</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_STOP_BITS_1">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=20">SERIAL_STOP_BITS_1</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_STOP_BITS_2">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=21">SERIAL_STOP_BITS_2</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_STOP_BITS_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=22">SERIAL_STOP_BITS_MASK</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.serialimpl/serial-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=105)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serialimpl/serial-impl.fidl;l=106">device</a></td>
            <td>
                <code>fuchsia.hardware.serialimpl/Device</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
