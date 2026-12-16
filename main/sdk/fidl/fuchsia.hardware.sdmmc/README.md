<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.sdmmc

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Cqhci {#Cqhci}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=236)*


### DisableCqhci {#Cqhci.DisableCqhci}

<p>Disables the Command Queueing Engine.  <code>EnableCqhci</code> must have previously been called.  From
this point onwards, regular requests can be submitted (until <code>EnableCqhci</code> is called again).</p>



#### Request {#Cqhci.DisableCqhci_Request}

&lt;EMPTY&gt;


#### Response {#Cqhci.DisableCqhci_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Cqhci_DisableCqhci_Result'>Cqhci_DisableCqhci_Result</a></code>
            </td>
        </tr>
</table>

### EnableCqhci {#Cqhci.EnableCqhci}

<p>Enables the Command Queueing Engine.  The CQHCI driver is expected to already have called
<a class='link' href='#InitializeCommandQueueing'>InitializeCommandQueueing</a> to handle interrupts.
While CQHCI is enabled, it is the caller's responsibility to only submit regular requests
(via <a class='link' href='#Request'>Request</a>) via DCMD, or after disabling CQHCI.</p>



#### Request {#Cqhci.EnableCqhci_Request}

&lt;EMPTY&gt;


#### Response {#Cqhci.EnableCqhci_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Cqhci_EnableCqhci_Result'>Cqhci_EnableCqhci_Result</a></code>
            </td>
        </tr>
</table>

### InitializeCommandQueueing {#Cqhci.InitializeCommandQueueing}

<p>Initializes the CQHCI driver, providing it with all necessary resources.</p>
<p>This call is expected to be made once.  The server should reject any additional calls
until the peer end of <code>virtual_interrupt_lifeline</code> closes.</p>
<h1>Interrupt Delegation</h1>
<p>While the CQHCI driver is running, it takes over the physical IRQ object from its underlying
driver, and directly handles any CQHCI-specific interrupts.  Interrupts which it cannot
service (e.g. SDHCI interrupts) are forwarded to the underlying driver via
<code>virtual_interrupt</code>.  The server should service interrupts exactly as it normally would.
The CQHCI driver will wait for the virtual IRQ to be acked before acking the physical IRQ.</p>
<h1>Arguments</h1>
<ul>
<li><code>virtual_interrupt</code> - A virtual interrupt to monitor instead of the physical IRQ.
The CQHCI driver will use this to forward interrupts which it cannot directly service.</li>
<li><code>virtual_interrupt_lifeline</code> - A lifeline for the virtual interrupt.  The CQHCI
driver will destroy the peer end upon shutdown, which should be handled by the server as a
signal to stop monitoring the virtual interrupt and return to monitoring the physical
interrupt.</li>
</ul>
<h1>Returns</h1>
<ul>
<li><code>cqhci_mmio</code> and <code>cqhci_mmio_offset</code> - An MMIO for the CQHCI register block.
MMIO size minus offset must be at least 512 bytes as per the CQHCI specification.</li>
<li><code>sdhci_mmio</code> and <code>sdhci_mmio_offset</code> - An MMIO for the SDHCI register block.
MMIO size minus offset must be at least 512 bytes as per the SDHCI specification.</li>
<li><code>bti</code> - The BTI to use for pinning pages for DMA.</li>
<li><code>interrupt</code> - The physical interrupt to monitor.</li>
</ul>



#### Request {#Cqhci.InitializeCommandQueueing_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>virtual_interrupt</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>virtual_interrupt_lifeline</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Cqhci.InitializeCommandQueueing_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Cqhci_InitializeCommandQueueing_Result'>Cqhci_InitializeCommandQueueing_Result</a></code>
            </td>
        </tr>
</table>

## InBandInterrupt {#InBandInterrupt}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=136)*


### Callback {#InBandInterrupt.Callback}




#### Request {#InBandInterrupt.Callback_Request}

&lt;EMPTY&gt;


#### Response {#InBandInterrupt.Callback_Response}

&lt;EMPTY&gt;

## Sdmmc {#Sdmmc}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=142)*


### AckInBandInterrupt {#Sdmmc.AckInBandInterrupt}




#### Request {#Sdmmc.AckInBandInterrupt_Request}

&lt;EMPTY&gt;


### DisableCqhci {#Sdmmc.DisableCqhci}

<p>Disables the Command Queueing Engine.  <code>EnableCqhci</code> must have previously been called.  From
this point onwards, regular requests can be submitted (until <code>EnableCqhci</code> is called again).</p>



#### Request {#Sdmmc.DisableCqhci_Request}

&lt;EMPTY&gt;


#### Response {#Sdmmc.DisableCqhci_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Cqhci_DisableCqhci_Result'>Cqhci_DisableCqhci_Result</a></code>
            </td>
        </tr>
</table>

### EnableCqhci {#Sdmmc.EnableCqhci}

<p>Enables the Command Queueing Engine.  The CQHCI driver is expected to already have called
<a class='link' href='#InitializeCommandQueueing'>InitializeCommandQueueing</a> to handle interrupts.
While CQHCI is enabled, it is the caller's responsibility to only submit regular requests
(via <a class='link' href='#Request'>Request</a>) via DCMD, or after disabling CQHCI.</p>



#### Request {#Sdmmc.EnableCqhci_Request}

&lt;EMPTY&gt;


#### Response {#Sdmmc.EnableCqhci_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Cqhci_EnableCqhci_Result'>Cqhci_EnableCqhci_Result</a></code>
            </td>
        </tr>
</table>

### HostInfo {#Sdmmc.HostInfo}

<p>Get host info.</p>



#### Request {#Sdmmc.HostInfo_Request}

&lt;EMPTY&gt;


#### Response {#Sdmmc.HostInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_HostInfo_Result'>Sdmmc_HostInfo_Result</a></code>
            </td>
        </tr>
</table>

### HwReset {#Sdmmc.HwReset}

<p>Issue a hw reset.</p>



#### Request {#Sdmmc.HwReset_Request}

&lt;EMPTY&gt;


#### Response {#Sdmmc.HwReset_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_HwReset_Result'>Sdmmc_HwReset_Result</a></code>
            </td>
        </tr>
</table>

### InitializeCommandQueueing {#Sdmmc.InitializeCommandQueueing}

<p>Initializes the CQHCI driver, providing it with all necessary resources.</p>
<p>This call is expected to be made once.  The server should reject any additional calls
until the peer end of <code>virtual_interrupt_lifeline</code> closes.</p>
<h1>Interrupt Delegation</h1>
<p>While the CQHCI driver is running, it takes over the physical IRQ object from its underlying
driver, and directly handles any CQHCI-specific interrupts.  Interrupts which it cannot
service (e.g. SDHCI interrupts) are forwarded to the underlying driver via
<code>virtual_interrupt</code>.  The server should service interrupts exactly as it normally would.
The CQHCI driver will wait for the virtual IRQ to be acked before acking the physical IRQ.</p>
<h1>Arguments</h1>
<ul>
<li><code>virtual_interrupt</code> - A virtual interrupt to monitor instead of the physical IRQ.
The CQHCI driver will use this to forward interrupts which it cannot directly service.</li>
<li><code>virtual_interrupt_lifeline</code> - A lifeline for the virtual interrupt.  The CQHCI
driver will destroy the peer end upon shutdown, which should be handled by the server as a
signal to stop monitoring the virtual interrupt and return to monitoring the physical
interrupt.</li>
</ul>
<h1>Returns</h1>
<ul>
<li><code>cqhci_mmio</code> and <code>cqhci_mmio_offset</code> - An MMIO for the CQHCI register block.
MMIO size minus offset must be at least 512 bytes as per the CQHCI specification.</li>
<li><code>sdhci_mmio</code> and <code>sdhci_mmio_offset</code> - An MMIO for the SDHCI register block.
MMIO size minus offset must be at least 512 bytes as per the SDHCI specification.</li>
<li><code>bti</code> - The BTI to use for pinning pages for DMA.</li>
<li><code>interrupt</code> - The physical interrupt to monitor.</li>
</ul>



#### Request {#Sdmmc.InitializeCommandQueueing_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>virtual_interrupt</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>virtual_interrupt_lifeline</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Sdmmc.InitializeCommandQueueing_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Cqhci_InitializeCommandQueueing_Result'>Cqhci_InitializeCommandQueueing_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Sdmmc.PerformTuning_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_PerformTuning_Result'>Sdmmc_PerformTuning_Result</a></code>
            </td>
        </tr>
</table>

### RegisterInBandInterrupt {#Sdmmc.RegisterInBandInterrupt}

<p>Register the given callback to be called when an in-band interrupt is received from the
card. Before calling the callback the protocol implementation will disable the in-band
interrupt in the controller. In-band interrupts can be re-enabled by calling
<code>AckInBandInterrupt()</code> once the previous interrupt has been handled by the client.</p>



#### Request {#Sdmmc.RegisterInBandInterrupt_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>interrupt_cb</code></td>
            <td>
                <code>client_end:<a class='link' href='#InBandInterrupt'>InBandInterrupt</a></code>
            </td>
        </tr>
</table>


#### Response {#Sdmmc.RegisterInBandInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_RegisterInBandInterrupt_Result'>Sdmmc_RegisterInBandInterrupt_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
        <tr>
            <td><code>client_id</code></td>
            <td>
                <code>uint8</code>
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
                <code><a class='link' href='#SdmmcVmoRight'>SdmmcVmoRight</a></code>
            </td>
        </tr>
</table>


#### Response {#Sdmmc.RegisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_RegisterVmo_Result'>Sdmmc_RegisterVmo_Result</a></code>
            </td>
        </tr>
</table>

### Request {#Sdmmc.Request}

<p>Perform the requests in order, atomically (i.e., no intervening requests). Furthermore,
calls are replied to in the order they are received. If an error occurs, abort any remaining
requests. Else, return the response of the last request.</p>
<p>The protocol implementation chooses whether or not to use DMA
depending on the properties of the request and the capabilities of the controller.</p>
<p>Clients are responsible for performing the following cache operations:</p>
<p>After read requests:</p>
<ul>
<li>Call zx_cache_flush with ZX_CACHE_FLUSH_DATA | ZX_CACHE_FLUSH_INVALIDATE on buffers that
have been mapped by the client.</li>
<li>Call zx_vmo_op_range with ZX_VMO_OP_CACHE_CLEAN_INVALIDATE on all other buffers.</li>
</ul>
<p>Note that writing to any portion of a buffer before Request has returned can corrupt the
received data.</p>
<p>Before write requests:</p>
<ul>
<li>Call zx_cache_flush with ZX_CACHE_FLUSH_DATA on buffers that have been mapped by the
client.</li>
<li>Call zx_vmo_op_range with ZX_VMO_OP_CACHE_CLEAN on all other buffers.</li>
</ul>



#### Request {#Sdmmc.Request_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>reqs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SdmmcReq'>SdmmcReq</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Sdmmc.Request_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_Request_Result'>Sdmmc_Request_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Sdmmc.SetBusFreq_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_SetBusFreq_Result'>Sdmmc_SetBusFreq_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Sdmmc.SetBusWidth_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_SetBusWidth_Result'>Sdmmc_SetBusWidth_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Sdmmc.SetSignalVoltage_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_SetSignalVoltage_Result'>Sdmmc_SetSignalVoltage_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Sdmmc.SetTiming_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_SetTiming_Result'>Sdmmc_SetTiming_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
        <tr>
            <td><code>client_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#Sdmmc.UnregisterVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_UnregisterVmo_Result'>Sdmmc_UnregisterVmo_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Cqhci_DisableCqhci_Response  {#Cqhci_DisableCqhci_Response data-text="Cqhci_DisableCqhci_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=287)*

&lt;EMPTY&gt;

### Cqhci_EnableCqhci_Response  {#Cqhci_EnableCqhci_Response data-text="Cqhci_EnableCqhci_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=283)*

&lt;EMPTY&gt;

### Cqhci_InitializeCommandQueueing_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Cqhci_InitializeCommandQueueing_Response data-text="Cqhci_InitializeCommandQueueing_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=270)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Cqhci_InitializeCommandQueueing_Response.cqhci_mmio">
            <td><code>cqhci_mmio</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Cqhci_InitializeCommandQueueing_Response.cqhci_mmio_offset">
            <td><code>cqhci_mmio_offset</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Off'>Off</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Cqhci_InitializeCommandQueueing_Response.sdhci_mmio">
            <td><code>sdhci_mmio</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Cqhci_InitializeCommandQueueing_Response.sdhci_mmio_offset">
            <td><code>sdhci_mmio_offset</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Off'>Off</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Cqhci_InitializeCommandQueueing_Response.bti">
            <td><code>bti</code></td>
            <td>
                <code>handle&lt;bti&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Cqhci_InitializeCommandQueueing_Response.interrupt">
            <td><code>interrupt</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SdmmcBufferRegion [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SdmmcBufferRegion data-text="SdmmcBufferRegion"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=57)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SdmmcBufferRegion.buffer">
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='#SdmmcBuffer'>SdmmcBuffer</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcBufferRegion.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset into the VMO to start reading or writing. This is relative to the offset passed to
RegisterVmo if type is VMO_ID.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcBufferRegion.size">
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
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=119)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SdmmcHostInfo.caps">
            <td><code>caps</code></td>
            <td>
                <code><a class='link' href='#SdmmcHostCap'>SdmmcHostCap</a></code>
            </td>
            <td><p>Controller capabilities</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcHostInfo.max_transfer_size">
            <td><code>max_transfer_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum data request size, in bytes.
