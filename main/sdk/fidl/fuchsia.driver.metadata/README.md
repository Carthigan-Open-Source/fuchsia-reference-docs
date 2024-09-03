<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.driver.metadata

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Metadata {#Metadata}
*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=9)*


### GetMetadata {#Metadata.GetMetadata}

<p>Provide the serialized metadata stored by the driver. Expected usage sees the unserialized
metadata as some generic FIDL object. The actual type of the unserialzied metadata is
decided outside of this method.</p>



#### Request {#Metadata.GetMetadata_Request}

&lt;EMPTY&gt;


#### Response {#Metadata.GetMetadata_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Metadata_GetMetadata_Result'>Metadata_GetMetadata_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Metadata_GetMetadata_Response  {#Metadata_GetMetadata_Response data-text="Metadata_GetMetadata_Response"}
*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=13)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Metadata_GetMetadata_Response.metadata">
            <td><code>metadata</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### Metadata_GetMetadata_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Metadata_GetMetadata_Result data-text="Metadata_GetMetadata_Result"}
*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=13)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata_GetMetadata_Result.response">
<td><h3 id="Metadata_GetMetadata_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Metadata_GetMetadata_Response'>Metadata_GetMetadata_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Metadata_GetMetadata_Result.err">
<td><h3 id="Metadata_GetMetadata_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=18)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="metadata">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=19">metadata</a></td>
            <td>
                <code>fuchsia.driver.metadata/Metadata</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
