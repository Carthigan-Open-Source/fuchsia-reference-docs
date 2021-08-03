<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.rpmb



## **PROTOCOLS**

## Rpmb {#Rpmb}
*Defined in [fuchsia.hardware.rpmb/rpmb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.rpmb/rpmb.fidl;l=10)*



### ConnectServer {#Rpmb.ConnectServer}

<p>Tells the RPMB driver to start listening for fuchsia.hardware.rpmb messages on server.
See sdk/fidl/fuchsia.hardware.rpmb/rpmb.fidl.</p>


#### Request {#Rpmb.ConnectServer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Rpmb.ConnectServer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Rpmb {#Rpmb}
*Defined in [fuchsia.hardware.rpmb/rpmb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rpmb/rpmb.fidl;l=47)*



### GetDeviceInfo {#Rpmb.GetDeviceInfo}



#### Request {#Rpmb.GetDeviceInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Rpmb.GetDeviceInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#DeviceInfo'>DeviceInfo</a></code>
            </td>
        </tr></table>

### Request {#Rpmb.Request}



#### Request {#Rpmb.Request_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#Request'>Request</a></code>
            </td>
        </tr></table>


#### Response {#Rpmb.Request_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Rpmb_Request_Result'>Rpmb_Request_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### EmmcDeviceInfo  {#EmmcDeviceInfo data-text="EmmcDeviceInfo"}
*Defined in [fuchsia.hardware.rpmb/rpmb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rpmb/rpmb.fidl;l=16)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EmmcDeviceInfo.cid">
            <td><code>cid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td><p>The device's CID register.</p>

</td>
            <td>No default</td>
        </tr><tr id="EmmcDeviceInfo.rpmb_size">
            <td><code>rpmb_size</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>RPMB_SIZE_MULT from the device's EXT_CSD register.</p>

</td>
            <td>No default</td>
        </tr><tr id="EmmcDeviceInfo.reliable_write_sector_count">
            <td><code>reliable_write_sector_count</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>REL_WR_SEC_C from the device's EXT_CSD register.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Request [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Request data-text="Request"}
*Defined in [fuchsia.hardware.rpmb/rpmb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rpmb/rpmb.fidl;l=37)*

<p>Represents an RPMB operation, which consists of sending one or more frames then receiving zero
or more frames. The tx_frames and rx_frames VMOs will be transferred to the protocol
implementation, so clients should keep duplicates of them if access is needed after the call to
Request().
The request will be aborted as soon as an error is encountered, meaning the read operation will
not be performed if the write operation failed. Invalid parameters passed through tx_frames or
rx_frames will cause an error to be returned immediately, without either operation having been
performed.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Request.tx_frames">
            <td><code>tx_frames</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
            </td>
            <td><p>May not be null as all operations involve sending at least one frame. tx_frames.size must be
a multiple of and at least FRAME_SIZE.</p>

</td>
            <td>No default</td>
        </tr><tr id="Request.rx_frames">
            <td><code>rx_frames</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a>?</code>
            </td>
            <td><p>May be null if no frames need to be received. rx_frames.size must be a multiple of
FRAME_SIZE if rx_frames is not null.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Rpmb_Request_Response  {#Rpmb_Request_Response data-text="Rpmb_Request_Response"}
*Defined in [fuchsia.hardware.rpmb/rpmb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rpmb/rpmb.fidl;l=53)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### DeviceInfo [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DeviceInfo data-text="DeviceInfo"}
*Defined in [fuchsia.hardware.rpmb/rpmb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rpmb/rpmb.fidl;l=25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceInfo.emmc_info">
            <td><code>emmc_info</code></td>
            <td>
                <code><a class='link' href='#EmmcDeviceInfo'>EmmcDeviceInfo</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Rpmb_Request_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Rpmb_Request_Result data-text="Rpmb_Request_Result"}
*Defined in [fuchsia.hardware.rpmb/rpmb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rpmb/rpmb.fidl;l=53)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Rpmb_Request_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Rpmb_Request_Response'>Rpmb_Request_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Rpmb_Request_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="FRAME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rpmb/rpmb.fidl;l=14">FRAME_SIZE</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The RPMB frame size in bytes.</p>

</td>
        </tr>
    
</table>



