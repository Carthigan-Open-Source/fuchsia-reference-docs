<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.sdhci

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=58)*


### GetBaseClock {#Device.GetBaseClock}




#### Request {#Device.GetBaseClock_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetBaseClock_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>clock</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>

### GetBti {#Device.GetBti}

<p>Gets a handle to the bus transaction initiator for the device. The caller
receives ownership of the handle.</p>



#### Request {#Device.GetBti_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetBti_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetBti_Result'>Device_GetBti_Result</a></code>
            </td>
        </tr>
</table>

### GetCqhciMmio {#Device.GetCqhciMmio}

<p>Mmio size minus offset must be at least 128 bytes (0x7C + 4) as per the CQHCI specification.
Returns</p>
<ul>
<li>ZX_ERR_NOT_SUPPORTED if the device does not support CQHCI</li>
</ul>



#### Request {#Device.GetCqhciMmio_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetCqhciMmio_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetCqhciMmio_Result'>Device_GetCqhciMmio_Result</a></code>
            </td>
        </tr>
</table>

### GetInterrupt {#Device.GetInterrupt}




#### Request {#Device.GetInterrupt_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetInterrupt_Result'>Device_GetInterrupt_Result</a></code>
            </td>
        </tr>
</table>

### GetQuirks {#Device.GetQuirks}

<p>Returns device quirks.</p>



#### Request {#Device.GetQuirks_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetQuirks_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>quirks</code></td>
            <td>
                <code><a class='link' href='#Quirk'>Quirk</a></code>
            </td>
        </tr>
        <tr>
            <td><code>dma_boundary_alignment</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>

### GetSdhciMmio {#Device.GetSdhciMmio}

<p>Mmio size minus offset must be at least 512 bytes as per the SDHCI specification.</p>



#### Request {#Device.GetSdhciMmio_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetSdhciMmio_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetSdhciMmio_Result'>Device_GetSdhciMmio_Result</a></code>
            </td>
        </tr>
</table>

### HwReset {#Device.HwReset}

<p>Platform specific HW reset.</p>



#### Request {#Device.HwReset_Request}

&lt;EMPTY&gt;


#### Response {#Device.HwReset_Response}

&lt;EMPTY&gt;

### VendorConfigureBus {#Device.VendorConfigureBus}

<p>This method should be used to handle bus configuration on behalf of the SDHCI driver in
cases where the hardware deviates from the SDHCI specification. See the <code>Quirk</code> bits above.</p>



#### Request {#Device.VendorConfigureBus_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DeviceVendorConfigureBusRequest'>DeviceVendorConfigureBusRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.VendorConfigureBus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_VendorConfigureBus_Result'>Device_VendorConfigureBus_Result</a></code>
            </td>
        </tr>
</table>

### VendorPerformTuning {#Device.VendorPerformTuning}

<p>Perform a vendor-specific tuning sequence. <code>cmd_idx</code> is the command that should used to
receive the tuning pattern from the device.</p>



#### Request {#Device.VendorPerformTuning_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>cmd_idx</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.VendorPerformTuning_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_VendorPerformTuning_Result'>Device_VendorPerformTuning_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_GetBti_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetBti_Response data-text="Device_GetBti_Response"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=81)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetBti_Response.bti">
            <td><code>bti</code></td>
            <td>
                <code>handle&lt;bti&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetCqhciMmio_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetCqhciMmio_Response data-text="Device_GetCqhciMmio_Response"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=72)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetCqhciMmio_Response.mmio">
            <td><code>mmio</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetCqhciMmio_Response.offset">
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Off'>Off</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetInterrupt_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetInterrupt_Response data-text="Device_GetInterrupt_Response"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=59)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetInterrupt_Response.irq">
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetSdhciMmio_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetSdhciMmio_Response data-text="Device_GetSdhciMmio_Response"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=64)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetSdhciMmio_Response.mmio">
            <td><code>mmio</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetSdhciMmio_Response.offset">
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Off'>Off</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_VendorConfigureBus_Response  {#Device_VendorConfigureBus_Response data-text="Device_VendorConfigureBus_Response"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=113)*

&lt;EMPTY&gt;

### Device_VendorPerformTuning_Response  {#Device_VendorPerformTuning_Response data-text="Device_VendorPerformTuning_Response"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=119)*

&lt;EMPTY&gt;




## **UNIONS**

### DeviceVendorConfigureBusRequest [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DeviceVendorConfigureBusRequest data-text="DeviceVendorConfigureBusRequest"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=100)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceVendorConfigureBusRequest.voltage">
<td><h3 id="DeviceVendorConfigureBusRequest.voltage" class="add-link hide-from-toc">1</h3></td>
            <td><code>voltage</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sdmmc/'>fuchsia.hardware.sdmmc</a>/<a class='link' href='../fuchsia.hardware.sdmmc/#SdmmcVoltage'>SdmmcVoltage</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DeviceVendorConfigureBusRequest.width">
