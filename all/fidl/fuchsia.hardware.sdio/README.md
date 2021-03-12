[TOC]

# fuchsia.hardware.sdio


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=68)*


### DisableFn {#fuchsia.hardware.sdio/Device.DisableFn}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFn_Result'>Device_DisableFn_Result</a></code>
            </td>
        </tr></table>

### DisableFnIntr {#fuchsia.hardware.sdio/Device.DisableFnIntr}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFnIntr_Result'>Device_DisableFnIntr_Result</a></code>
            </td>
        </tr></table>

### DoRwByte {#fuchsia.hardware.sdio/Device.DoRwByte}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_DoRwByte_Result'>Device_DoRwByte_Result</a></code>
            </td>
        </tr></table>

### DoRwTxn {#fuchsia.hardware.sdio/Device.DoRwTxn}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#SdioRwTxn'>SdioRwTxn</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_DoRwTxn_Result'>Device_DoRwTxn_Result</a></code>
            </td>
        </tr></table>

### DoVendorControlRwByte {#fuchsia.hardware.sdio/Device.DoVendorControlRwByte}

<p>Reads or writes to a vendor CCCR register. addr must be in [0xF0, 0xFF].</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_DoVendorControlRwByte_Result'>Device_DoVendorControlRwByte_Result</a></code>
            </td>
        </tr></table>

### EnableFn {#fuchsia.hardware.sdio/Device.EnableFn}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFn_Result'>Device_EnableFn_Result</a></code>
            </td>
        </tr></table>

### EnableFnIntr {#fuchsia.hardware.sdio/Device.EnableFnIntr}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFnIntr_Result'>Device_EnableFnIntr_Result</a></code>
            </td>
        </tr></table>

### GetBlockSize {#fuchsia.hardware.sdio/Device.GetBlockSize}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetBlockSize_Result'>Device_GetBlockSize_Result</a></code>
            </td>
        </tr></table>

### GetDevHwInfo {#fuchsia.hardware.sdio/Device.GetDevHwInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetDevHwInfo_Result'>Device_GetDevHwInfo_Result</a></code>
            </td>
        </tr></table>

### GetInBandIntr {#fuchsia.hardware.sdio/Device.GetInBandIntr}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetInBandIntr_Result'>Device_GetInBandIntr_Result</a></code>
            </td>
        </tr></table>

### IntrPending {#fuchsia.hardware.sdio/Device.IntrPending}

<p>Returns true if an interrupt is pending for function fn_idx, false otherwise.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_IntrPending_Result'>Device_IntrPending_Result</a></code>
            </td>
        </tr></table>

### IoAbort {#fuchsia.hardware.sdio/Device.IoAbort}

<p>The following functions access the card common control registers (CCCR) on function 0.
Aborts an I/O operation occurring on the specified function.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_IoAbort_Result'>Device_IoAbort_Result</a></code>
            </td>
        </tr></table>

### UpdateBlockSize {#fuchsia.hardware.sdio/Device.UpdateBlockSize}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_UpdateBlockSize_Result'>Device_UpdateBlockSize_Result</a></code>
            </td>
        </tr></table>

## Sdio {#Sdio}
*Defined in [fuchsia.hardware.sdio/sdio.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.sdio/sdio.banjo;l=80)*


### DisableFn {#fuchsia.hardware.sdio/Sdio.DisableFn}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DisableFnIntr {#fuchsia.hardware.sdio/Sdio.DisableFnIntr}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DoRwByte {#fuchsia.hardware.sdio/Sdio.DoRwByte}


#### Request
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


#### Response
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

### DoRwTxn {#fuchsia.hardware.sdio/Sdio.DoRwTxn}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#SdioRwTxn'>SdioRwTxn</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DoRwTxnNew {#fuchsia.hardware.sdio/Sdio.DoRwTxnNew}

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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#SdioRwTxnNew'>SdioRwTxnNew</a></code>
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

### DoVendorControlRwByte {#fuchsia.hardware.sdio/Sdio.DoVendorControlRwByte}

<p>Reads or writes to a vendor CCCR register. addr must be in [0xF0, 0xFF].</p>

#### Request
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


#### Response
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

### EnableFn {#fuchsia.hardware.sdio/Sdio.EnableFn}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EnableFnIntr {#fuchsia.hardware.sdio/Sdio.EnableFnIntr}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetBlockSize {#fuchsia.hardware.sdio/Sdio.GetBlockSize}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### GetDevHwInfo {#fuchsia.hardware.sdio/Sdio.GetDevHwInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### GetInBandIntr {#fuchsia.hardware.sdio/Sdio.GetInBandIntr}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### IntrPending {#fuchsia.hardware.sdio/Sdio.IntrPending}

