<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.sdmmc



## **PROTOCOLS**

## InBandInterrupt {#InBandInterrupt}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=154)*



### Callback {#InBandInterrupt.Callback}



#### Request {#InBandInterrupt.Callback_Request}
&lt;EMPTY&gt;


#### Response {#InBandInterrupt.Callback_Response}
&lt;EMPTY&gt;

## Sdmmc {#Sdmmc}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=160)*



### HostInfo {#Sdmmc.HostInfo}

<p>Get host info.</p>


#### Request {#Sdmmc.HostInfo_Request}
&lt;EMPTY&gt;


#### Response {#Sdmmc.HostInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#SdmmcHostInfo'>SdmmcHostInfo</a></code>
            </td>
        </tr></table>

### HwReset {#Sdmmc.HwReset}

<p>Issue a hw reset.</p>


#### Request {#Sdmmc.HwReset_Request}
&lt;EMPTY&gt;


#### Response {#Sdmmc.HwReset_Response}
&lt;EMPTY&gt;

### PerformTuning {#Sdmmc.PerformTuning}

<p>Perform tuning.</p>


#### Request {#Sdmmc.PerformTuning_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cmd_idx</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Sdmmc.PerformTuning_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RegisterInBandInterrupt {#Sdmmc.RegisterInBandInterrupt}



#### Request {#Sdmmc.RegisterInBandInterrupt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interrupt_cb</code></td>
            <td>
                <code><a class='link' href='#InBandInterrupt'>InBandInterrupt</a></code>
            </td>
        </tr></table>


#### Response {#Sdmmc.RegisterInBandInterrupt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RegisterVmo {#Sdmmc.RegisterVmo}

<p>In the methods below, vmo_id is used to uniquely identify a VMO that will be passed to
Request in an SdmmcBufferRegion. VMO IDs are chosen by the caller, and may be any uint32
value.
Registers a VMO and transfers ownership to the protocol implementation. vmo_rights is a bit
field containing SdmmcVmoRight values, and determines the read/write permissions used by
the implementation when pinning or mapping the VMO. The implementation may pin vmo during
this call or any time it is used in a request, and may keep it pinned until the VMO is
unregistered. client_id may be in [0, SDMMC_MAX_CLIENT_ID] and identifies the ID space for
this VMO to be registered in (that is, two different VMOs may use the same ID if they are
registered for different clients).</p>


#### Request {#Sdmmc.RegisterVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>client_id</code></td>
            <td>
                <code>uint8</code>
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


#### Response {#Sdmmc.RegisterVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Request {#Sdmmc.Request}

<p>Issue a request.</p>


#### Request {#Sdmmc.Request_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#SdmmcReq'>SdmmcReq</a></code>
            </td>
        </tr></table>


#### Response {#Sdmmc.Request_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RequestNew {#Sdmmc.RequestNew}

<p>Perform the request. The protocol implementation chooses whether or not to use DMA depending
on the properties of the request and the capabilities of the controller.</p>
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


#### Request {#Sdmmc.RequestNew_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#SdmmcReqNew'>SdmmcReqNew</a></code>
            </td>
        </tr></table>


#### Response {#Sdmmc.RequestNew_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>response</code></td>
            <td>
                <code>uint32[4]</code>
            </td>
        </tr></table>

### SetBusFreq {#Sdmmc.SetBusFreq}

<p>Set bus frequency, zero means disable the clock to the card.</p>


#### Request {#Sdmmc.SetBusFreq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bus_freq</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Sdmmc.SetBusFreq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBusWidth {#Sdmmc.SetBusWidth}

<p>Set bus width.</p>


#### Request {#Sdmmc.SetBusWidth_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bus_width</code></td>
            <td>
                <code><a class='link' href='#SdmmcBusWidth'>SdmmcBusWidth</a></code>
            </td>
        </tr></table>


#### Response {#Sdmmc.SetBusWidth_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetSignalVoltage {#Sdmmc.SetSignalVoltage}

<p>Set signal voltage.</p>


#### Request {#Sdmmc.SetSignalVoltage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>voltage</code></td>
            <td>
                <code><a class='link' href='#SdmmcVoltage'>SdmmcVoltage</a></code>
            </td>
        </tr></table>


