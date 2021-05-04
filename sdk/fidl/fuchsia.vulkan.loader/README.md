[TOC]

# fuchsia.vulkan.loader


## **PROTOCOLS**

## Loader {#Loader}
*Defined in [fuchsia.vulkan.loader/loader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.vulkan.loader/loader.fidl;l=11)*

<p>Service to provide Vulkan libraries to the loader.</p>

### ConnectToDeviceFs {#fuchsia.vulkan.loader/Loader.ConnectToDeviceFs}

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



### Get {#fuchsia.vulkan.loader/Loader.Get}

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



## **STRUCTS**













