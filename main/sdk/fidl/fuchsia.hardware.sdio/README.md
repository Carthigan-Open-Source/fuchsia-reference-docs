<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.sdio

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=61)*


### AckInBandIntr {#Device.AckInBandIntr}

<p>See above. Clients should call <code>AckInBandIntr()</code> after starting to wait on the interrupt
object just in case there is already an in-band interrupt pending for this function.</p>



#### Request {#Device.AckInBandIntr_Request}

&lt;EMPTY&gt;


### DisableFn {#Device.DisableFn}




#### Request {#Device.DisableFn_Request}

&lt;EMPTY&gt;


#### Response {#Device.DisableFn_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFn_Result'>Device_DisableFn_Result</a></code>
            </td>
        </tr>
</table>

### DisableFnIntr {#Device.DisableFnIntr}




#### Request {#Device.DisableFnIntr_Request}

&lt;EMPTY&gt;


#### Response {#Device.DisableFnIntr_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFnIntr_Result'>Device_DisableFnIntr_Result</a></code>
            </td>
        </tr>
</table>

### DoRwTxn {#Device.DoRwTxn}

<p>Clients are responsible for performing the following cache operations:</p>
<p>After read requests:</p>
<ul>
<li>Call zx_cache_flush with ZX_CACHE_FLUSH_DATA | ZX_CACHE_FLUSH_INVALIDATE on buffers that
have been mapped by the client.</li>
<li>Call zx_vmo_op_range with ZX_VMO_OP_CACHE_CLEAN_INVALIDATE on all other buffers.</li>
</ul>
<p>Note that writing to any portion of a buffer before DoRwTxn has returned can corrupt the
received data.</p>
<p>Before write requests:</p>
<ul>
<li>Call zx_cache_flush with ZX_CACHE_FLUSH_DATA on buffers that have been mapped by the
client.</li>
<li>Call zx_vmo_op_range with ZX_VMO_OP_CACHE_CLEAN on all other buffers.</li>
</ul>



#### Request {#Device.DoRwTxn_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#SdioRwTxn'>SdioRwTxn</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.DoRwTxn_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_DoRwTxn_Result'>Device_DoRwTxn_Result</a></code>
            </td>
        </tr>
</table>

### DoVendorControlRwByte {#Device.DoVendorControlRwByte}

<p>Reads or writes to a vendor CCCR register. addr must be in [0xF0, 0xFF].</p>



#### Request {#Device.DoVendorControlRwByte_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>addr</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
        <tr>
            <td><code>write_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#Device.DoVendorControlRwByte_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_DoVendorControlRwByte_Result'>Device_DoVendorControlRwByte_Result</a></code>
            </td>
        </tr>
</table>

### EnableFn {#Device.EnableFn}




#### Request {#Device.EnableFn_Request}

&lt;EMPTY&gt;


#### Response {#Device.EnableFn_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFn_Result'>Device_EnableFn_Result</a></code>
            </td>
        </tr>
</table>

### EnableFnIntr {#Device.EnableFnIntr}




#### Request {#Device.EnableFnIntr_Request}

&lt;EMPTY&gt;


#### Response {#Device.EnableFnIntr_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFnIntr_Result'>Device_EnableFnIntr_Result</a></code>
            </td>
        </tr>
</table>

### GetBlockSize {#Device.GetBlockSize}




#### Request {#Device.GetBlockSize_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetBlockSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetBlockSize_Result'>Device_GetBlockSize_Result</a></code>
            </td>
        </tr>
</table>

### GetDevHwInfo {#Device.GetDevHwInfo}




#### Request {#Device.GetDevHwInfo_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetDevHwInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetDevHwInfo_Result'>Device_GetDevHwInfo_Result</a></code>
            </td>
        </tr>
</table>

### GetInBandIntr {#Device.GetInBandIntr}

<p>Returns a virtual interrupt that will be triggered by the SDIO driver when the card signals
an interrupt corresponding to this function. No additional interrupts will be triggered
until <code>AckInBandIntr()</code> is called.</p>



#### Request {#Device.GetInBandIntr_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetInBandIntr_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetInBandIntr_Result'>Device_GetInBandIntr_Result</a></code>
            </td>
        </tr>
</table>

### IntrPending {#Device.IntrPending}

<p>Returns true if an interrupt is pending for function fn_idx, false otherwise.</p>



