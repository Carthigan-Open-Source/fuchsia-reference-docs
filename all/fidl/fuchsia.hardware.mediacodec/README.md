<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.mediacodec



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.mediacodec/mediacodec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mediacodec/mediacodec.fidl;l=9)*



### GetCodecFactory {#Device.GetCodecFactory}

<p>This method connects the caller with a fuchsia.mediacodec.CodecFactory.</p>


#### Request {#Device.GetCodecFactory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### SetAuxServiceDirectory {#Device.SetAuxServiceDirectory}

<p>This method hands a service directory to the codec.  Currently the only service available
via this service directory is fuchsia.cobalt.LoggerFactory.  Any services available via this
service directory are services we'd prefer to get via the DDK.  A device can simply close
this channel if the device doesn't need to use any services available via this service
directory.</p>


#### Request {#Device.SetAuxServiceDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>service_directory</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr></table>



## Tester {#Tester}
*Defined in [fuchsia.hardware.mediacodec/tester.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mediacodec/tester.fidl;l=10)*

<p>This protocol is used by a client to run the amlogic video decoder tests.</p>


### RunTests {#Tester.RunTests}

<p>Runs the full suite of tests. Test output will go to klog.</p>


#### Request {#Tester.RunTests_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Tester.RunTests_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetOutputDirectoryHandle {#Tester.SetOutputDirectoryHandle}

<p>Takes a directory handle from the client and installs that as /tmp in the driver so that debugging files can be written there.</p>


#### Request {#Tester.SetOutputDirectoryHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**













