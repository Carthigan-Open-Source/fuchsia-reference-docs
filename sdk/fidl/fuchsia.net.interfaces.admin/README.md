<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.net.interfaces.admin



## **PROTOCOLS**

## AddressStateProvider {#AddressStateProvider}
*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=124)*

<p>Offers state information about an IP address.</p>
<p>This protocol encodes the underlying object's lifetime in both directions;
the underlying object is alive iff both ends of the protocol are open
(unless <a class='link' href='#AddressStateProvider.Detach'>AddressStateProvider.Detach</a> has been called). That is:</p>
<ul>
<li>Closing the client end causes the object to be destroyed.</li>
<li>Observing a closure of the server end indicates the object no longer
exists.</li>
</ul>


### Detach {#AddressStateProvider.Detach}

<p>Detaches the address' lifetime from the client end of the protocol.</p>
<p>The client end of the protocol can be closed immediately after
calling this method, and the address will not be removed.</p>


#### Request {#AddressStateProvider.Detach_Request}
&lt;EMPTY&gt;



### OnAddressRemoved {#AddressStateProvider.OnAddressRemoved}

<p>Terminal event. Immediately precedes the closure of the server end of
the protocol.</p>
<ul>
<li>response <code>error</code> the removal reason.</li>
</ul>




#### Response {#AddressStateProvider.OnAddressRemoved_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#AddressRemovalReason'>AddressRemovalReason</a></code>
            </td>
        </tr></table>

### UpdateAddressProperties {#AddressStateProvider.UpdateAddressProperties}

<p>Push an update when the address properties change.</p>
<p>The client pushes updates on address properties changes, such as the
address becoming deprecated, or the preferred and valid lifetimes being
updated as a result of extending the address' lifetime. The server is
expected to cache address properties.</p>
<ul>
<li>request <code>address_properties</code> the updated properties of the address.</li>
</ul>


#### Request {#AddressStateProvider.UpdateAddressProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address_properties</code></td>
            <td>
                <code><a class='link' href='#AddressProperties'>AddressProperties</a></code>
            </td>
        </tr></table>


#### Response {#AddressStateProvider.UpdateAddressProperties_Response}
&lt;EMPTY&gt;

### WatchAddressAssignmentState {#AddressStateProvider.WatchAddressAssignmentState}

<p>Hanging get for address assignment state.</p>
<p>The server does not keep a queue of assignment states, it returns the
latest state if it differs from the last one observed.</p>
<p>The first call will always immediately return the current assignment
state. Subsequent calls will block until the returned value differs
from the last observed value.</p>
<p>It is invalid to call this method while a previous call is pending.
Doing so will cause the server end of the protocol to be closed.</p>
<ul>
<li>response <code>assignment_state</code> the assignment state of the address.</li>
</ul>


#### Request {#AddressStateProvider.WatchAddressAssignmentState_Request}
&lt;EMPTY&gt;


#### Response {#AddressStateProvider.WatchAddressAssignmentState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>assignment_state</code></td>
            <td>
                <code><a class='link' href='#AddressAssignmentState'>AddressAssignmentState</a></code>
            </td>
        </tr></table>

## Control {#Control}
*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=20)*

<p>Provides control over an interface.</p>
<p>This protocol encodes the underlying interface's lifetime in both
directions; the interface exists iff both ends of the protocol are open.
That is:</p>
<ul>
<li>Closing the client end causes the interface to be removed.</li>
<li>Observing a closure of the server end indicates the interface no longer
exists.</li>
</ul>


### AddAddress {#Control.AddAddress}

<p>Assigns an address to the interface.</p>
<p>Errors are communicated via
<a class='link' href='../fuchsia.net.interfaces.admin/'>fuchsia.net.interfaces.admin</a>/<a class='link' href='../fuchsia.net.interfaces.admin/#AddressStateProvider.OnAddressRemoved'>AddressStateProvider.OnAddressRemoved</a>.</p>
<ul>
<li>request <code>address</code> the address to assign to the interface.</li>
<li>request <code>parameters</code> additional address-specific options.</li>
<li>request <code>address_state_provider</code> provides address assignment state
and enables updating address properties.</li>
</ul>


