<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.device.manager.test



## **PROTOCOLS**

## Metadata {#Metadata}
*Defined in [fuchsia.device.manager.test/metadata.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/isolateddevmgr/metadata.test.fidl;l=12)*

<p>Protocol to query a driver's metadata. This is only used to test that the
isolateddevmgr sends test metadata correctly to drivers.</p>


### GetMetadata {#Metadata.GetMetadata}

<p>Recieves the metadata that the driver has been given.</p>


#### Request {#Metadata.GetMetadata_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>type</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Metadata.GetMetadata_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[4096]</code>
            </td>
        </tr></table>



## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="METADATA_MAX_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tests/isolateddevmgr/metadata.test.fidl;l=7">METADATA_MAX_SIZE</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