Set to MAX_TRANSFER_UNBOUNDED if no such maximum exists.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcHostInfo.max_buffer_regions">
            <td><code>max_buffer_regions</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of buffer regions that may be used in a single request.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SdmmcReq [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SdmmcReq data-text="SdmmcReq"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=66)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SdmmcReq.cmd_idx">
            <td><code>cmd_idx</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcReq.cmd_flags">
            <td><code>cmd_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcReq.arg">
            <td><code>arg</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcReq.blocksize">
            <td><code>blocksize</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcReq.suppress_error_messages">
            <td><code>suppress_error_messages</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the SDMMC driver should reduce the log level of any error
messages that this request produces. This will be set on requests for
which errors are expected or not fatal.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcReq.client_id">
            <td><code>client_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The client ID for this request. Only VMOs registered with this client may be present in
buffers below.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcReq.use_inline_crypto">
            <td><code>use_inline_crypto</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the <code>slot</code> and <code>dun</code> will be used to encrypt/decrypt this request.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcReq.slot">
            <td><code>slot</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The key slot used to encrypt/decrypt the bytes in this request.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcReq.dun">
            <td><code>dun</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The data unit number used as an initialization vector for this encrypted IO request.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SdmmcReq.buffers">
            <td><code>buffers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SdmmcBufferRegion'>SdmmcBufferRegion</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sdmmc_HostInfo_Response  {#Sdmmc_HostInfo_Response data-text="Sdmmc_HostInfo_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=144)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Sdmmc_HostInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#SdmmcHostInfo'>SdmmcHostInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sdmmc_HwReset_Response  {#Sdmmc_HwReset_Response data-text="Sdmmc_HwReset_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=164)*

&lt;EMPTY&gt;

### Sdmmc_PerformTuning_Response  {#Sdmmc_PerformTuning_Response data-text="Sdmmc_PerformTuning_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=168)*

&lt;EMPTY&gt;

### Sdmmc_RegisterInBandInterrupt_Response  {#Sdmmc_RegisterInBandInterrupt_Response data-text="Sdmmc_RegisterInBandInterrupt_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=176)*

&lt;EMPTY&gt;

### Sdmmc_RegisterVmo_Response  {#Sdmmc_RegisterVmo_Response data-text="Sdmmc_RegisterVmo_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=196)*

&lt;EMPTY&gt;

### Sdmmc_Request_Response  {#Sdmmc_Request_Response data-text="Sdmmc_Request_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=228)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Sdmmc_Request_Response.response">
            <td><code>response</code></td>
            <td>
                <code>array&lt;uint32,&nbsp;4&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sdmmc_SetBusFreq_Response  {#Sdmmc_SetBusFreq_Response data-text="Sdmmc_SetBusFreq_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=158)*

&lt;EMPTY&gt;

### Sdmmc_SetBusWidth_Response  {#Sdmmc_SetBusWidth_Response data-text="Sdmmc_SetBusWidth_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=154)*

&lt;EMPTY&gt;

### Sdmmc_SetSignalVoltage_Response  {#Sdmmc_SetSignalVoltage_Response data-text="Sdmmc_SetSignalVoltage_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=150)*

&lt;EMPTY&gt;

### Sdmmc_SetTiming_Response  {#Sdmmc_SetTiming_Response data-text="Sdmmc_SetTiming_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=162)*

&lt;EMPTY&gt;

### Sdmmc_UnregisterVmo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Sdmmc_UnregisterVmo_Response data-text="Sdmmc_UnregisterVmo_Response"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=201)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Sdmmc_UnregisterVmo_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### SdmmcBusWidth [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SdmmcBusWidth data-text="SdmmcBusWidth"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=27)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SdmmcBusWidth.ONE">
<td><h3 id="SdmmcBusWidth.ONE" class="add-link hide-from-toc">ONE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcBusWidth.FOUR">
<td><h3 id="SdmmcBusWidth.FOUR" class="add-link hide-from-toc">FOUR</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcBusWidth.EIGHT">
<td><h3 id="SdmmcBusWidth.EIGHT" class="add-link hide-from-toc">EIGHT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcBusWidth.MAX">
<td><h3 id="SdmmcBusWidth.MAX" class="add-link hide-from-toc">MAX</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### SdmmcTiming [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SdmmcTiming data-text="SdmmcTiming"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=34)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SdmmcTiming.LEGACY">
<td><h3 id="SdmmcTiming.LEGACY" class="add-link hide-from-toc">LEGACY</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcTiming.HS">
<td><h3 id="SdmmcTiming.HS" class="add-link hide-from-toc">HS</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcTiming.HSDDR">
<td><h3 id="SdmmcTiming.HSDDR" class="add-link hide-from-toc">HSDDR</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcTiming.HS200">
<td><h3 id="SdmmcTiming.HS200" class="add-link hide-from-toc">HS200</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcTiming.HS400">
<td><h3 id="SdmmcTiming.HS400" class="add-link hide-from-toc">HS400</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcTiming.SDR12">
<td><h3 id="SdmmcTiming.SDR12" class="add-link hide-from-toc">SDR12</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcTiming.SDR25">
<td><h3 id="SdmmcTiming.SDR25" class="add-link hide-from-toc">SDR25</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcTiming.SDR50">
<td><h3 id="SdmmcTiming.SDR50" class="add-link hide-from-toc">SDR50</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcTiming.SDR104">
<td><h3 id="SdmmcTiming.SDR104" class="add-link hide-from-toc">SDR104</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcTiming.DDR50">
<td><h3 id="SdmmcTiming.DDR50" class="add-link hide-from-toc">DDR50</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcTiming.HS400_ENHANCED_STROBE">
<td><h3 id="SdmmcTiming.HS400_ENHANCED_STROBE" class="add-link hide-from-toc">HS400_ENHANCED_STROBE</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcTiming.MAX">
<td><h3 id="SdmmcTiming.MAX" class="add-link hide-from-toc">MAX</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
</table>

### SdmmcVoltage [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SdmmcVoltage data-text="SdmmcVoltage"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=21)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SdmmcVoltage.V330">
<td><h3 id="SdmmcVoltage.V330" class="add-link hide-from-toc">V330</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcVoltage.V180">
<td><h3 id="SdmmcVoltage.V180" class="add-link hide-from-toc">V180</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SdmmcVoltage.MAX">
<td><h3 id="SdmmcVoltage.MAX" class="add-link hide-from-toc">MAX</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### SdmmcMetadata  {#SdmmcMetadata data-text="SdmmcMetadata"}


*Defined in [fuchsia.hardware.sdmmc/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/metadata.fidl;l=10)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SdmmcMetadata.max_frequency">
<td><h3 id="SdmmcMetadata.max_frequency" class="add-link hide-from-toc">1</h3></td>
            <td><code>max_frequency</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum bus operating frequency. The SDMMC core driver will cap the bus frequency to this
level. The default value is UINT32_MAX if no metadata is specified.</p>
</td>
        </tr>
        <tr id="SdmmcMetadata.speed_capabilities">
<td><h3 id="SdmmcMetadata.speed_capabilities" class="add-link hide-from-toc">2</h3></td>
            <td><code>speed_capabilities</code></td>
            <td>
                <code><a class='link' href='#SdmmcHostPrefs'>SdmmcHostPrefs</a></code>
            </td>
            <td><p>Host-specific speed capabilities. The default value is 0 (no flags) if no metadata is
specified.</p>
</td>
        </tr>
        <tr id="SdmmcMetadata.enable_cache">
<td><h3 id="SdmmcMetadata.enable_cache" class="add-link hide-from-toc">3</h3></td>
            <td><code>enable_cache</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, utilize the on-device volatile cache. The default value is true if no metadata is
specified. Ignored if the attached device or inserted card does not have storage.</p>
</td>
        </tr>
        <tr id="SdmmcMetadata.removable">
<td><h3 id="SdmmcMetadata.removable" class="add-link hide-from-toc">4</h3></td>
            <td><code>removable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, this SDMMC controller corresponds to a removable card slot that may have an
MMC/SD/SDIO card inserted or removed at any time. In this case, failure to probe during
driver initialization is not considered fatal. The default value is false if no metadata is
specified.</p>
</td>
        </tr>
        <tr id="SdmmcMetadata.max_command_packing">
<td><h3 id="SdmmcMetadata.max_command_packing" class="add-link hide-from-toc">5</h3></td>
            <td><code>max_command_packing</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Use command packing (batching) up to this many commands. If zero, command packing is
disabled. The default value is 16 if no metadata is specified. Ignored if the attached
device or inserted card does not support command packing.</p>
</td>
        </tr>
        <tr id="SdmmcMetadata.use_fidl">
<td><h3 id="SdmmcMetadata.use_fidl" class="add-link hide-from-toc">6</h3></td>
            <td><code>use_fidl</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>complete. If true, use the FIDL SDMMC protocol. If false, use the Banjo SDMMC protocol. The
default value is true if no metadata is specified.</p>
</td>
        </tr>
        <tr id="SdmmcMetadata.instance_identifier">
<td><h3 id="SdmmcMetadata.instance_identifier" class="add-link hide-from-toc">7</h3></td>
            <td><code>instance_identifier</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>instead.
String identifier for the port instance. The default value is an empty string if no metadata
is specified.</p>
</td>
        </tr>
        <tr id="SdmmcMetadata.vccq_off_with_controller_off">
<td><h3 id="SdmmcMetadata.vccq_off_with_controller_off" class="add-link hide-from-toc">8</h3></td>
            <td><code>vccq_off_with_controller_off</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the controller driver turns off VCC and VCCQ when in the OFF state. In this case
the card must be re-initialized after leaving the OFF state. If not set (or if no metadata
is provided), the default value is false.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Cqhci_DisableCqhci_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Cqhci_DisableCqhci_Result data-text="Cqhci_DisableCqhci_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=287)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Cqhci_DisableCqhci_Result.response">
<td><h3 id="Cqhci_DisableCqhci_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Cqhci_DisableCqhci_Response'>Cqhci_DisableCqhci_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Cqhci_DisableCqhci_Result.err">
<td><h3 id="Cqhci_DisableCqhci_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Cqhci_EnableCqhci_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Cqhci_EnableCqhci_Result data-text="Cqhci_EnableCqhci_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=283)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Cqhci_EnableCqhci_Result.response">
<td><h3 id="Cqhci_EnableCqhci_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Cqhci_EnableCqhci_Response'>Cqhci_EnableCqhci_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Cqhci_EnableCqhci_Result.err">
<td><h3 id="Cqhci_EnableCqhci_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Cqhci_InitializeCommandQueueing_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Cqhci_InitializeCommandQueueing_Result data-text="Cqhci_InitializeCommandQueueing_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=270)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Cqhci_InitializeCommandQueueing_Result.response">
<td><h3 id="Cqhci_InitializeCommandQueueing_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Cqhci_InitializeCommandQueueing_Response'>Cqhci_InitializeCommandQueueing_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Cqhci_InitializeCommandQueueing_Result.err">
<td><h3 id="Cqhci_InitializeCommandQueueing_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SdmmcBuffer [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SdmmcBuffer data-text="SdmmcBuffer"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=49)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SdmmcBuffer.vmo_id">
<td><h3 id="SdmmcBuffer.vmo_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The ID of a VMO that was previously registered.</p>
</td>
        </tr>
        <tr id="SdmmcBuffer.vmo">
