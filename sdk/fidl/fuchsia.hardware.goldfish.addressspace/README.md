<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.goldfish.addressspace



## **PROTOCOLS**

## GoldfishAddressSpace {#GoldfishAddressSpace}
*Defined in [fuchsia.hardware.goldfish.addressspace/goldfish-address-space.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.goldfish.addressspace/goldfish-address-space.fidl;l=18)*

<p>Interface for the Goldfish address space driver.
See //sdk/fidl/fuchsia.hardware.goldfish for details.</p>


### OpenChildDriver {#GoldfishAddressSpace.OpenChildDriver}



#### Request {#GoldfishAddressSpace.OpenChildDriver_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#AddressSpaceChildDriverType'>AddressSpaceChildDriverType</a></code>
            </td>
        </tr><tr>
            <td><code>req</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#GoldfishAddressSpace.OpenChildDriver_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### AddressSpaceChildDriverType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AddressSpaceChildDriverType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.goldfish.addressspace/goldfish-address-space.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.goldfish.addressspace/goldfish-address-space.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AddressSpaceChildDriverType.DEFAULT">
            <td><code>DEFAULT</code></td>
            <td><code>0</code></td>
            <td><p>The DEFAULT child driver type is for graphics.</p>

</td>
        </tr></table>











