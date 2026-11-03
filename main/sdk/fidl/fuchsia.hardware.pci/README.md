<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.pci

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Debug {#Debug}
*Defined in [fuchsia.hardware.pci/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=63)*
<p>The Debug protocol provides information about devices on a particular bus.
It is used for tools like lspci and not for driver operations.</p>


### GetDevices {#Debug.GetDevices}

<p>Retrieve all Devices on the Bus.</p>



#### Request {#Debug.GetDevices_Request}

&lt;EMPTY&gt;


#### Response {#Debug.GetDevices_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PciDevice'>PciDevice</a>&gt;:64</code>
            </td>
        </tr>
</table>

### GetHostBridgeInfo {#Debug.GetHostBridgeInfo}

<p>Retrieve information about the segment group and buses covered by a Bus.</p>



#### Request {#Debug.GetHostBridgeInfo_Request}

&lt;EMPTY&gt;


#### Response {#Debug.GetHostBridgeInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#HostBridgeInfo'>HostBridgeInfo</a></code>
            </td>
        </tr>
</table>

### ReadBar {#Debug.ReadBar}

<p>Read from a Device's base address register (BAR). The BAR must be an MMIO type.</p>
<p>Parameters
|device|: The address of the device to read from.
|bar_id|: The ID of the BAR to read.
|offset|: The offset, in bytes, to start the read (default: 0 bytes).
|size|: The size of the read (default: 128 bytes). The max size for a
read is |READBAR_MAX_SIZE|.</p>
<p>Errors:
|ZX_ERR_NOT_FOUND|: |device| was not found, or |bar_id| did not exist in |device|.
|ZX_ERR_INVALID_ARGS|: |bar_id| is invalid,  or offset / size combined
are invalid for the given BAR's size.
|ZX_ERR_NOT_SUPPORTED|: The BAR specified by |bar_id| is not an MMIO BAR.</p>



#### Request {#Debug.ReadBar_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#Address'>Address</a></code>
            </td>
        </tr>
        <tr>
            <td><code>bar_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Debug.ReadBar_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Debug_ReadBar_Result'>Debug_ReadBar_Result</a></code>
            </td>
        </tr>
</table>

## Device {#Device}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=244)*


### AckInterrupt {#Device.AckInterrupt}

<p>Alerts the bus driver to deassert the raised legacy interrupt so that it
may be waited on again. Only used if |SetInterruptMode| was called with
|PCI_INTERRUPT_MODE_LEGACY|.</p>
<p>Errors:
|ZX_ERR_BAD_STATE|: device is not configured to use the Legacy interrupt mode.</p>



#### Request {#Device.AckInterrupt_Request}

&lt;EMPTY&gt;


#### Response {#Device.AckInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_AckInterrupt_Result'>Device_AckInterrupt_Result</a></code>
            </td>
        </tr>
</table>

### GetBar {#Device.GetBar}

<p>Retrieves information for a specified Base Address Register (BAR). If the BAR contains
MSI-X capability tables then an attempt will be made to return an MMIO region excluding
those tables, if possible. Otherwise, an error will be returned.</p>
<p>Parameters:
|bar_id|: The id of the BAR being requested. Valid range is [0, 6).</p>
<p>Errors:
|ZX_ERR_ACCESS_DENIED|: The specified BAR does not have a driver-accessible region due to
the presence of MSI-X tables. To use MSI-X see the |SetInterruptMode| method.
|ZX_ERR_INTERNAL|: A bus driver error has occurred.
|ZX_ERR_INVALID_ARGS|: The |bar_id| specified is outside of the acceptable range.
|ZX_ERR_NOT_FOUND|: The specified |bar_id| does not exist for this device.</p>



#### Request {#Device.GetBar_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>bar_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetBar_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetBar_Result'>Device_GetBar_Result</a></code>
            </td>
        </tr>
</table>

### GetBti {#Device.GetBti}

<p>Returns the Bus Transaction Intiator (BTI) at a given index for the device.</p>
<p>Parameters:
|index|: the BTI to request.</p>
<p>Errors:
|ZX_ERR_OUT_OF_RANGE|: |index| was not 0.</p>



#### Request {#Device.GetBti_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetBti_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetBti_Result'>Device_GetBti_Result</a></code>
            </td>
        </tr>
</table>

### GetCapabilities {#Device.GetCapabilities}

<p>Returns a vector of offsets in configuration space corresponding to
capabilities matching the provided capability |id|.  If no corresponding
match is found then the vector will be empty.</p>
<p>Parameters:
|id|: the capability id to search for.</p>



#### Request {#Device.GetCapabilities_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.GetCapabilities_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offsets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ConfigOffset'>ConfigOffset</a>&gt;:32</code>
            </td>
        </tr>
</table>

### GetDeviceInfo {#Device.GetDeviceInfo}

<p>Returns a structure containing device information from the configuration header.</p>



#### Request {#Device.GetDeviceInfo_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetDeviceInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#DeviceInfo'>DeviceInfo</a></code>
            </td>
        </tr>
</table>

### GetExtendedCapabilities {#Device.GetExtendedCapabilities}

<p>Returns a vector of offsets in configuration space corresponding to
extended capabilities matching the provided extended capability |id|.
If no corresponding match is found then the vector will be empty.</p>
<p>Parameters:
|id|: the capability id to search for</p>



#### Request {#Device.GetExtendedCapabilities_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#ExtendedCapabilityId'>ExtendedCapabilityId</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.GetExtendedCapabilities_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offsets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ExtendedConfigOffset'>ExtendedConfigOffset</a>&gt;:32</code>
            </td>
        </tr>
</table>

### GetInterruptModes {#Device.GetInterruptModes}

<p>Returns the supported interrupt modes for a device.</p>



#### Request {#Device.GetInterruptModes_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetInterruptModes_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>modes</code></td>
            <td>
                <code><a class='link' href='#InterruptModes'>InterruptModes</a></code>
            </td>
        </tr>
</table>

### MapInterrupt {#Device.MapInterrupt}

<p>Maps a device's interrupt to a zx:interrupt. The device's interrupt mode
must already be configured with |SetInterruptMode|, and |which_irq| must
be &gt;= to the number of interrupts reported for that interrupt mode by
|GetInterruptModes|. A Legacy interrupt may be mapped multiple times,
but the handles will point to the same interrupt object. MSI &amp; MSI-X
interrupts may only have one outstanding mapping at a time per
interrupt. Outstanding MSI &amp; MSI-X interrupt handles must be closed
before attempting to change the interrupt mode in a subsequent call to
|SetInterruptMode|.</p>
<p>Parameters:
|which_irq|: The id of the interrupt to map.</p>
<p>Errors:
|ZX_ERR_ALREADY_BOUND|: The interrupt specified by |which_irq| is
already mapped to a valid handle.
|ZX_ERR_BAD_STATE|: interrupts are currently disabled for the device.
|ZX_ERR_INVALID_ARGS|: |which_irq| is invalid for the mode.</p>



#### Request {#Device.MapInterrupt_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>which_irq</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.MapInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_MapInterrupt_Result'>Device_MapInterrupt_Result</a></code>
            </td>
        </tr>
</table>

### ReadConfig16 {#Device.ReadConfig16}

<p>Reads two bytes from the device's configuration space. |Offset| must be
within [0x0, 0xFE] if PCI, or [0x0, 0xFFE] if PCIe. In most cases a
device will be PCIe.</p>
<p>Parameters:
|offset|: The offset into the device's configuration space to read.</p>
<p>Errors:
|ZX_ERR_OUT_OF_RANGE|: |offset| is an invalid address.</p>



#### Request {#Device.ReadConfig16_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='#ExtendedConfigOffset'>ExtendedConfigOffset</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.ReadConfig16_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadConfig16_Result'>Device_ReadConfig16_Result</a></code>
            </td>
        </tr>
</table>

### ReadConfig32 {#Device.ReadConfig32}

<p>Reads four bytes from the device's configuration space. |Offset| must be
within [0x0, 0xFC] if PCI, or [0x0, 0xFFC] if PCIe. In most cases a
device will be PCIe.</p>
<p>Parameters:
|offset|: The offset into the device's configuration space to read.</p>
<p>Errors:
|ZX_ERR_OUT_OF_RANGE|: |offset| is an invalid address.</p>



#### Request {#Device.ReadConfig32_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='#ExtendedConfigOffset'>ExtendedConfigOffset</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.ReadConfig32_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadConfig32_Result'>Device_ReadConfig32_Result</a></code>
            </td>
        </tr>
</table>

### ReadConfig8 {#Device.ReadConfig8}

<p>Reads a byte from the device's configuration space. |Offset| must be
within [0x0, 0xFF] if PCI, or [0x0, 0xFFF) if PCIe. In most cases a
device will be PCIe.</p>
<p>Parameters:
|offset|: The offset into the device's configuration space to read.</p>
<p>Errors:
|ZX_ERR_OUT_OF_RANGE|: |offset| is an invalid address.</p>



#### Request {#Device.ReadConfig8_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='#ExtendedConfigOffset'>ExtendedConfigOffset</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.ReadConfig8_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadConfig8_Result'>Device_ReadConfig8_Result</a></code>
            </td>
        </tr>
</table>

### ResetDevice {#Device.ResetDevice}

<p>Initiates a function level reset for the device. This is a synchronous
operation that will not return ontil the reset is complete. Interrupt
operation of the device must be disabled before initiating a reset.</p>
<p>Errors:
|ZX_ERR_BAD_STATE|: Interrupts were not disabled before calling |ResetDevice|.
|ZX_ERR_NOT_SUPPORTED|: The device does not support reset.
|ZX_ERR_TIMED_OUT|: The device did not complete its reset in the
expected amount of time and is presumed to no longer be operating
properly.</p>



#### Request {#Device.ResetDevice_Request}

&lt;EMPTY&gt;


#### Response {#Device.ResetDevice_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ResetDevice_Result'>Device_ResetDevice_Result</a></code>
            </td>
        </tr>
</table>

### SetBusMastering {#Device.SetBusMastering}

<p>Enables or disables the bus mastering capability for the device.</p>
<p>Parameters:
|enable|: true to enable bus mastering, false to disable.</p>
<p>Errors:
|ZX_ERR_BAD_STATE|: Method was called while the device is disabled.</p>



#### Request {#Device.SetBusMastering_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetBusMastering_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetBusMastering_Result'>Device_SetBusMastering_Result</a></code>
            </td>
        </tr>
</table>

### SetInterruptMode {#Device.SetInterruptMode}

<p>Configures the interrupt mode for a device. When changing from one
interrupt mode to another the driver must ensure existing interrupt
handles are closed beforehand.</p>
<p>Parameters:
|mode|: The |InterruptMode| to request from the bus driver.
|requested_irq_count|: The number of interrupts requested.</p>
<p>Errors:
|ZX_ERR_BAD_STATE|: The driver attempted to change interrupt mode while
existing handles to mapped MSIs exist.
|ZX_ERR_INVALID_ARGS|: |requested_irq_count| is 0.
|ZX_ERR_NOT_SUPPORTED|: The provided |mode| is not supported, or invalid.</p>



#### Request {#Device.SetInterruptMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#InterruptMode'>InterruptMode</a></code>
            </td>
        </tr>
        <tr>
            <td><code>requested_irq_count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetInterruptMode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetInterruptMode_Result'>Device_SetInterruptMode_Result</a></code>
            </td>
        </tr>
</table>

### WriteConfig16 {#Device.WriteConfig16}

<p>Writes two bytes to the device's configuration space. The acceptable
ranges of |offset| for writes are [0x40, 0xFE] if PCI, or [0x40,
0xFFE] if PCIe. For most purposes a device will be PCIe.</p>
<p>Parameters
|offset|: The offset into the device's configuration space to read.
|value|: The value to write.</p>
<p>Errors:
|ZX_ERR_ACCESS_DENIED|: |offset| is within the device's configuration header.
|ZX_ERR_OUT_OF_RANGE|: |offset| is an invalid address.</p>



#### Request {#Device.WriteConfig16_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='#ExtendedConfigOffset'>ExtendedConfigOffset</a></code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
</table>


#### Response {#Device.WriteConfig16_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WriteConfig16_Result'>Device_WriteConfig16_Result</a></code>
            </td>
        </tr>
</table>

### WriteConfig32 {#Device.WriteConfig32}

<p>Writes four bytes to the device's configuration space. The acceptable
ranges of |offset| for writes are [0x40, 0xFC] if PCI, or [0x40,
0xFFC] if PCIe. For most purposes a device will be PCIe.</p>
<p>Parameters
|offset|: The offset into the device's configuration space to read.
|value|: The value to write.</p>
<p>Errors:
|ZX_ERR_ACCESS_DENIED|: |offset| is within the device's configuration header.
|ZX_ERR_OUT_OF_RANGE|: |offset| is an invalid address.</p>



#### Request {#Device.WriteConfig32_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='#ExtendedConfigOffset'>ExtendedConfigOffset</a></code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.WriteConfig32_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WriteConfig32_Result'>Device_WriteConfig32_Result</a></code>
            </td>
        </tr>
</table>

### WriteConfig8 {#Device.WriteConfig8}

<p>Writes a byte to the device's configuration space. The acceptable
ranges of |offset| for writes are [0x40, 0xFF] if PCI, or [0x40,
0xFFF] if PCIe. For most purposes a device will be PCIe.</p>
<p>Parameters
|offset|: The offset into the device's configuration space to read.
|value|: The value to write.</p>
<p>Errors:
|ZX_ERR_ACCESS_DENIED|: |offset| is within the device's configuration header.
|ZX_ERR_OUT_OF_RANGE|: |offset| is an invalid address.</p>



#### Request {#Device.WriteConfig8_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='#ExtendedConfigOffset'>ExtendedConfigOffset</a></code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#Device.WriteConfig8_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WriteConfig8_Result'>Device_WriteConfig8_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Address  {#Address data-text="Address"}
*Defined in [fuchsia.hardware.pci/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=34)*
<p>An address of a PCI device.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Address.bus">
            <td><code>bus</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Address.device">
            <td><code>device</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Address.function">
            <td><code>function</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Bar [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Bar data-text="Bar"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=225)*
<p>Describes and provides access to a given Base Address Register for the device.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Bar.bar_id">
            <td><code>bar_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The BAR id, [0-5).</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Bar.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Bar.address">
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The bus-assigned PCI base address.
For an I/O BAR, this is the same port address as |IoBar.address|.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Bar.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BarResult'>BarResult</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseAddress  {#BaseAddress data-text="BaseAddress"}
*Defined in [fuchsia.hardware.pci/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=24)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BaseAddress.address">
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BaseAddress.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BaseAddress.is_memory">
            <td><code>is_memory</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BaseAddress.is_prefetchable">
            <td><code>is_prefetchable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BaseAddress.is_64bit">
            <td><code>is_64bit</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BaseAddress.id">
            <td><code>id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Bdf  {#Bdf data-text="Bdf"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=17)*
<p>Bus/device/function address used by the PCI root protocols.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Bdf.bus_id">
            <td><code>bus_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Bdf.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Bdf.function_id">
            <td><code>function_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Capability  {#Capability data-text="Capability"}
*Defined in [fuchsia.hardware.pci/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=40)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Capability.id">
            <td><code>id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Capability.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Debug_ReadBar_Response  {#Debug_ReadBar_Response data-text="Debug_ReadBar_Response"}
*Defined in [fuchsia.hardware.pci/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=91)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Debug_ReadBar_Response.buffer">
            <td><code>buffer</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeviceInfo  {#DeviceInfo data-text="DeviceInfo"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=196)*
<p>Device specific information from a device's configuration header.
PCI Local Bus Specification v3, chapter 6.1.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DeviceInfo.vendor_id">
            <td><code>vendor_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Device identification information.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.base_class">
            <td><code>base_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.sub_class">
            <td><code>sub_class</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.program_interface">
            <td><code>program_interface</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.revision_id">
            <td><code>revision_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.bus_id">
            <td><code>bus_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Information pertaining to the device's location in the bus topology.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.dev_id">
            <td><code>dev_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.func_id">
            <td><code>func_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.padding">
            <td><code>padding</code></td>
            <td>
                <code><a class='link' href='#Padding'>Padding</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_AckInterrupt_Response  {#Device_AckInterrupt_Response data-text="Device_AckInterrupt_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=298)*

&lt;EMPTY&gt;

### Device_GetBar_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetBar_Response data-text="Device_GetBar_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=265)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetBar_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Bar'>Bar</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetBti_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetBti_Response data-text="Device_GetBti_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=477)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetBti_Response.bti">
            <td><code>bti</code></td>
            <td>
                <code>handle&lt;bti&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_MapInterrupt_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_MapInterrupt_Response data-text="Device_MapInterrupt_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=320)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_MapInterrupt_Response.interrupt">
            <td><code>interrupt</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ReadConfig16_Response  {#Device_ReadConfig16_Response data-text="Device_ReadConfig16_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=373)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ReadConfig16_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ReadConfig32_Response  {#Device_ReadConfig32_Response data-text="Device_ReadConfig32_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=388)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ReadConfig32_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ReadConfig8_Response  {#Device_ReadConfig8_Response data-text="Device_ReadConfig8_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=358)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ReadConfig8_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ResetDevice_Response  {#Device_ResetDevice_Response data-text="Device_ResetDevice_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=290)*

&lt;EMPTY&gt;

### Device_SetBusMastering_Response  {#Device_SetBusMastering_Response data-text="Device_SetBusMastering_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=278)*

&lt;EMPTY&gt;

### Device_SetInterruptMode_Response  {#Device_SetInterruptMode_Response data-text="Device_SetInterruptMode_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=345)*

&lt;EMPTY&gt;

### Device_WriteConfig16_Response  {#Device_WriteConfig16_Response data-text="Device_WriteConfig16_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=424)*

&lt;EMPTY&gt;

### Device_WriteConfig32_Response  {#Device_WriteConfig32_Response data-text="Device_WriteConfig32_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=441)*

&lt;EMPTY&gt;

### Device_WriteConfig8_Response  {#Device_WriteConfig8_Response data-text="Device_WriteConfig8_Response"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=407)*

&lt;EMPTY&gt;

### ExtendedCapability  {#ExtendedCapability data-text="ExtendedCapability"}
*Defined in [fuchsia.hardware.pci/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=45)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ExtendedCapability.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ExtendedCapability.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HostBridgeInfo  {#HostBridgeInfo data-text="HostBridgeInfo"}
*Defined in [fuchsia.hardware.pci/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=17)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HostBridgeInfo.name">
            <td><code>name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="HostBridgeInfo.start_bus_number">
            <td><code>start_bus_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="HostBridgeInfo.end_bus_number">
            <td><code>end_bus_number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="HostBridgeInfo.segment_group">
            <td><code>segment_group</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InterruptModes  {#InterruptModes data-text="InterruptModes"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=183)*
<p>Returned by |GetInterruptModes|. Contains the number of interrupts supported
by a given PCI device interrupt mode. 0 is returned for a mode if
unsupported.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InterruptModes.has_legacy">
            <td><code>has_legacy</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>|True| if the device supports a legacy interrupt.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="InterruptModes.msi_count">
            <td><code>msi_count</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The number of Message-Signaled interrupted supported. Will be in the
range of [0, 0x8) depending on device support.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="InterruptModes.msix_count">
            <td><code>msix_count</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The number of MSI-X interrupts supported. Will be in the range of [0,
0x800), depending on device and platform support.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### IoBar [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#IoBar data-text="IoBar"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=214)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="IoBar.address">
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="IoBar.resource">
            <td><code>resource</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Padding  {#Padding data-text="Padding"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=211)*

&lt;EMPTY&gt;

### PciDevice  {#PciDevice data-text="PciDevice"}
*Defined in [fuchsia.hardware.pci/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=50)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PciDevice.base_addresses">
            <td><code>base_addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BaseAddress'>BaseAddress</a>&gt;:6</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PciDevice.capabilities">
            <td><code>capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Capability'>Capability</a>&gt;:32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PciDevice.ext_capabilities">
            <td><code>ext_capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ExtendedCapability'>ExtendedCapability</a>&gt;:32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PciDevice.config">
            <td><code>config</code></td>
            <td>
                <code>vector&lt;uint8&gt;:256</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PciDevice.bus_id">
            <td><code>bus_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PciDevice.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PciDevice.function_id">
            <td><code>function_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UseIntxWorkaroundType  {#UseIntxWorkaroundType data-text="UseIntxWorkaroundType"}
*Defined in [fuchsia.hardware.pci/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/metadata.fidl;l=8)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

&lt;EMPTY&gt;


## **ENUMS**

### CapabilityId [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CapabilityId data-text="CapabilityId"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=92)*
<p>PCI Capability ID.
PCI Local Bus Specification v3, appendex H.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CapabilityId.NULL">
<td><h3 id="CapabilityId.NULL" class="add-link hide-from-toc">NULL</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.PCI_PWR_MGMT">
<td><h3 id="CapabilityId.PCI_PWR_MGMT" class="add-link hide-from-toc">PCI_PWR_MGMT</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.AGP">
<td><h3 id="CapabilityId.AGP" class="add-link hide-from-toc">AGP</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.VITAL_PRODUCT_DATA">
<td><h3 id="CapabilityId.VITAL_PRODUCT_DATA" class="add-link hide-from-toc">VITAL_PRODUCT_DATA</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.SLOT_IDENTIFICATION">
<td><h3 id="CapabilityId.SLOT_IDENTIFICATION" class="add-link hide-from-toc">SLOT_IDENTIFICATION</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.MSI">
<td><h3 id="CapabilityId.MSI" class="add-link hide-from-toc">MSI</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.COMPACT_PCI_HOTSWAP">
<td><h3 id="CapabilityId.COMPACT_PCI_HOTSWAP" class="add-link hide-from-toc">COMPACT_PCI_HOTSWAP</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.PCIX">
<td><h3 id="CapabilityId.PCIX" class="add-link hide-from-toc">PCIX</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.HYPERTRANSPORT">
<td><h3 id="CapabilityId.HYPERTRANSPORT" class="add-link hide-from-toc">HYPERTRANSPORT</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.VENDOR">
<td><h3 id="CapabilityId.VENDOR" class="add-link hide-from-toc">VENDOR</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.DEBUG_PORT">
<td><h3 id="CapabilityId.DEBUG_PORT" class="add-link hide-from-toc">DEBUG_PORT</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.COMPACT_PCI_CRC">
<td><h3 id="CapabilityId.COMPACT_PCI_CRC" class="add-link hide-from-toc">COMPACT_PCI_CRC</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.PCI_HOT_PLUG">
<td><h3 id="CapabilityId.PCI_HOT_PLUG" class="add-link hide-from-toc">PCI_HOT_PLUG</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.PCI_BRIDGE_SUBSYSTEM_VID">
<td><h3 id="CapabilityId.PCI_BRIDGE_SUBSYSTEM_VID" class="add-link hide-from-toc">PCI_BRIDGE_SUBSYSTEM_VID</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.AGP8X">
<td><h3 id="CapabilityId.AGP8X" class="add-link hide-from-toc">AGP8X</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.SECURE_DEVICE">
<td><h3 id="CapabilityId.SECURE_DEVICE" class="add-link hide-from-toc">SECURE_DEVICE</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.PCI_EXPRESS">
<td><h3 id="CapabilityId.PCI_EXPRESS" class="add-link hide-from-toc">PCI_EXPRESS</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.MSIX">
<td><h3 id="CapabilityId.MSIX" class="add-link hide-from-toc">MSIX</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.SATA_DATA_NDX_CFG">
<td><h3 id="CapabilityId.SATA_DATA_NDX_CFG" class="add-link hide-from-toc">SATA_DATA_NDX_CFG</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.ADVANCED_FEATURES">
<td><h3 id="CapabilityId.ADVANCED_FEATURES" class="add-link hide-from-toc">ADVANCED_FEATURES</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.ENHANCED_ALLOCATION">
<td><h3 id="CapabilityId.ENHANCED_ALLOCATION" class="add-link hide-from-toc">ENHANCED_ALLOCATION</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityId.FLATTENING_PORTAL_BRIDGE">
<td><h3 id="CapabilityId.FLATTENING_PORTAL_BRIDGE" class="add-link hide-from-toc">FLATTENING_PORTAL_BRIDGE</h3></td>
            <td><code>21</code></td>
            <td></td>
        </tr>
</table>

### Config [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Config data-text="Config"}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=25)*
<p>PCI Configuration Header registers.
PCI Local Bus Specification v3, chapter 6.1.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Config.VENDOR_ID">
<td><h3 id="Config.VENDOR_ID" class="add-link hide-from-toc">VENDOR_ID</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="Config.DEVICE_ID">
<td><h3 id="Config.DEVICE_ID" class="add-link hide-from-toc">DEVICE_ID</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="Config.COMMAND">
<td><h3 id="Config.COMMAND" class="add-link hide-from-toc">COMMAND</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="Config.STATUS">
<td><h3 id="Config.STATUS" class="add-link hide-from-toc">STATUS</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="Config.REVISION_ID">
<td><h3 id="Config.REVISION_ID" class="add-link hide-from-toc">REVISION_ID</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="Config.CLASS_CODE_INTR">
<td><h3 id="Config.CLASS_CODE_INTR" class="add-link hide-from-toc">CLASS_CODE_INTR</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="Config.CLASS_CODE_SUB">
<td><h3 id="Config.CLASS_CODE_SUB" class="add-link hide-from-toc">CLASS_CODE_SUB</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="Config.CLASS_CODE_BASE">
<td><h3 id="Config.CLASS_CODE_BASE" class="add-link hide-from-toc">CLASS_CODE_BASE</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="Config.CACHE_LINE_SIZE">
<td><h3 id="Config.CACHE_LINE_SIZE" class="add-link hide-from-toc">CACHE_LINE_SIZE</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="Config.LATENCY_TIMER">
<td><h3 id="Config.LATENCY_TIMER" class="add-link hide-from-toc">LATENCY_TIMER</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="Config.HEADER_TYPE">
<td><h3 id="Config.HEADER_TYPE" class="add-link hide-from-toc">HEADER_TYPE</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="Config.BIST">
<td><h3 id="Config.BIST" class="add-link hide-from-toc">BIST</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="Config.BASE_ADDRESSES">
<td><h3 id="Config.BASE_ADDRESSES" class="add-link hide-from-toc">BASE_ADDRESSES</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="Config.CARDBUS_CIS_PTR">
<td><h3 id="Config.CARDBUS_CIS_PTR" class="add-link hide-from-toc">CARDBUS_CIS_PTR</h3></td>
            <td><code>40</code></td>
            <td></td>
        </tr>
        <tr id="Config.SUBSYSTEM_VENDOR_ID">
<td><h3 id="Config.SUBSYSTEM_VENDOR_ID" class="add-link hide-from-toc">SUBSYSTEM_VENDOR_ID</h3></td>
            <td><code>44</code></td>
            <td></td>
        </tr>
        <tr id="Config.SUBSYSTEM_ID">
<td><h3 id="Config.SUBSYSTEM_ID" class="add-link hide-from-toc">SUBSYSTEM_ID</h3></td>
            <td><code>46</code></td>
            <td></td>
        </tr>
        <tr id="Config.EXP_ROM_ADDRESS">
<td><h3 id="Config.EXP_ROM_ADDRESS" class="add-link hide-from-toc">EXP_ROM_ADDRESS</h3></td>
            <td><code>48</code></td>
            <td></td>
        </tr>
        <tr id="Config.CAPABILITIES_PTR">
<td><h3 id="Config.CAPABILITIES_PTR" class="add-link hide-from-toc">CAPABILITIES_PTR</h3></td>
            <td><code>52</code></td>
            <td></td>
        </tr>
        <tr id="Config.INTERRUPT_LINE">
<td><h3 id="Config.INTERRUPT_LINE" class="add-link hide-from-toc">INTERRUPT_LINE</h3></td>
            <td><code>60</code></td>
            <td></td>
        </tr>
        <tr id="Config.INTERRUPT_PIN">
<td><h3 id="Config.INTERRUPT_PIN" class="add-link hide-from-toc">INTERRUPT_PIN</h3></td>
            <td><code>61</code></td>
            <td></td>
        </tr>
        <tr id="Config.MIN_GRANT">
<td><h3 id="Config.MIN_GRANT" class="add-link hide-from-toc">MIN_GRANT</h3></td>
            <td><code>62</code></td>
            <td></td>
        </tr>
        <tr id="Config.MAX_LATENCY">
<td><h3 id="Config.MAX_LATENCY" class="add-link hide-from-toc">MAX_LATENCY</h3></td>
            <td><code>63</code></td>
            <td></td>
        </tr>
</table>

### ExtendedCapabilityId [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ExtendedCapabilityId data-text="ExtendedCapabilityId"}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=119)*
<p>PCI Extended Capability IDs.
PCIe Base Specification rev4, chapter 7.6.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ExtendedCapabilityId.NULL">
<td><h3 id="ExtendedCapabilityId.NULL" class="add-link hide-from-toc">NULL</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.ADVANCED_ERROR_REPORTING">
<td><h3 id="ExtendedCapabilityId.ADVANCED_ERROR_REPORTING" class="add-link hide-from-toc">ADVANCED_ERROR_REPORTING</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.VIRTUAL_CHANNEL_NO_MFVC">
<td><h3 id="ExtendedCapabilityId.VIRTUAL_CHANNEL_NO_MFVC" class="add-link hide-from-toc">VIRTUAL_CHANNEL_NO_MFVC</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.DEVICE_SERIAL_NUMBER">
<td><h3 id="ExtendedCapabilityId.DEVICE_SERIAL_NUMBER" class="add-link hide-from-toc">DEVICE_SERIAL_NUMBER</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.POWER_BUDGETING">
<td><h3 id="ExtendedCapabilityId.POWER_BUDGETING" class="add-link hide-from-toc">POWER_BUDGETING</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.ROOT_COMPLEX_LINK_DECLARATION">
<td><h3 id="ExtendedCapabilityId.ROOT_COMPLEX_LINK_DECLARATION" class="add-link hide-from-toc">ROOT_COMPLEX_LINK_DECLARATION</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.ROOT_COMPLEX_INTERNAL_LINK_CONTROL">
<td><h3 id="ExtendedCapabilityId.ROOT_COMPLEX_INTERNAL_LINK_CONTROL" class="add-link hide-from-toc">ROOT_COMPLEX_INTERNAL_LINK_CONTROL</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.ROOT_COMPLEX_EVENT_COLLECTOR_ENDPOINT_ASSOCIATION">
<td><h3 id="ExtendedCapabilityId.ROOT_COMPLEX_EVENT_COLLECTOR_ENDPOINT_ASSOCIATION" class="add-link hide-from-toc">ROOT_COMPLEX_EVENT_COLLECTOR_ENDPOINT_ASSOCIATION</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.MULTI_FUNCTION_VIRTUAL_CHANNEL">
<td><h3 id="ExtendedCapabilityId.MULTI_FUNCTION_VIRTUAL_CHANNEL" class="add-link hide-from-toc">MULTI_FUNCTION_VIRTUAL_CHANNEL</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.VIRTUAL_CHANNEL">
<td><h3 id="ExtendedCapabilityId.VIRTUAL_CHANNEL" class="add-link hide-from-toc">VIRTUAL_CHANNEL</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.RCRB">
<td><h3 id="ExtendedCapabilityId.RCRB" class="add-link hide-from-toc">RCRB</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.VENDOR">
<td><h3 id="ExtendedCapabilityId.VENDOR" class="add-link hide-from-toc">VENDOR</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.CAC">
<td><h3 id="ExtendedCapabilityId.CAC" class="add-link hide-from-toc">CAC</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.ACS">
<td><h3 id="ExtendedCapabilityId.ACS" class="add-link hide-from-toc">ACS</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.ARI">
<td><h3 id="ExtendedCapabilityId.ARI" class="add-link hide-from-toc">ARI</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.ATS">
<td><h3 id="ExtendedCapabilityId.ATS" class="add-link hide-from-toc">ATS</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.SR_IOV">
<td><h3 id="ExtendedCapabilityId.SR_IOV" class="add-link hide-from-toc">SR_IOV</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.MR_IOV">
<td><h3 id="ExtendedCapabilityId.MR_IOV" class="add-link hide-from-toc">MR_IOV</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.MULTICAST">
<td><h3 id="ExtendedCapabilityId.MULTICAST" class="add-link hide-from-toc">MULTICAST</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.PRI">
<td><h3 id="ExtendedCapabilityId.PRI" class="add-link hide-from-toc">PRI</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.ENHANCED_ALLOCATION">
<td><h3 id="ExtendedCapabilityId.ENHANCED_ALLOCATION" class="add-link hide-from-toc">ENHANCED_ALLOCATION</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.RESIZABLE_BAR">
<td><h3 id="ExtendedCapabilityId.RESIZABLE_BAR" class="add-link hide-from-toc">RESIZABLE_BAR</h3></td>
            <td><code>21</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.DYNAMIC_POWER_ALLOCATION">
<td><h3 id="ExtendedCapabilityId.DYNAMIC_POWER_ALLOCATION" class="add-link hide-from-toc">DYNAMIC_POWER_ALLOCATION</h3></td>
            <td><code>22</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.TPH">
<td><h3 id="ExtendedCapabilityId.TPH" class="add-link hide-from-toc">TPH</h3></td>
            <td><code>23</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.LATENCY_TOLERANCE_REPORTING">
<td><h3 id="ExtendedCapabilityId.LATENCY_TOLERANCE_REPORTING" class="add-link hide-from-toc">LATENCY_TOLERANCE_REPORTING</h3></td>
            <td><code>24</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.SECONDARY_PCI_EXPRESS">
<td><h3 id="ExtendedCapabilityId.SECONDARY_PCI_EXPRESS" class="add-link hide-from-toc">SECONDARY_PCI_EXPRESS</h3></td>
            <td><code>25</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.PMUX">
<td><h3 id="ExtendedCapabilityId.PMUX" class="add-link hide-from-toc">PMUX</h3></td>
            <td><code>26</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.PASID">
<td><h3 id="ExtendedCapabilityId.PASID" class="add-link hide-from-toc">PASID</h3></td>
            <td><code>27</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.LNR">
<td><h3 id="ExtendedCapabilityId.LNR" class="add-link hide-from-toc">LNR</h3></td>
            <td><code>28</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.DPC">
<td><h3 id="ExtendedCapabilityId.DPC" class="add-link hide-from-toc">DPC</h3></td>
            <td><code>29</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.L1PM_SUBSTATES">
<td><h3 id="ExtendedCapabilityId.L1PM_SUBSTATES" class="add-link hide-from-toc">L1PM_SUBSTATES</h3></td>
            <td><code>30</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.PRECISION_TIME_MEASUREMENT">
<td><h3 id="ExtendedCapabilityId.PRECISION_TIME_MEASUREMENT" class="add-link hide-from-toc">PRECISION_TIME_MEASUREMENT</h3></td>
            <td><code>31</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.MPCIE">
<td><h3 id="ExtendedCapabilityId.MPCIE" class="add-link hide-from-toc">MPCIE</h3></td>
            <td><code>32</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.FRS_QUEUEING">
<td><h3 id="ExtendedCapabilityId.FRS_QUEUEING" class="add-link hide-from-toc">FRS_QUEUEING</h3></td>
            <td><code>33</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.READINESS_TIME_REPORTING">
<td><h3 id="ExtendedCapabilityId.READINESS_TIME_REPORTING" class="add-link hide-from-toc">READINESS_TIME_REPORTING</h3></td>
            <td><code>34</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.DESIGNATED_VENDOR">
<td><h3 id="ExtendedCapabilityId.DESIGNATED_VENDOR" class="add-link hide-from-toc">DESIGNATED_VENDOR</h3></td>
            <td><code>35</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.VF_RESIZABLE_BAR">
<td><h3 id="ExtendedCapabilityId.VF_RESIZABLE_BAR" class="add-link hide-from-toc">VF_RESIZABLE_BAR</h3></td>
            <td><code>36</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.DATA_LINK_FEATURE">
<td><h3 id="ExtendedCapabilityId.DATA_LINK_FEATURE" class="add-link hide-from-toc">DATA_LINK_FEATURE</h3></td>
            <td><code>37</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.PHYSICAL_LAYER_16">
<td><h3 id="ExtendedCapabilityId.PHYSICAL_LAYER_16" class="add-link hide-from-toc">PHYSICAL_LAYER_16</h3></td>
            <td><code>38</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.LANE_MARGINING_AT_RECEIVER">
<td><h3 id="ExtendedCapabilityId.LANE_MARGINING_AT_RECEIVER" class="add-link hide-from-toc">LANE_MARGINING_AT_RECEIVER</h3></td>
            <td><code>39</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.HIERARCHY_ID">
<td><h3 id="ExtendedCapabilityId.HIERARCHY_ID" class="add-link hide-from-toc">HIERARCHY_ID</h3></td>
            <td><code>40</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.NATIVE_PCIE_ENCLOSURE">
<td><h3 id="ExtendedCapabilityId.NATIVE_PCIE_ENCLOSURE" class="add-link hide-from-toc">NATIVE_PCIE_ENCLOSURE</h3></td>
            <td><code>41</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.PHYSICAL_LAYER_32">
<td><h3 id="ExtendedCapabilityId.PHYSICAL_LAYER_32" class="add-link hide-from-toc">PHYSICAL_LAYER_32</h3></td>
            <td><code>42</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.ALTERNATE_PROTOCOL">
<td><h3 id="ExtendedCapabilityId.ALTERNATE_PROTOCOL" class="add-link hide-from-toc">ALTERNATE_PROTOCOL</h3></td>
            <td><code>43</code></td>
            <td></td>
        </tr>
        <tr id="ExtendedCapabilityId.SYSTEM_FIRMWARE_INTERMEDIARY">
<td><h3 id="ExtendedCapabilityId.SYSTEM_FIRMWARE_INTERMEDIARY" class="add-link hide-from-toc">SYSTEM_FIRMWARE_INTERMEDIARY</h3></td>
            <td><code>44</code></td>
            <td></td>
        </tr>
</table>

### HeaderType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HeaderType data-text="HeaderType"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=80)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HeaderType.STANDARD">
<td><h3 id="HeaderType.STANDARD" class="add-link hide-from-toc">STANDARD</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="HeaderType.BRIDGE">
<td><h3 id="HeaderType.BRIDGE" class="add-link hide-from-toc">BRIDGE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="HeaderType.CARD_BUS">
<td><h3 id="HeaderType.CARD_BUS" class="add-link hide-from-toc">CARD_BUS</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="HeaderType.MASK">
<td><h3 id="HeaderType.MASK" class="add-link hide-from-toc">MASK</h3></td>
            <td><code>127</code></td>
            <td></td>
        </tr>
        <tr id="HeaderType.MULTI_FN">
<td><h3 id="HeaderType.MULTI_FN" class="add-link hide-from-toc">MULTI_FN</h3></td>
            <td><code>128</code></td>
            <td></td>
        </tr>
</table>

### InterruptMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#InterruptMode data-text="InterruptMode"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=170)*
<p>Used with ||SetInterruptMode| to configure an interrupt mode for the device.
Devices configured to use the LEGACY Irq mode must ack their interrupt after
servicing by calling |AckInterrupt|.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="InterruptMode.DISABLED">
<td><h3 id="InterruptMode.DISABLED" class="add-link hide-from-toc">DISABLED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="InterruptMode.LEGACY">
<td><h3 id="InterruptMode.LEGACY" class="add-link hide-from-toc">LEGACY</h3></td>
            <td><code>1</code></td>
            <td><p>Legacy interrupt mode.</p>
</td>
        </tr>
        <tr id="InterruptMode.MSI">
<td><h3 id="InterruptMode.MSI" class="add-link hide-from-toc">MSI</h3></td>
            <td><code>2</code></td>
            <td><p>MSI (message-signaled interrupt) mode.</p>
</td>
        </tr>
        <tr id="InterruptMode.MSI_X">
<td><h3 id="InterruptMode.MSI_X" class="add-link hide-from-toc">MSI_X</h3></td>
            <td><code>3</code></td>
            <td><p>MSI-X mode.</p>
</td>
        </tr>
</table>


## **TABLES**

### BoardConfiguration  {#BoardConfiguration data-text="BoardConfiguration"}


*Defined in [fuchsia.hardware.pci/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/metadata.fidl;l=12)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BoardConfiguration.use_intx_workaround">
<td><h3 id="BoardConfiguration.use_intx_workaround" class="add-link hide-from-toc">1</h3></td>
            <td><code>use_intx_workaround</code></td>
            <td>
                <code><a class='link' href='#UseIntxWorkaroundType'>UseIntxWorkaroundType</a></code>
            </td>
            <td><p>If set, use legacy interrupt workarounds for systems that don't properly implement
InterruptPin and/or the InterruptStatus bit in device configuration space. Instead, the
bus driver will assume INTA and rely on interrupt mappings, and will wake any device sharing
a legacy interrupt even if their InterruptStatus bit is not set.</p>
</td>
        </tr>
        <tr id="BoardConfiguration.devicetree_bdfs">
<td><h3 id="BoardConfiguration.devicetree_bdfs" class="add-link hide-from-toc">2</h3></td>
            <td><code>devicetree_bdfs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Address'>Address</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### BarResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BarResult data-text="BarResult"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=219)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BarResult.io">
<td><h3 id="BarResult.io" class="add-link hide-from-toc">1</h3></td>
            <td><code>io</code></td>
            <td>
                <code><a class='link' href='#IoBar'>IoBar</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BarResult.vmo">
<td><h3 id="BarResult.vmo" class="add-link hide-from-toc">2</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### Debug_ReadBar_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Debug_ReadBar_Result data-text="Debug_ReadBar_Result"}
*Defined in [fuchsia.hardware.pci/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=91)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Debug_ReadBar_Result.response">
<td><h3 id="Debug_ReadBar_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Debug_ReadBar_Response'>Debug_ReadBar_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_ReadBar_Result.err">
<td><h3 id="Debug_ReadBar_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_AckInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_AckInterrupt_Result data-text="Device_AckInterrupt_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=298)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_AckInterrupt_Result.response">
<td><h3 id="Device_AckInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_AckInterrupt_Response'>Device_AckInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_AckInterrupt_Result.err">
<td><h3 id="Device_AckInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetBar_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetBar_Result data-text="Device_GetBar_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=265)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetBar_Result.response">
<td><h3 id="Device_GetBar_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetBar_Response'>Device_GetBar_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetBar_Result.err">
<td><h3 id="Device_GetBar_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetBti_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetBti_Result data-text="Device_GetBti_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=477)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetBti_Result.response">
<td><h3 id="Device_GetBti_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetBti_Response'>Device_GetBti_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetBti_Result.err">
<td><h3 id="Device_GetBti_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_MapInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_MapInterrupt_Result data-text="Device_MapInterrupt_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=320)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_MapInterrupt_Result.response">
<td><h3 id="Device_MapInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_MapInterrupt_Response'>Device_MapInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_MapInterrupt_Result.err">
<td><h3 id="Device_MapInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ReadConfig16_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadConfig16_Result data-text="Device_ReadConfig16_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=373)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ReadConfig16_Result.response">
<td><h3 id="Device_ReadConfig16_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadConfig16_Response'>Device_ReadConfig16_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadConfig16_Result.err">
<td><h3 id="Device_ReadConfig16_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ReadConfig32_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadConfig32_Result data-text="Device_ReadConfig32_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=388)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ReadConfig32_Result.response">
<td><h3 id="Device_ReadConfig32_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadConfig32_Response'>Device_ReadConfig32_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadConfig32_Result.err">
<td><h3 id="Device_ReadConfig32_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ReadConfig8_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadConfig8_Result data-text="Device_ReadConfig8_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=358)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ReadConfig8_Result.response">
<td><h3 id="Device_ReadConfig8_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadConfig8_Response'>Device_ReadConfig8_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadConfig8_Result.err">
<td><h3 id="Device_ReadConfig8_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ResetDevice_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ResetDevice_Result data-text="Device_ResetDevice_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=290)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ResetDevice_Result.response">
<td><h3 id="Device_ResetDevice_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ResetDevice_Response'>Device_ResetDevice_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ResetDevice_Result.err">
<td><h3 id="Device_ResetDevice_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetBusMastering_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetBusMastering_Result data-text="Device_SetBusMastering_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=278)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetBusMastering_Result.response">
<td><h3 id="Device_SetBusMastering_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetBusMastering_Response'>Device_SetBusMastering_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetBusMastering_Result.err">
<td><h3 id="Device_SetBusMastering_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetInterruptMode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetInterruptMode_Result data-text="Device_SetInterruptMode_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=345)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetInterruptMode_Result.response">
<td><h3 id="Device_SetInterruptMode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetInterruptMode_Response'>Device_SetInterruptMode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetInterruptMode_Result.err">
<td><h3 id="Device_SetInterruptMode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_WriteConfig16_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_WriteConfig16_Result data-text="Device_WriteConfig16_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=424)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_WriteConfig16_Result.response">
<td><h3 id="Device_WriteConfig16_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WriteConfig16_Response'>Device_WriteConfig16_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WriteConfig16_Result.err">
<td><h3 id="Device_WriteConfig16_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_WriteConfig32_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_WriteConfig32_Result data-text="Device_WriteConfig32_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=441)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_WriteConfig32_Result.response">
<td><h3 id="Device_WriteConfig32_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WriteConfig32_Response'>Device_WriteConfig32_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WriteConfig32_Result.err">
<td><h3 id="Device_WriteConfig32_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_WriteConfig8_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_WriteConfig8_Result data-text="Device_WriteConfig8_Result"}
*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=407)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_WriteConfig8_Result.response">
<td><h3 id="Device_WriteConfig8_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WriteConfig8_Response'>Device_WriteConfig8_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WriteConfig8_Result.err">
<td><h3 id="Device_WriteConfig8_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### Command [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Command data-text="Command"}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=50)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Command.IO_EN">
<td><h3 id="Command.IO_EN" class="add-link hide-from-toc">IO_EN</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="Command.MEM_EN">
<td><h3 id="Command.MEM_EN" class="add-link hide-from-toc">MEM_EN</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="Command.BUS_MASTER_EN">
<td><h3 id="Command.BUS_MASTER_EN" class="add-link hide-from-toc">BUS_MASTER_EN</h3></td>
            <td>4</td>
            <td></td>
        </tr>
        <tr id="Command.SPECIAL_EN">
