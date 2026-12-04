<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.platform.bus

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Firmware {#Firmware}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=304)*


### GetFirmware {#Firmware.GetFirmware}




#### Request {#Firmware.GetFirmware_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#FirmwareType'>FirmwareType</a></code>
            </td>
        </tr>
</table>


#### Response {#Firmware.GetFirmware_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Firmware_GetFirmware_Result'>Firmware_GetFirmware_Result</a></code>
            </td>
        </tr>
</table>

## InterruptAttributor {#InterruptAttributor}
*Defined in [fuchsia.hardware.platform.bus/observability.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/observability.fidl;l=12)*
<p>Provides information related to interrupts assigned by the board driver to various
devices.</p>


### GetInterruptInfo {#InterruptAttributor.GetInterruptInfo}




#### Request {#InterruptAttributor.GetInterruptInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InterruptAttributorGetInterruptInfoRequest'>InterruptAttributorGetInterruptInfoRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#InterruptAttributor.GetInterruptInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InterruptAttributor_GetInterruptInfo_Result'>InterruptAttributor_GetInterruptInfo_Result</a></code>
            </td>
        </tr>
</table>

## PlatformBus {#PlatformBus}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=238)*


### AddCompositeNodeSpec {#PlatformBus.AddCompositeNodeSpec}

<p>Adds a composite node specification that has |node| as one of the
composite node's parents. To accomplish this, this method does a couple
of things. The method adds a platform device node specified by |node| as
a child of the platform bus. Also, a
<code>fuchsia.driver.framework.ParentSpec</code> is added to |spec| which matches
the newly added platform device node. Composite bind rules should include
a stanza that matches the properites of |node| in order for the bind
rules to match against the <code>CompositeNodeSpec</code>.</p>



#### Request {#PlatformBus.AddCompositeNodeSpec_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>node</code></td>
            <td>
                <code><a class='link' href='#Node'>Node</a></code>
            </td>
        </tr>
        <tr>
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#CompositeNodeSpec'>CompositeNodeSpec</a></code>
            </td>
        </tr>
</table>


#### Response {#PlatformBus.AddCompositeNodeSpec_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_AddCompositeNodeSpec_Result'>PlatformBus_AddCompositeNodeSpec_Result</a></code>
            </td>
        </tr>
</table>

### GetBoardInfo {#PlatformBus.GetBoardInfo}

<p>Board drivers may use this to get information about the board, and to
differentiate between multiple boards that they support.</p>



#### Request {#PlatformBus.GetBoardInfo_Request}

&lt;EMPTY&gt;


#### Response {#PlatformBus.GetBoardInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_GetBoardInfo_Result'>PlatformBus_GetBoardInfo_Result</a></code>
            </td>
        </tr>
</table>

### NodeAdd {#PlatformBus.NodeAdd}

<p>Adds a new platform device node to the bus, using configuration provided
by |node|. Platform device nodes are created in their own separate
driver hosts.</p>



#### Request {#PlatformBus.NodeAdd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>node</code></td>
            <td>
                <code><a class='link' href='#Node'>Node</a></code>
            </td>
        </tr>
</table>


#### Response {#PlatformBus.NodeAdd_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_NodeAdd_Result'>PlatformBus_NodeAdd_Result</a></code>
            </td>
        </tr>
</table>

### RegisterIommu {#PlatformBus.RegisterIommu}

<p>Register an iommu. The platform bus will use this to create a new iommu
object with the kernel based on the parameters passed in.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#PlatformBus.RegisterIommu_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iommu_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>iommu</code></td>
            <td>
                <code><a class='link' href='#Iommu'>Iommu</a></code>
            </td>
        </tr>
</table>


#### Response {#PlatformBus.RegisterIommu_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_RegisterIommu_Result'>PlatformBus_RegisterIommu_Result</a></code>
            </td>
        </tr>
</table>

### RegisterSysSuspendCallback {#PlatformBus.RegisterSysSuspendCallback}

<p>Registers a callback that's invoked by the platform bus when it's suspending.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#PlatformBus.RegisterSysSuspendCallback_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>suspend_cb</code></td>
            <td>
                <code>client_end:<a class='link' href='#SysSuspend'>SysSuspend</a></code>
            </td>
        </tr>
</table>


#### Response {#PlatformBus.RegisterSysSuspendCallback_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_RegisterSysSuspendCallback_Result'>PlatformBus_RegisterSysSuspendCallback_Result</a></code>
            </td>
        </tr>
</table>

### SetBoardInfo {#PlatformBus.SetBoardInfo}

<p>Board drivers may use this to set information about the board.</p>



#### Request {#PlatformBus.SetBoardInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BoardInfo'>BoardInfo</a></code>
            </td>
        </tr>
</table>


#### Response {#PlatformBus.SetBoardInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_SetBoardInfo_Result'>PlatformBus_SetBoardInfo_Result</a></code>
            </td>
        </tr>
</table>

### SetBootloaderInfo {#PlatformBus.SetBootloaderInfo}

<p>Board drivers may use this to set information about the bootloader.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#PlatformBus.SetBootloaderInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BootloaderInfo'>BootloaderInfo</a></code>
            </td>
        </tr>
</table>


#### Response {#PlatformBus.SetBootloaderInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_SetBootloaderInfo_Result'>PlatformBus_SetBootloaderInfo_Result</a></code>
            </td>
        </tr>
</table>

## SysSuspend {#SysSuspend}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=211)*
<p>Servers that implement this protocol can be registered to the platform
bus to receive callbacks on why the platform bus is suspending.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Callback {#SysSuspend.Callback}

<p>Invoked by the platform bus when its suspend hook is called.</p>



#### Request {#SysSuspend.Callback_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enable_wake</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>suspend_reason</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#SysSuspend.Callback_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>out_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ArmSmmu  {#ArmSmmu data-text="ArmSmmu"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=225)*
<p>An ARM SMMU</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ArmSmmu.base_address">
            <td><code>base_address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The base address for the SMMU. This is used to uniquely identify which SMMU
to use when the hardware supports multiple SMMUs.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### FirmwareBlob [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FirmwareBlob data-text="FirmwareBlob"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=297)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="FirmwareBlob.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="FirmwareBlob.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Firmware_GetFirmware_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Firmware_GetFirmware_Response data-text="Firmware_GetFirmware_Response"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=307)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Firmware_GetFirmware_Response.blobs">
            <td><code>blobs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FirmwareBlob'>FirmwareBlob</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InterruptAttributor_GetInterruptInfo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InterruptAttributor_GetInterruptInfo_Response data-text="InterruptAttributor_GetInterruptInfo_Response"}
*Defined in [fuchsia.hardware.platform.bus/observability.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/observability.fidl;l=18)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InterruptAttributor_GetInterruptInfo_Response.device_name">
            <td><code>device_name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>The name of the device which the board driver gave to the device the interrupt
was assigned to.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="InterruptAttributor_GetInterruptInfo_Response.component_token">
            <td><code>component_token</code></td>
            <td>
                <code>handle&lt;event&gt;?</code>
            </td>
            <td><p>Token that represents the driver component instance which the interrupt was given to.
It may be be exchanged with the driver framework or component framework to learn more
information about component, such as it's URL or moniker.</p>
<p>If a driver has not yet bound to the device and taken control of the interrupt yet,
it will not yet be present.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### PlatformBus_AddCompositeNodeSpec_Response  {#PlatformBus_AddCompositeNodeSpec_Response data-text="PlatformBus_AddCompositeNodeSpec_Response"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=280)*

&lt;EMPTY&gt;

### PlatformBus_GetBoardInfo_Response  {#PlatformBus_GetBoardInfo_Response data-text="PlatformBus_GetBoardInfo_Response"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=248)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PlatformBus_GetBoardInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#TemporaryBoardInfo'>TemporaryBoardInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PlatformBus_NodeAdd_Response  {#PlatformBus_NodeAdd_Response data-text="PlatformBus_NodeAdd_Response"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=244)*

&lt;EMPTY&gt;

### PlatformBus_RegisterIommu_Response  {#PlatformBus_RegisterIommu_Response data-text="PlatformBus_RegisterIommu_Response"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=288)*

&lt;EMPTY&gt;

### PlatformBus_RegisterSysSuspendCallback_Response  {#PlatformBus_RegisterSysSuspendCallback_Response data-text="PlatformBus_RegisterSysSuspendCallback_Response"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=267)*

&lt;EMPTY&gt;

### PlatformBus_SetBoardInfo_Response  {#PlatformBus_SetBoardInfo_Response data-text="PlatformBus_SetBoardInfo_Response"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=255)*

&lt;EMPTY&gt;

### PlatformBus_SetBootloaderInfo_Response  {#PlatformBus_SetBootloaderInfo_Response data-text="PlatformBus_SetBootloaderInfo_Response"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=261)*

&lt;EMPTY&gt;

### StubIommu  {#StubIommu data-text="StubIommu"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=222)*
<p>A Stub IOMMU</p>

&lt;EMPTY&gt;

### TemporaryBoardInfo  {#TemporaryBoardInfo data-text="TemporaryBoardInfo"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=200)*
<p>This is originally from the Banjo fuchsia.hardware.platform.device library,
but it is temporarily included here until that is migrated to FIDL.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TemporaryBoardInfo.board_name">
            <td><code>board_name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>Board name from the boot image platform ID record,
(or from the BIOS on x86 platforms).</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TemporaryBoardInfo.board_revision">
            <td><code>board_revision</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Board specific revision number.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### UserspaceIrq  {#UserspaceIrq data-text="UserspaceIrq"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=46)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UserspaceIrq.irq">
            <td><code>irq</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The userspace irq number, unique to the interrupt controller driver that provides it.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="UserspaceIrq.controller_id">
            <td><code>controller_id</code></td>
            <td>
                <code><a class='link' href='#InterruptControllerId'>InterruptControllerId</a></code>
            </td>
            <td><p>A unique identifier for the controller that provides this interrupt.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### FirmwareType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FirmwareType data-text="FirmwareType"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=291)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FirmwareType.DEVICE_TREE">
<td><h3 id="FirmwareType.DEVICE_TREE" class="add-link hide-from-toc">DEVICE_TREE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="FirmwareType.ACPI">
<td><h3 id="FirmwareType.ACPI" class="add-link hide-from-toc">ACPI</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="FirmwareType.SMBIOS">
<td><h3 id="FirmwareType.SMBIOS" class="add-link hide-from-toc">SMBIOS</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### ZirconInterruptMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ZirconInterruptMode data-text="ZirconInterruptMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=24)*
<p>Mode for creating zircon interrupts. In sync with ZX_INTERRUPT_MODE_&#42; values
from //zircon/system/public/zircon/types.h.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ZirconInterruptMode.DEFAULT">
<td><h3 id="ZirconInterruptMode.DEFAULT" class="add-link hide-from-toc">DEFAULT</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="ZirconInterruptMode.EDGE_LOW">
<td><h3 id="ZirconInterruptMode.EDGE_LOW" class="add-link hide-from-toc">EDGE_LOW</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ZirconInterruptMode.EDGE_HIGH">
<td><h3 id="ZirconInterruptMode.EDGE_HIGH" class="add-link hide-from-toc">EDGE_HIGH</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="ZirconInterruptMode.LEVEL_LOW">
<td><h3 id="ZirconInterruptMode.LEVEL_LOW" class="add-link hide-from-toc">LEVEL_LOW</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="ZirconInterruptMode.LEVEL_HIGH">
<td><h3 id="ZirconInterruptMode.LEVEL_HIGH" class="add-link hide-from-toc">LEVEL_HIGH</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="ZirconInterruptMode.EDGE_BOTH">
<td><h3 id="ZirconInterruptMode.EDGE_BOTH" class="add-link hide-from-toc">EDGE_BOTH</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### BoardInfo  {#BoardInfo data-text="BoardInfo"}


*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=148)*
<p>Board information set by the board driver.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BoardInfo.board_name">
<td><h3 id="BoardInfo.board_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>board_name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>Board name from the boot image platform ID record or from the BIOS on x86 platforms.</p>
</td>
        </tr>
        <tr id="BoardInfo.board_revision">
<td><h3 id="BoardInfo.board_revision" class="add-link hide-from-toc">2</h3></td>
            <td><code>board_revision</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Board specific revision number.</p>
</td>
        </tr>
</table>

### BootMetadata  {#BootMetadata data-text="BootMetadata"}


*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=139)*
<p>Device metadata to be passed from bootloader via a ZBI record.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BootMetadata.zbi_type">
<td><h3 id="BootMetadata.zbi_type" class="add-link hide-from-toc">1</h3></td>
            <td><code>zbi_type</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Metadata type (matches <code>zbi_header_t.type</code> for bootloader metadata).</p>