#### Request {#Device.IntrPending_Request}

&lt;EMPTY&gt;


#### Response {#Device.IntrPending_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_IntrPending_Result'>Device_IntrPending_Result</a></code>
            </td>
        </tr>
</table>

### IoAbort {#Device.IoAbort}

<p>The following functions access the card common control registers (CCCR) on function 0.
Aborts an I/O operation occurring on the specified function.</p>



#### Request {#Device.IoAbort_Request}

&lt;EMPTY&gt;


#### Response {#Device.IoAbort_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_IoAbort_Result'>Device_IoAbort_Result</a></code>
            </td>
        </tr>
</table>

### IoReady {#Device.IoReady}

<p>Returns the value of the I/O Ready bit for this function in CCCR.</p>



#### Request {#Device.IoReady_Request}

&lt;EMPTY&gt;


#### Response {#Device.IoReady_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_IoReady_Result'>Device_IoReady_Result</a></code>
            </td>
        </tr>
</table>

### PerformTuning {#Device.PerformTuning}

<p>Perform tuning in the background. Clients can use this to update the host controller delay
settings in case the bus delay has changed due to temperature or other factors. For example,
clients could call this periodically, or only in response to data CRC errors. The amount of
time this call takes (and the amount of time that other requests are blocked for) is
controller-dependent.</p>
<p>Returns <code>ZX_ERR_ALREADY_BOUND</code> if another call to <code>PerformTuning()</code> is already pending.
Otherwise returns <code>ZX_OK</code> or an error value if the SDMMC driver's tuning process failed (see
the <a href="/sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl">SDMMC protocol</a>).</p>



#### Request {#Device.PerformTuning_Request}

&lt;EMPTY&gt;


#### Response {#Device.PerformTuning_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_PerformTuning_Result'>Device_PerformTuning_Result</a></code>
            </td>
        </tr>
</table>

### ReadByte {#Device.ReadByte}

<p>Reads a byte from a register. If <code>suppress_error_messages</code> is true, the SDMMC stack will not
log error-severity messages.</p>



#### Request {#Device.ReadByte_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>address</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>suppress_error_messages</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Device.ReadByte_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadByte_Result'>Device_ReadByte_Result</a></code>
            </td>
        </tr>
</table>

### RegisterVmo {#Device.RegisterVmo}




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
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>vmo_rights</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.RegisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterVmo_Result'>Device_RegisterVmo_Result</a></code>
            </td>
        </tr>
</table>

### RequestCardReset {#Device.RequestCardReset}

<p>Requests that the core driver hard reset the card and perform the SDIO initialization
sequence again. The callback will be called after the card has been re-initialized, and in
the meantime all IO calls from this client will return ZX_ERR_SHOULD_WAIT. If an error
occurs during initialization then all subsequent IO calls will return ZX_ERR_IO_NOT_PRESENT.
The only way to recover from this situation would be to call <code>RequestCardReset()</code> again.</p>
<p>The SDIO core driver will wait for all clients to call this method before performing the
reset and re-initialization. After the reset clients will have to perform their own
initialization steps again, such as calling <code>EnableFnIntr()</code> or <code>UpdateBlockSize()</code>.</p>
<p>VMO registration methods can always be called regardless of the reset state.</p>
<p>The specific method used to hard reset the card is platform- or board-specific; examples
include toggling a reset GPIO or power cycling the card.</p>



#### Request {#Device.RequestCardReset_Request}

&lt;EMPTY&gt;


#### Response {#Device.RequestCardReset_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_RequestCardReset_Result'>Device_RequestCardReset_Result</a></code>
            </td>
        </tr>
</table>

### UnregisterVmo {#Device.UnregisterVmo}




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
                <code><a class='link' href='#Device_UnregisterVmo_Result'>Device_UnregisterVmo_Result</a></code>
            </td>
        </tr>
</table>

### UpdateBlockSize {#Device.UpdateBlockSize}




#### Request {#Device.UpdateBlockSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>blk_sz</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
        <tr>
            <td><code>deflt</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Device.UpdateBlockSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_UpdateBlockSize_Result'>Device_UpdateBlockSize_Result</a></code>
            </td>
        </tr>
</table>

### WriteByte {#Device.WriteByte}

<p>Writes a byte to a register. If <code>read_after_write</code> is true, the register is read after
writing and the value is returned, otherwise the original value is returned. If
<code>suppress_error_messages</code> is true, the write is expected to fail, and the SDMMC stack will
not log error-severity messages.</p>



