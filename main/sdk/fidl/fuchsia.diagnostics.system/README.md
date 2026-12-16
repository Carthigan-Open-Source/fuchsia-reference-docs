<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.diagnostics.system

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## SerialLogControl {#SerialLogControl}
*Defined in [fuchsia.diagnostics.system/log_freeze.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.system/log_freeze.fidl;l=10)*


### FreezeSerialForwarding {#SerialLogControl.FreezeSerialForwarding}

<p>Obtains an exclusive lock to the serial console.
When token is dropped, the lock will be released.
Future callers will be blocked until the returned eventpair is dropped.</p>



#### Request {#SerialLogControl.FreezeSerialForwarding_Request}

&lt;EMPTY&gt;


#### Response {#SerialLogControl.FreezeSerialForwarding_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SerialLogControl_FreezeSerialForwarding_Result'>SerialLogControl_FreezeSerialForwarding_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### SerialLogControl_FreezeSerialForwarding_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SerialLogControl_FreezeSerialForwarding_Response data-text="SerialLogControl_FreezeSerialForwarding_Response"}
*Defined in [fuchsia.diagnostics.system/log_freeze.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.system/log_freeze.fidl;l=14)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SerialLogControl_FreezeSerialForwarding_Response.token">
            <td><code>token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### SerialLogControl_FreezeSerialForwarding_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SerialLogControl_FreezeSerialForwarding_Result data-text="SerialLogControl_FreezeSerialForwarding_Result"}
*Defined in [fuchsia.diagnostics.system/log_freeze.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.system/log_freeze.fidl;l=14)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SerialLogControl_FreezeSerialForwarding_Result.response">
<td><h3 id="SerialLogControl_FreezeSerialForwarding_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SerialLogControl_FreezeSerialForwarding_Response'>SerialLogControl_FreezeSerialForwarding_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SerialLogControl_FreezeSerialForwarding_Result.framework_err">
<td><h3 id="SerialLogControl_FreezeSerialForwarding_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



