[TOC]

# fuchsia.hardware.sysmem


## **PROTOCOLS**

## Sysmem {#Sysmem}
*Defined in [fuchsia.hardware.sysmem/sysmem.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.sysmem/sysmem.banjo;l=10)*


### Connect {#fuchsia.hardware.sysmem/Sysmem.Connect}

<p>Takes the server end of a FIDL connection that'll serve
fuchsia.sysmem.Allocator.  If the connection fails, the channel will
close.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>allocator_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RegisterHeap {#fuchsia.hardware.sysmem/Sysmem.RegisterHeap}

<p>Takes the client end of a FIDL connection that'll serve
fuchsia.sysmem.Heap.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>heap</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>heap_connection</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RegisterSecureMem {#fuchsia.hardware.sysmem/Sysmem.RegisterSecureMem}

<p>Takes the client end of a FIDL connection that'll serve
fuchsia.sysmem.SecureMem, which is a protocol that's specific to
sysmem&lt;-&gt;securemem concerns.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>secure_mem_connection</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UnregisterSecureMem {#fuchsia.hardware.sysmem/Sysmem.UnregisterSecureMem}

<p>Informs sysmem that the channel previously passed to RegisterSecureMem()
will be closing soon, and that this channel closure should not be
considered an error.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













