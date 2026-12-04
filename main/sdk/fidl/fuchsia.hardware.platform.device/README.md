<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.platform.device

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=43)*


### GetBoardInfo {#Device.GetBoardInfo}

<p>Return information about the board the device is attached to.</p>



#### Request {#Device.GetBoardInfo_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetBoardInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetBoardInfo_Result'>Device_GetBoardInfo_Result</a></code>
            </td>
        </tr>
</table>

### GetBtiById {#Device.GetBtiById}

<p>Returns a bus transaction initiator (bti) handle for the given |index|.</p>
<ul>
<li>error <code>ZX_ERR_OUT_OF_RANGE</code> if |index| is equal or greater than the number of
btis.</li>
<li>error <code>ZX_ERR_INTERNAL</code> if the retrieved bti is not valid.</li>
</ul>



#### Request {#Device.GetBtiById_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetBtiById_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetBtiById_Result'>Device_GetBtiById_Result</a></code>
            </td>
        </tr>
</table>

### GetBtiByName {#Device.GetBtiByName}

<p>Returns a bus transaction initiator (bti) handle for the given |name|.</p>
<ul>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if |name| is an empty string.</li>
<li>error <code>ZX_ERR_OUT_OF_RANGE</code> if |name| is not found.</li>
<li>error <code>ZX_ERR_INTERNAL</code> if the retrieved bti is not valid.</li>
</ul>



#### Request {#Device.GetBtiByName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetBtiByName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetBtiByName_Result'>Device_GetBtiByName_Result</a></code>
            </td>
        </tr>
</table>

### GetInterruptById {#Device.GetInterruptById}

<p>Returns an interrupt handle for the given |index|.
|flags| is forwarded as the |options| parameter to <code>zx_interrupt_create</code>.</p>
<ul>
<li>error <code>ZX_ERR_OUT_OF_RANGE</code> if |index| is equal or greater than the number of
interrupts.</li>
<li>error <code>ZX_ERR_INTERNAL</code> if the retrieved interrupt is not valid.</li>
</ul>



#### Request {#Device.GetInterruptById_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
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


#### Response {#Device.GetInterruptById_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetInterruptById_Result'>Device_GetInterruptById_Result</a></code>
            </td>
        </tr>
</table>

### GetInterruptByName {#Device.GetInterruptByName}

<p>Returns an interrupt handle for the given |name|.
|flags| is forwarded as the |options| parameter to <code>zx_interrupt_create</code>.</p>
<ul>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if |name| is an empty string.</li>
<li>error <code>ZX_ERR_OUT_OF_RANGE</code> if |name| is not found.</li>
<li>error <code>ZX_ERR_INTERNAL</code> if the retrieved interrupt is not valid.</li>
</ul>



#### Request {#Device.GetInterruptByName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
        </tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetInterruptByName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetInterruptByName_Result'>Device_GetInterruptByName_Result</a></code>
            </td>
        </tr>
</table>

### GetIommuById {#Device.GetIommuById}

<p>Returns a power-only IOMMU handle for the given |index|.
The returned handle has rights <code>ZX_RIGHT_TRANSFER | ZX_RIGHT_INSPECT | ZX_RIGHT_WRITE</code>
(stripping <code>ZX_RIGHT_OP_CHILDREN</code> and <code>ZX_RIGHT_DUPLICATE</code>), allowing the recipient to
suspend and resume the IOMMU without creating BTIs.</p>
<ul>
<li>error <code>ZX_ERR_OUT_OF_RANGE</code> if |index| is equal or greater than the number of
iommus.</li>
<li>error <code>ZX_ERR_NOT_FOUND</code> if the referenced IOMMU has not been registered.</li>
<li>error <code>ZX_ERR_INTERNAL</code> if the retrieved iommu entry is not valid.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Device.GetIommuById_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetIommuById_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetIommuById_Result'>Device_GetIommuById_Result</a></code>
            </td>
        </tr>
</table>

### GetIommuByName {#Device.GetIommuByName}

<p>Returns a power-only IOMMU handle for the given |name|.
The returned handle has rights <code>ZX_RIGHT_TRANSFER | ZX_RIGHT_INSPECT | ZX_RIGHT_WRITE</code>
(stripping <code>ZX_RIGHT_OP_CHILDREN</code> and <code>ZX_RIGHT_DUPLICATE</code>), allowing the recipient to
suspend and resume the IOMMU without creating BTIs.</p>
<ul>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if |name| is an empty string.</li>
<li>error <code>ZX_ERR_NOT_FOUND</code> if |name| is not found or the referenced IOMMU has not been
registered.</li>
<li>error <code>ZX_ERR_INTERNAL</code> if the retrieved iommu entry is not valid.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Device.GetIommuByName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetIommuByName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetIommuByName_Result'>Device_GetIommuByName_Result</a></code>
            </td>
        </tr>
