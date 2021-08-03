<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.pci



## **PROTOCOLS**

## Bus {#Bus}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=51)*



### GetDevices {#Bus.GetDevices}



#### Request {#Bus.GetDevices_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Bus.GetDevices_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Device'>Device</a>&gt;[64]</code>
            </td>
        </tr></table>

### GetHostBridgeInfo {#Bus.GetHostBridgeInfo}



#### Request {#Bus.GetHostBridgeInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Bus.GetHostBridgeInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#HostBridgeInfo'>HostBridgeInfo</a></code>
            </td>
        </tr></table>

## Pci {#Pci}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pci/pci.fidl;l=119)*

<p>fxbug.dev/33713: Remove the zx_pcie types and implement them here</p>


### AckInterrupt {#Pci.AckInterrupt}



#### Request {#Pci.AckInterrupt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Pci.AckInterrupt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigRead16 {#Pci.ConfigRead16}



#### Request {#Pci.ConfigRead16_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Pci.ConfigRead16_Response}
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

### ConfigRead32 {#Pci.ConfigRead32}



#### Request {#Pci.ConfigRead32_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Pci.ConfigRead32_Response}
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
                <code>uint32</code>
            </td>
        </tr></table>

### ConfigRead8 {#Pci.ConfigRead8}



#### Request {#Pci.ConfigRead8_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Pci.ConfigRead8_Response}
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
                <code>uint8</code>
            </td>
        </tr></table>

### ConfigWrite16 {#Pci.ConfigWrite16}



#### Request {#Pci.ConfigWrite16_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Pci.ConfigWrite16_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigWrite32 {#Pci.ConfigWrite32}



#### Request {#Pci.ConfigWrite32_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Pci.ConfigWrite32_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigWrite8 {#Pci.ConfigWrite8}



#### Request {#Pci.ConfigWrite8_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Pci.ConfigWrite8_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigureIrqMode {#Pci.ConfigureIrqMode}



#### Request {#Pci.ConfigureIrqMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_irq_count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Pci.ConfigureIrqMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#PciIrqMode'>PciIrqMode</a></code>
            </td>
        </tr></table>

### EnableBusMaster {#Pci.EnableBusMaster}



#### Request {#Pci.EnableBusMaster_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Pci.EnableBusMaster_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetBar {#Pci.GetBar}



#### Request {#Pci.GetBar_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bar_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Pci.GetBar_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.syscalls.pci/'>fuchsia.hardware.syscalls.pci</a>/<a class='link' href='../fuchsia.hardware.syscalls.pci/#PciBar'>PciBar</a></code>
            </td>
        </tr></table>

### GetBti {#Pci.GetBti}



#### Request {#Pci.GetBti_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Pci.GetBti_Response}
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

### GetDeviceInfo {#Pci.GetDeviceInfo}



#### Request {#Pci.GetDeviceInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Pci.GetDeviceInfo_Response}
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
                <code><a class='link' href='../fuchsia.hardware.syscalls.pci/'>fuchsia.hardware.syscalls.pci</a>/<a class='link' href='../fuchsia.hardware.syscalls.pci/#PcieDeviceInfo'>PcieDeviceInfo</a></code>
            </td>
        </tr></table>

### GetFirstCapability {#Pci.GetFirstCapability}



#### Request {#Pci.GetFirstCapability_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Pci.GetFirstCapability_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### GetFirstExtendedCapability {#Pci.GetFirstExtendedCapability}



#### Request {#Pci.GetFirstExtendedCapability_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Pci.GetFirstExtendedCapability_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### GetNextCapability {#Pci.GetNextCapability}



#### Request {#Pci.GetNextCapability_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Pci.GetNextCapability_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### GetNextExtendedCapability {#Pci.GetNextExtendedCapability}



#### Request {#Pci.GetNextExtendedCapability_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Pci.GetNextExtendedCapability_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### MapInterrupt {#Pci.MapInterrupt}



#### Request {#Pci.MapInterrupt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>which_irq</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Pci.MapInterrupt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
        </tr></table>

### QueryIrqMode {#Pci.QueryIrqMode}



#### Request {#Pci.QueryIrqMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.syscalls.pci/'>fuchsia.hardware.syscalls.pci</a>/<a class='link' href='../fuchsia.hardware.syscalls.pci/#PciIrqMode'>PciIrqMode</a></code>
            </td>
        </tr></table>


