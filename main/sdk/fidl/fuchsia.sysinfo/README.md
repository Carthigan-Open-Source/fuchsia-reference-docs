<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.sysinfo

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## SysInfo {#SysInfo}
*Defined in [fuchsia.sysinfo/sysinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysinfo/sysinfo.fidl;l=28)*


### GetBoardName {#SysInfo.GetBoardName}

<p>Return the board name for the platform we are running on.</p>



#### Request {#SysInfo.GetBoardName_Request}

&lt;EMPTY&gt;


#### Response {#SysInfo.GetBoardName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:32?</code>
            </td>
        </tr>
</table>

### GetBoardRevision {#SysInfo.GetBoardRevision}

<p>Return the board revision for the board we are running on.</p>



#### Request {#SysInfo.GetBoardRevision_Request}

&lt;EMPTY&gt;


#### Response {#SysInfo.GetBoardRevision_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>revision</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>

### GetBootloaderVendor {#SysInfo.GetBootloaderVendor}

<p>Return the bootloader vendor for the platform we are running on.</p>



#### Request {#SysInfo.GetBootloaderVendor_Request}

&lt;EMPTY&gt;


#### Response {#SysInfo.GetBootloaderVendor_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>vendor</code></td>
            <td>
                <code>string:32?</code>
            </td>
        </tr>
</table>

### GetInterruptControllerInfo {#SysInfo.GetInterruptControllerInfo}

<p>Return interrupt controller information.</p>



#### Request {#SysInfo.GetInterruptControllerInfo_Request}

&lt;EMPTY&gt;


#### Response {#SysInfo.GetInterruptControllerInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#InterruptControllerInfo'>InterruptControllerInfo</a>?</code>
            </td>
        </tr>
</table>

### GetSerialNumber {#SysInfo.GetSerialNumber}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#SysInfo.GetSerialNumber_Request}

&lt;EMPTY&gt;


#### Response {#SysInfo.GetSerialNumber_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SysInfo_GetSerialNumber_Result'>SysInfo_GetSerialNumber_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### InterruptControllerInfo  {#InterruptControllerInfo data-text="InterruptControllerInfo"}
*Defined in [fuchsia.sysinfo/sysinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysinfo/sysinfo.fidl;l=23)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InterruptControllerInfo.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#InterruptControllerType'>InterruptControllerType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SysInfo_GetSerialNumber_Response  {#SysInfo_GetSerialNumber_Response data-text="SysInfo_GetSerialNumber_Response"}
*Defined in [fuchsia.sysinfo/sysinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysinfo/sysinfo.fidl;l=54)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SysInfo_GetSerialNumber_Response.serial">
            <td><code>serial</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### InterruptControllerType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#InterruptControllerType data-text="InterruptControllerType"}
Type: <code>uint32</code>

*Defined in [fuchsia.sysinfo/sysinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysinfo/sysinfo.fidl;l=14)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="InterruptControllerType.UNKNOWN">
<td><h3 id="InterruptControllerType.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="InterruptControllerType.APIC">
<td><h3 id="InterruptControllerType.APIC" class="add-link hide-from-toc">APIC</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="InterruptControllerType.GIC_V2">
<td><h3 id="InterruptControllerType.GIC_V2" class="add-link hide-from-toc">GIC_V2</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="InterruptControllerType.GIC_V3">
<td><h3 id="InterruptControllerType.GIC_V3" class="add-link hide-from-toc">GIC_V3</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="InterruptControllerType.PLIC">
<td><h3 id="InterruptControllerType.PLIC" class="add-link hide-from-toc">PLIC</h3></td>
            <td><code>4</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>
</td>
        </tr>
</table>



## **UNIONS**

### SysInfo_GetSerialNumber_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SysInfo_GetSerialNumber_Result data-text="SysInfo_GetSerialNumber_Result"}
*Defined in [fuchsia.sysinfo/sysinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysinfo/sysinfo.fidl;l=54)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SysInfo_GetSerialNumber_Result.response">
<td><h3 id="SysInfo_GetSerialNumber_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SysInfo_GetSerialNumber_Response'>SysInfo_GetSerialNumber_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SysInfo_GetSerialNumber_Result.err">
<td><h3 id="SysInfo_GetSerialNumber_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="BOARD_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysinfo/sysinfo.fidl;l=9">BOARD_NAME_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="BOOTLOADER_VENDOR_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysinfo/sysinfo.fidl;l=10">BOOTLOADER_VENDOR_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="SERIAL_NUMBER_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysinfo/sysinfo.fidl;l=12">SERIAL_NUMBER_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.sysinfo/sysinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysinfo/sysinfo.fidl;l=59)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysinfo/sysinfo.fidl;l=60">device</a></td>
            <td>
                <code>fuchsia.sysinfo/SysInfo</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
