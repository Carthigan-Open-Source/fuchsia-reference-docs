<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.tee



## **PROTOCOLS**

## DeviceConnector {#DeviceConnector}
*Defined in [fuchsia.hardware.tee/device_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tee/device_connector.fidl;l=10)*

<p>Protocol used by the TEE Manager to proxy requests for TEE access to the driver.</p>


### ConnectToApplication {#DeviceConnector.ConnectToApplication}

<p>Requests an <code>Application</code> connection from the TEE driver while the caller provides a client
channel end to a <code>Provider</code> server that supports the driver on any RPCs.</p>
<p>The sole caller of this should be the TEE Manager.</p>


#### Request {#DeviceConnector.ConnectToApplication_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>application_uuid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tee/'>fuchsia.tee</a>/<a class='link' href='../fuchsia.tee/#Uuid'>Uuid</a></code>
            </td>
        </tr><tr>
            <td><code>service_provider</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tee.manager/'>fuchsia.tee.manager</a>/<a class='link' href='../fuchsia.tee.manager/#Provider'>Provider</a>?</code>
            </td>
        </tr><tr>
            <td><code>application_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.tee/'>fuchsia.tee</a>/<a class='link' href='../fuchsia.tee/#Application'>Application</a>&gt;</code>
            </td>
        </tr></table>



### ConnectToDeviceInfo {#DeviceConnector.ConnectToDeviceInfo}

<p>Requests a <code>DeviceInfo</code> connection to the TEE driver to enumerate device info.</p>
<p>The sole caller of this should be the TEE Manager.</p>


#### Request {#DeviceConnector.ConnectToDeviceInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_info_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.tee/'>fuchsia.tee</a>/<a class='link' href='../fuchsia.tee/#DeviceInfo'>DeviceInfo</a>&gt;</code>
            </td>
        </tr></table>



## Tee {#Tee}
*Defined in [fuchsia.hardware.tee/tee.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.tee/tee.fidl;l=17)*



### ConnectToApplication {#Tee.ConnectToApplication}

<p>Takes the server end of a FIDL connection that'll serve fuchsia.tee.Application for the
given application_uuid.</p>
<p>If the connection fails, |s| will be a failing status and tee_app_request and
service_provider (if valid) will both be closed.</p>
<p>The service_provider can be ZX_HANDLE_INVALID if the connection won't be used for any
requests that'll result in filesystem requests from the TEE.  If not ZX_HANDLE_INVALID, the
service provider will be used in serving filesystem requests from the TEE.</p>


#### Request {#Tee.ConnectToApplication_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>application_uuid</code></td>
            <td>
                <code><a class='link' href='#Uuid'>Uuid</a></code>
            </td>
        </tr><tr>
            <td><code>tee_app_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr><tr>
            <td><code>service_provider</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Tee.ConnectToApplication_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Uuid  {#Uuid data-text="Uuid"}
*Defined in [fuchsia.hardware.tee/tee.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.tee/tee.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Uuid.time_low">
            <td><code>time_low</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Uuid.time_mid">
            <td><code>time_mid</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Uuid.time_hi_and_version">
            <td><code>time_hi_and_version</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Uuid.clock_seq_and_node">
            <td><code>clock_seq_and_node</code></td>
            <td>
                <code>uint8[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