</td>
        </tr>
        <tr id="BootMetadata.zbi_extra">
<td><h3 id="BootMetadata.zbi_extra" class="add-link hide-from-toc">2</h3></td>
            <td><code>zbi_extra</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Matches <code>zbi_header_t.extra</code> for bootloader metadata.
Used in cases where bootloader provides multiple metadata records of the same type.</p>
</td>
        </tr>
</table>

### BootloaderInfo  {#BootloaderInfo data-text="BootloaderInfo"}


*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=157)*
<p>Bootloader information set by the board driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BootloaderInfo.vendor">
<td><h3 id="BootloaderInfo.vendor" class="add-link hide-from-toc">1</h3></td>
            <td><code>vendor</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td></td>
        </tr>
</table>

### Bti  {#Bti data-text="Bti"}


*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=82)*
<p>Definition of a bus transaction initiator (bti) for a platform device node.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Bti.iommu_id">
<td><h3 id="Bti.iommu_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>iommu_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="Bti.bti_id">
<td><h3 id="Bti.bti_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>bti_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="Bti.name">
<td><h3 id="Bti.name" class="add-link hide-from-toc">3</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Name that can be used to retrieve the bti using
<a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetBtiByName'>GetBtiByName</a>.
It is valid for this to be empty, however the resource will only be able
to be retrieved using <a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetBtiById'>GetBtiById</a>.</p>
</td>
        </tr>
        <tr id="Bti.bti_id_mask">