</table>

### GetMetadata {#Device.GetMetadata}

<p>Returns the metadata associated with the device and |id|.
Returns ZX_ERR_NOT_FOUND if the metadata does not exist.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Device.GetMetadata_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetMetadata_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetMetadata_Result'>Device_GetMetadata_Result</a></code>
            </td>
        </tr>
</table>

### GetMmioById {#Device.GetMmioById}

<p>Returns a memory mapped IO (MMIO) resource for the given |index|.</p>
<ul>
<li>error <code>ZX_ERR_OUT_OF_RANGE</code> if |index| is equal or greater than the number of
mmios.</li>
<li>error <code>ZX_ERR_INTERNAL</code> if the retrieved mmio is not valid.</li>
<li>error <code>ZX_ERR_NOT_FOUND</code> if the retrieved mmio's base address is NULL.</li>
</ul>



#### Request {#Device.GetMmioById_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetMmioById_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetMmioById_Result'>Device_GetMmioById_Result</a></code>
            </td>
        </tr>
</table>

### GetMmioByName {#Device.GetMmioByName}

<p>Returns a memory mapped IO (MMIO) resource for the given |name|.</p>
<ul>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if |name| is an empty string.</li>
<li>error <code>ZX_ERR_OUT_OF_RANGE</code> if |name| is not found.</li>
<li>error <code>ZX_ERR_INTERNAL</code> if the retrieved mmio is not valid.</li>
<li>error <code>ZX_ERR_NOT_FOUND</code> if the retrieved's mmio base address is NULL.</li>
</ul>



#### Request {#Device.GetMmioByName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetMmioByName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetMmioByName_Result'>Device_GetMmioByName_Result</a></code>
            </td>
        </tr>
</table>

### GetNodeDeviceInfo {#Device.GetNodeDeviceInfo}

<p>Returns information about the device corresponding to the node
that the driver has bound to.</p>



#### Request {#Device.GetNodeDeviceInfo_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetNodeDeviceInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetNodeDeviceInfo_Result'>Device_GetNodeDeviceInfo_Result</a></code>
            </td>
        </tr>
</table>

### GetPowerConfiguration {#Device.GetPowerConfiguration}

<p>Returns power configuration for the device the driver has bound to.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Device.GetPowerConfiguration_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetPowerConfiguration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetPowerConfiguration_Result'>Device_GetPowerConfiguration_Result</a></code>
            </td>
        </tr>
</table>

### GetSmcById {#Device.GetSmcById}

<p>Returns a secure monitor call (smc) handle for the given |index|.</p>
<ul>
<li>error <code>ZX_ERR_OUT_OF_RANGE</code> if |index| is equal or greater than the number of
smcs.</li>
<li>error <code>ZX_ERR_INTERNAL</code> if the retrieved smc is not valid.</li>
</ul>



#### Request {#Device.GetSmcById_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetSmcById_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetSmcById_Result'>Device_GetSmcById_Result</a></code>
            </td>
        </tr>
</table>

### GetSmcByName {#Device.GetSmcByName}

<p>Returns a secure monitor call (smc) handle for the given |name|.</p>
<ul>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if |name| is an empty string.</li>
<li>error <code>ZX_ERR_OUT_OF_RANGE</code> if |name| is not found.</li>
<li>error <code>ZX_ERR_INTERNAL</code> if the retrieved smc is not valid.</li>
</ul>



#### Request {#Device.GetSmcByName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetSmcByName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetSmcByName_Result'>Device_GetSmcByName_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_GetBtiById_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetBtiById_Response data-text="Device_GetBtiById_Response"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=92)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetBtiById_Response.bti">
            <td><code>bti</code></td>
            <td>
                <code>handle&lt;bti&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetBtiByName_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetBtiByName_Response data-text="Device_GetBtiByName_Response"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=102)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetBtiByName_Response.bti">
            <td><code>bti</code></td>
            <td>
                <code>handle&lt;bti&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetInterruptById_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetInterruptById_Response data-text="Device_GetInterruptById_Response"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=70)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetInterruptById_Response.irq">
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetInterruptByName_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetInterruptByName_Response data-text="Device_GetInterruptByName_Response"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=82)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetInterruptByName_Response.irq">
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetIommuById_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetIommuById_Response data-text="Device_GetIommuById_Response"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=137)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetIommuById_Response.iommu">
            <td><code>iommu</code></td>
            <td>
                <code>handle&lt;iommu&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetIommuByName_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetIommuByName_Response data-text="Device_GetIommuByName_Response"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=152)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetIommuByName_Response.iommu">
            <td><code>iommu</code></td>
            <td>
                <code>handle&lt;iommu&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetMetadata_Response  {#Device_GetMetadata_Response data-text="Device_GetMetadata_Response"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=174)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetMetadata_Response.metadata">
            <td><code>metadata</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetPowerConfiguration_Response  {#Device_GetPowerConfiguration_Response data-text="Device_GetPowerConfiguration_Response"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=158)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetPowerConfiguration_Response.config">
            <td><code>config</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.power/'>fuchsia.hardware.power</a>/<a class='link' href='../fuchsia.hardware.power/#PowerElementConfiguration'>PowerElementConfiguration</a>&gt;:32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetSmcById_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetSmcById_Response data-text="Device_GetSmcById_Response"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=112)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetSmcById_Response.smc">
            <td><code>smc</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetSmcByName_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetSmcByName_Response data-text="Device_GetSmcByName_Response"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=122)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetSmcByName_Response.smc">
            <td><code>smc</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### BoardInfo  {#BoardInfo data-text="BoardInfo"}


*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=25)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BoardInfo.board_name">
<td><h3 id="BoardInfo.board_name" class="add-link hide-from-toc">3</h3></td>
            <td><code>board_name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>Board name from the boot image platform ID record,