#### Response {#Pci.QueryIrqMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>max_irqs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### ResetDevice {#Pci.ResetDevice}



#### Request {#Pci.ResetDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Pci.ResetDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetIrqMode {#Pci.SetIrqMode}



#### Request {#Pci.SetIrqMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.syscalls.pci/'>fuchsia.hardware.syscalls.pci</a>/<a class='link' href='../fuchsia.hardware.syscalls.pci/#PciIrqMode'>PciIrqMode</a></code>
            </td>
        </tr><tr>
            <td><code>requested_irq_count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Pci.SetIrqMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BaseAddress  {#BaseAddress data-text="BaseAddress"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=21)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseAddress.address">
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BaseAddress.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BaseAddress.is_memory">
            <td><code>is_memory</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BaseAddress.is_prefetchable">
            <td><code>is_prefetchable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BaseAddress.is_64bit">
            <td><code>is_64bit</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BaseAddress.id">
            <td><code>id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Capability  {#Capability data-text="Capability"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=30)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Capability.id">
            <td><code>id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Capability.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device  {#Device data-text="Device"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=40)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device.base_addresses">
            <td><code>base_addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BaseAddress'>BaseAddress</a>&gt;[6]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Device.capabilities">
            <td><code>capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Capability'>Capability</a>&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Device.ext_capabilities">
            <td><code>ext_capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ExtendedCapability'>ExtendedCapability</a>&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Device.config">
            <td><code>config</code></td>
            <td>
                <code>vector&lt;uint8&gt;[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Device.bus_id">
            <td><code>bus_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Device.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Device.function_id">
            <td><code>function_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ExtendedCapability  {#ExtendedCapability data-text="ExtendedCapability"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=35)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExtendedCapability.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ExtendedCapability.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HostBridgeInfo  {#HostBridgeInfo data-text="HostBridgeInfo"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=15)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HostBridgeInfo.start_bus_number">
            <td><code>start_bus_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="HostBridgeInfo.end_bus_number">
            <td><code>end_bus_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="HostBridgeInfo.segment_group">
            <td><code>segment_group</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### PciCapId [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PciCapId}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pci/pci.fidl;l=34)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PciCapId.NULL">
            <td><code>NULL</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.PCI_PWR_MGMT">
            <td><code>PCI_PWR_MGMT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.AGP">
            <td><code>AGP</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.VITAL_PRODUCT_DATA">
            <td><code>VITAL_PRODUCT_DATA</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.SLOT_IDENTIFICATION">
            <td><code>SLOT_IDENTIFICATION</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.MSI">
            <td><code>MSI</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.COMPACT_PCI_HOTSWAP">
            <td><code>COMPACT_PCI_HOTSWAP</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.PCIX">
            <td><code>PCIX</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.HYPERTRANSPORT">
            <td><code>HYPERTRANSPORT</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.VENDOR">
            <td><code>VENDOR</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.DEBUG_PORT">
            <td><code>DEBUG_PORT</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.COMPACT_PCI_CRC">
            <td><code>COMPACT_PCI_CRC</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.PCI_HOT_PLUG">
            <td><code>PCI_HOT_PLUG</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.PCI_BRIDGE_SUBSYSTEM_VID">
            <td><code>PCI_BRIDGE_SUBSYSTEM_VID</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.AGP8X">
            <td><code>AGP8X</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.SECURE_DEVICE">
            <td><code>SECURE_DEVICE</code></td>
            <td><code>15</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.PCI_EXPRESS">
            <td><code>PCI_EXPRESS</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.MSIX">
            <td><code>MSIX</code></td>
            <td><code>17</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.SATA_DATA_NDX_CFG">
            <td><code>SATA_DATA_NDX_CFG</code></td>
            <td><code>18</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.ADVANCED_FEATURES">
            <td><code>ADVANCED_FEATURES</code></td>
            <td><code>19</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.ENHANCED_ALLOCATION">
            <td><code>ENHANCED_ALLOCATION</code></td>
            <td><code>20</code></td>
            <td>
</td>
        </tr><tr id="PciCapId.FLATTENING_PORTAL_BRIDGE">
            <td><code>FLATTENING_PORTAL_BRIDGE</code></td>
            <td><code>21</code></td>
            <td>
</td>
        </tr></table>

### PciCfg [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PciCfg}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pci/pci.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PciCfg.VENDOR_ID">
            <td><code>VENDOR_ID</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.DEVICE_ID">
            <td><code>DEVICE_ID</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.COMMAND">
            <td><code>COMMAND</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.STATUS">
            <td><code>STATUS</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.REVISION_ID">
            <td><code>REVISION_ID</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.CLASS_CODE_INTR">
            <td><code>CLASS_CODE_INTR</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.CLASS_CODE_SUB">
            <td><code>CLASS_CODE_SUB</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.CLASS_CODE_BASE">
            <td><code>CLASS_CODE_BASE</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.CACHE_LINE_SIZE">
            <td><code>CACHE_LINE_SIZE</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.LATENCY_TIMER">
            <td><code>LATENCY_TIMER</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.HEADER_TYPE">
            <td><code>HEADER_TYPE</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.BIST">
            <td><code>BIST</code></td>
            <td><code>15</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.BASE_ADDRESSES">
            <td><code>BASE_ADDRESSES</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.CARDBUS_CIS_PTR">
            <td><code>CARDBUS_CIS_PTR</code></td>
            <td><code>40</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.SUBSYSTEM_VENDOR_ID">
            <td><code>SUBSYSTEM_VENDOR_ID</code></td>
            <td><code>44</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.SUBSYSTEM_ID">
            <td><code>SUBSYSTEM_ID</code></td>
            <td><code>46</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.EXP_ROM_ADDRESS">
            <td><code>EXP_ROM_ADDRESS</code></td>
            <td><code>48</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.CAPABILITIES_PTR">
            <td><code>CAPABILITIES_PTR</code></td>
            <td><code>52</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.INTERRUPT_LINE">
            <td><code>INTERRUPT_LINE</code></td>
            <td><code>60</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.INTERRUPT_PIN">
            <td><code>INTERRUPT_PIN</code></td>
            <td><code>61</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.MIN_GRANT">
            <td><code>MIN_GRANT</code></td>
            <td><code>62</code></td>
            <td>
</td>
        </tr><tr id="PciCfg.MAX_LATENCY">
            <td><code>MAX_LATENCY</code></td>
            <td><code>63</code></td>
            <td>
</td>
        </tr></table>

### PciExtCapId [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PciExtCapId}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pci/pci.fidl;l=59)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PciExtCapId.NULL">
            <td><code>NULL</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.ADVANCED_ERROR_REPORTING">
            <td><code>ADVANCED_ERROR_REPORTING</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.VIRTUAL_CHANNEL_NO_MFVC">
            <td><code>VIRTUAL_CHANNEL_NO_MFVC</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.DEVICE_SERIAL_NUMBER">
            <td><code>DEVICE_SERIAL_NUMBER</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.POWER_BUDGETING">
            <td><code>POWER_BUDGETING</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.ROOT_COMPLEX_LINK_DECLARATION">
            <td><code>ROOT_COMPLEX_LINK_DECLARATION</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.ROOT_COMPLEX_INTERNAL_LINK_CONTROL">
            <td><code>ROOT_COMPLEX_INTERNAL_LINK_CONTROL</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.ROOT_COMPLEX_EVENT_COLLECTOR_ENDPOINT_ASSOCIATION">
            <td><code>ROOT_COMPLEX_EVENT_COLLECTOR_ENDPOINT_ASSOCIATION</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.MULTI_FUNCTION_VIRTUAL_CHANNEL">
            <td><code>MULTI_FUNCTION_VIRTUAL_CHANNEL</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.VIRTUAL_CHANNEL">
            <td><code>VIRTUAL_CHANNEL</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.RCRB">
            <td><code>RCRB</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.VENDOR">
            <td><code>VENDOR</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.CAC">
            <td><code>CAC</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.ACS">
            <td><code>ACS</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.ARI">
            <td><code>ARI</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.ATS">
            <td><code>ATS</code></td>
            <td><code>15</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.SR_IOV">
            <td><code>SR_IOV</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.MR_IOV">
            <td><code>MR_IOV</code></td>
            <td><code>17</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.MULTICAST">
            <td><code>MULTICAST</code></td>
            <td><code>18</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.PRI">
            <td><code>PRI</code></td>
            <td><code>19</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.ENHANCED_ALLOCATION">
            <td><code>ENHANCED_ALLOCATION</code></td>
            <td><code>20</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.RESIZABLE_BAR">
            <td><code>RESIZABLE_BAR</code></td>
            <td><code>21</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.DYNAMIC_POWER_ALLOCATION">
            <td><code>DYNAMIC_POWER_ALLOCATION</code></td>
            <td><code>22</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.TPH">
            <td><code>TPH</code></td>
            <td><code>23</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.LATENCY_TOLERANCE_REPORTING">
            <td><code>LATENCY_TOLERANCE_REPORTING</code></td>
            <td><code>24</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.SECONDARY_PCI_EXPRESS">
            <td><code>SECONDARY_PCI_EXPRESS</code></td>
            <td><code>25</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.PMUX">
            <td><code>PMUX</code></td>
            <td><code>26</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.PASID">
            <td><code>PASID</code></td>
            <td><code>27</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.LNR">
            <td><code>LNR</code></td>
            <td><code>28</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.DPC">
            <td><code>DPC</code></td>
            <td><code>29</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.L1PM_SUBSTATES">
            <td><code>L1PM_SUBSTATES</code></td>
            <td><code>30</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.PRECISION_TIME_MEASUREMENT">
            <td><code>PRECISION_TIME_MEASUREMENT</code></td>
            <td><code>31</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.MPCIE">
            <td><code>MPCIE</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.FRS_QUEUEING">
            <td><code>FRS_QUEUEING</code></td>
            <td><code>33</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.READINESS_TIME_REPORTING">
            <td><code>READINESS_TIME_REPORTING</code></td>
            <td><code>34</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.DESIGNATED_VENDOR">
            <td><code>DESIGNATED_VENDOR</code></td>
            <td><code>35</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.VF_RESIZABLE_BAR">
            <td><code>VF_RESIZABLE_BAR</code></td>
            <td><code>36</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.DATA_LINK_FEATURE">
            <td><code>DATA_LINK_FEATURE</code></td>
            <td><code>37</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.PHYSICAL_LAYER_16">
            <td><code>PHYSICAL_LAYER_16</code></td>
            <td><code>38</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.LANE_MARGINING_AT_RECEIVER">
            <td><code>LANE_MARGINING_AT_RECEIVER</code></td>
            <td><code>39</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.HIERARCHY_ID">
            <td><code>HIERARCHY_ID</code></td>
            <td><code>40</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.NATIVE_PCIE_ENCLOSURE">
            <td><code>NATIVE_PCIE_ENCLOSURE</code></td>
            <td><code>41</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.PHYSICAL_LAYER_32">
            <td><code>PHYSICAL_LAYER_32</code></td>
            <td><code>42</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.ALTERNATE_PROTOCOL">
            <td><code>ALTERNATE_PROTOCOL</code></td>
            <td><code>43</code></td>
            <td>
</td>
        </tr><tr id="PciExtCapId.SYSTEM_FIRMWARE_INTERMEDIARY">
            <td><code>SYSTEM_FIRMWARE_INTERMEDIARY</code></td>
            <td><code>44</code></td>
            <td>
</td>
        </tr></table>

### PciIrqMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PciIrqMode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pci/pci.fidl;l=107)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PciIrqMode.DISABLED">
            <td><code>DISABLED</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="PciIrqMode.LEGACY">
            <td><code>LEGACY</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PciIrqMode.LEGACY_NOACK">
            <td><code>LEGACY_NOACK</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="PciIrqMode.MSI">
            <td><code>MSI</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="PciIrqMode.MSI_X">
            <td><code>MSI_X</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="PciIrqMode.COUNT">
            <td><code>COUNT</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="BASE_ADDRESS_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=13">BASE_ADDRESS_COUNT</a></td>
            <td>
                    <code>6</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="BASE_CONFIG_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=12">BASE_CONFIG_SIZE</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_CAPABILITIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=8">MAX_CAPABILITIES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_DEVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=7">MAX_DEVICES</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_EXT_CAPABILITIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=9">MAX_EXT_CAPABILITIES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



