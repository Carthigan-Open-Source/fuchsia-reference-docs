<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.intelgpucore



## **PROTOCOLS**

## IntelGpuCore {#IntelGpuCore}
*Defined in [fuchsia.hardware.intelgpucore/intel-gpu-core.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.intelgpucore/intel-gpu-core.fidl;l=23)*



### GetPciBti {#IntelGpuCore.GetPciBti}

<p>Returns a bus transaction initiator.</p>


#### Request {#IntelGpuCore.GetPciBti_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#IntelGpuCore.GetPciBti_Response}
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

### GttAlloc {#IntelGpuCore.GttAlloc}

<p>Allocates a region of the GTT of the given |page_count|, returning the page-aligned virtual
address in |addr_out|.</p>


#### Request {#IntelGpuCore.GttAlloc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>page_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#IntelGpuCore.GttAlloc_Response}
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

### GttClear {#IntelGpuCore.GttClear}

<p>Clears the page table entries for the GTT allocation given by |addr|.</p>


#### Request {#IntelGpuCore.GttClear_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#IntelGpuCore.GttClear_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GttFree {#IntelGpuCore.GttFree}

<p>Frees the GTT allocation given by |addr|.</p>


#### Request {#IntelGpuCore.GttFree_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#IntelGpuCore.GttFree_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GttGetSize {#IntelGpuCore.GttGetSize}

<p>Returns the size of the GTT (global translation table) in bytes.</p>


#### Request {#IntelGpuCore.GttGetSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#IntelGpuCore.GttGetSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GttInsert {#IntelGpuCore.GttInsert}

<p>Inserts page tables entries for the GTT allocation given by |addr| for the vmo represented by
handle |buffer|, at the given |page_offset| and |page_count|. Takes ownership of |buffer|.</p>


#### Request {#IntelGpuCore.GttInsert_Request}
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


#### Response {#IntelGpuCore.GttInsert_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### MapPciMmio {#IntelGpuCore.MapPciMmio}

<p>Maps the given |pci_bar|; address returned in |addr_out|, size in bytes returned in
|size_out|.</p>


#### Request {#IntelGpuCore.MapPciMmio_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pci_bar</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#IntelGpuCore.MapPciMmio_Response}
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

### ReadPciConfig16 {#IntelGpuCore.ReadPciConfig16}

<p>Reads 16 bits from pci config space; returned in |value_out|.</p>


#### Request {#IntelGpuCore.ReadPciConfig16_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#IntelGpuCore.ReadPciConfig16_Response}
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

### RegisterInterruptCallback {#IntelGpuCore.RegisterInterruptCallback}

<p>Registers the given |callback| to be invoked with parameter |data| when an interrupt occurs
matching |interrupt_mask|.</p>


#### Request {#IntelGpuCore.RegisterInterruptCallback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>callback</code></td>
            <td>
                <code><a class='link' href='#IntelGpuCoreInterrupt'>IntelGpuCoreInterrupt</a></code>
            </td>
        </tr><tr>
            <td><code>interrupt_mask</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#IntelGpuCore.RegisterInterruptCallback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UnmapPciMmio {#IntelGpuCore.UnmapPciMmio}

<p>Unmaps the given |pci_bar|.</p>


#### Request {#IntelGpuCore.UnmapPciMmio_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pci_bar</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#IntelGpuCore.UnmapPciMmio_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UnregisterInterruptCallback {#IntelGpuCore.UnregisterInterruptCallback}

<p>Un-registers a previously registered interrupt callback.</p>


#### Request {#IntelGpuCore.UnregisterInterruptCallback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#IntelGpuCore.UnregisterInterruptCallback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## IntelGpuCoreInterrupt {#IntelGpuCoreInterrupt}
*Defined in [fuchsia.hardware.intelgpucore/intel-gpu-core.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.intelgpucore/intel-gpu-core.fidl;l=14)*



### Callback {#IntelGpuCoreInterrupt.Callback}



#### Request {#IntelGpuCoreInterrupt.Callback_Request}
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


#### Response {#IntelGpuCoreInterrupt.Callback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="IMAGE_TYPE_X_TILED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.intelgpucore/intel-gpu-core.fidl;l=8">IMAGE_TYPE_X_TILED</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="IMAGE_TYPE_YF_TILED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.intelgpucore/intel-gpu-core.fidl;l=10">IMAGE_TYPE_YF_TILED</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="IMAGE_TYPE_Y_LEGACY_TILED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.intelgpucore/intel-gpu-core.fidl;l=9">IMAGE_TYPE_Y_LEGACY_TILED</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



