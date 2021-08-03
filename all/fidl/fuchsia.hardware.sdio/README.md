<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.sdio



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=67)*



### DisableFn {#Device.DisableFn}



#### Request {#Device.DisableFn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.DisableFn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFn_Result'>Device_DisableFn_Result</a></code>
            </td>
        </tr></table>

### DisableFnIntr {#Device.DisableFnIntr}



#### Request {#Device.DisableFnIntr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.DisableFnIntr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFnIntr_Result'>Device_DisableFnIntr_Result</a></code>
            </td>
        </tr></table>

### DoRwByte {#Device.DoRwByte}



#### Request {#Device.DoRwByte_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>addr</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>write_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Device.DoRwByte_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_DoRwByte_Result'>Device_DoRwByte_Result</a></code>
            </td>
        </tr></table>

### DoRwTxn {#Device.DoRwTxn}



#### Request {#Device.DoRwTxn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#SdioRwTxn'>SdioRwTxn</a></code>
            </td>
        </tr></table>


#### Response {#Device.DoRwTxn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_DoRwTxn_Result'>Device_DoRwTxn_Result</a></code>
            </td>
        </tr></table>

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
        </tr><tr>
            <td><code>addr</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>write_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Device.DoVendorControlRwByte_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_DoVendorControlRwByte_Result'>Device_DoVendorControlRwByte_Result</a></code>
            </td>
        </tr></table>

### EnableFn {#Device.EnableFn}



#### Request {#Device.EnableFn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.EnableFn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFn_Result'>Device_EnableFn_Result</a></code>
            </td>
        </tr></table>

### EnableFnIntr {#Device.EnableFnIntr}



#### Request {#Device.EnableFnIntr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.EnableFnIntr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFnIntr_Result'>Device_EnableFnIntr_Result</a></code>
            </td>
        </tr></table>

### GetBlockSize {#Device.GetBlockSize}



#### Request {#Device.GetBlockSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetBlockSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetBlockSize_Result'>Device_GetBlockSize_Result</a></code>
            </td>
        </tr></table>

### GetDevHwInfo {#Device.GetDevHwInfo}



#### Request {#Device.GetDevHwInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetDevHwInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetDevHwInfo_Result'>Device_GetDevHwInfo_Result</a></code>
            </td>
        </tr></table>

### GetInBandIntr {#Device.GetInBandIntr}



#### Request {#Device.GetInBandIntr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetInBandIntr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetInBandIntr_Result'>Device_GetInBandIntr_Result</a></code>
            </td>
        </tr></table>

### IntrPending {#Device.IntrPending}

<p>Returns true if an interrupt is pending for function fn_idx, false otherwise.</p>


#### Request {#Device.IntrPending_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.IntrPending_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_IntrPending_Result'>Device_IntrPending_Result</a></code>
            </td>
        </tr></table>

### IoAbort {#Device.IoAbort}

<p>The following functions access the card common control registers (CCCR) on function 0.
Aborts an I/O operation occurring on the specified function.</p>


#### Request {#Device.IoAbort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.IoAbort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_IoAbort_Result'>Device_IoAbort_Result</a></code>
            </td>
        </tr></table>

### UpdateBlockSize {#Device.UpdateBlockSize}



#### Request {#Device.UpdateBlockSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>blk_sz</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>deflt</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Device.UpdateBlockSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_UpdateBlockSize_Result'>Device_UpdateBlockSize_Result</a></code>
            </td>
        </tr></table>

## Sdio {#Sdio}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdio/sdio.fidl;l=82)*



### DisableFn {#Sdio.DisableFn}



#### Request {#Sdio.DisableFn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdio.DisableFn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DisableFnIntr {#Sdio.DisableFnIntr}



#### Request {#Sdio.DisableFnIntr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdio.DisableFnIntr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DoRwByte {#Sdio.DoRwByte}



#### Request {#Sdio.DoRwByte_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>addr</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>write_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Sdio.DoRwByte_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>read_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### DoRwTxn {#Sdio.DoRwTxn}



#### Request {#Sdio.DoRwTxn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#SdioRwTxn'>SdioRwTxn</a></code>
            </td>
        </tr></table>


#### Response {#Sdio.DoRwTxn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DoRwTxnNew {#Sdio.DoRwTxnNew}

