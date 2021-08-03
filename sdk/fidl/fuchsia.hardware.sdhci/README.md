<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.sdhci



## **PROTOCOLS**

## Sdhci {#Sdhci}
*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdhci/sdhci.fidl;l=38)*



### GetBaseClock {#Sdhci.GetBaseClock}



#### Request {#Sdhci.GetBaseClock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdhci.GetBaseClock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clock</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetBti {#Sdhci.GetBti}

<p>Gets a handle to the bus transaction initiator for the device. The caller
receives ownership of the handle.</p>


#### Request {#Sdhci.GetBti_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Sdhci.GetBti_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>bti</code></td>
            <td>
                <code>handle&lt;bti&gt;</code>
            </td>
        </tr></table>

### GetInterrupt {#Sdhci.GetInterrupt}



#### Request {#Sdhci.GetInterrupt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdhci.GetInterrupt_Response}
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

### GetMmio {#Sdhci.GetMmio}

<p>mmio size minus offset must be at least 512 bytes as per the SDHCI specification.</p>


#### Request {#Sdhci.GetMmio_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdhci.GetMmio_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>mmio</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#off'>off</a></code>
            </td>
        </tr></table>

### GetQuirks {#Sdhci.GetQuirks}

<p>returns device quirks</p>


#### Request {#Sdhci.GetQuirks_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdhci.GetQuirks_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>quirks</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>dma_boundary_alignment</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### HwReset {#Sdhci.HwReset}

<p>platform specific HW reset</p>


#### Request {#Sdhci.HwReset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Sdhci.HwReset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**



## **ENUMS**

### SdhciQuirk [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SdhciQuirk}
Type: <code>uint64</code>

*Defined in [fuchsia.hardware.sdhci/sdhci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.sdhci/sdhci.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SdhciQuirk.STRIP_RESPONSE_CRC">
            <td><code>STRIP_RESPONSE_CRC</code></td>
            <td><code>1</code></td>
            <td><p>This is a BCM28xx specific quirk. The bottom 8 bits of the 136
bit response are normally filled by 7 CRC bits and 1 reserved bit.
The BCM controller checks the CRC for us and strips it off in the
process.
The higher level stack expects 136B responses to be packed in a
certain way so we shift all the fields back to their proper offsets.</p>

</td>
        </tr><tr id="SdhciQuirk.NO_DMA">
            <td><code>NO_DMA</code></td>
            <td><code>2</code></td>
            <td><p>BCM28xx quirk: The BCM28xx appears to use its internal DMA engine to
perform transfers against the SD card. Normally we would use SDMA or
ADMA (if the part supported it). Since this part doesn't appear to
support either, we just use PIO.</p>

</td>
        </tr><tr id="SdhciQuirk.STRIP_RESPONSE_CRC_PRESERVE_ORDER">
            <td><code>STRIP_RESPONSE_CRC_PRESERVE_ORDER</code></td>
            <td><code>4</code></td>
            <td><p>The bottom 8 bits of the 136 bit response are normally filled by 7 CRC bits
and 1 reserved bit. Some controllers strip off the CRC.
The higher level stack expects 136B responses to be packed in a certain way
so we shift all the fields back to their proper offsets.</p>

</td>
        </tr><tr id="SdhciQuirk.NON_STANDARD_TUNING">
            <td><code>NON_STANDARD_TUNING</code></td>
            <td><code>8</code></td>
            <td><p>The controller uses a tuning process that does not follow the SDHCI specification.</p>

</td>
        </tr><tr id="SdhciQuirk.NO_DDR">
            <td><code>NO_DDR</code></td>
            <td><code>16</code></td>
            <td><p>Don't use DDR modes even if the SDHCI capabilites register indicates it is supported.</p>

</td>
        </tr><tr id="SdhciQuirk.USE_DMA_BOUNDARY_ALIGNMENT">
            <td><code>USE_DMA_BOUNDARY_ALIGNMENT</code></td>
            <td><code>32</code></td>
            <td><p>Prevent DMA buffers from crossing boundaries specified by dma_boundary_alignment. For
example, a boundary alignment of 0x10000 will cause buffers crossing 64K boundaries to be
split across multiple descriptors.</p>

</td>
        </tr></table>











