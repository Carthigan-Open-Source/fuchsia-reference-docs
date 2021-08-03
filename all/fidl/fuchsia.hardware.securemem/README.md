<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.securemem



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.securemem/securemem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.securemem/securemem.fidl;l=10)*

<p>This protocol currently is a temporary measure to allow for services to get the physical address
of a previously pinned VMO until trusted services can be handed BTI handles.</p>


### GetSecureMemoryPhysicalAddress {#Device.GetSecureMemoryPhysicalAddress}

<p>Gets the physical address of a previously pinned VMO.</p>
<p>Note:</p>
<ul>
<li>The VMO must be contiguous.</li>
<li><code>secure_mem</code> is expected to have a stable physical address that is pinned by some other
entity. The protocol implementation should not be expected to keep the VMO pinned.</li>
<li>The server implementation must not use an IOMMU-backed BTI handle, as the physical
address of the VMO being pinned must be stable.</li>
</ul>


#### Request {#Device.GetSecureMemoryPhysicalAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>secure_mem</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#Device.GetSecureMemoryPhysicalAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>paddr</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#paddr'>paddr</a></code>
            </td>
        </tr></table>



## **STRUCTS**













