[TOC]

# fuchsia.blobfs


## **PROTOCOLS**

## Blobfs {#Blobfs}
*Defined in [fuchsia.blobfs/blobfs.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.blobfs/blobfs.fidl#16)*


### GetAllocatedRegions {#fuchsia.blobfs/Blobfs.GetAllocatedRegions}

<p>Retrieve information about allocated regions on the filesystem.</p>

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

### SetCorruptBlobHandler {#fuchsia.blobfs/Blobfs.SetCorruptBlobHandler}

<p>Assign the handler for blob corruption callbacks. Only one handler will receive callbacks at
any given time.</p>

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
*Defined in [fuchsia.blobfs/blobfs.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.blobfs/blobfs.fidl#40)*


### CorruptBlob {#fuchsia.blobfs/CorruptBlobHandler.CorruptBlob}

<p>A corruption handler may determine that a blob is sufficiently critical that returning errors
to clients may lead to undesirable system configuration or behavior. In this case the handler
may return DELETE_AND_HANG to prevent such an event. As this behavior effectively leaks
resources, it is expected that the corruption handler otherwise arranges that the system will
be restarted/recovered.
For non critical blobs, CorruptBlob will return with a DELETE_AND_RETURN_ERROR or
RETURN_ERROR, and the read may &quot;continue&quot; i.e an error will be observed by the blobfs
client that is reading.</p>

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
*Defined in [fuchsia.blobfs/blobfs.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.blobfs/blobfs.fidl#10)*

<p>Describes contiguous run of allocated blocks.</p>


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

*Defined in [fuchsia.blobfs/blobfs.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.blobfs/blobfs.fidl#28)*

<p>Action to be taken on blob corruption.
Depending on the &quot;type&quot; of blob (i.e system critical/non critical),
CorruptBlobHandler can instruct blobfs to take appropriate action on the blob.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>RETURN_ERROR</code></td>
            <td><code>0</code></td>
            <td><p>Return error without deleting.</p>
</td>
        </tr><tr>
            <td><code>DELETE_AND_HANG</code></td>
            <td><code>1</code></td>
            <td><p>Delete the blob and hang execution.</p>
</td>
        </tr><tr>
            <td><code>DELETE_AND_RETURN_ERROR</code></td>
            <td><code>2</code></td>
            <td><p>Delete the blob and return error.</p>
</td>
        </tr></table>