<td><h3 id="Command.SPECIAL_EN" class="add-link hide-from-toc">SPECIAL_EN</h3></td>
            <td>8</td>
            <td></td>
        </tr>
        <tr id="Command.MEM_WR_INV_EN">
<td><h3 id="Command.MEM_WR_INV_EN" class="add-link hide-from-toc">MEM_WR_INV_EN</h3></td>
            <td>16</td>
            <td></td>
        </tr>
        <tr id="Command.PAL_SNOOP_EN">
<td><h3 id="Command.PAL_SNOOP_EN" class="add-link hide-from-toc">PAL_SNOOP_EN</h3></td>
            <td>32</td>
            <td></td>
        </tr>
        <tr id="Command.PERR_RESP_EN">
<td><h3 id="Command.PERR_RESP_EN" class="add-link hide-from-toc">PERR_RESP_EN</h3></td>
            <td>64</td>
            <td></td>
        </tr>
        <tr id="Command.AD_STEP_EN">
<td><h3 id="Command.AD_STEP_EN" class="add-link hide-from-toc">AD_STEP_EN</h3></td>
            <td>128</td>
            <td></td>
        </tr>
        <tr id="Command.SERR_EN">
<td><h3 id="Command.SERR_EN" class="add-link hide-from-toc">SERR_EN</h3></td>
            <td>256</td>
            <td></td>
        </tr>
        <tr id="Command.FAST_B2B_EN">