<td><h3 id="Bti.bti_id_mask" class="add-link hide-from-toc">4</h3></td>
            <td><code>bti_id_mask</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional 32-bit StreamID mask where each set (<code>1</code>) bit marks a masked
("don't-care") StreamID bit position; a StreamID matches this BTI when it
equals <code>bti_id</code> in every bit position where <code>bti_id_mask</code> is <code>0</code>.
When omitted, defaults to <code>0</code> (matching only the single StreamID <code>bti_id</code>).
Placed in bits 63:32 (with <code>bti_id</code> in bits 31:0) of the 64-bit <code>bti_id</code>
passed to <code>zx_bti_create</code>.</p>
</td>
        </tr>
</table>

### Irq  {#Irq data-text="Irq"}


*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=62)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Irq.irq">
<td><h3 id="Irq.irq" class="add-link hide-from-toc">1</h3></td>
            <td><code>irq</code></td>
            <td>
                <code><a class='link' href='#IrqSpec'>IrqSpec</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Irq.mode">
<td><h3 id="Irq.mode" class="add-link hide-from-toc">2</h3></td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ZirconInterruptMode'>ZirconInterruptMode</a></code>
            </td>
            <td><p>Bit flag for setting the interrupt mode.</p>
</td>
        </tr>
        <tr id="Irq.properties">
