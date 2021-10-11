<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.platform.bus



## **PROTOCOLS**

## PBus {#PBus}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.bus/platform-bus.fidl;l=104)*



### AddComposite {#PBus.AddComposite}

<p>Adds a composite platform device to the bus.</p>


#### Request {#PBus.AddComposite_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dev</code></td>
            <td>
                <code><a class='link' href='#PbusDev'>PbusDev</a></code>
            </td>
        </tr><tr>
            <td><code>fragments</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>fragment_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>primary_fragment</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#PBus.AddComposite_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### CompositeDeviceAdd {#PBus.CompositeDeviceAdd}

<p>Deprecated, use AddComposite() instead.
Adds a composite platform device to the bus. The platform device specified by |dev|
is the zeroth fragment and the |fragments| array specifies fragments 1 through n.
The composite device is started in a the driver host of the
|primary_fragment| if it is specified, or a new driver host if it is is
NULL. It is not possible to set the primary fragment to &quot;pdev&quot; as that
would cause the driver to spawn in the platform bus's driver host.</p>


#### Request {#PBus.CompositeDeviceAdd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dev</code></td>
            <td>
                <code><a class='link' href='#PbusDev'>PbusDev</a></code>
            </td>
        </tr><tr>
            <td><code>fragments</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>fragments_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>primary_fragment</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#PBus.CompositeDeviceAdd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DeviceAdd {#PBus.DeviceAdd}

<p>Adds a new platform device to the bus, using configuration provided by |dev|.
Platform devices are created in their own separate devhosts.</p>


#### Request {#PBus.DeviceAdd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dev</code></td>
            <td>
                <code><a class='link' href='#PbusDev'>PbusDev</a></code>
            </td>
        </tr></table>


#### Response {#PBus.DeviceAdd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetBoardInfo {#PBus.GetBoardInfo}

<p>Board drivers may use this to get information about the board, and to
differentiate between multiple boards that they support.</p>


#### Request {#PBus.GetBoardInfo_Request}
&lt;EMPTY&gt;


#### Response {#PBus.GetBoardInfo_Response}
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
                <code><a class='link' href='../fuchsia.hardware.platform.device/'>fuchsia.hardware.platform.device</a>/<a class='link' href='../fuchsia.hardware.platform.device/#PdevBoardInfo'>PdevBoardInfo</a></code>
            </td>
        </tr></table>

### ProtocolDeviceAdd {#PBus.ProtocolDeviceAdd}

<p>Adds a device for binding a protocol implementation driver.
These devices are added in the same devhost as the platform bus.
After the driver binds to the device it calls <code>pbus_register_protocol()</code>
to register its protocol with the platform bus.
<code>pbus_protocol_device_add()</code> blocks until the protocol implementation driver
registers its protocol (or times out).</p>


#### Request {#PBus.ProtocolDeviceAdd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>proto_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>dev</code></td>
            <td>
                <code><a class='link' href='#PbusDev'>PbusDev</a></code>
            </td>
        </tr></table>


#### Response {#PBus.ProtocolDeviceAdd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RegisterProtocol {#PBus.RegisterProtocol}

<p>Called by protocol implementation drivers to register their protocol
with the platform bus.</p>


#### Request {#PBus.RegisterProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>proto_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>protocol</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#PBus.RegisterProtocol_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RegisterSysSuspendCallback {#PBus.RegisterSysSuspendCallback}



#### Request {#PBus.RegisterSysSuspendCallback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>suspend_cb</code></td>
            <td>
                <code><a class='link' href='#PbusSysSuspend'>PbusSysSuspend</a></code>
            </td>
        </tr></table>


#### Response {#PBus.RegisterSysSuspendCallback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBoardInfo {#PBus.SetBoardInfo}

<p>Board drivers may use this to set information about the board
(like the board revision number).
Platform device drivers can access this via <code>pdev_get_board_info()</code>.</p>


#### Request {#PBus.SetBoardInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#PbusBoardInfo'>PbusBoardInfo</a></code>
            </td>
        </tr></table>


#### Response {#PBus.SetBoardInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBootloaderInfo {#PBus.SetBootloaderInfo}

<p>Board drivers may use this to set information about the bootloader.</p>


#### Request {#PBus.SetBootloaderInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#PbusBootloaderInfo'>PbusBootloaderInfo</a></code>
            </td>
        </tr></table>


#### Response {#PBus.SetBootloaderInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## PbusSysSuspend {#PbusSysSuspend}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.bus/platform-bus.fidl;l=90)*



### Callback {#PbusSysSuspend.Callback}



#### Request {#PbusSysSuspend.Callback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_state</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>enable_wake</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>suspend_reason</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#PbusSysSuspend.Callback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>out_state</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>



## **STRUCTS**

