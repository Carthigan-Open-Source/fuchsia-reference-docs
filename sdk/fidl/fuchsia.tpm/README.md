<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.tpm



## **PROTOCOLS**

## TpmDevice {#TpmDevice}
*Defined in [fuchsia.tpm/tpm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm/tpm.fidl;l=19)*



### ExecuteVendorCommand {#TpmDevice.ExecuteVendorCommand}

<p>Execute a vendor command.
Returns ZX_ERR_BUFFER_TOO_SMALL if the TPM responded with data that
wouldn't fit in the response buffer.</p>


#### Request {#TpmDevice.ExecuteVendorCommand_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>command_code</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[512]</code>
            </td>
        </tr></table>


#### Response {#TpmDevice.ExecuteVendorCommand_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TpmDevice_ExecuteVendorCommand_Result'>TpmDevice_ExecuteVendorCommand_Result</a></code>
            </td>
        </tr></table>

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

### TpmDevice_ExecuteVendorCommand_Response  {#TpmDevice_ExecuteVendorCommand_Response data-text="TpmDevice_ExecuteVendorCommand_Response"}
*Defined in [fuchsia.tpm/tpm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm/tpm.fidl;l=33)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TpmDevice_ExecuteVendorCommand_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TpmRc'>TpmRc</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TpmDevice_ExecuteVendorCommand_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[512]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TpmDevice_GetDeviceId_Response  {#TpmDevice_GetDeviceId_Response data-text="TpmDevice_GetDeviceId_Response"}
*Defined in [fuchsia.tpm/tpm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm/tpm.fidl;l=21)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TpmDevice_GetDeviceId_Response.vendor_id">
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

### TpmDevice_ExecuteVendorCommand_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TpmDevice_ExecuteVendorCommand_Result data-text="TpmDevice_ExecuteVendorCommand_Result"}
*Defined in [fuchsia.tpm/tpm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm/tpm.fidl;l=33)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TpmDevice_ExecuteVendorCommand_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TpmDevice_ExecuteVendorCommand_Response'>TpmDevice_ExecuteVendorCommand_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TpmDevice_ExecuteVendorCommand_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TpmDevice_GetDeviceId_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TpmDevice_GetDeviceId_Result data-text="TpmDevice_GetDeviceId_Result"}
*Defined in [fuchsia.tpm/tpm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm/tpm.fidl;l=21)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TpmDevice_GetDeviceId_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TpmDevice_GetDeviceId_Response'>TpmDevice_GetDeviceId_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TpmDevice_GetDeviceId_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_VENDOR_COMMAND_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm/tpm.fidl;l=10">MAX_VENDOR_COMMAND_LEN</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Arbitrarily large value which should be enough to handle any vendor
commands.</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TpmRc">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm/tpm.fidl;l=17">TpmRc</a></td>
            <td>
                <code>uint16</code></td>
            <td><p>TPM response codes are fairly complex.
See Section 6.6, &quot;TPM_RC (Response Codes)&quot; of the &quot;Trusted Platform Module Library
Part 2: Structures&quot; for more information on how they should be interpreted.
The TPM may return vendor-defined error codes or set various bits in the
error to provide more information about the nature of the error.</p>

</td>
        </tr></table>