#### Request {#Device.WriteByte_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>address</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>byte</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
        <tr>
            <td><code>read_after_write</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>suppress_error_messages</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Device.WriteByte_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WriteByte_Result'>Device_WriteByte_Result</a></code>
            </td>
        </tr>
</table>

## DriverDevice {#DriverDevice}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=195)*
<p>A driver transport variant of the <code>Device</code> protocol.</p>


### AckInBandIntr {#DriverDevice.AckInBandIntr}

<p>See above. Clients should call <code>AckInBandIntr()</code> after starting to wait on the interrupt
object just in case there is already an in-band interrupt pending for this function.</p>



#### Request {#DriverDevice.AckInBandIntr_Request}

&lt;EMPTY&gt;


### DisableFn {#DriverDevice.DisableFn}




#### Request {#DriverDevice.DisableFn_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.DisableFn_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFn_Result'>Device_DisableFn_Result</a></code>
            </td>
        </tr>
</table>

### DisableFnIntr {#DriverDevice.DisableFnIntr}




#### Request {#DriverDevice.DisableFnIntr_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.DisableFnIntr_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFnIntr_Result'>Device_DisableFnIntr_Result</a></code>
            </td>
        </tr>
</table>

### DoRwTxn {#DriverDevice.DoRwTxn}

<p>Clients are responsible for performing the following cache operations:</p>
<p>After read requests:</p>
<ul>
<li>Call zx_cache_flush with ZX_CACHE_FLUSH_DATA | ZX_CACHE_FLUSH_INVALIDATE on buffers that
have been mapped by the client.</li>
<li>Call zx_vmo_op_range with ZX_VMO_OP_CACHE_CLEAN_INVALIDATE on all other buffers.</li>
</ul>
<p>Note that writing to any portion of a buffer before DoRwTxn has returned can corrupt the
received data.</p>
<p>Before write requests:</p>
<ul>
<li>Call zx_cache_flush with ZX_CACHE_FLUSH_DATA on buffers that have been mapped by the
client.</li>
<li>Call zx_vmo_op_range with ZX_VMO_OP_CACHE_CLEAN on all other buffers.</li>
</ul>



#### Request {#DriverDevice.DoRwTxn_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#SdioRwTxn'>SdioRwTxn</a></code>
            </td>
        </tr>
</table>


#### Response {#DriverDevice.DoRwTxn_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_DoRwTxn_Result'>Device_DoRwTxn_Result</a></code>
            </td>
        </tr>
</table>

### DoVendorControlRwByte {#DriverDevice.DoVendorControlRwByte}

<p>Reads or writes to a vendor CCCR register. addr must be in [0xF0, 0xFF].</p>



#### Request {#DriverDevice.DoVendorControlRwByte_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>addr</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
        <tr>
            <td><code>write_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#DriverDevice.DoVendorControlRwByte_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_DoVendorControlRwByte_Result'>Device_DoVendorControlRwByte_Result</a></code>
            </td>
        </tr>
</table>

### EnableFn {#DriverDevice.EnableFn}




#### Request {#DriverDevice.EnableFn_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.EnableFn_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFn_Result'>Device_EnableFn_Result</a></code>
            </td>
        </tr>
</table>

### EnableFnIntr {#DriverDevice.EnableFnIntr}




#### Request {#DriverDevice.EnableFnIntr_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.EnableFnIntr_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFnIntr_Result'>Device_EnableFnIntr_Result</a></code>
            </td>
        </tr>
</table>

### GetBlockSize {#DriverDevice.GetBlockSize}




#### Request {#DriverDevice.GetBlockSize_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.GetBlockSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetBlockSize_Result'>Device_GetBlockSize_Result</a></code>
            </td>
        </tr>
</table>

### GetDevHwInfo {#DriverDevice.GetDevHwInfo}




#### Request {#DriverDevice.GetDevHwInfo_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.GetDevHwInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetDevHwInfo_Result'>Device_GetDevHwInfo_Result</a></code>
            </td>
        </tr>
</table>

### GetInBandIntr {#DriverDevice.GetInBandIntr}

<p>Returns a virtual interrupt that will be triggered by the SDIO driver when the card signals
an interrupt corresponding to this function. No additional interrupts will be triggered
until <code>AckInBandIntr()</code> is called.</p>



