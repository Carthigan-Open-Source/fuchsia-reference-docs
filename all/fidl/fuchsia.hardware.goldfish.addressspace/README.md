[TOC]

# fuchsia.hardware.goldfish.addressspace


## **PROTOCOLS**

## GoldfishAddressSpace {#GoldfishAddressSpace}
*Defined in [fuchsia.hardware.goldfish.addressspace/goldfish-address-space.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.goldfish.addressspace/goldfish-address-space.banjo;l=18)*

<p>Interface for the Goldfish address space driver.
See //sdk/fidl/fuchsia.hardware.goldfish for details.</p>

### OpenChildDriver {#fuchsia.hardware.goldfish.addressspace/GoldfishAddressSpace.OpenChildDriver}


#### Request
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


#### Response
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

### AddressSpaceChildDriverType {#AddressSpaceChildDriverType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.goldfish.addressspace/goldfish-address-space.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.goldfish.addressspace/goldfish-address-space.banjo;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AddressSpaceChildDriverType.DEFAULT">
            <td><code>DEFAULT</code></td>
            <td><code>0</code></td>
            <td><p>The DEFAULT child driver type is for graphics.</p>
</td>
        </tr></table>











