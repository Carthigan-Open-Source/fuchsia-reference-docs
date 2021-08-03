<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.pciroot



## **PROTOCOLS**

## Pciroot {#Pciroot}
*Defined in [fuchsia.hardware.pciroot/pciroot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pciroot/pciroot.fidl;l=72)*



### AllocateMsi {#Pciroot.AllocateMsi}

<p>Allocate |msi_count| MSIs and return a handle to the backing MsiAllocation.</p>


#### Request {#Pciroot.AllocateMsi_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>msi_count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>can_target_64bit</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Pciroot.AllocateMsi_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>allocation</code></td>
            <td>
                <code>handle&lt;msi&gt;</code>
            </td>
        </tr></table>

### ConfigRead16 {#Pciroot.ConfigRead16}

<p>Read 16 bytes from config space for device at bdf address |address|, offset |offset|.</p>


#### Request {#Pciroot.ConfigRead16_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#PciBdf'>PciBdf</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Pciroot.ConfigRead16_Response}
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

### ConfigRead32 {#Pciroot.ConfigRead32}

<p>Read 32 bytes from config space for device at bdf address |address|, offset |offset|.</p>


#### Request {#Pciroot.ConfigRead32_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#PciBdf'>PciBdf</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Pciroot.ConfigRead32_Response}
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

### ConfigRead8 {#Pciroot.ConfigRead8}

<p>Read 8 bytes from config space for device at bdf address |address|:we, offset |offset|.</p>


#### Request {#Pciroot.ConfigRead8_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#PciBdf'>PciBdf</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Pciroot.ConfigRead8_Response}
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

### ConfigWrite16 {#Pciroot.ConfigWrite16}

<p>Write 16 bytes to config space for device at bdf |address| offset |offset|.</p>


#### Request {#Pciroot.ConfigWrite16_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#PciBdf'>PciBdf</a></code>
            </td>
        </tr><tr>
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


#### Response {#Pciroot.ConfigWrite16_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigWrite32 {#Pciroot.ConfigWrite32}

<p>Write 32 bytes to config space for device at bdf |address| offset |offset|.</p>


#### Request {#Pciroot.ConfigWrite32_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#PciBdf'>PciBdf</a></code>
            </td>
        </tr><tr>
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


#### Response {#Pciroot.ConfigWrite32_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigWrite8 {#Pciroot.ConfigWrite8}

<p>Write 8 bytes to config space for device at bdf |address| offset |offset|.</p>


#### Request {#Pciroot.ConfigWrite8_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#PciBdf'>PciBdf</a></code>
            </td>
        </tr><tr>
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


#### Response {#Pciroot.ConfigWrite8_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DriverShouldProxyConfig {#Pciroot.DriverShouldProxyConfig}

<p>Contemporary methods:
Returns true if the bus driver should proxy all device config access to pciroot. This is
necessary in cases of IO config on x86, or for controllers that require configuration to
map in device config headers.</p>


#### Request {#Pciroot.DriverShouldProxyConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Pciroot.DriverShouldProxyConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>use_proxy</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### GetAddressSpace {#Pciroot.GetAddressSpace}

<p>Request address space reservations from platform bus to use for mapping bars / bridges
|in_base| is an optional requested start address which should otherwise be 0. |size| is the
size of the request in bytes. |low| dictates whether the allocation should be an address
below 4 GB or not.</p>
<p>On success, the base address is provided in |out_base| and the size is |size|.</p>
<p>An error will be returned if |size| cannot be fulfilled, |low| is set with |in_base|+|size|
being &gt;=4GB, or if a requested |in_base| cannot be provided.</p>


#### Request {#Pciroot.GetAddressSpace_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>in_base</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#paddr'>paddr</a></code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#PciAddressSpace'>PciAddressSpace</a></code>
            </td>
        </tr><tr>
            <td><code>low</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Pciroot.GetAddressSpace_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#paddr'>paddr</a></code>
            </td>
        </tr><tr>
            <td><code>resource</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
        </tr><tr>
            <td><code>token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr></table>

### GetBti {#Pciroot.GetBti}

<p>Legacy methods</p>


#### Request {#Pciroot.GetBti_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bdf</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Pciroot.GetBti_Response}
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

### GetPciPlatformInfo {#Pciroot.GetPciPlatformInfo}

<p>Get the platform information structure from the pciroot protocol to be used for bus init.</p>


#### Request {#Pciroot.GetPciPlatformInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Pciroot.GetPciPlatformInfo_Response}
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
                <code><a class='link' href='#PciPlatformInfo'>PciPlatformInfo</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### PciBdf  {#PciBdf data-text="PciBdf"}