<td><h3 id="SdmmcBuffer.vmo" class="add-link hide-from-toc">2</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>An unregistered VMO of which the protocol implementation does not take ownership. The VMO is
pinned upon entering Request and is unpinned before returning.</p>
</td>
        </tr>
</table>

### Sdmmc_HostInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sdmmc_HostInfo_Result data-text="Sdmmc_HostInfo_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=144)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sdmmc_HostInfo_Result.response">
<td><h3 id="Sdmmc_HostInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_HostInfo_Response'>Sdmmc_HostInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sdmmc_HostInfo_Result.err">
<td><h3 id="Sdmmc_HostInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Sdmmc_HwReset_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sdmmc_HwReset_Result data-text="Sdmmc_HwReset_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=164)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sdmmc_HwReset_Result.response">
<td><h3 id="Sdmmc_HwReset_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_HwReset_Response'>Sdmmc_HwReset_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sdmmc_HwReset_Result.err">
<td><h3 id="Sdmmc_HwReset_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Sdmmc_PerformTuning_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sdmmc_PerformTuning_Result data-text="Sdmmc_PerformTuning_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=168)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sdmmc_PerformTuning_Result.response">
<td><h3 id="Sdmmc_PerformTuning_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_PerformTuning_Response'>Sdmmc_PerformTuning_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sdmmc_PerformTuning_Result.err">
<td><h3 id="Sdmmc_PerformTuning_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Sdmmc_RegisterInBandInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sdmmc_RegisterInBandInterrupt_Result data-text="Sdmmc_RegisterInBandInterrupt_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=176)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sdmmc_RegisterInBandInterrupt_Result.response">
<td><h3 id="Sdmmc_RegisterInBandInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_RegisterInBandInterrupt_Response'>Sdmmc_RegisterInBandInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sdmmc_RegisterInBandInterrupt_Result.err">
<td><h3 id="Sdmmc_RegisterInBandInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Sdmmc_RegisterVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sdmmc_RegisterVmo_Result data-text="Sdmmc_RegisterVmo_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=196)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sdmmc_RegisterVmo_Result.response">
<td><h3 id="Sdmmc_RegisterVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_RegisterVmo_Response'>Sdmmc_RegisterVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sdmmc_RegisterVmo_Result.err">
<td><h3 id="Sdmmc_RegisterVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Sdmmc_Request_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sdmmc_Request_Result data-text="Sdmmc_Request_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=228)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sdmmc_Request_Result.response">
<td><h3 id="Sdmmc_Request_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_Request_Response'>Sdmmc_Request_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sdmmc_Request_Result.err">
<td><h3 id="Sdmmc_Request_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Sdmmc_SetBusFreq_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sdmmc_SetBusFreq_Result data-text="Sdmmc_SetBusFreq_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=158)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sdmmc_SetBusFreq_Result.response">
<td><h3 id="Sdmmc_SetBusFreq_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_SetBusFreq_Response'>Sdmmc_SetBusFreq_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sdmmc_SetBusFreq_Result.err">
<td><h3 id="Sdmmc_SetBusFreq_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Sdmmc_SetBusWidth_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sdmmc_SetBusWidth_Result data-text="Sdmmc_SetBusWidth_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=154)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sdmmc_SetBusWidth_Result.response">
<td><h3 id="Sdmmc_SetBusWidth_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_SetBusWidth_Response'>Sdmmc_SetBusWidth_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sdmmc_SetBusWidth_Result.err">
<td><h3 id="Sdmmc_SetBusWidth_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Sdmmc_SetSignalVoltage_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sdmmc_SetSignalVoltage_Result data-text="Sdmmc_SetSignalVoltage_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=150)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sdmmc_SetSignalVoltage_Result.response">
<td><h3 id="Sdmmc_SetSignalVoltage_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_SetSignalVoltage_Response'>Sdmmc_SetSignalVoltage_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sdmmc_SetSignalVoltage_Result.err">
<td><h3 id="Sdmmc_SetSignalVoltage_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Sdmmc_SetTiming_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sdmmc_SetTiming_Result data-text="Sdmmc_SetTiming_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=162)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sdmmc_SetTiming_Result.response">
<td><h3 id="Sdmmc_SetTiming_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_SetTiming_Response'>Sdmmc_SetTiming_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sdmmc_SetTiming_Result.err">
<td><h3 id="Sdmmc_SetTiming_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Sdmmc_UnregisterVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Sdmmc_UnregisterVmo_Result data-text="Sdmmc_UnregisterVmo_Result"}
*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=201)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sdmmc_UnregisterVmo_Result.response">
<td><h3 id="Sdmmc_UnregisterVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sdmmc_UnregisterVmo_Response'>Sdmmc_UnregisterVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sdmmc_UnregisterVmo_Result.err">
<td><h3 id="Sdmmc_UnregisterVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### SdmmcHostCap [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SdmmcHostCap data-text="SdmmcHostCap"}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=99)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SdmmcHostCap.BUS_WIDTH_8">
<td><h3 id="SdmmcHostCap.BUS_WIDTH_8" class="add-link hide-from-toc">BUS_WIDTH_8</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="SdmmcHostCap.DMA">
<td><h3 id="SdmmcHostCap.DMA" class="add-link hide-from-toc">DMA</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="SdmmcHostCap.VOLTAGE_330">
<td><h3 id="SdmmcHostCap.VOLTAGE_330" class="add-link hide-from-toc">VOLTAGE_330</h3></td>
            <td>4</td>
            <td></td>
        </tr>
        <tr id="SdmmcHostCap.AUTO_CMD12">