#### Request {#DriverDevice.GetInBandIntr_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.GetInBandIntr_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetInBandIntr_Result'>Device_GetInBandIntr_Result</a></code>
            </td>
        </tr>
</table>

### IntrPending {#DriverDevice.IntrPending}

<p>Returns true if an interrupt is pending for function fn_idx, false otherwise.</p>



#### Request {#DriverDevice.IntrPending_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.IntrPending_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_IntrPending_Result'>Device_IntrPending_Result</a></code>
            </td>
        </tr>
</table>

### IoAbort {#DriverDevice.IoAbort}

<p>The following functions access the card common control registers (CCCR) on function 0.
Aborts an I/O operation occurring on the specified function.</p>



#### Request {#DriverDevice.IoAbort_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.IoAbort_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_IoAbort_Result'>Device_IoAbort_Result</a></code>
            </td>
        </tr>
</table>

### IoReady {#DriverDevice.IoReady}

<p>Returns the value of the I/O Ready bit for this function in CCCR.</p>



#### Request {#DriverDevice.IoReady_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.IoReady_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_IoReady_Result'>Device_IoReady_Result</a></code>
            </td>
        </tr>
</table>

### PerformTuning {#DriverDevice.PerformTuning}

<p>Perform tuning in the background. Clients can use this to update the host controller delay
settings in case the bus delay has changed due to temperature or other factors. For example,
clients could call this periodically, or only in response to data CRC errors. The amount of
time this call takes (and the amount of time that other requests are blocked for) is
controller-dependent.</p>
<p>Returns <code>ZX_ERR_ALREADY_BOUND</code> if another call to <code>PerformTuning()</code> is already pending.
Otherwise returns <code>ZX_OK</code> or an error value if the SDMMC driver's tuning process failed (see
the <a href="/sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl">SDMMC protocol</a>).</p>



#### Request {#DriverDevice.PerformTuning_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.PerformTuning_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_PerformTuning_Result'>Device_PerformTuning_Result</a></code>
            </td>
        </tr>
</table>

### ReadByte {#DriverDevice.ReadByte}

<p>Reads a byte from a register. If <code>suppress_error_messages</code> is true, the SDMMC stack will not
log error-severity messages.</p>



#### Request {#DriverDevice.ReadByte_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>address</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>suppress_error_messages</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#DriverDevice.ReadByte_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadByte_Result'>Device_ReadByte_Result</a></code>
            </td>
        </tr>
</table>

### RegisterVmo {#DriverDevice.RegisterVmo}




#### Request {#DriverDevice.RegisterVmo_Request}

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
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>vmo_rights</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#DriverDevice.RegisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterVmo_Result'>Device_RegisterVmo_Result</a></code>
            </td>
        </tr>
</table>

### RequestCardReset {#DriverDevice.RequestCardReset}

<p>Requests that the core driver hard reset the card and perform the SDIO initialization
sequence again. The callback will be called after the card has been re-initialized, and in
the meantime all IO calls from this client will return ZX_ERR_SHOULD_WAIT. If an error
occurs during initialization then all subsequent IO calls will return ZX_ERR_IO_NOT_PRESENT.
The only way to recover from this situation would be to call <code>RequestCardReset()</code> again.</p>
<p>The SDIO core driver will wait for all clients to call this method before performing the
reset and re-initialization. After the reset clients will have to perform their own
initialization steps again, such as calling <code>EnableFnIntr()</code> or <code>UpdateBlockSize()</code>.</p>
<p>VMO registration methods can always be called regardless of the reset state.</p>
<p>The specific method used to hard reset the card is platform- or board-specific; examples
include toggling a reset GPIO or power cycling the card.</p>



#### Request {#DriverDevice.RequestCardReset_Request}

&lt;EMPTY&gt;


#### Response {#DriverDevice.RequestCardReset_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_RequestCardReset_Result'>Device_RequestCardReset_Result</a></code>
            </td>
        </tr>
</table>

### UnregisterVmo {#DriverDevice.UnregisterVmo}




#### Request {#DriverDevice.UnregisterVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#DriverDevice.UnregisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_UnregisterVmo_Result'>Device_UnregisterVmo_Result</a></code>
            </td>
        </tr>
</table>

### UpdateBlockSize {#DriverDevice.UpdateBlockSize}