<p>Clients are responsible for performing the following cache operations:</p>
<p>After read requests:</p>
<ul>
<li>Call zx_cache_flush with ZX_CACHE_FLUSH_DATA | ZX_CACHE_FLUSH_INVALIDATE on buffers that
have been mapped by the client.</li>
<li>Call zx_vmo_op_range with ZX_VMO_OP_CACHE_CLEAN_INVALIDATE on all other buffers.</li>
</ul>
<p>Note that writing to any portion of a buffer before DoRwTxnNew has returned can corrupt the
received data.</p>
<p>Before write requests:</p>
<ul>
<li>Call zx_cache_flush with ZX_CACHE_FLUSH_DATA on buffers that have been mapped by the
client.</li>
<li>Call zx_vmo_op_range with ZX_VMO_OP_CACHE_CLEAN on all other buffers.</li>
</ul>


#### Request {#Sdio.DoRwTxnNew_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#SdioRwTxnNew'>SdioRwTxnNew</a></code>
            </td>
        </tr></table>


#### Response {#Sdio.DoRwTxnNew_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DoVendorControlRwByte {#Sdio.DoVendorControlRwByte}

<p>Reads or writes to a vendor CCCR register. addr must be in [0xF0, 0xFF].</p>


#### Request {#Sdio.DoVendorControlRwByte_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>addr</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>write_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Sdio.DoVendorControlRwByte_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>read_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### EnableFn {#Sdio.EnableFn}



#### Request {#Sdio.EnableFn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdio.EnableFn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EnableFnIntr {#Sdio.EnableFnIntr}



#### Request {#Sdio.EnableFnIntr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdio.EnableFnIntr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetBlockSize {#Sdio.GetBlockSize}



#### Request {#Sdio.GetBlockSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdio.GetBlockSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>cur_blk_size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### GetDevHwInfo {#Sdio.GetDevHwInfo}



#### Request {#Sdio.GetDevHwInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdio.GetDevHwInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>hw_info</code></td>
            <td>
                <code><a class='link' href='#SdioHwInfo'>SdioHwInfo</a></code>
            </td>
        </tr></table>

### GetInBandIntr {#Sdio.GetInBandIntr}



#### Request {#Sdio.GetInBandIntr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdio.GetInBandIntr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
        </tr></table>

### IntrPending {#Sdio.IntrPending}

<p>Returns true if an interrupt is pending for function fn_idx, false otherwise.</p>


#### Request {#Sdio.IntrPending_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdio.IntrPending_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>pending</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### IoAbort {#Sdio.IoAbort}

<p>The following functions access the card common control registers (CCCR) on function 0.
Aborts an I/O operation occurring on the specified function.</p>


#### Request {#Sdio.IoAbort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdio.IoAbort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RegisterVmo {#Sdio.RegisterVmo}



