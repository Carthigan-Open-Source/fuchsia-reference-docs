<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.acpi.chromeos



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=23)*



### GetActiveApFirmware {#Device.GetActiveApFirmware}

<p>Get the currently booted firmware slot.</p>


#### Request {#Device.GetActiveApFirmware_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetActiveApFirmware_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetActiveApFirmware_Result'>Device_GetActiveApFirmware_Result</a></code>
            </td>
        </tr></table>

### GetFlashmapAddress {#Device.GetFlashmapAddress}

<p>Get the address of the flashmap in physical memory.</p>


#### Request {#Device.GetFlashmapAddress_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetFlashmapAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetFlashmapAddress_Result'>Device_GetFlashmapAddress_Result</a></code>
            </td>
        </tr></table>

### GetHardwareId {#Device.GetHardwareId}

<p>Get the ChromeOS HWID for this device, which identifies a device's model
and configuration.</p>


#### Request {#Device.GetHardwareId_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetHardwareId_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetHardwareId_Result'>Device_GetHardwareId_Result</a></code>
            </td>
        </tr></table>

### GetNvdataVersion {#Device.GetNvdataVersion}

<p>Get the nvdata version.</p>


#### Request {#Device.GetNvdataVersion_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetNvdataVersion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetNvdataVersion_Result'>Device_GetNvdataVersion_Result</a></code>
            </td>
        </tr></table>

### GetNvramMetadataLocation {#Device.GetNvramMetadataLocation}

<p>Get the offset and size of the VBoot configuration in the CMOS nvram.</p>


#### Request {#Device.GetNvramMetadataLocation_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetNvramMetadataLocation_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetNvramMetadataLocation_Result'>Device_GetNvramMetadataLocation_Result</a></code>
            </td>
        </tr></table>

### GetRoFirmwareVersion {#Device.GetRoFirmwareVersion}

<p>Get the version of the RO firmware.</p>


#### Request {#Device.GetRoFirmwareVersion_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetRoFirmwareVersion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetRoFirmwareVersion_Result'>Device_GetRoFirmwareVersion_Result</a></code>
            </td>
        </tr></table>

### GetRwFirmwareVersion {#Device.GetRwFirmwareVersion}

<p>Get the version of the active RW firmware.</p>


#### Request {#Device.GetRwFirmwareVersion_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetRwFirmwareVersion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetRwFirmwareVersion_Result'>Device_GetRwFirmwareVersion_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_GetActiveApFirmware_Response  {#Device_GetActiveApFirmware_Response data-text="Device_GetActiveApFirmware_Response"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=57)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetActiveApFirmware_Response.slot">
            <td><code>slot</code></td>
            <td>
                <code><a class='link' href='#BootSlot'>BootSlot</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetFlashmapAddress_Response  {#Device_GetFlashmapAddress_Response data-text="Device_GetFlashmapAddress_Response"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=47)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetFlashmapAddress_Response.address">
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetHardwareId_Response  {#Device_GetHardwareId_Response data-text="Device_GetHardwareId_Response"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=26)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetHardwareId_Response.hwid">
            <td><code>hwid</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetNvdataVersion_Response  {#Device_GetNvdataVersion_Response data-text="Device_GetNvdataVersion_Response"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=52)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetNvdataVersion_Response.version">
            <td><code>version</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetNvramMetadataLocation_Response  {#Device_GetNvramMetadataLocation_Response data-text="Device_GetNvramMetadataLocation_Response"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=41)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetNvramMetadataLocation_Response.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Device_GetNvramMetadataLocation_Response.size">
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetRoFirmwareVersion_Response  {#Device_GetRoFirmwareVersion_Response data-text="Device_GetRoFirmwareVersion_Response"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=36)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetRoFirmwareVersion_Response.version">
            <td><code>version</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetRwFirmwareVersion_Response  {#Device_GetRwFirmwareVersion_Response data-text="Device_GetRwFirmwareVersion_Response"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=31)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetRwFirmwareVersion_Response.version">
            <td><code>version</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BootSlot [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BootSlot}
Type: <code>uint32</code>

*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=14)*

<p>Firmware boot slot.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BootSlot.RECOVERY">
            <td><code>RECOVERY</code></td>
            <td><code>0</code></td>
            <td><p>R/O recovery firmware.</p>

</td>
        </tr><tr id="BootSlot.A">
            <td><code>A</code></td>
            <td><code>1</code></td>
            <td><p>Slot A.</p>

</td>
        </tr><tr id="BootSlot.B">
            <td><code>B</code></td>
            <td><code>2</code></td>
            <td><p>Slot B.</p>

</td>
        </tr></table>





## **UNIONS**

### Device_GetActiveApFirmware_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetActiveApFirmware_Result data-text="Device_GetActiveApFirmware_Result"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=57)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetActiveApFirmware_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetActiveApFirmware_Response'>Device_GetActiveApFirmware_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetActiveApFirmware_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetFlashmapAddress_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetFlashmapAddress_Result data-text="Device_GetFlashmapAddress_Result"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=47)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetFlashmapAddress_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetFlashmapAddress_Response'>Device_GetFlashmapAddress_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetFlashmapAddress_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetHardwareId_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetHardwareId_Result data-text="Device_GetHardwareId_Result"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=26)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetHardwareId_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetHardwareId_Response'>Device_GetHardwareId_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetHardwareId_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetNvdataVersion_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetNvdataVersion_Result data-text="Device_GetNvdataVersion_Result"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=52)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetNvdataVersion_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetNvdataVersion_Response'>Device_GetNvdataVersion_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetNvdataVersion_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetNvramMetadataLocation_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetNvramMetadataLocation_Result data-text="Device_GetNvramMetadataLocation_Result"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=41)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetNvramMetadataLocation_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetNvramMetadataLocation_Response'>Device_GetNvramMetadataLocation_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetNvramMetadataLocation_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetRoFirmwareVersion_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetRoFirmwareVersion_Result data-text="Device_GetRoFirmwareVersion_Result"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=36)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetRoFirmwareVersion_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetRoFirmwareVersion_Response'>Device_GetRoFirmwareVersion_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetRoFirmwareVersion_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetRwFirmwareVersion_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetRwFirmwareVersion_Result data-text="Device_GetRwFirmwareVersion_Result"}
*Defined in [fuchsia.acpi.chromeos/chromeos.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=31)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetRwFirmwareVersion_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetRwFirmwareVersion_Response'>Device_GetRwFirmwareVersion_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetRwFirmwareVersion_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_FW_VERSION_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=11">MAX_FW_VERSION_LEN</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of a firmware version.</p>

</td>
        </tr>
    <tr id="MAX_HWID_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.acpi.chromeos/chromeos.fidl;l=8">MAX_HWID_LEN</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of the HWID.</p>

</td>
        </tr>
    
</table>