#### Request {#DriverDevice.UpdateBlockSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>blk_sz</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
        <tr>
            <td><code>deflt</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#DriverDevice.UpdateBlockSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_UpdateBlockSize_Result'>Device_UpdateBlockSize_Result</a></code>
            </td>
        </tr>
</table>

### WriteByte {#DriverDevice.WriteByte}

<p>Writes a byte to a register. If <code>read_after_write</code> is true, the register is read after
writing and the value is returned, otherwise the original value is returned. If
<code>suppress_error_messages</code> is true, the write is expected to fail, and the SDMMC stack will
not log error-severity messages.</p>



#### Request {#DriverDevice.WriteByte_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>address</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>byte</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
        <tr>
            <td><code>read_after_write</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>suppress_error_messages</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#DriverDevice.WriteByte_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WriteByte_Result'>Device_WriteByte_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_DisableFnIntr_Response  {#Device_DisableFnIntr_Response data-text="Device_DisableFnIntr_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=72)*

&lt;EMPTY&gt;

### Device_DisableFn_Response  {#Device_DisableFn_Response data-text="Device_DisableFn_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=66)*

&lt;EMPTY&gt;

### Device_DoRwTxn_Response  {#Device_DoRwTxn_Response data-text="Device_DoRwTxn_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=158)*

&lt;EMPTY&gt;