(or from the BIOS on x86 platforms).</p>
</td>
        </tr>
        <tr id="BoardInfo.board_revision">
<td><h3 id="BoardInfo.board_revision" class="add-link hide-from-toc">4</h3></td>
            <td><code>board_revision</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Board specific revision number.</p>
</td>
        </tr>
</table>

### Mmio [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Mmio data-text="Mmio"}


*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=33)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Mmio.offset">
<td><h3 id="Mmio.offset" class="add-link hide-from-toc">1</h3></td>
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Off'>Off</a></code>
            </td>
            <td><p>Offset from beginning of VMO where the mmio region begins.</p>
</td>
        </tr>
        <tr id="Mmio.size">
<td><h3 id="Mmio.size" class="add-link hide-from-toc">2</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of mmio region.</p>
</td>
        </tr>
        <tr id="Mmio.vmo">
<td><h3 id="Mmio.vmo" class="add-link hide-from-toc">3</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>The virtual memory object which should be mapped into the driver's address space.</p>
</td>
        </tr>
</table>

### NodeDeviceInfo  {#NodeDeviceInfo data-text="NodeDeviceInfo"}


*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=10)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeDeviceInfo.mmio_count">
<td><h3 id="NodeDeviceInfo.mmio_count" class="add-link hide-from-toc">4</h3></td>
            <td><code>mmio_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of MMIO regions provided to this device.</p>
</td>
        </tr>
        <tr id="NodeDeviceInfo.irq_count">
<td><h3 id="NodeDeviceInfo.irq_count" class="add-link hide-from-toc">5</h3></td>
            <td><code>irq_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of interrupts provided to this device.</p>
</td>
        </tr>
        <tr id="NodeDeviceInfo.bti_count">
<td><h3 id="NodeDeviceInfo.bti_count" class="add-link hide-from-toc">6</h3></td>
            <td><code>bti_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of bus transaction initiaitors provided to this device.</p>
</td>
        </tr>
        <tr id="NodeDeviceInfo.smc_count">
<td><h3 id="NodeDeviceInfo.smc_count" class="add-link hide-from-toc">7</h3></td>
            <td><code>smc_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of secure monitor call resources provided to this device.</p>
</td>
        </tr>
        <tr id="NodeDeviceInfo.metadata_count">
<td><h3 id="NodeDeviceInfo.metadata_count" class="add-link hide-from-toc">8</h3></td>
            <td><code>metadata_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of metadata blobs associated provided this device.</p>
</td>
        </tr>
        <tr id="NodeDeviceInfo.name">