#### Response {#Sdmmc.SetSignalVoltage_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetTiming {#Sdmmc.SetTiming}

<p>Set mmc timing.</p>


#### Request {#Sdmmc.SetTiming_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timing</code></td>
            <td>
                <code><a class='link' href='#SdmmcTiming'>SdmmcTiming</a></code>
            </td>
        </tr></table>


#### Response {#Sdmmc.SetTiming_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UnregisterVmo {#Sdmmc.UnregisterVmo}

<p>The callee unmaps/unpins the VMO and returns ownership to the caller.</p>


#### Request {#Sdmmc.UnregisterVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>client_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Sdmmc.UnregisterVmo_Response}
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

### SdmmcBufferRegion [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SdmmcBufferRegion data-text="SdmmcBufferRegion"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=52)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdmmcBufferRegion.buffer">
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='#SdmmcBuffer'>SdmmcBuffer</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcBufferRegion.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#SdmmcBufferType'>SdmmcBufferType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcBufferRegion.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset into the VMO to start reading or writing. This is relative to the offset passed to
RegisterVmo if type is VMO_ID.</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcBufferRegion.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes to read from or write to this buffer region.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### SdmmcHostInfo  {#SdmmcHostInfo data-text="SdmmcHostInfo"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=135)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdmmcHostInfo.caps">
            <td><code>caps</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Controller capabilities</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcHostInfo.max_transfer_size">
            <td><code>max_transfer_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Maximum data request size</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcHostInfo.max_transfer_size_non_dma">
            <td><code>max_transfer_size_non_dma</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcHostInfo.max_buffer_regions">
            <td><code>max_buffer_regions</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of buffer regions that may be used in a single request.</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcHostInfo.prefs">
            <td><code>prefs</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Host specific preferences</p>

</td>
            <td>No default</td>
        </tr>
</table>

### SdmmcReq [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SdmmcReq data-text="SdmmcReq"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=86)*

<p>sdmmc requests. one per command</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdmmcReq.cmd_idx">
            <td><code>cmd_idx</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.cmd_flags">
            <td><code>cmd_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.arg">
            <td><code>arg</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.blockcount">
            <td><code>blockcount</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>data command parameters</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.blocksize">
            <td><code>blocksize</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.use_dma">
            <td><code>use_dma</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.dma_vmo">
            <td><code>dma_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Used if use_dma is true</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.virt">
            <td><code>virt</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Used if use_dma is false</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.buf_offset">
            <td><code>buf_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>offset into dma_vmo or virt</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.pmt">
            <td><code>pmt</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.suppress_error_messages">
            <td><code>suppress_error_messages</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the SDMMC driver should reduce the log level of any error
messages that this request produces. This will be set on requests for
which errors are expected or not fatal.</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.response">
            <td><code>response</code></td>
            <td>
                <code>uint32[4]</code>
            </td>
            <td><p>response data</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcReq.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>status</p>

</td>
            <td>No default</td>
        </tr>
</table>

### SdmmcReqNew [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SdmmcReqNew data-text="SdmmcReqNew"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=62)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SdmmcReqNew.cmd_idx">
            <td><code>cmd_idx</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcReqNew.cmd_flags">
            <td><code>cmd_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcReqNew.arg">
            <td><code>arg</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcReqNew.blocksize">
            <td><code>blocksize</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SdmmcReqNew.suppress_error_messages">
            <td><code>suppress_error_messages</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the SDMMC driver should reduce the log level of any error
messages that this request produces. This will be set on requests for
which errors are expected or not fatal.</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcReqNew.client_id">
            <td><code>client_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The client ID for this request. Only VMOs registered with this client may be present in
buffers below.</p>

