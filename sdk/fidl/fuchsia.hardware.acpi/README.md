[TOC]

# fuchsia.hardware.acpi


## **PROTOCOLS**

## Acpi {#Acpi}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.acpi/acpi.fidl;l=18)*


### ConnectServer {#Acpi.ConnectServer}

<p>Tells the ACPI driver to start listening for fuchsia.hardware.acpi
messages on server.
See //sdk/fidl/fuchsia.hardware.acpi/device.fidl.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ConnectSysmem {#Acpi.ConnectSysmem}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>connection</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetBti {#Acpi.GetBti}


#### Request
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


#### Response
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

### GetMmio {#Acpi.GetMmio}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>mmio</code></td>
            <td>
                <code><a class='link' href='#AcpiMmio'>AcpiMmio</a></code>
            </td>
        </tr></table>

### GetPio {#Acpi.GetPio}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>pio</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
        </tr></table>

### MapInterrupt {#Acpi.MapInterrupt}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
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

### RegisterSysmemHeap {#Acpi.RegisterSysmemHeap}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>heap</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>connection</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Acpi {#Acpi}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=26)*

<p>Defines access to raw system ACPI data.</p>
<p>This interface is intended only for low-level debugging tools.</p>

### ListTableEntries {#Acpi.ListTableEntries}

<p>Return the list of ACPI tables present in the system.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Acpi_ListTableEntries_Result'>Acpi_ListTableEntries_Result</a></code>
            </td>
        </tr></table>

### ReadNamedTable {#Acpi.ReadNamedTable}

<p>Write the raw content of the named ACPI table into the given VMO.</p>
<p>Some systems may have multiple ACPI tables with the same name (&quot;SSDT&quot; is
a commonly repeated table, for example). |instance| is used to specify
which instance of the named table to return. A value of |n| returns the
|n|'th occurence. If only one table with the given name is present,
|instance| should be 0.</p>
<p>On success, returns the number of bytes written into result.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#AcpiTableSignature'>AcpiTableSignature</a></code>
            </td>
        </tr><tr>
            <td><code>instance</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>result</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Acpi_ReadNamedTable_Result'>Acpi_ReadNamedTable_Result</a></code>
            </td>
        </tr></table>

## AcpiDevice {#AcpiDevice}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.acpi/acpi.fidl;l=35)*

<p>A generic ACPI device. This will allow devices to query information directly
from ACPI, removing the need for them to be implemented directly in the
board driver.</p>

### Stub {#AcpiDevice.Stub}

<p>For now, this has a single stub method, since banjo protocols require
at least one method, but we will add methods as the requirements become
clearer.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Device {#Device}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=9)*

<p>Provides access to an ACPI device.</p>

### GetBusId {#Device.GetBusId}

<p>If ACPI has determined this device is a bus, returns the bus ID.
Otherwise returns ZX_ERR_BAD_STATE.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetBusId_Result'>Device_GetBusId_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AcpiMmio {#AcpiMmio}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.acpi/acpi.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AcpiMmio.offset">
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#off'>off</a></code>
            </td>
            <td><p>Offset from beginning of VMO where the mmio region begins.</p>
</td>
            <td>No default</td>
        </tr><tr id="AcpiMmio.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of mmio region.</p>
</td>
            <td>No default</td>
        </tr><tr id="AcpiMmio.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Acpi_ListTableEntries_Response {#Acpi_ListTableEntries_Response}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Acpi_ListTableEntries_Response.entries">
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TableInfo'>TableInfo</a>&gt;[512]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Acpi_ReadNamedTable_Response {#Acpi_ReadNamedTable_Response}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Acpi_ReadNamedTable_Response.size">
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetBusId_Response {#Device_GetBusId_Response}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetBusId_Response.bus_id">
            <td><code>bus_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TableInfo {#TableInfo}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=15)*

<p>Metadata about an ACPI table entry.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TableInfo.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#AcpiTableSignature'>AcpiTableSignature</a></code>
            </td>
            <td><p>Name of the table. There may be multiple tables with the same name.</p>
</td>
            <td>No default</td>
        </tr><tr id="TableInfo.size">
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The size of the table, in bytes.</p>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Acpi_ListTableEntries_Result {#Acpi_ListTableEntries_Result}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=28)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Acpi_ListTableEntries_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Acpi_ListTableEntries_Response'>Acpi_ListTableEntries_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Acpi_ListTableEntries_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Acpi_ReadNamedTable_Result {#Acpi_ReadNamedTable_Result}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=40)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Acpi_ReadNamedTable_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Acpi_ReadNamedTable_Response'>Acpi_ReadNamedTable_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Acpi_ReadNamedTable_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_GetBusId_Result {#Device_GetBusId_Result}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=12)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetBusId_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetBusId_Response'>Device_GetBusId_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_GetBusId_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ACPI_TABLE_ENTRIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=9">MAX_ACPI_TABLE_ENTRIES</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AcpiTableSignature">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=12">AcpiTableSignature</a></td>
            <td>
                <code>array</code>[<code>4</code>]</td>
            <td><p>An ACPI table name signature. This consists of four ASCII characters.</p>
</td>
        </tr></table>

