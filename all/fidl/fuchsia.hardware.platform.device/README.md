<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.platform.device



## **PROTOCOLS**

## PDev {#PDev}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.device/platform-device.fidl;l=43)*



### GetBoardInfo {#PDev.GetBoardInfo}



#### Request {#PDev.GetBoardInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PDev.GetBoardInfo_Response}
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
                <code><a class='link' href='#PdevBoardInfo'>PdevBoardInfo</a></code>
            </td>
        </tr></table>

### GetBti {#PDev.GetBti}



#### Request {#PDev.GetBti_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#PDev.GetBti_Response}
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

### GetDeviceInfo {#PDev.GetDeviceInfo}



#### Request {#PDev.GetDeviceInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PDev.GetDeviceInfo_Response}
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
                <code><a class='link' href='#PdevDeviceInfo'>PdevDeviceInfo</a></code>
            </td>
        </tr></table>

### GetInterrupt {#PDev.GetInterrupt}



#### Request {#PDev.GetInterrupt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#PDev.GetInterrupt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
        </tr></table>

### GetMmio {#PDev.GetMmio}



#### Request {#PDev.GetMmio_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#PDev.GetMmio_Response}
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
                <code><a class='link' href='#PdevMmio'>PdevMmio</a></code>
            </td>
        </tr></table>

### GetSmc {#PDev.GetSmc}



#### Request {#PDev.GetSmc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#PDev.GetSmc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>smc</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### PdevBoardInfo  {#PdevBoardInfo data-text="PdevBoardInfo"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.device/platform-device.fidl;l=21)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PdevBoardInfo.vid">
            <td><code>vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Vendor ID for the board.</p>

</td>
            <td>No default</td>
        </tr><tr id="PdevBoardInfo.pid">
            <td><code>pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Product ID for the board.</p>

</td>
            <td>No default</td>
        </tr><tr id="PdevBoardInfo.board_name">
            <td><code>board_name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>Board name from the boot image platform ID record,
(or from the BIOS on x86 platforms).</p>

</td>
            <td>No default</td>
        </tr><tr id="PdevBoardInfo.board_revision">
            <td><code>board_revision</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Board specific revision number.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### PdevDeviceInfo  {#PdevDeviceInfo data-text="PdevDeviceInfo"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.device/platform-device.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PdevDeviceInfo.vid">
            <td><code>vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PdevDeviceInfo.pid">
            <td><code>pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PdevDeviceInfo.did">
            <td><code>did</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PdevDeviceInfo.mmio_count">
            <td><code>mmio_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PdevDeviceInfo.irq_count">
            <td><code>irq_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PdevDeviceInfo.bti_count">
            <td><code>bti_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PdevDeviceInfo.smc_count">
            <td><code>smc_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PdevDeviceInfo.metadata_count">
            <td><code>metadata_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PdevDeviceInfo.reserved">
            <td><code>reserved</code></td>
            <td>
                <code>uint32[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PdevDeviceInfo.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PdevMmio [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PdevMmio data-text="PdevMmio"}
*Defined in [fuchsia.hardware.platform.device/platform-device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.platform.device/platform-device.fidl;l=33)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PdevMmio.offset">
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#off'>off</a></code>
            </td>
            <td><p>Offset from beginning of VMO where the mmio region begins.</p>

</td>
            <td>No default</td>
        </tr><tr id="PdevMmio.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of mmio region.</p>

</td>
            <td>No default</td>
        </tr><tr id="PdevMmio.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













