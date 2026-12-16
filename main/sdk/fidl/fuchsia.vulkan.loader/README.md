<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.vulkan.loader

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


## **PROTOCOLS**

## Loader {#Loader}
*Defined in [fuchsia.vulkan.loader/loader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=38)*
<p>Provides Vulkan ICD (installable client driver) libraries.
Regular clients should access this protocol directly.
Trusted clients should access this protocol using the <a class='link' href='#TrustedService'>TrustedService</a>.</p>


### ConnectToDeviceFs {#Loader.ConnectToDeviceFs}

<p>Connects to a FS serving fuchsia.io containing all device nodes
potentially relevant to ICDs.  Trusted devices are exposed only to trusted
loader clients (see <a class='link' href='#TrustedService'>TrustedService</a>).</p>



#### Request {#Loader.ConnectToDeviceFs_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


### ConnectToManifestFs {#Loader.ConnectToManifestFs}

<p>Connects to a FS serving fuchsia.io containing all Vulkan ICD manifests.
See
<a href="https://github.com/KhronosGroup/Vulkan-Loader/blob/master/loader/LoaderAndLayerInterface.md#icd-manifest-file-format">https://github.com/KhronosGroup/Vulkan-Loader/blob/master/loader/LoaderAndLayerInterface.md#icd-manifest-file-format</a>
for a description of the manifest file format.  Manifests will always
appear in this directory after the relevant device appears in
<code>ConnectToDeviceFs()</code>.</p>



#### Request {#Loader.ConnectToManifestFs_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectToManifestOptions'>ConnectToManifestOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


### Get {#Loader.Get}

<p>Requests a client driver library with the given name from the Vulkan loader
service. Returns a VMO suitable for loading as a dynamic library on
success, a null handle on failure.</p>



#### Request {#Loader.Get_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
        </tr>
</table>


#### Response {#Loader.Get_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>lib</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr>
</table>

### GetSupportedFeatures {#Loader.GetSupportedFeatures}

<p>Returns the set of features the loader service supports.</p>



#### Request {#Loader.GetSupportedFeatures_Request}

&lt;EMPTY&gt;


#### Response {#Loader.GetSupportedFeatures_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='#Features'>Features</a></code>
            </td>
        </tr>
</table>

### GetVmexResource {#Loader.GetVmexResource}

<p>Returns a VmexResource that can be used by Lavapipe to JIT-compile code in the client
process, or an error.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Loader.GetVmexResource_Request}

&lt;EMPTY&gt;


#### Response {#Loader.GetVmexResource_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Loader_GetVmexResource_Result'>Loader_GetVmexResource_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Loader_GetVmexResource_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Loader_GetVmexResource_Response data-text="Loader_GetVmexResource_Response"}
*Defined in [fuchsia.vulkan.loader/loader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=74)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Loader_GetVmexResource_Response.resource">
            <td><code>resource</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### GetVmexResourceError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GetVmexResourceError data-text="GetVmexResourceError"}
Type: <code>uint32</code>

*Defined in [fuchsia.vulkan.loader/loader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=26)*
<p>Error type returned by <a class='link' href='#Loader.GetVmexResource'>Loader.GetVmexResource</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GetVmexResourceError.LAVAPIPE_ICD_NOT_ALLOWED">
<td><h3 id="GetVmexResourceError.LAVAPIPE_ICD_NOT_ALLOWED" class="add-link hide-from-toc">LAVAPIPE_ICD_NOT_ALLOWED</h3></td>
            <td><code>1</code></td>
            <td><p>The structured config value <code>allow_lavapipe_icd</code> is false.</p>
</td>
        </tr>
        <tr id="GetVmexResourceError.FAILED_TO_OBTAIN_RESOURCE">
<td><h3 id="GetVmexResourceError.FAILED_TO_OBTAIN_RESOURCE" class="add-link hide-from-toc">FAILED_TO_OBTAIN_RESOURCE</h3></td>
            <td><code>2</code></td>
            <td><p>The loader was unable to obtain a <code>VmexResource</code> handle.</p>
</td>
        </tr>
</table>



## **UNIONS**

### Loader_GetVmexResource_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Loader_GetVmexResource_Result data-text="Loader_GetVmexResource_Result"}
*Defined in [fuchsia.vulkan.loader/loader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=74)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Loader_GetVmexResource_Result.response">
<td><h3 id="Loader_GetVmexResource_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Loader_GetVmexResource_Response'>Loader_GetVmexResource_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Loader_GetVmexResource_Result.err">
<td><h3 id="Loader_GetVmexResource_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GetVmexResourceError'>GetVmexResourceError</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### ConnectToManifestOptions [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConnectToManifestOptions data-text="ConnectToManifestOptions"}
Type: <code>uint32</code>

*Defined in [fuchsia.vulkan.loader/loader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=18)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConnectToManifestOptions.WAIT_FOR_IDLE">
<td><h3 id="ConnectToManifestOptions.WAIT_FOR_IDLE" class="add-link hide-from-toc">WAIT_FOR_IDLE</h3></td>
            <td>1</td>
            <td><p>Wait for the loader to finish processing current ICD loading/unloading
operations before completing the connection.</p>
</td>
        </tr>
</table>

### Features [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Features data-text="Features"}
Type: <code>uint32</code>

*Defined in [fuchsia.vulkan.loader/loader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=9)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Features.GET">
<td><h3 id="Features.GET" class="add-link hide-from-toc">GET</h3></td>
            <td>1</td>
            <td><p>Implements Get().</p>
</td>
        </tr>
        <tr id="Features.CONNECT_TO_DEVICE_FS">
<td><h3 id="Features.CONNECT_TO_DEVICE_FS" class="add-link hide-from-toc">CONNECT_TO_DEVICE_FS</h3></td>
            <td>2</td>
            <td><p>Implements ConnectToDeviceFs().</p>
</td>
        </tr>
        <tr id="Features.CONNECT_TO_MANIFEST_FS">
<td><h3 id="Features.CONNECT_TO_MANIFEST_FS" class="add-link hide-from-toc">CONNECT_TO_MANIFEST_FS</h3></td>
            <td>4</td>
            <td><p>Implements ConnectToManifestFs().</p>
</td>
        </tr>
</table>



## **SERVICES**

### TrustedService {#TrustedService data-text="TrustedService"}

*Defined in [fuchsia.vulkan.loader/loader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=81)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="loader">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=82">loader</a></td>
            <td>
                <code>fuchsia.vulkan.loader/Loader</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