<td><h3 id="SdmmcHostCap.AUTO_CMD12" class="add-link hide-from-toc">AUTO_CMD12</h3></td>
            <td>8</td>
            <td></td>
        </tr>
        <tr id="SdmmcHostCap.SDR104">
<td><h3 id="SdmmcHostCap.SDR104" class="add-link hide-from-toc">SDR104</h3></td>
            <td>16</td>
            <td></td>
        </tr>
        <tr id="SdmmcHostCap.SDR50">
<td><h3 id="SdmmcHostCap.SDR50" class="add-link hide-from-toc">SDR50</h3></td>
            <td>32</td>
            <td></td>
        </tr>
        <tr id="SdmmcHostCap.DDR50">
<td><h3 id="SdmmcHostCap.DDR50" class="add-link hide-from-toc">DDR50</h3></td>
            <td>64</td>
            <td></td>
        </tr>
        <tr id="SdmmcHostCap.NO_TUNING_SDR50">
<td><h3 id="SdmmcHostCap.NO_TUNING_SDR50" class="add-link hide-from-toc">NO_TUNING_SDR50</h3></td>
            <td>128</td>
            <td><p>The host does not require tuning for SDR50.</p>
</td>
        </tr>
        <tr id="SdmmcHostCap.HS400_ENHANCED_STROBE">