<td><h3 id="Command.FAST_B2B_EN" class="add-link hide-from-toc">FAST_B2B_EN</h3></td>
            <td>512</td>
            <td></td>
        </tr>
</table>

### Status [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Status data-text="Status"}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=63)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Status.INTERRUPT">
<td><h3 id="Status.INTERRUPT" class="add-link hide-from-toc">INTERRUPT</h3></td>
            <td>8</td>
            <td></td>
        </tr>
        <tr id="Status.NEW_CAPS">
<td><h3 id="Status.NEW_CAPS" class="add-link hide-from-toc">NEW_CAPS</h3></td>
            <td>16</td>
            <td></td>
        </tr>
        <tr id="Status.SIXTYSIX_MHZ">
<td><h3 id="Status.SIXTYSIX_MHZ" class="add-link hide-from-toc">SIXTYSIX_MHZ</h3></td>
            <td>32</td>
            <td></td>
        </tr>
        <tr id="Status.FAST_B2B">
<td><h3 id="Status.FAST_B2B" class="add-link hide-from-toc">FAST_B2B</h3></td>
            <td>128</td>
            <td></td>
        </tr>
        <tr id="Status.MSTR_PERR">
<td><h3 id="Status.MSTR_PERR" class="add-link hide-from-toc">MSTR_PERR</h3></td>
            <td>256</td>
            <td></td>
        </tr>
        <tr id="Status.DEVSEL_LOW">
