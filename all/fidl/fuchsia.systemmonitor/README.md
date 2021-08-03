<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.systemmonitor



## **PROTOCOLS**

## Harvester {#Harvester}
*Defined in [fuchsia.systemmonitor/harvester.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.systemmonitor/harvester.fidl;l=9)*



### ConnectGrpc {#Harvester.ConnectGrpc}

<p>Connect a socket over which the legacy gRPC protocol can be used.</p>


#### Request {#Harvester.ConnectGrpc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>


#### Response {#Harvester.ConnectGrpc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Harvester_ConnectGrpc_Result'>Harvester_ConnectGrpc_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Harvester_ConnectGrpc_Response  {#Harvester_ConnectGrpc_Response data-text="Harvester_ConnectGrpc_Response"}
*Defined in [fuchsia.systemmonitor/harvester.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.systemmonitor/harvester.fidl;l=13)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### Harvester_ConnectGrpc_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Harvester_ConnectGrpc_Result data-text="Harvester_ConnectGrpc_Result"}
*Defined in [fuchsia.systemmonitor/harvester.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.systemmonitor/harvester.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Harvester_ConnectGrpc_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Harvester_ConnectGrpc_Response'>Harvester_ConnectGrpc_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Harvester_ConnectGrpc_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







