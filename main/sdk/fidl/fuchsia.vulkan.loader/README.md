<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.vulkan.loader

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


## **PROTOCOLS**

## Loader {#Loader}
*Defined in [fuchsia.vulkan.loader/loader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=26)*
<p>Service to provide Vulkan libraries to the loader.</p>


### ConnectToDeviceFs {#Loader.ConnectToDeviceFs}

<p>Connects to a FS serving fuchsia.io containing all device nodes
potentially relevant to ICDs.  /dev/<devname> will be served under
<devname> in this directory.</p>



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
                <code>string[64]</code>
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