<td><h3 id="Status.DEVSEL_LOW" class="add-link hide-from-toc">DEVSEL_LOW</h3></td>
            <td>512</td>
            <td></td>
        </tr>
        <tr id="Status.DEVSEL_HIGH">
<td><h3 id="Status.DEVSEL_HIGH" class="add-link hide-from-toc">DEVSEL_HIGH</h3></td>
            <td>1024</td>
            <td></td>
        </tr>
        <tr id="Status.TARG_ABORT_SIG">
<td><h3 id="Status.TARG_ABORT_SIG" class="add-link hide-from-toc">TARG_ABORT_SIG</h3></td>
            <td>2048</td>
            <td></td>
        </tr>
        <tr id="Status.TARG_ABORT_RCV">
<td><h3 id="Status.TARG_ABORT_RCV" class="add-link hide-from-toc">TARG_ABORT_RCV</h3></td>
            <td>4096</td>
            <td></td>
        </tr>
        <tr id="Status.MSTR_ABORT_RCV">
<td><h3 id="Status.MSTR_ABORT_RCV" class="add-link hide-from-toc">MSTR_ABORT_RCV</h3></td>
            <td>8192</td>
            <td></td>
        </tr>
        <tr id="Status.SERR_SIG">
<td><h3 id="Status.SERR_SIG" class="add-link hide-from-toc">SERR_SIG</h3></td>
            <td>16384</td>
            <td></td>
        </tr>
        <tr id="Status.PERR">
