<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.acpi



## **PROTOCOLS**

## Acpi {#Acpi}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.acpi/acpi.fidl;l=18)*



### ConnectServer {#Acpi.ConnectServer}

<p>Tells the ACPI driver to start listening for fuchsia.hardware.acpi
messages on server.
See //sdk/fidl/fuchsia.hardware.acpi/device.fidl.</p>


#### Request {#Acpi.ConnectServer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Acpi.ConnectServer_Response}
&lt;EMPTY&gt;

### ConnectSysmem {#Acpi.ConnectSysmem}



#### Request {#Acpi.ConnectSysmem_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>connection</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Acpi.ConnectSysmem_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetBti {#Acpi.GetBti}



#### Request {#Acpi.GetBti_Request}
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


#### Response {#Acpi.GetBti_Response}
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

### RegisterSysmemHeap {#Acpi.RegisterSysmemHeap}



#### Request {#Acpi.RegisterSysmemHeap_Request}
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


#### Response {#Acpi.RegisterSysmemHeap_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Acpi {#Acpi}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=24)*

<p>Defines access to raw system ACPI data.</p>
<p>This interface is intended only for low-level debugging tools.</p>


### ListTableEntries {#Acpi.ListTableEntries}

<p>Return the list of ACPI tables present in the system.</p>


#### Request {#Acpi.ListTableEntries_Request}
&lt;EMPTY&gt;


#### Response {#Acpi.ListTableEntries_Response}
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


#### Request {#Acpi.ReadNamedTable_Request}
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


#### Response {#Acpi.ReadNamedTable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Acpi_ReadNamedTable_Result'>Acpi_ReadNamedTable_Result</a></code>
            </td>
        </tr></table>

## AcpiDevice {#AcpiDevice}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.acpi/acpi.fidl;l=50)*

<p>A generic ACPI device. This will allow devices to query information directly
from ACPI, removing the need for them to be implemented directly in the
board driver.</p>


### Stub {#AcpiDevice.Stub}

<p>For now, this has a single stub method, since banjo protocols require
at least one method, but we will add methods as the requirements become
clearer.</p>


#### Request {#AcpiDevice.Stub_Request}
&lt;EMPTY&gt;


#### Response {#AcpiDevice.Stub_Response}
&lt;EMPTY&gt;

## Device {#Device}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=286)*

<p>Provides access to an ACPI device.</p>


### EvaluateObject {#Device.EvaluateObject}

<p>Evaluate the object at the given |path|, relative to this device, with |parameters| as
arguments.
|mode| determines how the return value is treated.
Paths cannot be absolute, and must only refer to children of this
device.
|result| is the result of the evaluation. See |fuchsia.acpi/EncodedObject| for more information.</p>


#### Request {#Device.EvaluateObject_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#EvaluateObjectMode'>EvaluateObjectMode</a></code>
            </td>
        </tr><tr>
            <td><code>parameters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Object'>Object</a>&gt;[7]?</code>
            </td>
        </tr></table>


#### Response {#Device.EvaluateObject_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_EvaluateObject_Result'>Device_EvaluateObject_Result</a></code>
            </td>
        </tr></table>

### GetBusId {#Device.GetBusId}

<p>If ACPI has determined this device is a bus, returns the bus ID.
Otherwise returns ZX_ERR_BAD_STATE.</p>


#### Request {#Device.GetBusId_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetBusId_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetBusId_Result'>Device_GetBusId_Result</a></code>
            </td>
        </tr></table>

### GetMmio {#Device.GetMmio}

<p>Get the &quot;index&quot;th MMIO region for this device.</p>


#### Request {#Device.GetMmio_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Device.GetMmio_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetMmio_Result'>Device_GetMmio_Result</a></code>
            </td>
        </tr></table>

### GetPio {#Device.GetPio}

<p>Get the &quot;index&quot;th I/O port for this device.</p>


#### Request {#Device.GetPio_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Device.GetPio_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetPio_Result'>Device_GetPio_Result</a></code>
            </td>
        </tr></table>

### InstallNotifyHandler {#Device.InstallNotifyHandler}

<p>Install a Device Object Notification handler for the given notification
type. A device can only have a single notification handler at a time.
Returns:
BAD_PARAMETER - if &quot;mode&quot; is invalid.
ALREADY_EXISTS - if a handler is already installed.</p>