<td><h3 id="SdmmcHostCap.HS400_ENHANCED_STROBE" class="add-link hide-from-toc">HS400_ENHANCED_STROBE</h3></td>
            <td>256</td>
            <td></td>
        </tr>
        <tr id="SdmmcHostCap.COMMAND_QUEUEING">
<td><h3 id="SdmmcHostCap.COMMAND_QUEUEING" class="add-link hide-from-toc">COMMAND_QUEUEING</h3></td>
            <td>512</td>
            <td></td>
        </tr>
</table>

### SdmmcHostPrefs [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SdmmcHostPrefs data-text="SdmmcHostPrefs"}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=113)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SdmmcHostPrefs.DISABLE_HS400">
<td><h3 id="SdmmcHostPrefs.DISABLE_HS400" class="add-link hide-from-toc">DISABLE_HS400</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="SdmmcHostPrefs.DISABLE_HS200">
<td><h3 id="SdmmcHostPrefs.DISABLE_HS200" class="add-link hide-from-toc">DISABLE_HS200</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="SdmmcHostPrefs.DISABLE_HSDDR">
<td><h3 id="SdmmcHostPrefs.DISABLE_HSDDR" class="add-link hide-from-toc">DISABLE_HSDDR</h3></td>
            <td>4</td>
            <td></td>
        </tr>
