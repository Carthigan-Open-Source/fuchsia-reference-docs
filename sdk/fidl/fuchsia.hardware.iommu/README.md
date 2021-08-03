<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.iommu



## **PROTOCOLS**

## Iommu {#Iommu}
*Defined in [fuchsia.hardware.iommu/iommu.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.iommu/iommu.fidl;l=10)*



### GetBti {#Iommu.GetBti}



#### Request {#Iommu.GetBti_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iommu_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>bti_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Iommu.GetBti_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;bti&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**