### PbusBoardInfo  {#PbusBoardInfo data-text="PbusBoardInfo"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.bus/platform-bus.fidl;l=76)*

<p>Subset of pdev_board_info_t to be set by the board driver.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PbusBoardInfo.board_name">
            <td><code>board_name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>Board name from the boot image platform ID record,
(or from the BIOS on x86 platforms).</p>

</td>
            <td>No default</td>
        </tr><tr id="PbusBoardInfo.board_revision">
            <td><code>board_revision</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Board specific revision number.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### PbusBootMetadata  {#PbusBootMetadata data-text="PbusBootMetadata"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.bus/platform-bus.fidl;l=48)*

<p>Device metadata to be passed from bootloader via a ZBI record.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PbusBootMetadata.zbi_type">
            <td><code>zbi_type</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Metadata type (matches <code>zbi_header_t.type</code> for bootloader metadata).</p>

</td>
            <td>No default</td>
        </tr><tr id="PbusBootMetadata.zbi_extra">
            <td><code>zbi_extra</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Matches <code>zbi_header_t.extra</code> for bootloader metadata.
Used in cases where bootloader provides multiple metadata records of the same type.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### PbusBootloaderInfo  {#PbusBootloaderInfo data-text="PbusBootloaderInfo"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.bus/platform-bus.fidl;l=84)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PbusBootloaderInfo.vendor">
            <td><code>vendor</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PbusBti  {#PbusBti data-text="PbusBti"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.bus/platform-bus.fidl;l=24)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PbusBti.iommu_index">
            <td><code>iommu_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PbusBti.bti_id">
            <td><code>bti_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PbusDev  {#PbusDev data-text="PbusDev"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.bus/platform-bus.fidl;l=56)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PbusDev.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PbusDev.vid">
            <td><code>vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p><code>BIND_PLATFORM_DEV_VID</code></p>

</td>
            <td>No default</td>
        </tr><tr id="PbusDev.pid">
            <td><code>pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p><code>BIND_PLATFORM_DEV_PID</code></p>

</td>
            <td>No default</td>
        </tr><tr id="PbusDev.did">
            <td><code>did</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p><code>BIND_PLATFORM_DEV_DID</code></p>

</td>
            <td>No default</td>
        </tr><tr id="PbusDev.instance_id">
            <td><code>instance_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Instance ID. Contributes to device-name if non-zero.
<code>BIND_PLATFORM_DEV_INSTANCE_ID</code></p>

</td>
            <td>No default</td>
        </tr><tr id="PbusDev.mmio">
            <td><code>mmio</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PbusMmio'>PbusMmio</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PbusDev.irq">
            <td><code>irq</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PbusIrq'>PbusIrq</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PbusDev.bti">
            <td><code>bti</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PbusBti'>PbusBti</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PbusDev.smc">
            <td><code>smc</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PbusSmc'>PbusSmc</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PbusDev.metadata">
            <td><code>metadata</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PbusMetadata'>PbusMetadata</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PbusDev.boot_metadata">
            <td><code>boot_metadata</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PbusBootMetadata'>PbusBootMetadata</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PbusIrq  {#PbusIrq data-text="PbusIrq"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.bus/platform-bus.fidl;l=18)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PbusIrq.irq">
            <td><code>irq</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PbusIrq.mode">
            <td><code>mode</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p><code>ZX_INTERRUPT_MODE_*</code> flags</p>

</td>
            <td>No default</td>
        </tr>
</table>

### PbusMetadata  {#PbusMetadata data-text="PbusMetadata"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.bus/platform-bus.fidl;l=39)*

<p>Device metadata.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PbusMetadata.type">
            <td><code>type</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Metadata type.</p>

</td>
            <td>No default</td>
        </tr><tr id="PbusMetadata.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Pointer to metadata.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### PbusMmio  {#PbusMmio data-text="PbusMmio"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.bus/platform-bus.fidl;l=9)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PbusMmio.base">
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#paddr'>paddr</a></code>
            </td>
            <td><p>Physical address of MMIO region.
Does not need to be page aligned.</p>

</td>
            <td>No default</td>
        </tr><tr id="PbusMmio.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Length of MMIO region in bytes.
Does not need to be page aligned.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### PbusSmc  {#PbusSmc data-text="PbusSmc"}
*Defined in [fuchsia.hardware.platform.bus/platform-bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.bus/platform-bus.fidl;l=29)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PbusSmc.service_call_num_base">
            <td><code>service_call_num_base</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The device is granted the ability to make SMC calls with service call numbers ranging from
service_call_num_base to service_call_num_base + count - 1.</p>

</td>
            <td>No default</td>
        </tr><tr id="PbusSmc.count">
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PbusSmc.exclusive">
            <td><code>exclusive</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The device has exclusive access to this smc range.</p>

</td>
            <td>No default</td>
        </tr>
</table>













