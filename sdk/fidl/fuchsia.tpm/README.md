<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.tpm



## **PROTOCOLS**

## TpmDevice {#TpmDevice}
*Defined in [fuchsia.tpm/tpm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm/tpm.fidl;l=8)*



### GetDeviceId {#TpmDevice.GetDeviceId}

<p>Get the TPM's device ID, vendor ID, and revision ID.</p>


#### Request {#TpmDevice.GetDeviceId_Request}
&lt;EMPTY&gt;


#### Response {#TpmDevice.GetDeviceId_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TpmDevice_GetDeviceId_Result'>TpmDevice_GetDeviceId_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TpmDevice_GetDeviceId_Response  {#TpmDevice_GetDeviceId_Response data-text="TpmDevice_GetDeviceId_Response"}
*Defined in [fuchsia.tpm/tpm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm/tpm.fidl;l=10)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TpmDevice_GetDeviceId_Response.vendor_id">
            <td><code>vendor_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TpmDevice_GetDeviceId_Response.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TpmDevice_GetDeviceId_Response.revision_id">
            <td><code>revision_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### TpmDevice_GetDeviceId_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TpmDevice_GetDeviceId_Result data-text="TpmDevice_GetDeviceId_Result"}
*Defined in [fuchsia.tpm/tpm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm/tpm.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TpmDevice_GetDeviceId_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TpmDevice_GetDeviceId_Response'>TpmDevice_GetDeviceId_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TpmDevice_GetDeviceId_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







