<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.device.fs



## **PROTOCOLS**

## Exporter {#Exporter}
*Defined in [fuchsia.device.fs/exporter.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/exporter.fidl;l=12)*

<p>Protocol through which a driver can export services to devfs.</p>


### Export {#Exporter.Export}

<p>Export <code>service_node</code> to <code>devfs_path</code>. If <code>protocol_id</code> matches a known
protocol, <code>service_node</code> will also be accessible through a class path.</p>


#### Request {#Exporter.Export_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>service_node</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a></code>
            </td>
        </tr><tr>
            <td><code>devfs_path</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>protocol_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Exporter.Export_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Exporter_Export_Result'>Exporter_Export_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Exporter_Export_Response  {#Exporter_Export_Response data-text="Exporter_Export_Response"}
*Defined in [fuchsia.device.fs/exporter.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/exporter.fidl;l=19)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### Exporter_Export_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Exporter_Export_Result data-text="Exporter_Export_Result"}
*Defined in [fuchsia.device.fs/exporter.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.device.fs/exporter.fidl;l=19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Exporter_Export_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Exporter_Export_Response'>Exporter_Export_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Exporter_Export_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