<td><h3 id="NodeDeviceInfo.name" class="add-link hide-from-toc">9</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>The name the board driver provided for this device.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Device_GetBoardInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetBoardInfo_Result data-text="Device_GetBoardInfo_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=167)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetBoardInfo_Result.response">
<td><h3 id="Device_GetBoardInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BoardInfo'>BoardInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetBoardInfo_Result.err">
<td><h3 id="Device_GetBoardInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetBoardInfo_Result.framework_err">
<td><h3 id="Device_GetBoardInfo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetBtiById_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetBtiById_Result data-text="Device_GetBtiById_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=92)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetBtiById_Result.response">
<td><h3 id="Device_GetBtiById_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetBtiById_Response'>Device_GetBtiById_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetBtiById_Result.err">
<td><h3 id="Device_GetBtiById_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetBtiById_Result.framework_err">
<td><h3 id="Device_GetBtiById_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetBtiByName_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetBtiByName_Result data-text="Device_GetBtiByName_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=102)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetBtiByName_Result.response">
<td><h3 id="Device_GetBtiByName_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetBtiByName_Response'>Device_GetBtiByName_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetBtiByName_Result.err">
<td><h3 id="Device_GetBtiByName_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetBtiByName_Result.framework_err">
<td><h3 id="Device_GetBtiByName_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetInterruptById_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetInterruptById_Result data-text="Device_GetInterruptById_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=70)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetInterruptById_Result.response">
<td><h3 id="Device_GetInterruptById_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetInterruptById_Response'>Device_GetInterruptById_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetInterruptById_Result.err">
<td><h3 id="Device_GetInterruptById_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetInterruptById_Result.framework_err">
<td><h3 id="Device_GetInterruptById_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetInterruptByName_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetInterruptByName_Result data-text="Device_GetInterruptByName_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=82)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetInterruptByName_Result.response">
<td><h3 id="Device_GetInterruptByName_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetInterruptByName_Response'>Device_GetInterruptByName_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetInterruptByName_Result.err">
<td><h3 id="Device_GetInterruptByName_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetInterruptByName_Result.framework_err">
<td><h3 id="Device_GetInterruptByName_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetIommuById_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetIommuById_Result data-text="Device_GetIommuById_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=137)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetIommuById_Result.response">
<td><h3 id="Device_GetIommuById_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetIommuById_Response'>Device_GetIommuById_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetIommuById_Result.err">
<td><h3 id="Device_GetIommuById_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetIommuById_Result.framework_err">
<td><h3 id="Device_GetIommuById_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetIommuByName_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetIommuByName_Result data-text="Device_GetIommuByName_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=152)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetIommuByName_Result.response">
<td><h3 id="Device_GetIommuByName_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetIommuByName_Response'>Device_GetIommuByName_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetIommuByName_Result.err">
<td><h3 id="Device_GetIommuByName_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetIommuByName_Result.framework_err">
<td><h3 id="Device_GetIommuByName_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetMetadata_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetMetadata_Result data-text="Device_GetMetadata_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=174)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetMetadata_Result.response">
<td><h3 id="Device_GetMetadata_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetMetadata_Response'>Device_GetMetadata_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetMetadata_Result.err">
<td><h3 id="Device_GetMetadata_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetMetadata_Result.framework_err">
<td><h3 id="Device_GetMetadata_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetMmioById_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetMmioById_Result data-text="Device_GetMmioById_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=51)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetMmioById_Result.response">
<td><h3 id="Device_GetMmioById_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Mmio'>Mmio</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetMmioById_Result.err">
<td><h3 id="Device_GetMmioById_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetMmioById_Result.framework_err">
<td><h3 id="Device_GetMmioById_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetMmioByName_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetMmioByName_Result data-text="Device_GetMmioByName_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=60)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetMmioByName_Result.response">
<td><h3 id="Device_GetMmioByName_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Mmio'>Mmio</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetMmioByName_Result.err">
<td><h3 id="Device_GetMmioByName_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetMmioByName_Result.framework_err">
<td><h3 id="Device_GetMmioByName_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetNodeDeviceInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetNodeDeviceInfo_Result data-text="Device_GetNodeDeviceInfo_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=164)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetNodeDeviceInfo_Result.response">
<td><h3 id="Device_GetNodeDeviceInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NodeDeviceInfo'>NodeDeviceInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetNodeDeviceInfo_Result.err">
<td><h3 id="Device_GetNodeDeviceInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetNodeDeviceInfo_Result.framework_err">
<td><h3 id="Device_GetNodeDeviceInfo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetPowerConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetPowerConfiguration_Result data-text="Device_GetPowerConfiguration_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=158)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetPowerConfiguration_Result.response">
<td><h3 id="Device_GetPowerConfiguration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetPowerConfiguration_Response'>Device_GetPowerConfiguration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetPowerConfiguration_Result.err">
<td><h3 id="Device_GetPowerConfiguration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetPowerConfiguration_Result.framework_err">
<td><h3 id="Device_GetPowerConfiguration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetSmcById_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetSmcById_Result data-text="Device_GetSmcById_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=112)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetSmcById_Result.response">
<td><h3 id="Device_GetSmcById_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetSmcById_Response'>Device_GetSmcById_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetSmcById_Result.err">
<td><h3 id="Device_GetSmcById_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetSmcById_Result.framework_err">
<td><h3 id="Device_GetSmcById_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetSmcByName_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetSmcByName_Result data-text="Device_GetSmcByName_Result"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=122)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetSmcByName_Result.response">
<td><h3 id="Device_GetSmcByName_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetSmcByName_Response'>Device_GetSmcByName_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetSmcByName_Result.err">
<td><h3 id="Device_GetSmcByName_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetSmcByName_Result.framework_err">
<td><h3 id="Device_GetSmcByName_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=179)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.device/platform-device.fidl;l=180">device</a></td>
            <td>
                <code>fuchsia.hardware.platform.device/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