<td><h3 id="Irq.properties" class="add-link hide-from-toc">3</h3></td>
            <td><code>properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#NodeProperty2'>NodeProperty2</a>&gt;:64</code>
            </td>
            <td><p>Properties for this interrupt's fragment.</p>
</td>
        </tr>
        <tr id="Irq.name">
<td><h3 id="Irq.name" class="add-link hide-from-toc">4</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Name that can be used to retrieve the irq using
<a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetInterruptByName'>GetInterruptByName</a>.
It is valid for this to be empty, however the resource will only be able
to be retrieved using <a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetInterruptById'>GetInterruptById</a>.</p>
</td>
        </tr>
        <tr id="Irq.wake_vector">
<td><h3 id="Irq.wake_vector" class="add-link hide-from-toc">5</h3></td>
            <td><code>wake_vector</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, this interrupt will wake the device out of suspend.</p>
</td>
        </tr>
</table>

### Metadata  {#Metadata data-text="Metadata"}


*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=131)*
<p>Represents the metadata that's available in a platform device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata.id">
<td><h3 id="Metadata.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Metadata identifier.</p>
</td>
        </tr>
        <tr id="Metadata.data">
<td><h3 id="Metadata.data" class="add-link hide-from-toc">2</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Metadata bytes.</p>
</td>
        </tr>