#### Request {#Device.InstallNotifyHandler_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#NotificationMode'>NotificationMode</a></code>
            </td>
        </tr><tr>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#NotifyHandler'>NotifyHandler</a></code>
            </td>
        </tr></table>


#### Response {#Device.InstallNotifyHandler_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_InstallNotifyHandler_Result'>Device_InstallNotifyHandler_Result</a></code>
            </td>
        </tr></table>

### MapInterrupt {#Device.MapInterrupt}

<p>Get the &quot;index&quot;th interrupt for this device.</p>


#### Request {#Device.MapInterrupt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Device.MapInterrupt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_MapInterrupt_Result'>Device_MapInterrupt_Result</a></code>
            </td>
        </tr></table>

## NotifyHandler {#NotifyHandler}
*Defined in [fuchsia.hardware.acpi/notification.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/notification.fidl;l=14)*



### Handle {#NotifyHandler.Handle}



#### Request {#NotifyHandler.Handle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#NotifyHandler.Handle_Response}
&lt;EMPTY&gt;



## **STRUCTS**

### AcpiMmio [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AcpiMmio data-text="AcpiMmio"}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.acpi/acpi.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AcpiMmio.offset">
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
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Acpi_ListTableEntries_Response  {#Acpi_ListTableEntries_Response data-text="Acpi_ListTableEntries_Response"}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=26)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Acpi_ListTableEntries_Response.entries">
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TableInfo'>TableInfo</a>&gt;[512]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Acpi_ReadNamedTable_Response  {#Acpi_ReadNamedTable_Response data-text="Acpi_ReadNamedTable_Response"}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=43)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Acpi_ReadNamedTable_Response.size">
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_EvaluateObject_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_EvaluateObject_Response data-text="Device_EvaluateObject_Response"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=324)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_EvaluateObject_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#EncodedObject'>EncodedObject</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetBusId_Response  {#Device_GetBusId_Response data-text="Device_GetBusId_Response"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=289)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetBusId_Response.bus_id">
            <td><code>bus_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetMmio_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetMmio_Response data-text="Device_GetMmio_Response"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=310)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetMmio_Response.mmio">
            <td><code>mmio</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetPio_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetPio_Response data-text="Device_GetPio_Response"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=303)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetPio_Response.pio">
            <td><code>pio</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_InstallNotifyHandler_Response  {#Device_InstallNotifyHandler_Response data-text="Device_InstallNotifyHandler_Response"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=336)*




&lt;EMPTY&gt;

### Device_MapInterrupt_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_MapInterrupt_Response data-text="Device_MapInterrupt_Response"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=296)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_MapInterrupt_Response.irq">
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Handle  {#Handle data-text="Handle"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=222)*

<p>A handle to an arbitrary path in the ACPI tree.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Handle.object_type">
            <td><code>object_type</code></td>
            <td>
                <code><a class='link' href='#ObjectType'>ObjectType</a></code>
            </td>
            <td><p>Type of the object this handle refers to.</p>

</td>
            <td>No default</td>
        </tr><tr id="Handle.path">
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Relative path to the object this handle refers to.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ObjectList  {#ObjectList data-text="ObjectList"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=247)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ObjectList.value">
            <td><code>value</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Object'>Object</a>&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PowerResource  {#PowerResource data-text="PowerResource"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=237)*

<p>Represents a PowerResource.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PowerResource.system_level">
            <td><code>system_level</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Deepest system sleep level that must be maintained to keep this resource
on.</p>

</td>
            <td>No default</td>
        </tr><tr id="PowerResource.resource_order">
            <td><code>resource_order</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Resource order that this power resource belongs to.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Processor  {#Processor data-text="Processor"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=230)*

<p>Represents a Processor declaration.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Processor.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Processor.pblk_address">
            <td><code>pblk_address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Processor.pblk_length">
            <td><code>pblk_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TableInfo  {#TableInfo data-text="TableInfo"}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=13)*

<p>Metadata about an ACPI table entry.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TableInfo.name">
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



## **ENUMS**

### EvaluateObjectMode [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EvaluateObjectMode}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=213)*

<p>Type that should be returned by |Device.EvaluateObject|.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EvaluateObjectMode.PLAIN_OBJECT">
            <td><code>PLAIN_OBJECT</code></td>
            <td><code>0</code></td>
            <td><p>Return an Object.</p>

</td>
        </tr><tr id="EvaluateObjectMode.PARSE_RESOURCES">
            <td><code>PARSE_RESOURCES</code></td>
            <td><code>1</code></td>
            <td><p>Treat the returned buffer as a resource template. Parse it and return
any resources that are found.</p>

</td>
        </tr></table>

### ObjectType [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ObjectType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=11)*

<p>ACPI Object Types.
See ACPI spec v6.4, 19.6.96 - ObjectType (Get Object Type).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ObjectType.ANY">
            <td><code>ANY</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.INTEGER">
            <td><code>INTEGER</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.STRING">
            <td><code>STRING</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.BUFFER">
            <td><code>BUFFER</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.PACKAGE">
            <td><code>PACKAGE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.FIELD_UNIT">
            <td><code>FIELD_UNIT</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.DEVICE">
            <td><code>DEVICE</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.EVENT">
            <td><code>EVENT</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.METHOD">
            <td><code>METHOD</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.MUTEX">
            <td><code>MUTEX</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.OPERATION_REGION">
            <td><code>OPERATION_REGION</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.POWER_RESOURCE">
            <td><code>POWER_RESOURCE</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.THERMAL_ZONE">
            <td><code>THERMAL_ZONE</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.BUFFER_FIELD">
            <td><code>BUFFER_FIELD</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.DEBUG_OBJECT">
            <td><code>DEBUG_OBJECT</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr></table>

### Status [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Status}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=32)*

<p>ACPI status codes.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Status.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td><p>Success.</p>

</td>
        </tr><tr id="Status.ERROR">
            <td><code>ERROR</code></td>
            <td><code>1</code></td>
            <td><p>Unknown error occurred.</p>

</td>
        </tr><tr id="Status.NO_ACPI_TABLES">
            <td><code>NO_ACPI_TABLES</code></td>
            <td><code>2</code></td>
            <td><p>Couldn't find ACPI tables.</p>

</td>
        </tr><tr id="Status.NO_NAMESPACE">
            <td><code>NO_NAMESPACE</code></td>
            <td><code>3</code></td>
            <td><p>No namespace loaded.</p>

</td>
        </tr><tr id="Status.NO_MEMORY">
            <td><code>NO_MEMORY</code></td>
            <td><code>4</code></td>
            <td><p>Ran out of memory.</p>

</td>
        </tr><tr id="Status.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>5</code></td>
            <td><p>Requested entity not found.</p>

</td>
        </tr><tr id="Status.NOT_EXIST">
            <td><code>NOT_EXIST</code></td>
            <td><code>6</code></td>
            <td><p>Required entity does not exist.</p>

</td>
        </tr><tr id="Status.ALREADY_EXISTS">
            <td><code>ALREADY_EXISTS</code></td>
            <td><code>7</code></td>
            <td><p>Entity already exists.</p>

</td>
        </tr><tr id="Status.TYPE">
            <td><code>TYPE</code></td>
            <td><code>8</code></td>
            <td><p>Incorrect object type.</p>

</td>
        </tr><tr id="Status.NULL_OBJECT">
            <td><code>NULL_OBJECT</code></td>
            <td><code>9</code></td>
            <td><p>Required object is missing.</p>

</td>
        </tr><tr id="Status.NULL_ENTRY">
            <td><code>NULL_ENTRY</code></td>
            <td><code>10</code></td>
            <td><p>Requested object does not exist.</p>

</td>
        </tr><tr id="Status.BUFFER_OVERFLOW">
            <td><code>BUFFER_OVERFLOW</code></td>
            <td><code>11</code></td>
            <td><p>Provided buffer was too small.</p>

</td>
        </tr><tr id="Status.STACK_OVERFLOW">
            <td><code>STACK_OVERFLOW</code></td>
            <td><code>12</code></td>
            <td><p>Internal stack overflow.</p>

</td>
        </tr><tr id="Status.STACK_UNDERFLOW">
            <td><code>STACK_UNDERFLOW</code></td>
            <td><code>13</code></td>
            <td><p>Internal stack underflow.</p>

</td>
        </tr><tr id="Status.NOT_IMPLEMENTED">
            <td><code>NOT_IMPLEMENTED</code></td>
            <td><code>14</code></td>
            <td><p>Not implemented.</p>

</td>
        </tr><tr id="Status.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>15</code></td>
            <td><p>Not supported.</p>

</td>
        </tr><tr id="Status.LIMIT">
            <td><code>LIMIT</code></td>
            <td><code>16</code></td>
            <td><p>A predefined limit was exceeded.</p>

</td>
        </tr><tr id="Status.TIME">
            <td><code>TIME</code></td>
            <td><code>17</code></td>
            <td><p>A timeout expired.</p>

</td>
        </tr><tr id="Status.ACQUIRE_DEADLOCK">
            <td><code>ACQUIRE_DEADLOCK</code></td>
            <td><code>18</code></td>
            <td><p>A mutex was acquired in improper order.</p>

</td>
        </tr><tr id="Status.RELEASE_DEADLOCK">
            <td><code>RELEASE_DEADLOCK</code></td>
            <td><code>19</code></td>
            <td><p>A mutex was released in improper order.</p>

</td>
        </tr><tr id="Status.NOT_ACQUIRED">
            <td><code>NOT_ACQUIRED</code></td>
            <td><code>20</code></td>
            <td><p>Attempted to release a mutex without acquiring it.</p>

</td>
        </tr><tr id="Status.ALREADY_ACQUIRED">
            <td><code>ALREADY_ACQUIRED</code></td>
            <td><code>21</code></td>
            <td><p>Attempted to acquire a mutex twice.</p>

</td>
        </tr><tr id="Status.NO_HARDWARE_RESPONSE">
            <td><code>NO_HARDWARE_RESPONSE</code></td>
            <td><code>22</code></td>
            <td><p>Hardware did not respond to an I/O operation.</p>

</td>
        </tr><tr id="Status.NO_GLOBAL_LOCK">
            <td><code>NO_GLOBAL_LOCK</code></td>
            <td><code>23</code></td>
            <td><p>There is no global lock.</p>

</td>
        </tr><tr id="Status.ABORT_METHOD">
            <td><code>ABORT_METHOD</code></td>
            <td><code>24</code></td>
            <td><p>A control method was aborted.</p>

</td>
        </tr><tr id="Status.SAME_HANDLER">
            <td><code>SAME_HANDLER</code></td>
            <td><code>25</code></td>
            <td><p>Attempt was made to install a handler that is already installed.</p>

</td>
        </tr><tr id="Status.NO_HANDLER">
            <td><code>NO_HANDLER</code></td>
            <td><code>26</code></td>
            <td><p>A handler for this operation is not installed.</p>

</td>
        </tr><tr id="Status.OWNER_ID_LIMIT">
            <td><code>OWNER_ID_LIMIT</code></td>
            <td><code>27</code></td>
            <td><p>There are no more Owner IDs available for ACPI tables or control methods.</p>

</td>
        </tr><tr id="Status.NOT_CONFIGURED">
            <td><code>NOT_CONFIGURED</code></td>
            <td><code>28</code></td>
            <td><p>The interface is not part of the current subsystem configuration.</p>

</td>
        </tr><tr id="Status.ACCESS">
            <td><code>ACCESS</code></td>
            <td><code>29</code></td>
            <td><p>Permission denied for the requested operation.</p>

</td>
        </tr><tr id="Status.IO_ERROR">
            <td><code>IO_ERROR</code></td>
            <td><code>30</code></td>
            <td><p>An I/O error occurred.</p>

</td>
        </tr><tr id="Status.NUMERIC_OVERFLOW">
            <td><code>NUMERIC_OVERFLOW</code></td>
            <td><code>31</code></td>
            <td><p>Overflow during string-to-integer conversion.</p>

</td>
        </tr><tr id="Status.HEX_OVERFLOW">
            <td><code>HEX_OVERFLOW</code></td>
            <td><code>32</code></td>
            <td><p>Overflow during ASCII hex-to-binary conversion.</p>

</td>
        </tr><tr id="Status.DECIMAL_OVERFLOW">
            <td><code>DECIMAL_OVERFLOW</code></td>
            <td><code>33</code></td>
            <td><p>Overflow during ASCII decimal-to-binary conversion.</p>

</td>
        </tr><tr id="Status.OCTAL_OVERFLOW">
            <td><code>OCTAL_OVERFLOW</code></td>
            <td><code>34</code></td>
            <td><p>Overflow during ASCII octal-to-binary conversion.</p>

</td>
        </tr><tr id="Status.END_OF_TABLE">
            <td><code>END_OF_TABLE</code></td>
            <td><code>35</code></td>
            <td><p>Reached the end of the table.</p>

</td>
        </tr><tr id="Status.BAD_PARAMETER">
            <td><code>BAD_PARAMETER</code></td>
            <td><code>4097</code></td>
            <td><p>Invalid paramter supplied.</p>

</td>
        </tr><tr id="Status.BAD_CHARACTER">
            <td><code>BAD_CHARACTER</code></td>
            <td><code>4098</code></td>
            <td><p>Invalid character in a name.</p>

</td>
        </tr><tr id="Status.BAD_PATHNAME">
            <td><code>BAD_PATHNAME</code></td>
            <td><code>4099</code></td>
            <td><p>Invalid character in a pathname.</p>

</td>
        </tr><tr id="Status.BAD_DATA">
            <td><code>BAD_DATA</code></td>
            <td><code>4100</code></td>
            <td><p>Package or buffer contained incorrect data.</p>

</td>
        </tr><tr id="Status.BAD_HEX_CONSTANT">
            <td><code>BAD_HEX_CONSTANT</code></td>
            <td><code>4101</code></td>
            <td><p>Invalid character in a hex constant.</p>

</td>
        </tr><tr id="Status.BAD_OCTAL_CONSTANT">
            <td><code>BAD_OCTAL_CONSTANT</code></td>
            <td><code>4102</code></td>
            <td><p>Invalid character in an octal constant.</p>

</td>
        </tr><tr id="Status.BAD_DECIMAL_CONSTANT">
            <td><code>BAD_DECIMAL_CONSTANT</code></td>
            <td><code>4103</code></td>
            <td><p>Invalid character in a decimal constant.</p>

</td>
        </tr><tr id="Status.MISSING_ARGUMENTS">
            <td><code>MISSING_ARGUMENTS</code></td>
            <td><code>4104</code></td>
            <td><p>Too few arguments passed to a method.</p>

</td>
        </tr><tr id="Status.BAD_ADDRESS">
            <td><code>BAD_ADDRESS</code></td>
            <td><code>4105</code></td>
            <td><p>Illegal null I/O addres.</p>

</td>
        </tr><tr id="Status.BAD_TABLE_SIGNATURE">
            <td><code>BAD_TABLE_SIGNATURE</code></td>
            <td><code>8193</code></td>
            <td><p>Bad ACPI table signature.</p>

</td>
        </tr><tr id="Status.BAD_TABLE_HEADER">
            <td><code>BAD_TABLE_HEADER</code></td>
            <td><code>8194</code></td>
            <td><p>Invalid field in ACPI table header.</p>

</td>
        </tr><tr id="Status.BAD_TABLE_CHECKSUM">
            <td><code>BAD_TABLE_CHECKSUM</code></td>
            <td><code>8195</code></td>
            <td><p>ACPI table checksum is incorrect.</p>

</td>
        </tr><tr id="Status.BAD_TABLE_VALUE">
            <td><code>BAD_TABLE_VALUE</code></td>
            <td><code>8196</code></td>
            <td><p>Invalid value found in an ACPI table.</p>

</td>
        </tr><tr id="Status.INVALID_TABLE_LENGTH">
            <td><code>INVALID_TABLE_LENGTH</code></td>
            <td><code>8197</code></td>
            <td><p>The FADT or FACS has an improper length.</p>

</td>
        </tr><tr id="Status.AML_BAD_OPCODE">
            <td><code>AML_BAD_OPCODE</code></td>
            <td><code>12289</code></td>
            <td><p>Invalid AML opcode.</p>

</td>
        </tr><tr id="Status.AML_NO_OPERAND">
            <td><code>AML_NO_OPERAND</code></td>
            <td><code>12290</code></td>
            <td><p>Missing operand.</p>

</td>
        </tr><tr id="Status.AML_OPERAND_TYPE">
            <td><code>AML_OPERAND_TYPE</code></td>
            <td><code>12291</code></td>
            <td><p>Operand has incorrect type.</p>

</td>
        </tr><tr id="Status.AML_OPERAND_VALUE">
            <td><code>AML_OPERAND_VALUE</code></td>
            <td><code>12292</code></td>
            <td><p>Operand has inappropriate or invalid value.</p>

</td>
        </tr><tr id="Status.AML_UNINITIALIZED_LOCAL">
            <td><code>AML_UNINITIALIZED_LOCAL</code></td>
            <td><code>12293</code></td>
            <td><p>Method tried to use uninitialized local variable.</p>

</td>
        </tr><tr id="Status.AML_UNINITIALIZED_ARG">
            <td><code>AML_UNINITIALIZED_ARG</code></td>
            <td><code>12294</code></td>
            <td><p>Method tried to use uninitialized argument.</p>

</td>
        </tr><tr id="Status.AML_UNINITIALIZED_ELEMENT">
            <td><code>AML_UNINITIALIZED_ELEMENT</code></td>
            <td><code>12295</code></td>
            <td><p>Method tried to use an empty package element.</p>

</td>
        </tr><tr id="Status.AML_NUMERIC_OVERFLOW">
            <td><code>AML_NUMERIC_OVERFLOW</code></td>
            <td><code>12296</code></td>
            <td><p>Overflow during numeric conversion.</p>

</td>
        </tr><tr id="Status.AML_REGION_LIMIT">
            <td><code>AML_REGION_LIMIT</code></td>
            <td><code>12297</code></td>
            <td><p>Tried to access beyond the end of an Operation Region.</p>

</td>
        </tr><tr id="Status.AML_BUFFER_LIMIT">
            <td><code>AML_BUFFER_LIMIT</code></td>
            <td><code>12298</code></td>
            <td><p>Tried to access beyond the end of a buffer.</p>

</td>
        </tr><tr id="Status.AML_PACKAGE_LIMIT">
            <td><code>AML_PACKAGE_LIMIT</code></td>
            <td><code>12299</code></td>
            <td><p>Tried to access beyond the end of a package.</p>

</td>
        </tr><tr id="Status.AML_DIVIDE_BY_ZERO">
            <td><code>AML_DIVIDE_BY_ZERO</code></td>
            <td><code>12300</code></td>
            <td><p>Tried to divide by zero.</p>

</td>
        </tr><tr id="Status.AML_BAD_NAME">
            <td><code>AML_BAD_NAME</code></td>
            <td><code>12301</code></td>
            <td><p>ACPI name contains invalid characters.</p>

</td>
        </tr><tr id="Status.AML_NAME_NOT_FOUND">
            <td><code>AML_NAME_NOT_FOUND</code></td>
            <td><code>12302</code></td>
            <td><p>Couldn't resolve a reference.</p>

</td>
        </tr><tr id="Status.AML_INTERNAL">
            <td><code>AML_INTERNAL</code></td>
            <td><code>12303</code></td>
            <td><p>Internal error within the AML interpreter.</p>

</td>
        </tr><tr id="Status.AML_INVALID_SPACE_ID">
            <td><code>AML_INVALID_SPACE_ID</code></td>
            <td><code>12304</code></td>
            <td><p>Operation Region SpaceID is invalid.</p>

</td>
        </tr><tr id="Status.AML_STRING_LIMIT">
            <td><code>AML_STRING_LIMIT</code></td>
            <td><code>12305</code></td>
            <td><p>String is longer than 200 characters.</p>

</td>
        </tr><tr id="Status.AML_NO_RETURN_VALUE">
            <td><code>AML_NO_RETURN_VALUE</code></td>
            <td><code>12306</code></td>
            <td><p>Method did not return a required value.</p>

</td>
        </tr><tr id="Status.AML_METHOD_LIMIT">
            <td><code>AML_METHOD_LIMIT</code></td>
            <td><code>12307</code></td>
            <td><p>Method reached maximum reentrancy limit.</p>

</td>
        </tr><tr id="Status.AML_NOT_OWNER">
            <td><code>AML_NOT_OWNER</code></td>
            <td><code>12308</code></td>
            <td><p>A thread tried to release a mutex it doesn't own.</p>

</td>
        </tr><tr id="Status.AML_MUTEX_ORDER">
            <td><code>AML_MUTEX_ORDER</code></td>
            <td><code>12309</code></td>
            <td><p>Mutex SyncLevel release mismatch.</p>

</td>
        </tr><tr id="Status.AML_MUTEX_NOT_ACQUIRED">
            <td><code>AML_MUTEX_NOT_ACQUIRED</code></td>
            <td><code>12310</code></td>
            <td><p>Attempt to release mutex that was not previously acquired.</p>

</td>
        </tr><tr id="Status.AML_INVALID_RESOURCE_TYPE">
            <td><code>AML_INVALID_RESOURCE_TYPE</code></td>
            <td><code>12311</code></td>
            <td><p>Invalid resource type in resource list.</p>

</td>
        </tr><tr id="Status.AML_INVALID_INDEX">
            <td><code>AML_INVALID_INDEX</code></td>
            <td><code>12312</code></td>
            <td><p>Invalid Argx/Localx (x too large).</p>

</td>
        </tr><tr id="Status.AML_REGISTER_LIMIT">
            <td><code>AML_REGISTER_LIMIT</code></td>
            <td><code>12313</code></td>
            <td><p>Bank value or Index value beyond the range of a register.</p>

</td>
        </tr><tr id="Status.AML_NO_WHILE">
            <td><code>AML_NO_WHILE</code></td>
            <td><code>12314</code></td>
            <td><p>Break or Continue without a While.</p>

</td>
        </tr><tr id="Status.AML_ALIGNMENT">
            <td><code>AML_ALIGNMENT</code></td>
            <td><code>12315</code></td>
            <td><p>Unaligned memory transfer on platform that doesn't support this.</p>

</td>
        </tr><tr id="Status.AML_NO_RESOURCE_END_TAG">
            <td><code>AML_NO_RESOURCE_END_TAG</code></td>
            <td><code>12316</code></td>
            <td><p>No End Tag in a resource list.</p>

</td>
        </tr><tr id="Status.AML_BAD_RESOURCE_VALUE">
            <td><code>AML_BAD_RESOURCE_VALUE</code></td>
            <td><code>12317</code></td>
            <td><p>Invalid value in a resource.</p>

</td>
        </tr><tr id="Status.AML_CIRCULAR_REFERENCE">
            <td><code>AML_CIRCULAR_REFERENCE</code></td>
            <td><code>12318</code></td>
            <td><p>Two references refer to each other.</p>

</td>
        </tr><tr id="Status.AML_BAD_RESOURCE_LENGTH">
            <td><code>AML_BAD_RESOURCE_LENGTH</code></td>
            <td><code>12319</code></td>
            <td><p>The length of a resource descriptor in the AML is incorrect.</p>

</td>
        </tr><tr id="Status.AML_ILLEGAL_ADDRESS">
            <td><code>AML_ILLEGAL_ADDRESS</code></td>
            <td><code>12320</code></td>
            <td><p>A memory, I/O, or PCI configuration address is invalid.</p>

</td>
        </tr><tr id="Status.AML_LOOP_TIMEOUT">
            <td><code>AML_LOOP_TIMEOUT</code></td>
            <td><code>12321</code></td>
            <td><p>An AML While loop exceeded the maximum execution time.</p>

</td>
        </tr><tr id="Status.AML_UNINITIALIZED_NODE">
            <td><code>AML_UNINITIALIZED_NODE</code></td>
            <td><code>12322</code></td>
            <td><p>A namespace node is uninitialized or unresolved.</p>

</td>
        </tr><tr id="Status.AML_TARGET_TYPE">
            <td><code>AML_TARGET_TYPE</code></td>
            <td><code>12323</code></td>
            <td><p>A target operand of an incorrect type was encountered.</p>

</td>
        </tr><tr id="Status.AML_PROTOCOL">
            <td><code>AML_PROTOCOL</code></td>
            <td><code>12324</code></td>
            <td><p>Violation of a fixed ACPI protocol.</p>

</td>
        </tr><tr id="Status.AML_BUFFER_LENGTH">
            <td><code>AML_BUFFER_LENGTH</code></td>
            <td><code>12325</code></td>
            <td><p>The length of the buffer is invalid/incorrect.</p>

</td>
        </tr></table>





## **UNIONS**

### Acpi_ListTableEntries_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Acpi_ListTableEntries_Result data-text="Acpi_ListTableEntries_Result"}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=26)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Acpi_ListTableEntries_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Acpi_ListTableEntries_Response'>Acpi_ListTableEntries_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Acpi_ListTableEntries_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Acpi_ReadNamedTable_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Acpi_ReadNamedTable_Result data-text="Acpi_ReadNamedTable_Result"}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=43)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Acpi_ReadNamedTable_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Acpi_ReadNamedTable_Response'>Acpi_ReadNamedTable_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Acpi_ReadNamedTable_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_EvaluateObject_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_EvaluateObject_Result data-text="Device_EvaluateObject_Result"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=324)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_EvaluateObject_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_EvaluateObject_Response'>Device_EvaluateObject_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_EvaluateObject_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetBusId_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetBusId_Result data-text="Device_GetBusId_Result"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=289)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetBusId_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetBusId_Response'>Device_GetBusId_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetBusId_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetMmio_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetMmio_Result data-text="Device_GetMmio_Result"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=310)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetMmio_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetMmio_Response'>Device_GetMmio_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetMmio_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetPio_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetPio_Result data-text="Device_GetPio_Result"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=303)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_GetPio_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetPio_Response'>Device_GetPio_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetPio_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_InstallNotifyHandler_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_InstallNotifyHandler_Result data-text="Device_InstallNotifyHandler_Result"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=336)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_InstallNotifyHandler_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_InstallNotifyHandler_Response'>Device_InstallNotifyHandler_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_InstallNotifyHandler_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_MapInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_MapInterrupt_Result data-text="Device_MapInterrupt_Result"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=296)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_MapInterrupt_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_MapInterrupt_Response'>Device_MapInterrupt_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_MapInterrupt_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### EncodedObject [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EncodedObject data-text="EncodedObject"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=274)*

<p>Result of evaluating an object, returned by Device.EvaluateObject().</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="EncodedObject.object">
            <td>1</td>
            <td><code>object</code></td>
            <td>
                <code><a class='link' href='#Object'>Object</a></code>
            </td>
            <td><p>Always returned for EvaluateObjectMode.PLAIN_OBJECT.</p>

</td>
        </tr><tr id="EncodedObject.resources">
            <td>2</td>
            <td><code>resources</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Resource'>Resource</a>&gt;</code>
            </td>
            <td><p>Always returned for EvaluateObjectMode.PARSE_RESOURCES.</p>

</td>
        </tr></table>

### Object [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Object data-text="Object"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=253)*

<p>Represents an object passed to or returned by
fuchsia.hardware.acpi/Device.EvaluateMethod().</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Object.integer_val">
            <td>1</td>
            <td><code>integer_val</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr><tr id="Object.string_val">
            <td>2</td>
            <td><code>string_val</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="Object.buffer_val">
            <td>3</td>
            <td><code>buffer_val</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="Object.package_val">
            <td>4</td>
            <td><code>package_val</code></td>
            <td>
                <code><a class='link' href='#ObjectList'>ObjectList</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Object.reference_val">
            <td>5</td>
            <td><code>reference_val</code></td>
            <td>
                <code><a class='link' href='#Handle'>Handle</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Object.processor_val">
            <td>6</td>
            <td><code>processor_val</code></td>
            <td>
                <code><a class='link' href='#Processor'>Processor</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Object.power_resource_val">
            <td>7</td>
            <td><code>power_resource_val</code></td>
            <td>
                <code><a class='link' href='#PowerResource'>PowerResource</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Resource [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Resource data-text="Resource"}
*Defined in [fuchsia.hardware.acpi/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=264)*

<p>Represents a resource.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Resource.mmio">
            <td>1</td>
            <td><code>mmio</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
            </td>
            <td><p>A region of physical memory.</p>

</td>
        </tr><tr id="Resource.irq">
            <td>2</td>
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td><p>An interrupt.</p>

</td>
        </tr><tr id="Resource.pio">
            <td>3</td>
            <td><code>pio</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
            <td><p>An I/O port.</p>

</td>
        </tr></table>



## **BITS**

### NotificationMode [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#NotificationMode}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.acpi/notification.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/notification.fidl;l=7)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="NotificationMode.SYSTEM">
            <td>SYSTEM</td>
            <td>1</td>
            <td><p>Receive notifications with values 0x00-0x7f.</p>

</td>
        </tr><tr id="NotificationMode.DEVICE">
            <td>DEVICE</td>
            <td>2</td>
            <td><p>Receive notifications with values 0x80-0xff.</p>

</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ACPI_TABLE_ENTRIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=7">MAX_ACPI_TABLE_ENTRIES</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_METHOD_ARG">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/device.fidl;l=283">MAX_METHOD_ARG</a></td>
            <td>
                    <code>7</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of arguments that can be passed to a method.
ACPI Spec 6.4, Section 19.6.84 &quot;Method (Declare Control Method)&quot;.</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AcpiTableSignature">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=10">AcpiTableSignature</a></td>
            <td>
                <code>array</code>[<code>4</code>]</td>
            <td><p>An ACPI table name signature. This consists of four ASCII characters.</p>

</td>
        </tr></table>

