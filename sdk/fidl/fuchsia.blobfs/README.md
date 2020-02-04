[TOC]

# fuchsia.blobfs


## **PROTOCOLS**

## Blobfs {#Blobfs}
*Defined in [fuchsia.blobfs/blobfs.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-blobfs/blobfs.fidl#16)*


### GetAllocatedRegions {#GetAllocatedRegions}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>regions</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## BlobfsAdmin {#BlobfsAdmin}
*Defined in [fuchsia.blobfs/blobfs.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-blobfs/blobfs.fidl#22)*


### HandleCorruptBlobs {#HandleCorruptBlobs}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#CorruptBlobHandler'>CorruptBlobHandler</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## CorruptBlobHandler {#CorruptBlobHandler}
*Defined in [fuchsia.blobfs/blobfs.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-blobfs/blobfs.fidl#41)*


### CorruptBlob {#CorruptBlob}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>merkleroot</code></td>
            <td>
                <code>vector&lt;uint8&gt;[64]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#TakeAction'>TakeAction</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BlockRegion {#BlockRegion}
*Defined in [fuchsia.blobfs/blobfs.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-blobfs/blobfs.fidl#10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### TakeAction {#TakeAction}
Type: <code>uint8</code>

*Defined in [fuchsia.blobfs/blobfs.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-blobfs/blobfs.fidl#29)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>RETURN_ERROR</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>DELETE_AND_HANG</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>DELETE_AND_RETURN_ERROR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>