</td>
            <td>No default</td>
        </tr><tr id="SdmmcReqNew.buffers">
            <td><code>buffers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SdmmcBufferRegion'>SdmmcBufferRegion</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### SdmmcBufferType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SdmmcBufferType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=47)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SdmmcBufferType.VMO_ID">
            <td><code>VMO_ID</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SdmmcBufferType.VMO_HANDLE">
            <td><code>VMO_HANDLE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### SdmmcBusWidth [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SdmmcBusWidth}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=18)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SdmmcBusWidth.ONE">
            <td><code>ONE</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="SdmmcBusWidth.FOUR">
            <td><code>FOUR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SdmmcBusWidth.EIGHT">
            <td><code>EIGHT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="SdmmcBusWidth.MAX">
            <td><code>MAX</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### SdmmcHostCap [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SdmmcHostCap}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=117)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SdmmcHostCap.BUS_WIDTH_8">
            <td><code>BUS_WIDTH_8</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SdmmcHostCap.DMA">
            <td><code>DMA</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="SdmmcHostCap.VOLTAGE_330">
            <td><code>VOLTAGE_330</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="SdmmcHostCap.AUTO_CMD12">
            <td><code>AUTO_CMD12</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="SdmmcHostCap.SDR104">
            <td><code>SDR104</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="SdmmcHostCap.SDR50">
            <td><code>SDR50</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="SdmmcHostCap.DDR50">
            <td><code>DDR50</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="SdmmcHostCap.NO_TUNING_SDR50">
            <td><code>NO_TUNING_SDR50</code></td>
            <td><code>128</code></td>
            <td><p>The host does not require tuning for SDR50.</p>

</td>
        </tr></table>

### SdmmcHostPrefs [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SdmmcHostPrefs}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=129)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SdmmcHostPrefs.DISABLE_HS400">
            <td><code>DISABLE_HS400</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SdmmcHostPrefs.DISABLE_HS200">
            <td><code>DISABLE_HS200</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="SdmmcHostPrefs.DISABLE_HSDDR">
            <td><code>DISABLE_HSDDR</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### SdmmcTiming [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SdmmcTiming}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=25)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SdmmcTiming.LEGACY">
            <td><code>LEGACY</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="SdmmcTiming.HS">
            <td><code>HS</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SdmmcTiming.HSDDR">
            <td><code>HSDDR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="SdmmcTiming.HS200">
            <td><code>HS200</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="SdmmcTiming.HS400">
            <td><code>HS400</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="SdmmcTiming.SDR12">
            <td><code>SDR12</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="SdmmcTiming.SDR25">
            <td><code>SDR25</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="SdmmcTiming.SDR50">
            <td><code>SDR50</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="SdmmcTiming.SDR104">
            <td><code>SDR104</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="SdmmcTiming.DDR50">
            <td><code>DDR50</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="SdmmcTiming.MAX">
            <td><code>MAX</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr></table>

### SdmmcVmoRight [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SdmmcVmoRight}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=147)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SdmmcVmoRight.READ">
            <td><code>READ</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SdmmcVmoRight.WRITE">
            <td><code>WRITE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### SdmmcVoltage [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SdmmcVoltage}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SdmmcVoltage.V330">
            <td><code>V330</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="SdmmcVoltage.V180">
            <td><code>V180</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SdmmcVoltage.MAX">
            <td><code>MAX</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### SdmmcBuffer [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SdmmcBuffer data-text="SdmmcBuffer"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=39)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="SdmmcBuffer.vmo_id">
            <td>1</td>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The ID of a VMO that was previously registered.</p>

</td>
        </tr><tr id="SdmmcBuffer.vmo">
            <td>2</td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>An unregistered VMO of which the protocol implementation does not take ownership. The VMO is
pinned upon entering Request and is unpinned before returning.</p>

</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="SDMMC_MAX_CLIENT_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=10">SDMMC_MAX_CLIENT_ID</a></td>
            <td>
                    <code>7</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The max value of client_id fields below. There is no known need for more than eight clients at
the moment, however if that changes later this value will be increased.</p>

</td>
        </tr>
    <tr id="SDMMC_PAGES_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdmmc/sdmmc.fidl;l=83">SDMMC_PAGES_COUNT</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>number of pages per request - 2M per request
matches DMA_DESC_COUNT in dev/block/sdhci
(PAGE_SIZE / sizeof(zx_paddr_t))</p>

</td>
        </tr>
    
</table>



