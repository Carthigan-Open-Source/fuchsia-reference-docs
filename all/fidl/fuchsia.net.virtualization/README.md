<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.net.virtualization



## **PROTOCOLS**

## Control {#Control}
*Defined in [fuchsia.net.virtualization/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.virtualization/control.fidl;l=11)*

<p>Provides control over virtualization network configuration.</p>


### CreateNetwork {#Control.CreateNetwork}

<p>Create a new network with configurable upstream connectivity.</p>
<p>The network itself is always guaranteed to be created, but upstream
connectivity may not be established initially and may be lost at
any time.</p>
<ul>
<li>request <code>config</code> network configuration.</li>
<li>request <code>network</code> provides control over the created network.</li>
</ul>


#### Request {#Control.CreateNetwork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#Config'>Config</a></code>
            </td>
        </tr><tr>
            <td><code>network</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Network'>Network</a>&gt;</code>
            </td>
        </tr></table>



## Interface {#Interface}
*Defined in [fuchsia.net.virtualization/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.virtualization/control.fidl;l=72)*

<p>Provides control over an interface.</p>
<p>This protocol encodes the lifetime of the underlying interface in both
directions, that is:</p>
<ul>
<li>if the client end is closed, the server will detach the interface
from the network it belongs to and detach the network device;</li>
<li>if the server end is closed, the interface has been detached from
the network it was attached to and destroyed.</li>
</ul>


## Network {#Network}
*Defined in [fuchsia.net.virtualization/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.virtualization/control.fidl;l=47)*

<p>Provides control over a network.</p>
<p>This protocol encodes the lifetime of the underlying network in both
directions, that is:</p>
<ul>
<li>if the client end is closed: all interfaces added to the network
(not including any used to provide upstream connectivity) will be
removed and destroyed, and the network will be removed;</li>
<li>if the server end is closed, all interfaces on the network and the
network itself have been destroyed.</li>
</ul>


### AddDevice {#Network.AddDevice}

<p>Add a device to the network.</p>
<ul>
<li>request <code>port_id</code> the netdevice port ID.</li>
<li>request <code>device</code> the network device to be added.</li>
<li>request <code>interface</code> provides control over the device. The protocol
will be terminated with the epitaph <code>ZX_ERR_WRONG_TYPE</code> if the
device could not be added to the network due to incompatibility,
e.g. if the network is bridged and the device does not support
the same L2 protocol as other devices on the bridge.</li>
</ul>


#### Request {#Network.AddDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#port_id'>port_id</a></code>
            </td>
        </tr><tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a></code>
            </td>
        </tr><tr>
            <td><code>interface</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Interface'>Interface</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**





## **TABLES**

### Bridged  {#Bridged data-text="Bridged"}


*Defined in [fuchsia.net.virtualization/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.virtualization/control.fidl;l=32)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>



## **UNIONS**

### Config [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Config data-text="Config"}
*Defined in [fuchsia.net.virtualization/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.virtualization/control.fidl;l=21)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Config.bridged">
            <td>1</td>
            <td><code>bridged</code></td>
            <td>
                <code><a class='link' href='#Bridged'>Bridged</a></code>
            </td>
            <td><p>Create a bridged network.</p>
<p>The server will attempt to find a suitable interface to
attach to the bridge for providing upstream connectivity. The
selection process will be repeated to find a replacement
iff the interface attached to the bridge with Internet
connectivity is removed.</p>

</td>
        </tr></table>