### Device_DoVendorControlRwByte_Response  {#Device_DoVendorControlRwByte_Response data-text="Device_DoVendorControlRwByte_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=124)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_DoVendorControlRwByte_Response.read_byte">
            <td><code>read_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_EnableFnIntr_Response  {#Device_EnableFnIntr_Response data-text="Device_EnableFnIntr_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=71)*

&lt;EMPTY&gt;

### Device_EnableFn_Response  {#Device_EnableFn_Response data-text="Device_EnableFn_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=65)*

&lt;EMPTY&gt;

### Device_GetBlockSize_Response  {#Device_GetBlockSize_Response data-text="Device_GetBlockSize_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=77)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetBlockSize_Response.cur_blk_size">
            <td><code>cur_blk_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetDevHwInfo_Response  {#Device_GetDevHwInfo_Response data-text="Device_GetDevHwInfo_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=62)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetDevHwInfo_Response.hw_info">
            <td><code>hw_info</code></td>
            <td>
                <code><a class='link' href='#SdioHwInfo'>SdioHwInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetInBandIntr_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetInBandIntr_Response data-text="Device_GetInBandIntr_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=106)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetInBandIntr_Response.irq">
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_IntrPending_Response  {#Device_IntrPending_Response data-text="Device_IntrPending_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=116)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_IntrPending_Response.pending">
            <td><code>pending</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_IoAbort_Response  {#Device_IoAbort_Response data-text="Device_IoAbort_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=114)*

&lt;EMPTY&gt;

### Device_IoReady_Response  {#Device_IoReady_Response data-text="Device_IoReady_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=68)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_IoReady_Response.ready">
            <td><code>ready</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_PerformTuning_Response  {#Device_PerformTuning_Response data-text="Device_PerformTuning_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=185)*

&lt;EMPTY&gt;

### Device_ReadByte_Response  {#Device_ReadByte_Response data-text="Device_ReadByte_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=86)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ReadByte_Response.byte">
            <td><code>byte</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_RegisterVmo_Response  {#Device_RegisterVmo_Response data-text="Device_RegisterVmo_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=135)*

&lt;EMPTY&gt;

### Device_RequestCardReset_Response  {#Device_RequestCardReset_Response data-text="Device_RequestCardReset_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=174)*

&lt;EMPTY&gt;

### Device_UnregisterVmo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_UnregisterVmo_Response data-text="Device_UnregisterVmo_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=138)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_UnregisterVmo_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_UpdateBlockSize_Response  {#Device_UpdateBlockSize_Response data-text="Device_UpdateBlockSize_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=76)*

&lt;EMPTY&gt;

### Device_WriteByte_Response  {#Device_WriteByte_Response data-text="Device_WriteByte_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=99)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_WriteByte_Response.byte">
            <td><code>byte</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SdioDeviceHwInfo  {#SdioDeviceHwInfo data-text="SdioDeviceHwInfo"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=39)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SdioDeviceHwInfo.num_funcs">
            <td><code>num_funcs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>number of sdio funcs including func 0</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SdioDeviceHwInfo.sdio_vsn">
            <td><code>sdio_vsn</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdioDeviceHwInfo.cccr_vsn">
            <td><code>cccr_vsn</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdioDeviceHwInfo.caps">
            <td><code>caps</code></td>
            <td>
                <code><a class='link' href='#SdioDeviceCapabilities'>SdioDeviceCapabilities</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdioDeviceHwInfo.max_tran_speed">
            <td><code>max_tran_speed</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SdioFuncHwInfo  {#SdioFuncHwInfo data-text="SdioFuncHwInfo"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=12)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SdioFuncHwInfo.manufacturer_id">
            <td><code>manufacturer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdioFuncHwInfo.product_id">
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdioFuncHwInfo.max_blk_size">
            <td><code>max_blk_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdioFuncHwInfo.fn_intf_code">
            <td><code>fn_intf_code</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SdioHwInfo  {#SdioHwInfo data-text="SdioHwInfo"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=48)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SdioHwInfo.dev_hw_info">
            <td><code>dev_hw_info</code></td>
            <td>
                <code><a class='link' href='#SdioDeviceHwInfo'>SdioDeviceHwInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdioHwInfo.func_hw_info">
            <td><code>func_hw_info</code></td>
            <td>
                <code><a class='link' href='#SdioFuncHwInfo'>SdioFuncHwInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdioHwInfo.host_max_transfer_size">
            <td><code>host_max_transfer_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SdioRwTxn [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SdioRwTxn data-text="SdioRwTxn"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=54)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SdioRwTxn.addr">
            <td><code>addr</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdioRwTxn.incr">
            <td><code>incr</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdioRwTxn.write">
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdioRwTxn.buffers">
            <td><code>buffers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.sdmmc/'>fuchsia.hardware.sdmmc</a>/<a class='link' href='../fuchsia.hardware.sdmmc/#SdmmcBufferRegion'>SdmmcBufferRegion</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### FunctionMetadata  {#FunctionMetadata data-text="FunctionMetadata"}


*Defined in [fuchsia.hardware.sdio/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/metadata.fidl;l=7)*
<p>Metadata describing an SDIO function.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FunctionMetadata.function">
<td><h3 id="FunctionMetadata.function" class="add-link hide-from-toc">1</h3></td>
            <td><code>function</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The SDIO function number (1-7). Mandatory.</p>
</td>
        </tr>
        <tr id="FunctionMetadata.id">
<td><h3 id="FunctionMetadata.id" class="add-link hide-from-toc">2</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The global ID assigned to this function node for driver binding. Optional.</p>
</td>
        </tr>
</table>

### Metadata  {#Metadata data-text="Metadata"}


*Defined in [fuchsia.hardware.sdio/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/metadata.fidl;l=16)*
<p>SDIO metadata passed from the board driver to the SDMMC driver.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata.functions">
<td><h3 id="Metadata.functions" class="add-link hide-from-toc">1</h3></td>
            <td><code>functions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FunctionMetadata'>FunctionMetadata</a>&gt;:7</code>
            </td>
            <td><p>List of functions exposed by the SDIO device. Mandatory.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Device_DisableFnIntr_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_DisableFnIntr_Result data-text="Device_DisableFnIntr_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=72)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_DisableFnIntr_Result.response">
<td><h3 id="Device_DisableFnIntr_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFnIntr_Response'>Device_DisableFnIntr_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_DisableFnIntr_Result.err">
<td><h3 id="Device_DisableFnIntr_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_DisableFn_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_DisableFn_Result data-text="Device_DisableFn_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=66)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_DisableFn_Result.response">
<td><h3 id="Device_DisableFn_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFn_Response'>Device_DisableFn_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_DisableFn_Result.err">
<td><h3 id="Device_DisableFn_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_DoRwTxn_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_DoRwTxn_Result data-text="Device_DoRwTxn_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=158)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_DoRwTxn_Result.response">
<td><h3 id="Device_DoRwTxn_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DoRwTxn_Response'>Device_DoRwTxn_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_DoRwTxn_Result.err">
<td><h3 id="Device_DoRwTxn_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_DoVendorControlRwByte_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_DoVendorControlRwByte_Result data-text="Device_DoVendorControlRwByte_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=124)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_DoVendorControlRwByte_Result.response">
<td><h3 id="Device_DoVendorControlRwByte_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DoVendorControlRwByte_Response'>Device_DoVendorControlRwByte_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_DoVendorControlRwByte_Result.err">
<td><h3 id="Device_DoVendorControlRwByte_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_EnableFnIntr_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_EnableFnIntr_Result data-text="Device_EnableFnIntr_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=71)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_EnableFnIntr_Result.response">
<td><h3 id="Device_EnableFnIntr_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFnIntr_Response'>Device_EnableFnIntr_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_EnableFnIntr_Result.err">
<td><h3 id="Device_EnableFnIntr_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_EnableFn_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_EnableFn_Result data-text="Device_EnableFn_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=65)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_EnableFn_Result.response">
<td><h3 id="Device_EnableFn_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFn_Response'>Device_EnableFn_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_EnableFn_Result.err">
<td><h3 id="Device_EnableFn_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetBlockSize_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetBlockSize_Result data-text="Device_GetBlockSize_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=77)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetBlockSize_Result.response">
<td><h3 id="Device_GetBlockSize_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetBlockSize_Response'>Device_GetBlockSize_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetBlockSize_Result.err">
<td><h3 id="Device_GetBlockSize_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetDevHwInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetDevHwInfo_Result data-text="Device_GetDevHwInfo_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=62)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetDevHwInfo_Result.response">
<td><h3 id="Device_GetDevHwInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetDevHwInfo_Response'>Device_GetDevHwInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetDevHwInfo_Result.err">
<td><h3 id="Device_GetDevHwInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetInBandIntr_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetInBandIntr_Result data-text="Device_GetInBandIntr_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=106)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetInBandIntr_Result.response">
<td><h3 id="Device_GetInBandIntr_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetInBandIntr_Response'>Device_GetInBandIntr_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetInBandIntr_Result.err">
<td><h3 id="Device_GetInBandIntr_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_IntrPending_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_IntrPending_Result data-text="Device_IntrPending_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=116)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_IntrPending_Result.response">
<td><h3 id="Device_IntrPending_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_IntrPending_Response'>Device_IntrPending_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_IntrPending_Result.err">
<td><h3 id="Device_IntrPending_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_IoAbort_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_IoAbort_Result data-text="Device_IoAbort_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=114)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_IoAbort_Result.response">
<td><h3 id="Device_IoAbort_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_IoAbort_Response'>Device_IoAbort_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_IoAbort_Result.err">
<td><h3 id="Device_IoAbort_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_IoReady_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_IoReady_Result data-text="Device_IoReady_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=68)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_IoReady_Result.response">
<td><h3 id="Device_IoReady_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_IoReady_Response'>Device_IoReady_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_IoReady_Result.err">
<td><h3 id="Device_IoReady_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_PerformTuning_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_PerformTuning_Result data-text="Device_PerformTuning_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=185)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_PerformTuning_Result.response">
<td><h3 id="Device_PerformTuning_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_PerformTuning_Response'>Device_PerformTuning_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_PerformTuning_Result.err">
<td><h3 id="Device_PerformTuning_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ReadByte_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadByte_Result data-text="Device_ReadByte_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=86)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ReadByte_Result.response">
<td><h3 id="Device_ReadByte_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadByte_Response'>Device_ReadByte_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadByte_Result.err">
<td><h3 id="Device_ReadByte_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_RegisterVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_RegisterVmo_Result data-text="Device_RegisterVmo_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=135)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_RegisterVmo_Result.response">
<td><h3 id="Device_RegisterVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterVmo_Response'>Device_RegisterVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_RegisterVmo_Result.err">
<td><h3 id="Device_RegisterVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_RequestCardReset_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_RequestCardReset_Result data-text="Device_RequestCardReset_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=174)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_RequestCardReset_Result.response">
<td><h3 id="Device_RequestCardReset_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_RequestCardReset_Response'>Device_RequestCardReset_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_RequestCardReset_Result.err">
<td><h3 id="Device_RequestCardReset_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_UnregisterVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_UnregisterVmo_Result data-text="Device_UnregisterVmo_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=138)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_UnregisterVmo_Result.response">
<td><h3 id="Device_UnregisterVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_UnregisterVmo_Response'>Device_UnregisterVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_UnregisterVmo_Result.err">
<td><h3 id="Device_UnregisterVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_UpdateBlockSize_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_UpdateBlockSize_Result data-text="Device_UpdateBlockSize_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=76)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_UpdateBlockSize_Result.response">
<td><h3 id="Device_UpdateBlockSize_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_UpdateBlockSize_Response'>Device_UpdateBlockSize_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_UpdateBlockSize_Result.err">
<td><h3 id="Device_UpdateBlockSize_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_WriteByte_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_WriteByte_Result data-text="Device_WriteByte_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=99)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_WriteByte_Result.response">
<td><h3 id="Device_WriteByte_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WriteByte_Response'>Device_WriteByte_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WriteByte_Result.err">
<td><h3 id="Device_WriteByte_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### SdioDeviceCapabilities [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SdioDeviceCapabilities data-text="SdioDeviceCapabilities"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=19)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SdioDeviceCapabilities.MULTI_BLOCK">
<td><h3 id="SdioDeviceCapabilities.MULTI_BLOCK" class="add-link hide-from-toc">MULTI_BLOCK</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.SRW">
<td><h3 id="SdioDeviceCapabilities.SRW" class="add-link hide-from-toc">SRW</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.DIRECT_COMMAND">
<td><h3 id="SdioDeviceCapabilities.DIRECT_COMMAND" class="add-link hide-from-toc">DIRECT_COMMAND</h3></td>
            <td>4</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.SUSPEND_RESUME">