<td><h3 id="Status.PERR" class="add-link hide-from-toc">PERR</h3></td>
            <td>32768</td>
            <td></td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="BASE_ADDRESS_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=13">BASE_ADDRESS_COUNT</a></td>
                <td>
                    <code>6</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="BASE_CONFIG_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=12">BASE_CONFIG_SIZE</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Per the PCI specification.</p>
</td>
        </tr>
        <tr id="EXTENDED_CONFIG_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=12">EXTENDED_CONFIG_SIZE</a></td>
                <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="LEGACY_INTERRUPT_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=14">LEGACY_INTERRUPT_COUNT</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Legacy interrupt pins INTA through INTD.</p>
</td>
        </tr>
        <tr id="MAX_BAR_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=235">MAX_BAR_COUNT</a></td>
                <td>
                    <code>6</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_CAPABILITIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=8">MAX_CAPABILITIES</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DEVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=8">MAX_DEVICES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>At the time of writing, a Device is 571 bytes.</p>
</td>
        </tr>
        <tr id="MAX_EXT_CAPABILITIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=9">MAX_EXT_CAPABILITIES</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=15">MAX_NAME_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="READBAR_MAX_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=9">READBAR_MAX_SIZE</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="STATUS_DEVSEL_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=88">STATUS_DEVSEL_MASK</a></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConfigOffset">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=238">ConfigOffset</a></td>
            <td>
                <code>uint8</code></td>
            <td><p>An offset from the beginning of a device's PCI configuration space. [0, 0x100) is valid.</p>
</td>
        </tr>
        <tr id="ExtendedConfigOffset">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=240">ExtendedConfigOffset</a></td>
            <td>
                <code>uint16</code></td>
            <td><p>An offset from the beginning of a device's PCIe configuration space. [0, 0x800) is valid.</p>
</td>
        </tr>
</table>

## **SERVICES**

### DebugService {#DebugService data-text="DebugService"}

*Defined in [fuchsia.hardware.pci/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=97)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="debug">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/debug.fidl;l=98">debug</a></td>
            <td>
                <code>fuchsia.hardware.pci/Debug</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.pci/pci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=482)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pci/pci.fidl;l=483">device</a></td>
            <td>
                <code>fuchsia.hardware.pci/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