</table>

### Mmio  {#Mmio data-text="Mmio"}


*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=34)*
<p>Definition of a MMIO resource for a platform device node.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Mmio.base">
<td><h3 id="Mmio.base" class="add-link hide-from-toc">1</h3></td>
            <td><code>base</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Physical address of MMIO region. Does not need to be page aligned.</p>
</td>
        </tr>
        <tr id="Mmio.length">
<td><h3 id="Mmio.length" class="add-link hide-from-toc">2</h3></td>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Length of MMIO region in bytes. Does not need to be page aligned.</p>
</td>
        </tr>
        <tr id="Mmio.name">
<td><h3 id="Mmio.name" class="add-link hide-from-toc">3</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Name that can be used to retrieve the Mmio using
<a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetMmioByName'>GetMmioByName</a>.
It is valid for this to be empty, however the resource will only be able
to be retrieved using <a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetMmioById'>GetMmioById</a>.</p>
</td>
        </tr>
</table>

### Node  {#Node data-text="Node"}


*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=162)*
<p>Arguments for adding a platform device node to the platform bus.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Node.name">
<td><h3 id="Node.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Name of the node.</p>
</td>
        </tr>
        <tr id="Node.mmio">
<td><h3 id="Node.mmio" class="add-link hide-from-toc">6</h3></td>
            <td><code>mmio</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Mmio'>Mmio</a>&gt;:32</code>
            </td>
            <td><p>MMIO regions.</p>
</td>
        </tr>
        <tr id="Node.irq">
<td><h3 id="Node.irq" class="add-link hide-from-toc">7</h3></td>
            <td><code>irq</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Irq'>Irq</a>&gt;:64</code>
            </td>
            <td><p>Interrupts.</p>
</td>
        </tr>
        <tr id="Node.bti">
<td><h3 id="Node.bti" class="add-link hide-from-toc">8</h3></td>
            <td><code>bti</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Bti'>Bti</a>&gt;:32</code>
            </td>
            <td><p>BTIs.</p>
</td>
        </tr>
        <tr id="Node.smc">
<td><h3 id="Node.smc" class="add-link hide-from-toc">9</h3></td>
            <td><code>smc</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Smc'>Smc</a>&gt;:10</code>
            </td>
            <td><p>SMC calls.</p>
</td>
        </tr>
        <tr id="Node.metadata">
<td><h3 id="Node.metadata" class="add-link hide-from-toc">10</h3></td>
            <td><code>metadata</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Metadata'>Metadata</a>&gt;</code>
            </td>
            <td><p>Metadata</p>
</td>
        </tr>
        <tr id="Node.boot_metadata">
<td><h3 id="Node.boot_metadata" class="add-link hide-from-toc">11</h3></td>
            <td><code>boot_metadata</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BootMetadata'>BootMetadata</a>&gt;</code>
            </td>
            <td><p>Boot metadata (from ZBI items)</p>
</td>
        </tr>
        <tr id="Node.properties">
<td><h3 id="Node.properties" class="add-link hide-from-toc">12</h3></td>
            <td><code>properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#NodeProperty2'>NodeProperty2</a>&gt;:64</code>
            </td>
            <td><p>Node properties.</p>
</td>
        </tr>
        <tr id="Node.power_config">