<td><h3 id="SdioDeviceCapabilities.SUSPEND_RESUME" class="add-link hide-from-toc">SUSPEND_RESUME</h3></td>
            <td>8</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.LOW_SPEED">
<td><h3 id="SdioDeviceCapabilities.LOW_SPEED" class="add-link hide-from-toc">LOW_SPEED</h3></td>
            <td>16</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.HIGH_SPEED">
<td><h3 id="SdioDeviceCapabilities.HIGH_SPEED" class="add-link hide-from-toc">HIGH_SPEED</h3></td>
            <td>32</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.HIGH_POWER">
<td><h3 id="SdioDeviceCapabilities.HIGH_POWER" class="add-link hide-from-toc">HIGH_POWER</h3></td>
            <td>64</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.FOUR_BIT_BUS">
<td><h3 id="SdioDeviceCapabilities.FOUR_BIT_BUS" class="add-link hide-from-toc">FOUR_BIT_BUS</h3></td>
            <td>128</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.HS_SDR12">
<td><h3 id="SdioDeviceCapabilities.HS_SDR12" class="add-link hide-from-toc">HS_SDR12</h3></td>
            <td>256</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.HS_SDR25">
<td><h3 id="SdioDeviceCapabilities.HS_SDR25" class="add-link hide-from-toc">HS_SDR25</h3></td>
            <td>512</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.UHS_SDR50">
