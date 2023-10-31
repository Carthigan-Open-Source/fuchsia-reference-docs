<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.debugger

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>


## **PROTOCOLS**

## DebugAgent {#DebugAgent}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=10)*


### Connect {#DebugAgent.Connect}

<p>Hand the debug agent a socket that connects it to the debugger. This
will return ZX_ERR_ALREADY_BOUND if a connection already exists.</p>



#### Request {#DebugAgent.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
</table>


#### Response {#DebugAgent.Connect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_Connect_Result'>DebugAgent_Connect_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### DebugAgent_Connect_Response  {#DebugAgent_Connect_Response data-text="DebugAgent_Connect_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=15)*

&lt;EMPTY&gt;




## **UNIONS**

### DebugAgent_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DebugAgent_Connect_Result data-text="DebugAgent_Connect_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=15)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugAgent_Connect_Result.response">
<td><h3 id="DebugAgent_Connect_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_Connect_Response'>DebugAgent_Connect_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_Connect_Result.err">
<td><h3 id="DebugAgent_Connect_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_Connect_Result.transport_err">
<td><h3 id="DebugAgent_Connect_Result.transport_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>transport_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