<td><h3 id="Node.power_config" class="add-link hide-from-toc">13</h3></td>
            <td><code>power_config</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.power/'>fuchsia.hardware.power</a>/<a class='link' href='../fuchsia.hardware.power/#PowerElementConfiguration'>PowerElementConfiguration</a>&gt;:32</code>
            </td>
            <td></td>
        </tr>
        <tr id="Node.driver_host">
<td><h3 id="Node.driver_host" class="add-link hide-from-toc">14</h3></td>
            <td><code>driver_host</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr>
        <tr id="Node.interrupt_controller_id">
<td><h3 id="Node.interrupt_controller_id" class="add-link hide-from-toc">15</h3></td>
            <td><code>interrupt_controller_id</code></td>
            <td>
                <code><a class='link' href='#InterruptControllerId'>InterruptControllerId</a></code>
            </td>
            <td><p>The interrupt controller ID, if this node corresponds to an interrupt controller. If
specified, fuchsia.hardware.interrupt.ControllerRegistry will be served to this node. The
value must match <code>UserspaceIrq</code>s to be provided by this controller.</p>
</td>
        </tr>
        <tr id="Node.bus_type">
<td><h3 id="Node.bus_type" class="add-link hide-from-toc">16</h3></td>
            <td><code>bus_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#BusType'>BusType</a></code>
            </td>
            <td><p>Bus type reported in the created node's <code>BusInfo</code>. When omitted, defaults to
<code>BusType.PLATFORM</code>.</p>
</td>
        </tr>
        <tr id="Node.iommu">
<td><h3 id="Node.iommu" class="add-link hide-from-toc">17</h3></td>
            <td><code>iommu</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeIommu'>NodeIommu</a>&gt;:32</code>
            </td>
            <td><p>Power-only IOMMU handle references exposed to this node.</p>
</td>
        </tr>
</table>

### NodeIommu  {#NodeIommu data-text="NodeIommu"}


*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=120)*
<p>Definition of a power-only IOMMU handle resource for a platform device node.</p>
<p>The handle returned by <a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetIommuById'>GetIommuById</a> or
<a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetIommuByName'>GetIommuByName</a> has power-only rights
(<code>ZX_RIGHT_TRANSFER | ZX_RIGHT_INSPECT | ZX_RIGHT_WRITE</code>), allowing the
recipient driver to suspend and resume the IOMMU without creating BTIs.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeIommu.iommu_id">
<td><h3 id="NodeIommu.iommu_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>iommu_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>ID of the registered IOMMU (matching <code>RegisterIommu.iommu_id</code>).</p>
</td>
        </tr>
        <tr id="NodeIommu.name">
<td><h3 id="NodeIommu.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Name that can be used to retrieve the IOMMU using
<a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetIommuByName'>GetIommuByName</a>.
It is valid for this to be empty, however the resource will only be able
to be retrieved using <a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetIommuById'>GetIommuById</a>.</p>
</td>
        </tr>
</table>

### Smc  {#Smc data-text="Smc"}


*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=100)*
<p>Definition of a Secure Monitor Call (SMC), which allows calls to be made from the user space.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Smc.service_call_num_base">
<td><h3 id="Smc.service_call_num_base" class="add-link hide-from-toc">1</h3></td>
            <td><code>service_call_num_base</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The device is granted the ability to make SMC calls with service call numbers ranging from
service_call_num_base to service_call_num_base + count - 1.</p>
</td>
        </tr>
        <tr id="Smc.count">
<td><h3 id="Smc.count" class="add-link hide-from-toc">2</h3></td>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="Smc.exclusive">
<td><h3 id="Smc.exclusive" class="add-link hide-from-toc">3</h3></td>
            <td><code>exclusive</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The device has exclusive access to this smc range.</p>
</td>
        </tr>
        <tr id="Smc.name">