#### Request {#Control.AddAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceAddress'>InterfaceAddress</a></code>
            </td>
        </tr><tr>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#AddressParameters'>AddressParameters</a></code>
            </td>
        </tr><tr>
            <td><code>address_state_provider</code></td>
            <td>
                <code>request&lt;<a class='link' href='#AddressStateProvider'>AddressStateProvider</a>&gt;</code>
            </td>
        </tr></table>



### Detach {#Control.Detach}

<p>Detaches the client end from the interface's lifetime.</p>
<p>After calling <code>Detach</code>, closing this client end no longer causes the
interface to be removed.</p>


#### Request {#Control.Detach_Request}
&lt;EMPTY&gt;



### Disable {#Control.Disable}

<p>Disables the interface.</p>
<ul>
<li>response <code>did_disable</code> <code>true</code> iff the interface moved from enabled to
disabled as a consequence of this call.</li>
</ul>


#### Request {#Control.Disable_Request}
&lt;EMPTY&gt;


#### Response {#Control.Disable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Control_Disable_Result'>Control_Disable_Result</a></code>
            </td>
        </tr></table>

### Enable {#Control.Enable}

<p>Enables the interface.</p>
<ul>
<li>response <code>did_enable</code> <code>true</code> iff the interface moved from disabled to
enabled as a consequence of this call.</li>
</ul>


#### Request {#Control.Enable_Request}
&lt;EMPTY&gt;


#### Response {#Control.Enable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Control_Enable_Result'>Control_Enable_Result</a></code>
            </td>
        </tr></table>

### GetId {#Control.GetId}

<p>Gets the interface identifier.</p>
<ul>
<li>response <code>id</code> the interface identifier.</li>
</ul>


#### Request {#Control.GetId_Request}
&lt;EMPTY&gt;


#### Response {#Control.GetId_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>

### OnInterfaceRemoved {#Control.OnInterfaceRemoved}

<p>Terminal event. Immediately precedes the closure of the server end of
the protocol.</p>
<ul>
<li>response <code>reason</code> the removal reason.</li>
</ul>




#### Response {#Control.OnInterfaceRemoved_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reason</code></td>
            <td>
                <code><a class='link' href='#InterfaceRemovedReason'>InterfaceRemovedReason</a></code>
            </td>
        </tr></table>

### RemoveAddress {#Control.RemoveAddress}

<p>Removes an address from the interface.</p>
<ul>
<li>request <code>address</code> the address to remove.</li>
</ul>
<ul>
<li>response <code>did_remove</code> <code>true</code> iff <code>address</code> was removed from the
interface as a consequence of this call.</li>
</ul>


#### Request {#Control.RemoveAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceAddress'>InterfaceAddress</a></code>
            </td>
        </tr></table>


#### Response {#Control.RemoveAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Control_RemoveAddress_Result'>Control_RemoveAddress_Result</a></code>
            </td>
        </tr></table>

## DeviceControl {#DeviceControl}
*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=137)*

<p>Administrative control over an installed device on the network stack.</p>
<p>An instance of <code>DeviceControl</code> maps to an instance of
<a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Session'>Session</a>. All interfaces generated from a single
<code>DeviceControl</code> instance share the same <code>Session</code> and set of device buffers;
and are therefore subject to backpressure over the same pool of resources.</p>
<p>By the same measure, creating multiple <code>DeviceControl</code> instances attached to
the same underlying device causes data copies, because each <code>DeviceControl</code>
starts a new <code>Session</code>. For that reason, users should avoid creating
multiple <code>DeviceControl</code> instances for the same device and prefer
instantiating ports into interfaces from a single <code>DeviceControl</code> instance
per device.</p>
<p>This protocol encodes the underlying device's lifetime in both
directions; the device exists iff both ends of the protocol are open.
That is:</p>
<ul>
<li>Closing the client end causes the device to be removed, including all
interfaces created from it.</li>
<li>Observing a closure of the server end indicates the device (and all
interfaces created from it) no longer exists.</li>
</ul>


