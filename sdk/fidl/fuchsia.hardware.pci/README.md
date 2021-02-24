[TOC]

# fuchsia.hardware.pci


## **PROTOCOLS**

## Bus {#Bus}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=52)*


### GetDevices {#fuchsia.hardware.pci/Bus.GetDevices}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Device'>Device</a>&gt;[64]</code>
            </td>
        </tr></table>

### GetHostBridgeInfo {#fuchsia.hardware.pci/Bus.GetHostBridgeInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#HostBridgeInfo'>HostBridgeInfo</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BaseAddress {#BaseAddress}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseAddress.address">
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BaseAddress.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BaseAddress.is_memory">
            <td><code>is_memory</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BaseAddress.is_prefetchable">
            <td><code>is_prefetchable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BaseAddress.is_64bit">
            <td><code>is_64bit</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BaseAddress.id">
            <td><code>id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Capability {#Capability}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=31)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Capability.id">
            <td><code>id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Capability.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device {#Device}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device.base_addresses">
            <td><code>base_addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BaseAddress'>BaseAddress</a>&gt;[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Device.capabilities">
            <td><code>capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Capability'>Capability</a>&gt;[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Device.ext_capabilities">
            <td><code>ext_capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ExtendedCapability'>ExtendedCapability</a>&gt;[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Device.config">
            <td><code>config</code></td>
            <td>
                <code>vector&lt;uint8&gt;[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Device.bus_id">
            <td><code>bus_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Device.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Device.function_id">
            <td><code>function_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ExtendedCapability {#ExtendedCapability}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExtendedCapability.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExtendedCapability.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HostBridgeInfo {#HostBridgeInfo}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HostBridgeInfo.start_bus_number">
            <td><code>start_bus_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="HostBridgeInfo.end_bus_number">
            <td><code>end_bus_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="HostBridgeInfo.segment_group">
            <td><code>segment_group</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="BASE_ADDRESS_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=14">BASE_ADDRESS_COUNT</a></td>
            <td>
                    <code>6</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="BASE_CONFIG_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=13">BASE_CONFIG_SIZE</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_CAPABILITIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=9">MAX_CAPABILITIES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_DEVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=8">MAX_DEVICES</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_EXT_CAPABILITIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=10">MAX_EXT_CAPABILITIES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



