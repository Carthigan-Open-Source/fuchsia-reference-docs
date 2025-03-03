<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.driver.metadata

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Metadata {#Metadata}
*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=9)*


### GetPersistedMetadata {#Metadata.GetPersistedMetadata}

<p>Retrieve the persisted metadata provided by the server. Returns ZX_ERR_NOT_FOUND if the
server does not have metadata to provide.</p>



#### Request {#Metadata.GetPersistedMetadata_Request}

&lt;EMPTY&gt;


#### Response {#Metadata.GetPersistedMetadata_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Metadata_GetPersistedMetadata_Result'>Metadata_GetPersistedMetadata_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Metadata_GetPersistedMetadata_Response  {#Metadata_GetPersistedMetadata_Response data-text="Metadata_GetPersistedMetadata_Response"}
*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=12)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Metadata_GetPersistedMetadata_Response.persisted_metadata">
            <td><code>persisted_metadata</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The persisted metadata. Assumed to be a persisted FIDL object. The actual type of the
FIDL object is decided outside of this function.</p>
</td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### Metadata_GetPersistedMetadata_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Metadata_GetPersistedMetadata_Result data-text="Metadata_GetPersistedMetadata_Result"}
*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=12)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata_GetPersistedMetadata_Result.response">
<td><h3 id="Metadata_GetPersistedMetadata_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Metadata_GetPersistedMetadata_Response'>Metadata_GetPersistedMetadata_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Metadata_GetPersistedMetadata_Result.err">
<td><h3 id="Metadata_GetPersistedMetadata_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=19)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="metadata">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=20">metadata</a></td>
            <td>
                <code>fuchsia.driver.metadata/Metadata</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
