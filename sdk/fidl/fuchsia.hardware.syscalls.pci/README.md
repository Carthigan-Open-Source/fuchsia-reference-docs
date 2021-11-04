<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.syscalls.pci





## **STRUCTS**

### PciBar [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PciBar data-text="PciBar"}
*Defined in [fuchsia.hardware.syscalls.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.syscalls.pci/pci.fidl;l=34)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PciBar.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciBar.type">
            <td><code>type</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciBar.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciBar.address">
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PciBar.handle">
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PcieDeviceInfo  {#PcieDeviceInfo data-text="PcieDeviceInfo"}
*Defined in [fuchsia.hardware.syscalls.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.syscalls.pci/pci.fidl;l=10)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PcieDeviceInfo.vendor_id">
            <td><code>vendor_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PcieDeviceInfo.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PcieDeviceInfo.base_class">
            <td><code>base_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PcieDeviceInfo.sub_class">
            <td><code>sub_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PcieDeviceInfo.program_interface">
            <td><code>program_interface</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PcieDeviceInfo.revision_id">
            <td><code>revision_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PcieDeviceInfo.bus_id">
            <td><code>bus_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PcieDeviceInfo.dev_id">
            <td><code>dev_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PcieDeviceInfo.func_id">
            <td><code>func_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PcieDeviceInfo.padding1">
            <td><code>padding1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### PciIrqMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PciIrqMode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.syscalls.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.syscalls.pci/pci.fidl;l=26)*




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
        </tr></table>