*Defined in [fuchsia.hardware.pciroot/pciroot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pciroot/pciroot.fidl;l=7)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PciBdf.bus_id">
            <td><code>bus_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciBdf.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciBdf.function_id">
            <td><code>function_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PciIrqRoutingEntry  {#PciIrqRoutingEntry data-text="PciIrqRoutingEntry"}
*Defined in [fuchsia.hardware.pciroot/pciroot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pciroot/pciroot.fidl;l=29)*

<p>A protocol representation of a routing entry.
It is intentionally very similar to an ACPI _PRT entry to reduce the complexity of
the data structure that needs to be passed over the 'wire'. Endpoints
directly connected to a root complex will have port device and function_ids
of PCI_IRQ_ROUTING_NO_PARENT. For other endpoints hanging off root ports or
bridges their upstream port address will be contained in these fields.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PciIrqRoutingEntry.port_device_id">
            <td><code>port_device_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciIrqRoutingEntry.port_function_id">
            <td><code>port_function_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciIrqRoutingEntry.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciIrqRoutingEntry.pins">
            <td><code>pins</code></td>
            <td>
                <code>uint8[4]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PciLegacyIrq [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PciLegacyIrq data-text="PciLegacyIrq"}
*Defined in [fuchsia.hardware.pciroot/pciroot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pciroot/pciroot.fidl;l=40)*

<p>This represents one of the vectors wired up for PCI legacy interrupts. How
the bus driver uses them depends on the irq routing table provided to them.
The vector is supplied because interrupt objects cannot be inspected with
zx_get_object_info.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PciLegacyIrq.interrupt">
            <td><code>interrupt</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciLegacyIrq.vector">
            <td><code>vector</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PciPlatformInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PciPlatformInfo data-text="PciPlatformInfo"}
*Defined in [fuchsia.hardware.pciroot/pciroot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pciroot/pciroot.fidl;l=50)*

<p>This structure is the primary means of passing PCI platform information from
the platform bus implementation to the PCI bus driver. If an ecam is found
for this segment group then a handle to a VMO for it will be provided via
|ecam_vmo|. The VMO's start address will correspond to the base address of
the bus number specified by |start_bus_num|.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PciPlatformInfo.name">
            <td><code>name</code></td>
            <td>
                <code>string[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciPlatformInfo.start_bus_num">
            <td><code>start_bus_num</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciPlatformInfo.end_bus_num">
            <td><code>end_bus_num</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciPlatformInfo.segment_group">
            <td><code>segment_group</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciPlatformInfo.ecam_vmo">
            <td><code>ecam_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciPlatformInfo.legacy_irqs">
            <td><code>legacy_irqs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PciLegacyIrq'>PciLegacyIrq</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciPlatformInfo.irq_routing">
            <td><code>irq_routing</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PciIrqRoutingEntry'>PciIrqRoutingEntry</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciPlatformInfo.acpi_bdfs">
            <td><code>acpi_bdfs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PciBdf'>PciBdf</a>&gt;</code>
            </td>
            <td><p>A vector of PciBdfs that are known to ACPI.
For each BDF in this list, the composite device published by the PCI bus
driver will bind to an ACPI device with ACPI_BUS_TYPE == PCI and a
matching PCI_BIND_TOPO.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### PciAddressSpace [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PciAddressSpace}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.pciroot/pciroot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pciroot/pciroot.fidl;l=65)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PciAddressSpace.MEMORY">
            <td><code>MEMORY</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="PciAddressSpace.IO">
            <td><code>IO</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="DEVICES_PER_BUS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pciroot/pciroot.fidl;l=13">DEVICES_PER_BUS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="FUNCTIONS_PER_DEVICE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pciroot/pciroot.fidl;l=14">FUNCTIONS_PER_DEVICE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="PCI_IRQ_ROUTING_ALL_FUNCTIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pciroot/pciroot.fidl;l=21">PCI_IRQ_ROUTING_ALL_FUNCTIONS</a></td>
            <td>
                    <code>15</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>An entry corresponds to all functions for the given device.</p>

</td>
        </tr>
    <tr id="PCI_IRQ_ROUTING_NO_PARENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pciroot/pciroot.fidl;l=19">PCI_IRQ_ROUTING_NO_PARENT</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Used to indicate within a routing entry that there is no parent bridge/port
device, it is connected directly at the root.</p>

</td>
        </tr>
    <tr id="PINS_PER_FUNCTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pciroot/pciroot.fidl;l=15">PINS_PER_FUNCTION</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