<td><h3 id="SdioDeviceCapabilities.UHS_SDR50" class="add-link hide-from-toc">UHS_SDR50</h3></td>
            <td>1024</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.UHS_SDR104">
<td><h3 id="SdioDeviceCapabilities.UHS_SDR104" class="add-link hide-from-toc">UHS_SDR104</h3></td>
            <td>2048</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.UHS_DDR50">
<td><h3 id="SdioDeviceCapabilities.UHS_DDR50" class="add-link hide-from-toc">UHS_DDR50</h3></td>
            <td>4096</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.TYPE_A">
<td><h3 id="SdioDeviceCapabilities.TYPE_A" class="add-link hide-from-toc">TYPE_A</h3></td>
            <td>8192</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.TYPE_B">
<td><h3 id="SdioDeviceCapabilities.TYPE_B" class="add-link hide-from-toc">TYPE_B</h3></td>
            <td>16384</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.TYPE_C">
<td><h3 id="SdioDeviceCapabilities.TYPE_C" class="add-link hide-from-toc">TYPE_C</h3></td>
            <td>32768</td>
            <td></td>
        </tr>
        <tr id="SdioDeviceCapabilities.TYPE_D">
<td><h3 id="SdioDeviceCapabilities.TYPE_D" class="add-link hide-from-toc">TYPE_D</h3></td>
            <td>65536</td>
            <td></td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="SDIO_MAX_FUNCS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=10">SDIO_MAX_FUNCS</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### DriverService {#DriverService data-text="DriverService"}

*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=199)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=200">device</a></td>
            <td>
                <code>fuchsia.hardware.sdio/DriverDevice</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=188)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=189">device</a></td>
            <td>
                <code>fuchsia.hardware.sdio/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