### CreateInterface {#DeviceControl.CreateInterface}

<p>Creates an interface on the network stack.</p>
<ul>
<li>request <code>port</code> the device's port to instantiate as an interface.</li>
<li>request <code>control</code> grants access to the created interface.</li>
</ul>


#### Request {#DeviceControl.CreateInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#port_id'>port_id</a></code>
            </td>
        </tr><tr>
            <td><code>control</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Control'>Control</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#Options'>Options</a></code>
            </td>
        </tr></table>



### Detach {#DeviceControl.Detach}

<p>Detaches the client end from the device's lifetime.</p>
<p>After calling <code>Detach</code>, closing this client end no longer causes the
device or any of the interfaces created from it to be removed.</p>


#### Request {#DeviceControl.Detach_Request}
&lt;EMPTY&gt;



## Installer {#Installer}
*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=104)*

<p>Installs devices on the network stack.</p>


### InstallDevice {#Installer.InstallDevice}

<p>Installs a device on the network stack.</p>
<ul>
<li>request <code>device</code> the device to install on the network stack.</li>
<li>request <code>device_control</code> grants access to the installed device.</li>
</ul>


#### Request {#Installer.InstallDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.network/'>fuchsia.hardware.network</a>/<a class='link' href='../fuchsia.hardware.network/#Device'>Device</a></code>
            </td>
        </tr><tr>
            <td><code>device_control</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceControl'>DeviceControl</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### Control_Disable_Response  {#Control_Disable_Response data-text="Control_Disable_Response"}
*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=70)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Control_Disable_Response.did_disable">
            <td><code>did_disable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Control_Enable_Response  {#Control_Enable_Response data-text="Control_Enable_Response"}
*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=62)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Control_Enable_Response.did_enable">
            <td><code>did_enable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Control_RemoveAddress_Response  {#Control_RemoveAddress_Response data-text="Control_RemoveAddress_Response"}
*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=47)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Control_RemoveAddress_Response.did_remove">
            <td><code>did_remove</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Empty  {#Empty data-text="Empty"}
*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=8)*




&lt;EMPTY&gt;



## **ENUMS**

### AddressAssignmentState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AddressAssignmentState}
Type: <code>uint32</code>

*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=64)*

<p>Assignment state of an IP address.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AddressAssignmentState.TENTATIVE">
            <td><code>TENTATIVE</code></td>
            <td><code>1</code></td>
            <td><p>Address assignment is in progress, e.g. Duplicate Address Detection
is being performed. The address cannot be used when in this state
(cannot bind to it yet or receive packets destined to it).</p>
<p>The Duplicate Address Detection mechanism is described in
<a href="https://tools.ietf.org/html/rfc4862#section-5.4">RFC 4862, section 5.4</a></p>

</td>
        </tr><tr id="AddressAssignmentState.ASSIGNED">
            <td><code>ASSIGNED</code></td>
            <td><code>2</code></td>
            <td><p>The address is assigned to an interface.</p>

</td>
        </tr><tr id="AddressAssignmentState.UNAVAILABLE">
            <td><code>UNAVAILABLE</code></td>
            <td><code>3</code></td>
            <td><p>The address is unavailable, e.g. if the interface holding the address
is offline.</p>

</td>
        </tr></table>

### AddressRemovalReason [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AddressRemovalReason}
Type: <code>uint32</code>

*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=89)*

<p>Reasons from IP address removal.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AddressRemovalReason.INVALID">
            <td><code>INVALID</code></td>
            <td><code>1</code></td>
            <td><p>The address is not a valid address.</p>