<p>Returns true if an interrupt is pending for function fn_idx, false otherwise.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### IoAbort {#fuchsia.hardware.sdio/Sdio.IoAbort}

<p>The following functions access the card common control registers (CCCR) on function 0.
Aborts an I/O operation occurring on the specified function.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RegisterVmo {#fuchsia.hardware.sdio/Sdio.RegisterVmo}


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
        </tr><tr>
            <td><code>vmo_rights</code></td>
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

### RunDiagnostics {#fuchsia.hardware.sdio/Sdio.RunDiagnostics}

<p>Runs tests and logs the results in order to diagnose issues with the bus. Clients should
call this before shutting down due to unrecoverable errors. This method may block for some
time to send commands to the card, so it should be the last call made by the client.
Note: SDIO devices may have different drivers bound to different functions. Clients must not
call RunDiagnostics in these cases, since doing so could interfere with other clients.
TODO(fxbug.dev/64166): Remove this when the SDIO issues have been investigated.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### UnregisterVmo {#fuchsia.hardware.sdio/Sdio.UnregisterVmo}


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

### UpdateBlockSize {#fuchsia.hardware.sdio/Sdio.UpdateBlockSize}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_DisableFnIntr_Response {#Device_DisableFnIntr_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=73)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_DisableFn_Response {#Device_DisableFn_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=71)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_DoRwByte_Response {#Device_DoRwByte_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=77)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_DoRwByte_Response.read_byte">
            <td><code>read_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_DoRwTxn_Response {#Device_DoRwTxn_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=76)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_DoRwTxn_Response.txn">
            <td><code>txn</code></td>
            <td>
                <code><a class='link' href='#SdioRwTxn'>SdioRwTxn</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_DoVendorControlRwByte_Response {#Device_DoVendorControlRwByte_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=86)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_DoVendorControlRwByte_Response.read_byte">
            <td><code>read_byte</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_EnableFnIntr_Response {#Device_EnableFnIntr_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=72)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_EnableFn_Response {#Device_EnableFn_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=70)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_GetBlockSize_Response {#Device_GetBlockSize_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=75)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetBlockSize_Response.cur_blk_size">
            <td><code>cur_blk_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetDevHwInfo_Response {#Device_GetDevHwInfo_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=69)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetDevHwInfo_Response.hw_info">
            <td><code>hw_info</code></td>
            <td>
                <code><a class='link' href='#SdioHwInfo'>SdioHwInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetInBandIntr_Response {#Device_GetInBandIntr_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=78)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetInBandIntr_Response.irq">
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_IntrPending_Response {#Device_IntrPending_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=83)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_IntrPending_Response.pending">
            <td><code>pending</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_IoAbort_Response {#Device_IoAbort_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=81)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_UpdateBlockSize_Response {#Device_UpdateBlockSize_Response}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=74)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SdioDeviceHwInfo {#SdioDeviceHwInfo}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=40)*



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
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioDeviceHwInfo.cccr_vsn">
            <td><code>cccr_vsn</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioDeviceHwInfo.caps">
            <td><code>caps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SdioDeviceHwInfo {#SdioDeviceHwInfo}
*Defined in [fuchsia.hardware.sdio/sdio.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.sdio/sdio.banjo;l=43)*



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
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioDeviceHwInfo.cccr_vsn">
            <td><code>cccr_vsn</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioDeviceHwInfo.caps">
            <td><code>caps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SdioFuncHwInfo {#SdioFuncHwInfo}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioFuncHwInfo.manufacturer_id">
            <td><code>manufacturer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.product_id">
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.max_blk_size">
            <td><code>max_blk_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.max_tran_speed">
            <td><code>max_tran_speed</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.fn_intf_code">
            <td><code>fn_intf_code</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SdioFuncHwInfo {#SdioFuncHwInfo}
*Defined in [fuchsia.hardware.sdio/sdio.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.sdio/sdio.banjo;l=15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioFuncHwInfo.manufacturer_id">
            <td><code>manufacturer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.product_id">
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.max_blk_size">
            <td><code>max_blk_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.max_tran_speed">
            <td><code>max_tran_speed</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioFuncHwInfo.fn_intf_code">
            <td><code>fn_intf_code</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SdioHwInfo {#SdioHwInfo}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=48)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioHwInfo.dev_hw_info">
            <td><code>dev_hw_info</code></td>
            <td>
                <code><a class='link' href='#SdioDeviceHwInfo'>SdioDeviceHwInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioHwInfo.funcs_hw_info">
            <td><code>funcs_hw_info</code></td>
            <td>
                <code>[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioHwInfo.host_max_transfer_size">
            <td><code>host_max_transfer_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SdioHwInfo {#SdioHwInfo}
*Defined in [fuchsia.hardware.sdio/sdio.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.sdio/sdio.banjo;l=51)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioHwInfo.dev_hw_info">
            <td><code>dev_hw_info</code></td>
            <td>
                <code><a class='link' href='#SdioDeviceHwInfo'>SdioDeviceHwInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioHwInfo.funcs_hw_info">
            <td><code>funcs_hw_info</code></td>
            <td>
                <code>[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioHwInfo.host_max_transfer_size">
            <td><code>host_max_transfer_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SdioRwTxn {#SdioRwTxn}
*Defined in [fuchsia.hardware.sdio/sdio.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.sdio/sdio.banjo;l=65)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioRwTxn.addr">
            <td><code>addr</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.data_size">
            <td><code>data_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.incr">
            <td><code>incr</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.write">
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.use_dma">
            <td><code>use_dma</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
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

### SdioRwTxn {#SdioRwTxn}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=54)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioRwTxn.addr">
            <td><code>addr</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.data_size">
            <td><code>data_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.incr">
            <td><code>incr</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.write">
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioRwTxn.use_dma">
            <td><code>use_dma</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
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

### SdioRwTxnNew {#SdioRwTxnNew}
*Defined in [fuchsia.hardware.sdio/sdio.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.sdio/sdio.banjo;l=57)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdioRwTxnNew.addr">
            <td><code>addr</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioRwTxnNew.incr">
            <td><code>incr</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioRwTxnNew.write">
            <td><code>write</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SdioRwTxnNew.buffers">
            <td><code>buffers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.sdmmc/'>fuchsia.hardware.sdmmc</a>/<a class='link' href='../fuchsia.hardware.sdmmc/#SdmmcBufferRegion'>SdmmcBufferRegion</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### SDIO_CARD {#SDIO_CARD}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.sdio/sdio.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.sdio/sdio.banjo;l=23)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SDIO_CARD.MULTI_BLOCK">
            <td><code>MULTI_BLOCK</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.SRW">
            <td><code>SRW</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.DIRECT_COMMAND">
            <td><code>DIRECT_COMMAND</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.SUSPEND_RESUME">
            <td><code>SUSPEND_RESUME</code></td>
            <td><code>8</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.LOW_SPEED">
            <td><code>LOW_SPEED</code></td>
            <td><code>16</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.HIGH_SPEED">
            <td><code>HIGH_SPEED</code></td>
            <td><code>32</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.HIGH_POWER">
            <td><code>HIGH_POWER</code></td>
            <td><code>64</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.FOUR_BIT_BUS">
            <td><code>FOUR_BIT_BUS</code></td>
            <td><code>128</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.HS_SDR12">
            <td><code>HS_SDR12</code></td>
            <td><code>256</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.HS_SDR25">
            <td><code>HS_SDR25</code></td>
            <td><code>512</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.UHS_SDR50">
            <td><code>UHS_SDR50</code></td>
            <td><code>1024</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.UHS_SDR104">
            <td><code>UHS_SDR104</code></td>
            <td><code>2048</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.UHS_DDR50">
            <td><code>UHS_DDR50</code></td>
            <td><code>4096</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.TYPE_A">
            <td><code>TYPE_A</code></td>
            <td><code>8192</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.TYPE_B">
            <td><code>TYPE_B</code></td>
            <td><code>16384</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.TYPE_C">
            <td><code>TYPE_C</code></td>
            <td><code>32768</code></td>
            <td></td>
        </tr><tr id="SDIO_CARD.TYPE_D">
            <td><code>TYPE_D</code></td>
            <td><code>65536</code></td>
            <td></td>
        </tr></table>

### SdioDeviceCapabilities {#SdioDeviceCapabilities}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=20)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SdioDeviceCapabilities.MULTI_BLOCK">
            <td><code>MULTI_BLOCK</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.SRW">
            <td><code>SRW</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.DIRECT_COMMAND">
            <td><code>DIRECT_COMMAND</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.SUSPEND_RESUME">
            <td><code>SUSPEND_RESUME</code></td>
            <td><code>8</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.LOW_SPEED">
            <td><code>LOW_SPEED</code></td>
            <td><code>16</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.HIGH_SPEED">
            <td><code>HIGH_SPEED</code></td>
            <td><code>32</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.HIGH_POWER">
            <td><code>HIGH_POWER</code></td>
            <td><code>64</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.FOUR_BIT_BUS">
            <td><code>FOUR_BIT_BUS</code></td>
            <td><code>128</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.HS_SDR12">
            <td><code>HS_SDR12</code></td>
            <td><code>256</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.HS_SDR25">
            <td><code>HS_SDR25</code></td>
            <td><code>512</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.UHS_SDR50">
            <td><code>UHS_SDR50</code></td>
            <td><code>1024</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.UHS_SDR104">
            <td><code>UHS_SDR104</code></td>
            <td><code>2048</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.UHS_DDR50">
            <td><code>UHS_DDR50</code></td>
            <td><code>4096</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.TYPE_A">
            <td><code>TYPE_A</code></td>
            <td><code>8192</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.TYPE_B">
            <td><code>TYPE_B</code></td>
            <td><code>16384</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.TYPE_C">
            <td><code>TYPE_C</code></td>
            <td><code>32768</code></td>
            <td></td>
        </tr><tr id="SdioDeviceCapabilities.TYPE_D">
            <td><code>TYPE_D</code></td>
            <td><code>65536</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Device_DisableFnIntr_Result {#Device_DisableFnIntr_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=73)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_DisableFnIntr_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFnIntr_Response'>Device_DisableFnIntr_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_DisableFnIntr_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_DisableFn_Result {#Device_DisableFn_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=71)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_DisableFn_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DisableFn_Response'>Device_DisableFn_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_DisableFn_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_DoRwByte_Result {#Device_DoRwByte_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=77)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_DoRwByte_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DoRwByte_Response'>Device_DoRwByte_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_DoRwByte_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_DoRwTxn_Result {#Device_DoRwTxn_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=76)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_DoRwTxn_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DoRwTxn_Response'>Device_DoRwTxn_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_DoRwTxn_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_DoVendorControlRwByte_Result {#Device_DoVendorControlRwByte_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=86)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_DoVendorControlRwByte_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_DoVendorControlRwByte_Response'>Device_DoVendorControlRwByte_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_DoVendorControlRwByte_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_EnableFnIntr_Result {#Device_EnableFnIntr_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=72)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_EnableFnIntr_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFnIntr_Response'>Device_EnableFnIntr_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_EnableFnIntr_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_EnableFn_Result {#Device_EnableFn_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=70)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_EnableFn_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_EnableFn_Response'>Device_EnableFn_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_EnableFn_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_GetBlockSize_Result {#Device_GetBlockSize_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=75)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetBlockSize_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetBlockSize_Response'>Device_GetBlockSize_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_GetBlockSize_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_GetDevHwInfo_Result {#Device_GetDevHwInfo_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=69)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetDevHwInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetDevHwInfo_Response'>Device_GetDevHwInfo_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_GetDevHwInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_GetInBandIntr_Result {#Device_GetInBandIntr_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=78)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetInBandIntr_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetInBandIntr_Response'>Device_GetInBandIntr_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_GetInBandIntr_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_IntrPending_Result {#Device_IntrPending_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=83)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_IntrPending_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_IntrPending_Response'>Device_IntrPending_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_IntrPending_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_IoAbort_Result {#Device_IoAbort_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=81)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_IoAbort_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_IoAbort_Response'>Device_IoAbort_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_IoAbort_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_UpdateBlockSize_Result {#Device_UpdateBlockSize_Result}
*Defined in [fuchsia.hardware.sdio/sdio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=74)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_UpdateBlockSize_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_UpdateBlockSize_Response'>Device_UpdateBlockSize_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_UpdateBlockSize_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_TRANSFER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.sdio/sdio.fidl;l=10">MAX_TRANSFER_SIZE</a></td>
            <td>
                    <code>2097152</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>SDIO max block size is 2048, so this is an arbitrary limit of 1024 blocks.</p>
</td>
        </tr>
    <tr id="SDIO_FN_1">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.sdio/sdio.banjo;l=10">SDIO_FN_1</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="SDIO_FN_2">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.sdio/sdio.banjo;l=11">SDIO_FN_2</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="SDIO_MAX_FUNCS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.sdio/sdio.banjo;l=13">SDIO_MAX_FUNCS</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Including func 0</p>
</td>
        </tr>
    
</table>



