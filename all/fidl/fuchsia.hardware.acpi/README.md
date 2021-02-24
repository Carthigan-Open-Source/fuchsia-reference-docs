[TOC]

# fuchsia.hardware.acpi


## **PROTOCOLS**

## Acpi {#Acpi}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=25)*

<p>Defines access to raw system ACPI data.</p>
<p>This interface is intended only for low-level debugging tools.</p>

### ListTableEntries {#fuchsia.hardware.acpi/Acpi.ListTableEntries}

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

### ReadNamedTable {#fuchsia.hardware.acpi/Acpi.ReadNamedTable}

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



## **STRUCTS**

### Acpi_ListTableEntries_Response {#Acpi_ListTableEntries_Response}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=27)*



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
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=39)*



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

### TableInfo {#TableInfo}
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=14)*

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
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=27)*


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
*Defined in [fuchsia.hardware.acpi/acpi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=39)*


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





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ACPI_TABLE_ENTRIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=8">MAX_ACPI_TABLE_ENTRIES</a></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.acpi/acpi.fidl;l=11">AcpiTableSignature</a></td>
            <td>
                <code>array</code>[<code>4</code>]</td>
            <td><p>An ACPI table name signature. This consists of four ASCII characters.</p>
</td>
        </tr></table>