<td><h3 id="Smc.name" class="add-link hide-from-toc">4</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Name that can be used to retrieve the smc using
<a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetSmcByName'>GetSmcByName</a>.
It is valid for this to be empty, however the resource will only be able
to be retrieved using <a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#GetSmcById'>GetSmcById</a>.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Firmware_GetFirmware_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Firmware_GetFirmware_Result data-text="Firmware_GetFirmware_Result"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=307)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Firmware_GetFirmware_Result.response">
<td><h3 id="Firmware_GetFirmware_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Firmware_GetFirmware_Response'>Firmware_GetFirmware_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Firmware_GetFirmware_Result.err">
<td><h3 id="Firmware_GetFirmware_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### InterruptAttributorGetInterruptInfoRequest [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#InterruptAttributorGetInterruptInfoRequest data-text="InterruptAttributorGetInterruptInfoRequest"}
*Defined in [fuchsia.hardware.platform.bus/observability.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/observability.fidl;l=13)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InterruptAttributorGetInterruptInfoRequest.interrupt_vector">
<td><h3 id="InterruptAttributorGetInterruptInfoRequest.interrupt_vector" class="add-link hide-from-toc">1</h3></td>
            <td><code>interrupt_vector</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The vector the interrupt controller uses to refer to this interrupt.</p>
</td>
        </tr>
        <tr id="InterruptAttributorGetInterruptInfoRequest.interrupt_koid">
<td><h3 id="InterruptAttributorGetInterruptInfoRequest.interrupt_koid" class="add-link hide-from-toc">2</h3></td>
            <td><code>interrupt_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>The koid of the interrupt object that triggered the interrupt.</p>
</td>
        </tr>
</table>

### InterruptAttributor_GetInterruptInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InterruptAttributor_GetInterruptInfo_Result data-text="InterruptAttributor_GetInterruptInfo_Result"}
*Defined in [fuchsia.hardware.platform.bus/observability.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/observability.fidl;l=18)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InterruptAttributor_GetInterruptInfo_Result.response">
<td><h3 id="InterruptAttributor_GetInterruptInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InterruptAttributor_GetInterruptInfo_Response'>InterruptAttributor_GetInterruptInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="InterruptAttributor_GetInterruptInfo_Result.err">
<td><h3 id="InterruptAttributor_GetInterruptInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Iommu [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Iommu data-text="Iommu"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=231)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Iommu.stub_iommu">
<td><h3 id="Iommu.stub_iommu" class="add-link hide-from-toc">1</h3></td>
            <td><code>stub_iommu</code></td>
            <td>
                <code><a class='link' href='#StubIommu'>StubIommu</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Iommu.arm_smmu">
<td><h3 id="Iommu.arm_smmu" class="add-link hide-from-toc">2</h3></td>
            <td><code>arm_smmu</code></td>
            <td>
                <code><a class='link' href='#ArmSmmu'>ArmSmmu</a></code>
            </td>
            <td></td>
        </tr>
</table>

### IrqSpec [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#IrqSpec data-text="IrqSpec"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=54)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="IrqSpec.irq">
<td><h3 id="IrqSpec.irq" class="add-link hide-from-toc">1</h3></td>
            <td><code>irq</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The irq number of a kernel-provided interrupt.</p>
</td>
        </tr>
        <tr id="IrqSpec.userspace_irq">
<td><h3 id="IrqSpec.userspace_irq" class="add-link hide-from-toc">2</h3></td>
            <td><code>userspace_irq</code></td>
            <td>
                <code><a class='link' href='#UserspaceIrq'>UserspaceIrq</a></code>
            </td>
            <td><p>The specification for a userspace-provided interrupt.</p>
</td>
        </tr>
</table>