#### Request {#Sdio.RegisterVmo_Request}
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
        </tr><tr>
            <td><code>vmo_rights</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Sdio.RegisterVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RunDiagnostics {#Sdio.RunDiagnostics}

<p>Runs tests and logs the results in order to diagnose issues with the bus. Clients should
call this before shutting down due to unrecoverable errors. This method may block for some
time to send commands to the card, so it should be the last call made by the client.
Note: SDIO devices may have different drivers bound to different functions. Clients must not
call RunDiagnostics in these cases, since doing so could interfere with other clients.
TODO(fxbug.dev/64166): Remove this when the SDIO issues have been investigated.</p>


#### Request {#Sdio.RunDiagnostics_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### UnregisterVmo {#Sdio.UnregisterVmo}



#### Request {#Sdio.UnregisterVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Sdio.UnregisterVmo_Response}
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

### UpdateBlockSize {#Sdio.UpdateBlockSize}



#### Request {#Sdio.UpdateBlockSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>blk_sz</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>deflt</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Sdio.UpdateBlockSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_DisableFnIntr_Response  {#Device_DisableFnIntr_Response data-text="Device_DisableFnIntr_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=74)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_DisableFn_Response  {#Device_DisableFn_Response data-text="Device_DisableFn_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=72)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_DoRwByte_Response  {#Device_DoRwByte_Response data-text="Device_DoRwByte_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=91)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_DoRwByte_Response.read_byte">
            <td><code>read_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_DoRwTxn_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_DoRwTxn_Response data-text="Device_DoRwTxn_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=84)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_DoRwTxn_Response.txn">
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#SdioRwTxn'>SdioRwTxn</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_DoVendorControlRwByte_Response  {#Device_DoVendorControlRwByte_Response data-text="Device_DoVendorControlRwByte_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=109)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_DoVendorControlRwByte_Response.read_byte">
            <td><code>read_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_EnableFnIntr_Response  {#Device_EnableFnIntr_Response data-text="Device_EnableFnIntr_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=73)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_EnableFn_Response  {#Device_EnableFn_Response data-text="Device_EnableFn_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=71)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_GetBlockSize_Response  {#Device_GetBlockSize_Response data-text="Device_GetBlockSize_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=79)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetBlockSize_Response.cur_blk_size">
            <td><code>cur_blk_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetDevHwInfo_Response  {#Device_GetDevHwInfo_Response data-text="Device_GetDevHwInfo_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=68)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetDevHwInfo_Response.hw_info">
            <td><code>hw_info</code></td>
            <td>
                <code><a class='link' href='#SdioHwInfo'>SdioHwInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetInBandIntr_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetInBandIntr_Response data-text="Device_GetInBandIntr_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=94)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetInBandIntr_Response.irq">
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_IntrPending_Response  {#Device_IntrPending_Response data-text="Device_IntrPending_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=101)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_IntrPending_Response.pending">
            <td><code>pending</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_IoAbort_Response  {#Device_IoAbort_Response data-text="Device_IoAbort_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=99)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_UpdateBlockSize_Response  {#Device_UpdateBlockSize_Response data-text="Device_UpdateBlockSize_Response"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=78)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SdioDeviceHwInfo  {#SdioDeviceHwInfo data-text="SdioDeviceHwInfo"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdio/sdio.fidl;l=42)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioDeviceHwInfo.num_funcs">
            <td><code>num_funcs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>number of sdio funcs including func 0</p>

</td>
            <td>No default</td>
        </tr><tr id="SdioDeviceHwInfo.sdio_vsn">
            <td><code>sdio_vsn</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioDeviceHwInfo.cccr_vsn">
            <td><code>cccr_vsn</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioDeviceHwInfo.caps">
            <td><code>caps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SdioDeviceHwInfo  {#SdioDeviceHwInfo data-text="SdioDeviceHwInfo"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=39)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioDeviceHwInfo.num_funcs">
            <td><code>num_funcs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>number of sdio funcs including func 0</p>

</td>
            <td>No default</td>
        </tr><tr id="SdioDeviceHwInfo.sdio_vsn">
            <td><code>sdio_vsn</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioDeviceHwInfo.cccr_vsn">
            <td><code>cccr_vsn</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioDeviceHwInfo.caps">
            <td><code>caps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SdioFuncHwInfo  {#SdioFuncHwInfo data-text="SdioFuncHwInfo"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=11)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioFuncHwInfo.manufacturer_id">
            <td><code>manufacturer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.product_id">
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.max_blk_size">
            <td><code>max_blk_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.max_tran_speed">
            <td><code>max_tran_speed</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.fn_intf_code">
            <td><code>fn_intf_code</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SdioFuncHwInfo  {#SdioFuncHwInfo data-text="SdioFuncHwInfo"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdio/sdio.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioFuncHwInfo.manufacturer_id">
            <td><code>manufacturer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.product_id">
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.max_blk_size">
            <td><code>max_blk_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.max_tran_speed">
            <td><code>max_tran_speed</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.fn_intf_code">
            <td><code>fn_intf_code</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SdioHwInfo  {#SdioHwInfo data-text="SdioHwInfo"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=47)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioHwInfo.dev_hw_info">
            <td><code>dev_hw_info</code></td>
            <td>
                <code><a class='link' href='#SdioDeviceHwInfo'>SdioDeviceHwInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioHwInfo.funcs_hw_info">
            <td><code>funcs_hw_info</code></td>
            <td>
                <code>[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioHwInfo.host_max_transfer_size">
            <td><code>host_max_transfer_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SdioHwInfo  {#SdioHwInfo data-text="SdioHwInfo"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdio/sdio.fidl;l=50)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioHwInfo.dev_hw_info">
            <td><code>dev_hw_info</code></td>
            <td>
                <code><a class='link' href='#SdioDeviceHwInfo'>SdioDeviceHwInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioHwInfo.funcs_hw_info">
            <td><code>funcs_hw_info</code></td>
            <td>
                <code>[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioHwInfo.host_max_transfer_size">
            <td><code>host_max_transfer_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SdioRwTxn [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SdioRwTxn data-text="SdioRwTxn"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdio/sdio.fidl;l=64)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioRwTxn.addr">
            <td><code>addr</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.data_size">
            <td><code>data_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.incr">
            <td><code>incr</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.write">
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.use_dma">
            <td><code>use_dma</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.dma_vmo">
            <td><code>dma_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Used if use_dma is true</p>

</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.virt">
            <td><code>virt</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Used if use_dma is false</p>

</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.buf_offset">
            <td><code>buf_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>offset into dma_vmo or virt</p>

</td>
            <td>No default</td>
        </tr>
</table>

### SdioRwTxn [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SdioRwTxn data-text="SdioRwTxn"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=53)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioRwTxn.addr">
            <td><code>addr</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.data_size">
            <td><code>data_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.incr">
            <td><code>incr</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.write">
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.use_dma">
            <td><code>use_dma</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.dma_vmo">
            <td><code>dma_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
            <td><p>Used if use_dma is true</p>

</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.virt">
            <td><code>virt</code></td>
            <td>
                <code>vector&lt;uint8&gt;[2097152]?</code>
            </td>
            <td><p>Used if use_dma is false</p>

</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.buf_offset">
            <td><code>buf_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>offset into dma_vmo or virt</p>

</td>
            <td>No default</td>
        </tr>
</table>

### SdioRwTxnNew [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SdioRwTxnNew data-text="SdioRwTxnNew"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdio/sdio.fidl;l=56)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioRwTxnNew.addr">
            <td><code>addr</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxnNew.incr">
            <td><code>incr</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxnNew.write">
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdioRwTxnNew.buffers">
            <td><code>buffers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.sdmmc/'>fuchsia.hardware.sdmmc</a>/<a class='link' href='../fuchsia.hardware.sdmmc/#SdmmcBufferRegion'>SdmmcBufferRegion</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### SdioCard [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SdioCard}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdio/sdio.fidl;l=22)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SdioCard.MULTI_BLOCK">
            <td><code>MULTI_BLOCK</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.SRW">
            <td><code>SRW</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.DIRECT_COMMAND">
            <td><code>DIRECT_COMMAND</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.SUSPEND_RESUME">
            <td><code>SUSPEND_RESUME</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.LOW_SPEED">
            <td><code>LOW_SPEED</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.HIGH_SPEED">
            <td><code>HIGH_SPEED</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.HIGH_POWER">
            <td><code>HIGH_POWER</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.FOUR_BIT_BUS">
            <td><code>FOUR_BIT_BUS</code></td>
            <td><code>128</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.HS_SDR12">
            <td><code>HS_SDR12</code></td>
            <td><code>256</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.HS_SDR25">
            <td><code>HS_SDR25</code></td>
            <td><code>512</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.UHS_SDR50">
            <td><code>UHS_SDR50</code></td>
            <td><code>1024</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.UHS_SDR104">
            <td><code>UHS_SDR104</code></td>
            <td><code>2048</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.UHS_DDR50">
            <td><code>UHS_DDR50</code></td>
            <td><code>4096</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.TYPE_A">
            <td><code>TYPE_A</code></td>
            <td><code>8192</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.TYPE_B">
            <td><code>TYPE_B</code></td>
            <td><code>16384</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.TYPE_C">
            <td><code>TYPE_C</code></td>
            <td><code>32768</code></td>
            <td>
</td>
        </tr><tr id="SdioCard.TYPE_D">
            <td><code>TYPE_D</code></td>
            <td><code>65536</code></td>
            <td>
</td>
        </tr></table>

### SdioDeviceCapabilities [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SdioDeviceCapabilities}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=19)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SdioDeviceCapabilities.MULTI_BLOCK">
            <td><code>MULTI_BLOCK</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.SRW">
            <td><code>SRW</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.DIRECT_COMMAND">
            <td><code>DIRECT_COMMAND</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.SUSPEND_RESUME">
            <td><code>SUSPEND_RESUME</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.LOW_SPEED">
            <td><code>LOW_SPEED</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.HIGH_SPEED">
            <td><code>HIGH_SPEED</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.HIGH_POWER">
            <td><code>HIGH_POWER</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.FOUR_BIT_BUS">
            <td><code>FOUR_BIT_BUS</code></td>
            <td><code>128</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.HS_SDR12">
            <td><code>HS_SDR12</code></td>
            <td><code>256</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.HS_SDR25">
            <td><code>HS_SDR25</code></td>
            <td><code>512</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.UHS_SDR50">
            <td><code>UHS_SDR50</code></td>
            <td><code>1024</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.UHS_SDR104">
            <td><code>UHS_SDR104</code></td>
            <td><code>2048</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.UHS_DDR50">
            <td><code>UHS_DDR50</code></td>
            <td><code>4096</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.TYPE_A">
            <td><code>TYPE_A</code></td>
            <td><code>8192</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.TYPE_B">
            <td><code>TYPE_B</code></td>
            <td><code>16384</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.TYPE_C">
            <td><code>TYPE_C</code></td>
            <td><code>32768</code></td>
            <td>
</td>
        </tr><tr id="SdioDeviceCapabilities.TYPE_D">
            <td><code>TYPE_D</code></td>
            <td><code>65536</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### Device_DisableFnIntr_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_DisableFnIntr_Result data-text="Device_DisableFnIntr_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=74)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_DisableFnIntr_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFnIntr_Response'>Device_DisableFnIntr_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_DisableFnIntr_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_DisableFn_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_DisableFn_Result data-text="Device_DisableFn_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=72)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_DisableFn_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFn_Response'>Device_DisableFn_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_DisableFn_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_DoRwByte_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_DoRwByte_Result data-text="Device_DoRwByte_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=91)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_DoRwByte_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DoRwByte_Response'>Device_DoRwByte_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_DoRwByte_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_DoRwTxn_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_DoRwTxn_Result data-text="Device_DoRwTxn_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=84)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_DoRwTxn_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DoRwTxn_Response'>Device_DoRwTxn_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_DoRwTxn_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_DoVendorControlRwByte_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_DoVendorControlRwByte_Result data-text="Device_DoVendorControlRwByte_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_DoVendorControlRwByte_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DoVendorControlRwByte_Response'>Device_DoVendorControlRwByte_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_DoVendorControlRwByte_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_EnableFnIntr_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_EnableFnIntr_Result data-text="Device_EnableFnIntr_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=73)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_EnableFnIntr_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFnIntr_Response'>Device_EnableFnIntr_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_EnableFnIntr_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_EnableFn_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_EnableFn_Result data-text="Device_EnableFn_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=71)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_EnableFn_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFn_Response'>Device_EnableFn_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_EnableFn_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetBlockSize_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetBlockSize_Result data-text="Device_GetBlockSize_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=79)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetBlockSize_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetBlockSize_Response'>Device_GetBlockSize_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetBlockSize_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetDevHwInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetDevHwInfo_Result data-text="Device_GetDevHwInfo_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=68)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetDevHwInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetDevHwInfo_Response'>Device_GetDevHwInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetDevHwInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetInBandIntr_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetInBandIntr_Result data-text="Device_GetInBandIntr_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=94)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetInBandIntr_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetInBandIntr_Response'>Device_GetInBandIntr_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetInBandIntr_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_IntrPending_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_IntrPending_Result data-text="Device_IntrPending_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=101)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_IntrPending_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_IntrPending_Response'>Device_IntrPending_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_IntrPending_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_IoAbort_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_IoAbort_Result data-text="Device_IoAbort_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=99)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_IoAbort_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_IoAbort_Response'>Device_IoAbort_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_IoAbort_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_UpdateBlockSize_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_UpdateBlockSize_Result data-text="Device_UpdateBlockSize_Result"}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=78)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_UpdateBlockSize_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_UpdateBlockSize_Response'>Device_UpdateBlockSize_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_UpdateBlockSize_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_TRANSFER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=9">MAX_TRANSFER_SIZE</a></td>
            <td>
                    <code>2097152</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>SDIO max block size is 2048, so this is an arbitrary limit of 1024 blocks.</p>

</td>
        </tr>
    <tr id="SDIO_FN_1">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdio/sdio.fidl;l=9">SDIO_FN_1</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="SDIO_FN_2">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdio/sdio.fidl;l=10">SDIO_FN_2</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="SDIO_MAX_FUNCS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdio/sdio.fidl;l=12">SDIO_MAX_FUNCS</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Including func 0</p>

</td>
        </tr>
    
</table>