</td>
        </tr><tr id="AddressRemovalReason.ALREADY_ASSIGNED">
            <td><code>ALREADY_ASSIGNED</code></td>
            <td><code>2</code></td>
            <td><p>The address is already assigned to the interface.</p>

</td>
        </tr><tr id="AddressRemovalReason.DAD_FAILED">
            <td><code>DAD_FAILED</code></td>
            <td><code>3</code></td>
            <td><p>Duplicate Address Detection failed.</p>
<p>A neighbor was found to hold the address.</p>

</td>
        </tr><tr id="AddressRemovalReason.INTERFACE_REMOVED">
            <td><code>INTERFACE_REMOVED</code></td>
            <td><code>4</code></td>
            <td><p>The address was removed as a result of the interface being removed.</p>

</td>
        </tr><tr id="AddressRemovalReason.USER_REMOVED">
            <td><code>USER_REMOVED</code></td>
            <td><code>5</code></td>
            <td><p>The address was removed from the interface by user action.</p>

</td>
        </tr></table>

### Control_Disable_Error [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Control_Disable_Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=72)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr></table>

### Control_Enable_Error [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Control_Enable_Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=64)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr></table>

### Control_RemoveAddress_Error [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Control_RemoveAddress_Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=49)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr></table>

### InterfaceRemovedReason [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#InterfaceRemovedReason}
Type: <code>uint32</code>

*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=85)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InterfaceRemovedReason.DUPLICATE_NAME">
            <td><code>DUPLICATE_NAME</code></td>
            <td><code>1</code></td>
            <td><p>Interface failed to be instantiated because the requested name
is in use.</p>

</td>
        </tr><tr id="InterfaceRemovedReason.PORT_ALREADY_BOUND">
            <td><code>PORT_ALREADY_BOUND</code></td>
            <td><code>2</code></td>
            <td><p>The requested port is already bound to an interface.</p>

</td>
        </tr><tr id="InterfaceRemovedReason.BAD_PORT">
            <td><code>BAD_PORT</code></td>
            <td><code>3</code></td>
            <td><p>The provided device port can't be made into an interface because
of incompatible configuration.</p>

</td>
        </tr><tr id="InterfaceRemovedReason.PORT_CLOSED">
            <td><code>PORT_CLOSED</code></td>
            <td><code>4</code></td>
            <td><p>The device port backing this interface has been closed.</p>

</td>
        </tr><tr id="InterfaceRemovedReason.USER">
            <td><code>USER</code></td>
            <td><code>5</code></td>
            <td><p>Administrative user action removed the interface.</p>

</td>
        </tr></table>



## **TABLES**

### AddressParameters [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AddressParameters data-text="AddressParameters"}


*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=175)*

<p>Address assignment parameters.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="AddressParameters.initial_properties">
            <td>1</td>
            <td><code>initial_properties</code></td>
            <td>
                <code><a class='link' href='#AddressProperties'>AddressProperties</a></code>
            </td>
            <td><p>The initial properties of the address.</p>
<p>If not set, interpreted as an empty <code>AddressProperties</code>.</p>

</td>
        </tr><tr id="AddressParameters.temporary">
            <td>2</td>
            <td><code>temporary</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the address is temporary.</p>
<p>A temporary address is intended to be used for a short period of time
(hours to days), and its lifetime may not be extended, as detailed in
<a href="https://tools.ietf.org/html/rfc4941">RFC 4941</a>.</p>
<p>Both temporary and non-temporary addresses have preferred and valid
lifetimes, but temporary addresses may not be renewed beyond their
initial lifetime.</p>
<p>Information used in source address selection; temporary addresses are
preferred over non-temporary addresses if both types are available, as
detailed in
<a href="https://tools.ietf.org/html/rfc6724#section-5">RFC 6724, section 5</a>.</p>
<p>If not set, interpreted as false.</p>

</td>
        </tr></table>

### AddressProperties  {#AddressProperties data-text="AddressProperties"}


*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=40)*