### PlatformBus_AddCompositeNodeSpec_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PlatformBus_AddCompositeNodeSpec_Result data-text="PlatformBus_AddCompositeNodeSpec_Result"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=280)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PlatformBus_AddCompositeNodeSpec_Result.response">
<td><h3 id="PlatformBus_AddCompositeNodeSpec_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_AddCompositeNodeSpec_Response'>PlatformBus_AddCompositeNodeSpec_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PlatformBus_AddCompositeNodeSpec_Result.err">
<td><h3 id="PlatformBus_AddCompositeNodeSpec_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PlatformBus_GetBoardInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PlatformBus_GetBoardInfo_Result data-text="PlatformBus_GetBoardInfo_Result"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=248)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PlatformBus_GetBoardInfo_Result.response">
<td><h3 id="PlatformBus_GetBoardInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_GetBoardInfo_Response'>PlatformBus_GetBoardInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PlatformBus_GetBoardInfo_Result.err">
<td><h3 id="PlatformBus_GetBoardInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PlatformBus_NodeAdd_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PlatformBus_NodeAdd_Result data-text="PlatformBus_NodeAdd_Result"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=244)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PlatformBus_NodeAdd_Result.response">
<td><h3 id="PlatformBus_NodeAdd_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_NodeAdd_Response'>PlatformBus_NodeAdd_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PlatformBus_NodeAdd_Result.err">
<td><h3 id="PlatformBus_NodeAdd_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PlatformBus_RegisterIommu_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PlatformBus_RegisterIommu_Result data-text="PlatformBus_RegisterIommu_Result"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=288)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PlatformBus_RegisterIommu_Result.response">
<td><h3 id="PlatformBus_RegisterIommu_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_RegisterIommu_Response'>PlatformBus_RegisterIommu_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PlatformBus_RegisterIommu_Result.err">
<td><h3 id="PlatformBus_RegisterIommu_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PlatformBus_RegisterSysSuspendCallback_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PlatformBus_RegisterSysSuspendCallback_Result data-text="PlatformBus_RegisterSysSuspendCallback_Result"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=267)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PlatformBus_RegisterSysSuspendCallback_Result.response">
<td><h3 id="PlatformBus_RegisterSysSuspendCallback_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_RegisterSysSuspendCallback_Response'>PlatformBus_RegisterSysSuspendCallback_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PlatformBus_RegisterSysSuspendCallback_Result.err">
<td><h3 id="PlatformBus_RegisterSysSuspendCallback_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PlatformBus_SetBoardInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PlatformBus_SetBoardInfo_Result data-text="PlatformBus_SetBoardInfo_Result"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=255)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PlatformBus_SetBoardInfo_Result.response">
<td><h3 id="PlatformBus_SetBoardInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_SetBoardInfo_Response'>PlatformBus_SetBoardInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PlatformBus_SetBoardInfo_Result.err">
<td><h3 id="PlatformBus_SetBoardInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PlatformBus_SetBootloaderInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PlatformBus_SetBootloaderInfo_Result data-text="PlatformBus_SetBootloaderInfo_Result"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=261)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PlatformBus_SetBootloaderInfo_Result.response">
<td><h3 id="PlatformBus_SetBootloaderInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PlatformBus_SetBootloaderInfo_Response'>PlatformBus_SetBootloaderInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PlatformBus_SetBootloaderInfo_Result.err">
<td><h3 id="PlatformBus_SetBootloaderInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_BTI">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=18">MAX_BTI</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_INFO_STRING_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=13">MAX_INFO_STRING_LENGTH</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_IOMMU">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=20">MAX_IOMMU</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_IRQ">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=17">MAX_IRQ</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_MMIO">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=16">MAX_MMIO</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_POWER_CONFIGS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=14">MAX_POWER_CONFIGS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_SMC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=19">MAX_SMC</a></td>
                <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="InterruptControllerId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=11">InterruptControllerId</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### ObservabilityService {#ObservabilityService data-text="ObservabilityService"}

*Defined in [fuchsia.hardware.platform.bus/observability.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/observability.fidl;l=33)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="interrupt">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/observability.fidl;l=34">interrupt</a></td>
            <td>
                <code>fuchsia.hardware.platform.bus/InterruptAttributor</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=312)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="platform_bus">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=313">platform_bus</a></td>
            <td>
                <code>fuchsia.hardware.platform.bus/PlatformBus</code>
            </td>
            <td>Driver</td>
        </tr>
        <tr id="firmware">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.platform.bus/platform-bus.fidl;l=314">firmware</a></td>
            <td>
                <code>fuchsia.hardware.platform.bus/Firmware</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
