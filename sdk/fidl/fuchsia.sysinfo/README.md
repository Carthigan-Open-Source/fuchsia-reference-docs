[TOC]

# fuchsia.sysinfo


## **PROTOCOLS**

## SysInfo {#SysInfo}
*Defined in [fuchsia.sysinfo/sysinfo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.sysinfo/sysinfo.fidl#24)*


### GetBoardName {#fuchsia.sysinfo/SysInfo.GetBoardName}

<p>Return the board name for the platform we are running on.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>

### GetBoardRevision {#fuchsia.sysinfo/SysInfo.GetBoardRevision}

<p>Return the board revision for the board we are running on.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>revision</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetBootloaderVendor {#fuchsia.sysinfo/SysInfo.GetBootloaderVendor}

<p>Return the bootloader vendor for the platform we are running on.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>vendor</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>

### GetHypervisorResource {#fuchsia.sysinfo/SysInfo.GetHypervisorResource}

<p>Return the hypervisor resource (with only ZX_RIGHT_TRANSFER).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>resource</code></td>
            <td>
                <code>handle&lt;resource&gt;?</code>
            </td>
        </tr></table>

### GetInterruptControllerInfo {#fuchsia.sysinfo/SysInfo.GetInterruptControllerInfo}

<p>Return interrupt controller information.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#InterruptControllerInfo'>InterruptControllerInfo</a>?</code>
            </td>
        </tr></table>



## **STRUCTS**

### InterruptControllerInfo {#InterruptControllerInfo}
*Defined in [fuchsia.sysinfo/sysinfo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.sysinfo/sysinfo.fidl#19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InterruptControllerInfo.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#InterruptControllerType'>InterruptControllerType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### InterruptControllerType {#InterruptControllerType}
Type: <code>uint32</code>

*Defined in [fuchsia.sysinfo/sysinfo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.sysinfo/sysinfo.fidl#12)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InterruptControllerType.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="InterruptControllerType.APIC">
            <td><code>APIC</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="InterruptControllerType.GIC_V2">
            <td><code>GIC_V2</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="InterruptControllerType.GIC_V3">
            <td><code>GIC_V3</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="BOARD_NAME_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.sysinfo/sysinfo.fidl#9">BOARD_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="BOOTLOADER_VENDOR_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.sysinfo/sysinfo.fidl#10">BOOTLOADER_VENDOR_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