<p>Properties of an IP address.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="AddressProperties.preferred_lifetime_info">
            <td>1</td>
            <td><code>preferred_lifetime_info</code></td>
            <td>
                <code><a class='link' href='#PreferredLifetimeInfo'>PreferredLifetimeInfo</a></code>
            </td>
            <td><p>Information about the preferred lifetime of the address.</p>
<p>If not set, interpreted as
<code>PreferredLifetimeInfo.preferred_lifetime_end = zx.time.INFINITE</code>.</p>

</td>
        </tr><tr id="AddressProperties.valid_lifetime_end">
            <td>2</td>
            <td><code>valid_lifetime_end</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The end of the valid lifetime of the address.</p>
<p>The address should <em>not</em> be considered invalid if <code>zx.time</code> is in the
past. <code>valid_lifetime_end</code> is exchanged as a means to inform the
deadline where invalidation is expected to happen.</p>
<p>Refers to the valid lifetime of the address, as defined in
<a href="https://tools.ietf.org/html/rfc4862#section-2">RFC 4862, section 2</a>.</p>
<p>Must be greater than 0. If <code>zx.time.INFINITE</code>, the valid lifetime does
not expire.</p>
<p>If not set, interpreted as <code>zx.time.INFINITE</code>.</p>

</td>
        </tr></table>

### Options  {#Options data-text="Options"}


*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=145)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Options.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
            <td><p>New interface name.</p>
<p>If not set, an implementation-defined name will be selected.</p>

</td>
        </tr><tr id="Options.metric">
            <td>2</td>
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The default metric value used for routes through this interface.</p>
<p>If not set, interpreted as 0.</p>

</td>
        </tr></table>



## **UNIONS**

### Control_Disable_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Control_Disable_Result data-text="Control_Disable_Result"}
*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=70)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Control_Disable_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Control_Disable_Response'>Control_Disable_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Control_Disable_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Control_Disable_Error'>Control_Disable_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Control_Enable_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Control_Enable_Result data-text="Control_Enable_Result"}
*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=62)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Control_Enable_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Control_Enable_Response'>Control_Enable_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Control_Enable_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Control_Enable_Error'>Control_Enable_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Control_RemoveAddress_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Control_RemoveAddress_Result data-text="Control_RemoveAddress_Result"}
*Defined in [fuchsia.net.interfaces.admin/control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/control.fidl;l=47)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Control_RemoveAddress_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Control_RemoveAddress_Response'>Control_RemoveAddress_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Control_RemoveAddress_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Control_RemoveAddress_Error'>Control_RemoveAddress_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PreferredLifetimeInfo [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PreferredLifetimeInfo data-text="PreferredLifetimeInfo"}
*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=11)*

<p>Information about the preferred lifetime of an IP address.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="PreferredLifetimeInfo.preferred_lifetime_end">
            <td>1</td>
            <td><code>preferred_lifetime_end</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The end of the preferred lifetime of the address.</p>
<p>The address should <em>not</em> be considered deprecated if <code>zx.time</code> is in
the past. <code>preferred_lifetime_end</code> is exchanged as a means to inform
the deadline where deprecation is expected to happen.</p>
<p>Refers to the preferred lifetime of the address, as defined in
<a href="https://tools.ietf.org/html/rfc4862#section-2">RFC 4862, section 2</a>.</p>
<p>Must be greater than 0. If <code>zx.time.INFINITE</code>, the preferred lifetime
does not expire.</p>

</td>
        </tr><tr id="PreferredLifetimeInfo.deprecated">
            <td>2</td>
            <td><code>deprecated</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Set if the address is deprecated.</p>
<p>When deprecated, the address should no longer be used for initiating
new connection unless explicitly requested, or if no other
non-deprecated addresses are assigned (as described in
<a href="https://tools.ietf.org/html/rfc4862#section-1">RFC 4862, section 1</a>).</p>
<p>Once deprecated, an address can became undeprecated if its preferred
lifetime is extended.</p>
<p>This field is used to signal that the address should be deprecated.</p>

</td>
        </tr></table>







