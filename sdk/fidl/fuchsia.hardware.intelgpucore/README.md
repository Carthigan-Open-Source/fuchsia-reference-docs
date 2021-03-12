[TOC]

# fuchsia.hardware.intelgpucore


## **PROTOCOLS**

## ZxIntelGpuCore {#ZxIntelGpuCore}
*Defined in [fuchsia.hardware.intelgpucore/intel-gpu-core.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.intelgpucore/intel-gpu-core.banjo;l=19)*


### GetPciBti {#fuchsia.hardware.intelgpucore/ZxIntelGpuCore.GetPciBti}

<p>Returns a bus transaction initiator.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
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
            <td><code>bti</code></td>
            <td>
                <code>handle&lt;bti&gt;</code>
            </td>
        </tr></table>

### GttAlloc {#fuchsia.hardware.intelgpucore/ZxIntelGpuCore.GttAlloc}

<p>Allocates a region of the GTT of the given |page_count|, returning the page-aligned virtual
address in |addr_out|.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>page_count</code></td>
            <td>
                <code>uint64</code>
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
            <td><code>addr</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GttClear {#fuchsia.hardware.intelgpucore/ZxIntelGpuCore.GttClear}

<p>Clears the page table entries for the GTT allocation given by |addr|.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code>uint64</code>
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

### GttFree {#fuchsia.hardware.intelgpucore/ZxIntelGpuCore.GttFree}

<p>Frees the GTT allocation given by |addr|.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code>uint64</code>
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

### GttGetSize {#fuchsia.hardware.intelgpucore/ZxIntelGpuCore.GttGetSize}

<p>Returns the size of the GTT (global translation table) in bytes.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GttInsert {#fuchsia.hardware.intelgpucore/ZxIntelGpuCore.GttInsert}

<p>Inserts page tables entries for the GTT allocation given by |addr| for the vmo represented by
handle |buffer|, at the given |page_offset| and |page_count|. Takes ownership of |buffer|.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>page_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>page_count</code></td>
            <td>
                <code>uint64</code>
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

### MapPciMmio {#fuchsia.hardware.intelgpucore/ZxIntelGpuCore.MapPciMmio}

<p>Maps the given |pci_bar|; address returned in |addr_out|, size in bytes returned in
|size_out|.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pci_bar</code></td>
            <td>
                <code>uint32</code>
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
            <td><code>buf</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### ReadPciConfig16 {#fuchsia.hardware.intelgpucore/ZxIntelGpuCore.ReadPciConfig16}

<p>Reads 16 bits from pci config space; returned in |value_out|.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code>uint16</code>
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
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### RegisterInterruptCallback {#fuchsia.hardware.intelgpucore/ZxIntelGpuCore.RegisterInterruptCallback}

<p>Registers the given |callback| to be invoked with parameter |data| when an interrupt occurs
matching |interrupt_mask|.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>callback</code></td>
            <td>
                <code><a class='link' href='#ZxIntelGpuCoreInterrupt'>ZxIntelGpuCoreInterrupt</a></code>
            </td>
        </tr><tr>
            <td><code>interrupt_mask</code></td>
            <td>
                <code>uint32</code>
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

### UnmapPciMmio {#fuchsia.hardware.intelgpucore/ZxIntelGpuCore.UnmapPciMmio}

<p>Unmaps the given |pci_bar|.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pci_bar</code></td>
            <td>
                <code>uint32</code>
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

### UnregisterInterruptCallback {#fuchsia.hardware.intelgpucore/ZxIntelGpuCore.UnregisterInterruptCallback}

<p>Un-registers a previously registered interrupt callback.</p>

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

## ZxIntelGpuCoreInterrupt {#ZxIntelGpuCoreInterrupt}
*Defined in [fuchsia.hardware.intelgpucore/intel-gpu-core.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.intelgpucore/intel-gpu-core.banjo;l=14)*


### Callback {#fuchsia.hardware.intelgpucore/ZxIntelGpuCoreInterrupt.Callback}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>master_interrupt_control</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="IMAGE_TYPE_X_TILED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.intelgpucore/intel-gpu-core.banjo;l=9">IMAGE_TYPE_X_TILED</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="IMAGE_TYPE_YF_TILED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.intelgpucore/intel-gpu-core.banjo;l=11">IMAGE_TYPE_YF_TILED</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="IMAGE_TYPE_Y_LEGACY_TILED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.intelgpucore/intel-gpu-core.banjo;l=10">IMAGE_TYPE_Y_LEGACY_TILED</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