</table>

### SdmmcVmoRight [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SdmmcVmoRight data-text="SdmmcVmoRight"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=129)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SdmmcVmoRight.READ">
<td><h3 id="SdmmcVmoRight.READ" class="add-link hide-from-toc">READ</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="SdmmcVmoRight.WRITE">
<td><h3 id="SdmmcVmoRight.WRITE" class="add-link hide-from-toc">WRITE</h3></td>
            <td>2</td>
            <td></td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/metadata.fidl;l=7">MAX_NAME_LENGTH</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_TRANSFER_UNBOUNDED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=19">MAX_TRANSFER_UNBOUNDED</a></td>
                <td>
                    <code>4294967295</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum value for a transfer size, identifying that there
effectively exists no maximum for a single operation.</p>
</td>
        </tr>
        <tr id="SDMMC_MAX_CLIENT_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=15">SDMMC_MAX_CLIENT_ID</a></td>
                <td>
                    <code>7</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The max value of client_id fields below. There is no known need for more than eight clients at
the moment, however if that changes later this value will be increased.</p>
</td>
        </tr>
        <tr id="SDMMC_PAGES_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=97">SDMMC_PAGES_COUNT</a></td>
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

## **SERVICES**

### SdmmcService {#SdmmcService data-text="SdmmcService"}

*Defined in [fuchsia.hardware.sdmmc/sdmmc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=290)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="sdmmc">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=291">sdmmc</a></td>
            <td>
                <code>fuchsia.hardware.sdmmc/Sdmmc</code>
            </td>
            <td>Driver</td>
        </tr>
        <tr id="inline_crypto">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdmmc/sdmmc.fidl;l=292">inline_crypto</a></td>
            <td>
                <code>fuchsia.hardware.inlineencryption/DriverDevice</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
