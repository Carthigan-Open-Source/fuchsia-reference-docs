[TOC]

# fuchsia.hardware.tee


## **PROTOCOLS**

## DeviceConnector {#DeviceConnector}
*Defined in [fuchsia.hardware.tee/device_connector.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.tee/device_connector.fidl#11)*

<p>Protocol used by the TEE Manager to proxy requests for TEE access to the driver.</p>

### ConnectTee {#fuchsia.hardware.tee/DeviceConnector.ConnectTee}

<p>Requests service from the TEE driver while the caller provides a client end to a
Provider server that supports the driver on any RPCs.</p>
<p>The sole caller of this should be the TEE Manager.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>service_provider</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tee.manager/'>fuchsia.tee.manager</a>/<a class='link' href='../fuchsia.tee.manager/#Provider'>Provider</a>?</code>
            </td>
        </tr><tr>
            <td><code>tee_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.tee/'>fuchsia.tee</a>/<a class='link' href='../fuchsia.tee/#Device'>Device</a>&gt;</code>
            </td>
        </tr></table>



### ConnectToApplication {#fuchsia.hardware.tee/DeviceConnector.ConnectToApplication}

<p>Requests an <code>Application</code> connection from the TEE driver while the caller provides a client
channel end to a <code>Provider</code> server that supports the driver on any RPCs.</p>
<p>The sole caller of this should be the TEE Manager.</p>

#### Request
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



### ConnectToDeviceInfo {#fuchsia.hardware.tee/DeviceConnector.ConnectToDeviceInfo}

<p>Requests a <code>DeviceInfo</code> connection to the TEE driver to enumerate device info.</p>
<p>The sole caller of this should be the TEE Manager.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_info_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.tee/'>fuchsia.tee</a>/<a class='link' href='../fuchsia.tee/#DeviceInfo'>DeviceInfo</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**