<td><h3 id="DeviceVendorConfigureBusRequest.width" class="add-link hide-from-toc">2</h3></td>
            <td><code>width</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sdmmc/'>fuchsia.hardware.sdmmc</a>/<a class='link' href='../fuchsia.hardware.sdmmc/#SdmmcBusWidth'>SdmmcBusWidth</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DeviceVendorConfigureBusRequest.frequency_hz">
<td><h3 id="DeviceVendorConfigureBusRequest.frequency_hz" class="add-link hide-from-toc">3</h3></td>
            <td><code>frequency_hz</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>SDHCI defines two clocks: the clock delivered to the external card (&quot;SD clock&quot;) and the
internal clock (upstream of the SD clock).</p>
<p><code>VendorConfigureBus()</code> with <code>frequency_hz</code> always enables the internal clock, and if
<code>frequency_hz</code> is nonzero, enables the SD clock with the given frequency (the SD clock
is disabled if <code>frequency_hz</code> is zero). The driver must wait for all clocks to be stable
before returning.</p>
</td>
        </tr>
        <tr id="DeviceVendorConfigureBusRequest.timing">
<td><h3 id="DeviceVendorConfigureBusRequest.timing" class="add-link hide-from-toc">4</h3></td>
            <td><code>timing</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.sdmmc/'>fuchsia.hardware.sdmmc</a>/<a class='link' href='../fuchsia.hardware.sdmmc/#SdmmcTiming'>SdmmcTiming</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetBti_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetBti_Result data-text="Device_GetBti_Result"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=81)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetBti_Result.response">
<td><h3 id="Device_GetBti_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetBti_Response'>Device_GetBti_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetBti_Result.err">
<td><h3 id="Device_GetBti_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetCqhciMmio_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetCqhciMmio_Result data-text="Device_GetCqhciMmio_Result"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=72)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetCqhciMmio_Result.response">
<td><h3 id="Device_GetCqhciMmio_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetCqhciMmio_Response'>Device_GetCqhciMmio_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetCqhciMmio_Result.err">
<td><h3 id="Device_GetCqhciMmio_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetInterrupt_Result data-text="Device_GetInterrupt_Result"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=59)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetInterrupt_Result.response">
<td><h3 id="Device_GetInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetInterrupt_Response'>Device_GetInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetInterrupt_Result.err">
<td><h3 id="Device_GetInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetSdhciMmio_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetSdhciMmio_Result data-text="Device_GetSdhciMmio_Result"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=64)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetSdhciMmio_Result.response">
<td><h3 id="Device_GetSdhciMmio_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetSdhciMmio_Response'>Device_GetSdhciMmio_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetSdhciMmio_Result.err">
<td><h3 id="Device_GetSdhciMmio_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_VendorConfigureBus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_VendorConfigureBus_Result data-text="Device_VendorConfigureBus_Result"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=113)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_VendorConfigureBus_Result.response">
<td><h3 id="Device_VendorConfigureBus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_VendorConfigureBus_Response'>Device_VendorConfigureBus_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_VendorConfigureBus_Result.err">
<td><h3 id="Device_VendorConfigureBus_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_VendorPerformTuning_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_VendorPerformTuning_Result data-text="Device_VendorPerformTuning_Result"}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=119)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_VendorPerformTuning_Result.response">
<td><h3 id="Device_VendorPerformTuning_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_VendorPerformTuning_Response'>Device_VendorPerformTuning_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_VendorPerformTuning_Result.err">
<td><h3 id="Device_VendorPerformTuning_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### Quirk [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Quirk data-text="Quirk"}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=11)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Quirk.STRIP_RESPONSE_CRC">
<td><h3 id="Quirk.STRIP_RESPONSE_CRC" class="add-link hide-from-toc">STRIP_RESPONSE_CRC</h3></td>
            <td>1</td>
            <td><p>This is a BCM28xx specific quirk. The bottom 8 bits of the 136
bit response are normally filled by 7 CRC bits and 1 reserved bit.
The BCM controller checks the CRC for us and strips it off in the
process.
The higher level stack expects 136B responses to be packed in a
certain way so we shift all the fields back to their proper offsets.</p>
</td>
        </tr>
        <tr id="Quirk.NO_DMA">
<td><h3 id="Quirk.NO_DMA" class="add-link hide-from-toc">NO_DMA</h3></td>
            <td>2</td>
            <td><p>BCM28xx quirk: The BCM28xx appears to use its internal DMA engine to
perform transfers against the SD card. Normally we would use SDMA or
ADMA (if the part supported it). Since this part doesn't appear to
support either, we just use PIO.</p>
</td>
        </tr>
        <tr id="Quirk.STRIP_RESPONSE_CRC_PRESERVE_ORDER">
