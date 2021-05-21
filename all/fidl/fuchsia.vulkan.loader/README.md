[TOC]

# fuchsia.vulkan.loader


## **PROTOCOLS**

## Loader {#Loader}
*Defined in [fuchsia.vulkan.loader/loader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=18)*

<p>Service to provide Vulkan libraries to the loader.</p>

### ConnectToDeviceFs {#Loader.ConnectToDeviceFs}

<p>Connects to a FS serving fuchsia.io containing all device nodes
potentially relevant to ICDs.  /dev/<devname> will be served under
<devname> in this directory.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Get {#Loader.Get}

<p>Requests a client driver library with the given name from the Vulkan loader
service. Returns a VMO suitable for loading as a dynamic library on
success, a null handle on failure.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lib</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr></table>

### GetSupportedFeatures {#Loader.GetSupportedFeatures}

<p>Returns the set of features the loader service supports.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='#Features'>Features</a></code>
            </td>
        </tr></table>



## **STRUCTS**









## **BITS**

### Features {#Features}
Type: <code>uint32</code>

*Defined in [fuchsia.vulkan.loader/loader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Features.GET">
            <td>GET</td>
            <td>1</td>
            <td><p>Implements Get().</p>
</td>
        </tr><tr id="Features.CONNECT_TO_DEVICE_FS">
            <td>CONNECT_TO_DEVICE_FS</td>
            <td>2</td>
            <td><p>Implements ConnectToDeviceFs().</p>
</td>
        </tr></table>





