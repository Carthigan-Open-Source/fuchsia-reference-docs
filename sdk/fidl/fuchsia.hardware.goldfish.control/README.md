<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.goldfish.control



## **PROTOCOLS**

## GoldfishControl {#GoldfishControl}
*Defined in [fuchsia.hardware.goldfish.control/goldfish-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.goldfish.control/goldfish-control.fidl;l=10)*



### CreateSyncFence {#GoldfishControl.CreateSyncFence}

<p>Create a sync fence on goldfish control device. The fence <code>event</code>
argument will signal its peer once all the graphics work already queued
on the EGL display context associated with the device when it is created
has finished.
Returns ZX_ERR_INTERNAL if the device cannot create a fence or cannot
trigger the wait.</p>


#### Request {#GoldfishControl.CreateSyncFence_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr></table>


#### Response {#GoldfishControl.CreateSyncFence_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ret</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetColorBuffer {#GoldfishControl.GetColorBuffer}

<p>Get color buffer for VMO. Fails if VMO is not associated with a color
buffer.</p>


#### Request {#GoldfishControl.GetColorBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#GoldfishControl.GetColorBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ret</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>cb</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



## **STRUCTS**