<td><h3 id="Quirk.STRIP_RESPONSE_CRC_PRESERVE_ORDER" class="add-link hide-from-toc">STRIP_RESPONSE_CRC_PRESERVE_ORDER</h3></td>
            <td>4</td>
            <td><p>The bottom 8 bits of the 136 bit response are normally filled by 7 CRC bits
and 1 reserved bit. Some controllers strip off the CRC.
The higher level stack expects 136B responses to be packed in a certain way
so we shift all the fields back to their proper offsets.</p>
</td>
        </tr>
        <tr id="Quirk.NON_STANDARD_TUNING">
<td><h3 id="Quirk.NON_STANDARD_TUNING" class="add-link hide-from-toc">NON_STANDARD_TUNING</h3></td>
            <td>8</td>
            <td><p>The controller uses a tuning process that does not follow the SDHCI specification.</p>
</td>
        </tr>
        <tr id="Quirk.NO_DDR">
<td><h3 id="Quirk.NO_DDR" class="add-link hide-from-toc">NO_DDR</h3></td>
            <td>16</td>
            <td><p>Don't use DDR modes even if the SDHCI capabilities register indicates it is supported.</p>
</td>
        </tr>
        <tr id="Quirk.USE_DMA_BOUNDARY_ALIGNMENT">
<td><h3 id="Quirk.USE_DMA_BOUNDARY_ALIGNMENT" class="add-link hide-from-toc">USE_DMA_BOUNDARY_ALIGNMENT</h3></td>
            <td>32</td>
            <td><p>Prevent DMA buffers from crossing boundaries specified by dma_boundary_alignment. For
example, a boundary alignment of 0x10000 will cause buffers crossing 64K boundaries to be
split across multiple descriptors.</p>
</td>
        </tr>
        <tr id="Quirk.NO_HS400_ENHANCED_STROBE">
<td><h3 id="Quirk.NO_HS400_ENHANCED_STROBE" class="add-link hide-from-toc">NO_HS400_ENHANCED_STROBE</h3></td>
            <td>64</td>
            <td></td>
        </tr>
        <tr id="Quirk.VENDOR_SET_SIGNAL_VOLTAGE">
<td><h3 id="Quirk.VENDOR_SET_SIGNAL_VOLTAGE" class="add-link hide-from-toc">VENDOR_SET_SIGNAL_VOLTAGE</h3></td>
            <td>128</td>
            <td><p>These bits correspond to the following fuchsia.hardware.sdmmc.Sdmmc methods:</p>
<ul>
<li><code>SetSignalVoltage()</code></li>
<li><code>SetBusWidth()</code></li>
<li><code>SetBusFreq()</code></li>
<li><code>SetTiming()</code></li>
<li><code>PerformTuning()</code></li>
</ul>
<p>If the bit for a method is set, it means that the hardware deviates from the SDHCI
specification, and the SDHCI driver should call <code>VendorConfigureBus()</code> or
<code>VendorPerformTuning()</code> to let the vendor driver handle the operation. If the bit is not
set, the SDHCI will handle the operation as per the specification.</p>
</td>
        </tr>
        <tr id="Quirk.VENDOR_SET_BUS_WIDTH">
<td><h3 id="Quirk.VENDOR_SET_BUS_WIDTH" class="add-link hide-from-toc">VENDOR_SET_BUS_WIDTH</h3></td>
            <td>256</td>
            <td></td>
        </tr>
        <tr id="Quirk.VENDOR_SET_BUS_FREQ">
<td><h3 id="Quirk.VENDOR_SET_BUS_FREQ" class="add-link hide-from-toc">VENDOR_SET_BUS_FREQ</h3></td>
            <td>512</td>
            <td></td>
        </tr>
        <tr id="Quirk.VENDOR_SET_TIMING">
<td><h3 id="Quirk.VENDOR_SET_TIMING" class="add-link hide-from-toc">VENDOR_SET_TIMING</h3></td>
            <td>1024</td>
            <td></td>
        </tr>
        <tr id="Quirk.VENDOR_PERFORM_TUNING">
<td><h3 id="Quirk.VENDOR_PERFORM_TUNING" class="add-link hide-from-toc">VENDOR_PERFORM_TUNING</h3></td>
            <td>2048</td>
            <td></td>
        </tr>
</table>



## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=122)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=123">device</a></td>
            <td>
                <code>fuchsia.hardware.sdhci/Device</code>
            </td>
            <td>Driver</td>
        </tr>
        <tr id="inline_crypto">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.sdhci/sdhci.fidl;l=124">inline_crypto</a></td>
            <td>
                <code>fuchsia.hardware.inlineencryption/DriverDevice</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
