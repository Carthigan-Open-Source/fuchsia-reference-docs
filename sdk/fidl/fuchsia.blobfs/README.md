<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.blobfs



## **PROTOCOLS**

## Blobfs {#Blobfs}
*Defined in [fuchsia.blobfs/blobfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.blobfs/blobfs.fidl;l=16)*



### GetAllocatedRegions {#Blobfs.GetAllocatedRegions}

<p>Retrieve information about allocated regions on the filesystem.</p>


#### Request {#Blobfs.GetAllocatedRegions_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Blobfs.GetAllocatedRegions_Response}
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

### SetCorruptBlobHandler {#Blobfs.SetCorruptBlobHandler}

<p>Assign the handler for blob corruption callbacks. Only one handler will receive callbacks at
any given time.</p>


#### Request {#Blobfs.SetCorruptBlobHandler_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#CorruptBlobHandler'>CorruptBlobHandler</a></code>
            </td>
        </tr></table>


#### Response {#Blobfs.SetCorruptBlobHandler_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## CorruptBlobHandler {#CorruptBlobHandler}
*Defined in [fuchsia.blobfs/blobfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.blobfs/blobfs.fidl;l=34)*



### CorruptBlob {#CorruptBlobHandler.CorruptBlob}

<p>Notify that a particular blob is corrupted to the CorruptBlobHandler service.</p>


#### Request {#CorruptBlobHandler.CorruptBlob_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>merkleroot</code></td>
            <td>
                <code>vector&lt;uint8&gt;[64]</code>
            </td>
        </tr></table>





## **STRUCTS**

### BlockRegion  {#BlockRegion data-text="BlockRegion"}
*Defined in [fuchsia.blobfs/blobfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.blobfs/blobfs.fidl;l=10)*

<p>Describes contiguous run of allocated blocks.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockRegion.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockRegion.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













