<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.network.mac



## **PROTOCOLS**

## MacAddr {#MacAddr}
*Defined in [fuchsia.hardware.network.mac/network-mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.network.mac/network-mac.fidl;l=42)*



### GetAddress {#MacAddr.GetAddress}

<p>Gets this device's MAC address.</p>


#### Request {#MacAddr.GetAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#MacAddr.GetAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mac</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
        </tr></table>

### GetFeatures {#MacAddr.GetFeatures}

<p>Gets this device's features.</p>


#### Request {#MacAddr.GetFeatures_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#MacAddr.GetFeatures_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='#Features'>Features</a></code>
            </td>
        </tr></table>

### SetMode {#MacAddr.SetMode}

<p>Sets this device's operating mode.</p>
<p><code>mode</code> is one of the variants in <a class='link' href='#Mode'>Mode</a>, it's guaranteed to be one of the reported modes
in this device's reported features. <code>multicast_macs</code> is only provided (though it can still
be empty) when <code>mode</code> is <code>MULTICAST_FILTER</code>. <code>multicast_macs</code> is always guaranteed to be at
most <code>multicast_filter_count</code> entries.</p>


#### Request {#MacAddr.SetMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#Mode'>Mode</a></code>
            </td>
        </tr><tr>
            <td><code>multicast_macs</code></td>
            <td>
                <code>vector&lt;array&gt;[64]</code>
            </td>
        </tr></table>


#### Response {#MacAddr.SetMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### Features  {#Features data-text="Features"}
*Defined in [fuchsia.hardware.network.mac/network-mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.network.mac/network-mac.fidl;l=28)*

<p>Device features reported by <a class='link' href='#MacAddr.GetFeatures'>MacAddr.GetFeatures</a>.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Features.multicast_filter_count">
            <td><code>multicast_filter_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum number of multicast filtering entries available on this device.</p>
<p>Implementations must set 0 if multicast filtering is not supported. Values will always be
saturated to <a class='link' href='#MAX_MAC_FILTER'>MAX_MAC_FILTER</a>.</p>

</td>
            <td>No default</td>
        </tr><tr id="Features.supported_modes">
            <td><code>supported_modes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The filtering operating modes supported by this device.</p>
<p>Bitfield of possible <a class='link' href='#Mode'>Mode</a> values that can be passed to <a class='link' href='#MacAddr.SetMode'>MacAddr.SetMode</a>.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Mode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Mode}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.network.mac/network-mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.network.mac/network-mac.fidl;l=17)*

<p>Device MAC filtering modes supported.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Mode.MULTICAST_FILTER">
            <td><code>MULTICAST_FILTER</code></td>
            <td><code>1</code></td>
            <td><p>Device accepts only unicast frames addressed to its own unicast address, or multicast frames
that are part of the multicast address filter list.</p>

</td>
        </tr><tr id="Mode.MULTICAST_PROMISCUOUS">
            <td><code>MULTICAST_PROMISCUOUS</code></td>
            <td><code>2</code></td>
            <td><p>Device accepts unicast frames addressed to its own unicast address, or any multicast frames.</p>

</td>
        </tr><tr id="Mode.PROMISCUOUS">
            <td><code>PROMISCUOUS</code></td>
            <td><code>4</code></td>
            <td><p>Device accepts all frames.</p>

</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAC_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.network.mac/network-mac.fidl;l=7">MAC_SIZE</a></td>
            <td>
                    <code>6</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The length of an IEEE 802 MAC Address, in bytes.</p>

</td>
        </tr>
    <tr id="MAX_MAC_FILTER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.network.mac/network-mac.fidl;l=14">MAX_MAC_FILTER</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of multicast MAC addresses set to filter.</p>

</td>
        </tr>
    
</table>



