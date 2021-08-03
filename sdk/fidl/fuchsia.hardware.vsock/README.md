<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.vsock



## **PROTOCOLS**

## Callbacks {#Callbacks}
*Defined in [fuchsia.hardware.vsock/vsock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vsock/vsock.fidl;l=21)*



### Request {#Callbacks.Request}



#### Request {#Callbacks.Request_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#Addr'>Addr</a></code>
            </td>
        </tr></table>



### Response {#Callbacks.Response}



#### Request {#Callbacks.Response_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#Addr'>Addr</a></code>
            </td>
        </tr></table>



### Rst {#Callbacks.Rst}



#### Request {#Callbacks.Rst_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#Addr'>Addr</a></code>
            </td>
        </tr></table>



### SendVmoComplete {#Callbacks.SendVmoComplete}



#### Request {#Callbacks.SendVmoComplete_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#Addr'>Addr</a></code>
            </td>
        </tr></table>



### Shutdown {#Callbacks.Shutdown}



#### Request {#Callbacks.Shutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#Addr'>Addr</a></code>
            </td>
        </tr></table>



### TransportReset {#Callbacks.TransportReset}



#### Request {#Callbacks.TransportReset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>new_cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Callbacks.TransportReset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Device {#Device}
*Defined in [fuchsia.hardware.vsock/vsock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vsock/vsock.fidl;l=58)*



### GetCid {#Device.GetCid}



#### Request {#Device.GetCid_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetCid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>local_cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### SendRequest {#Device.SendRequest}



#### Request {#Device.SendRequest_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#Addr'>Addr</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>


#### Response {#Device.SendRequest_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SendResponse {#Device.SendResponse}



#### Request {#Device.SendResponse_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#Addr'>Addr</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>


#### Response {#Device.SendResponse_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SendRst {#Device.SendRst}



#### Request {#Device.SendRst_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#Addr'>Addr</a></code>
            </td>
        </tr></table>


#### Response {#Device.SendRst_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SendShutdown {#Device.SendShutdown}



#### Request {#Device.SendShutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#Addr'>Addr</a></code>
            </td>
        </tr></table>


#### Response {#Device.SendShutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SendVmo {#Device.SendVmo}



#### Request {#Device.SendVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#Addr'>Addr</a></code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>off</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>len</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Device.SendVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Start {#Device.Start}



#### Request {#Device.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cb</code></td>
            <td>
                <code><a class='link' href='#Callbacks'>Callbacks</a></code>
            </td>
        </tr></table>


#### Response {#Device.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Addr  {#Addr data-text="Addr"}
*Defined in [fuchsia.hardware.vsock/vsock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vsock/vsock.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Addr.local_port">
            <td><code>local_port</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Addr.remote_cid">
            <td><code>remote_cid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Addr.remote_port">
            <td><code>remote_port</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













