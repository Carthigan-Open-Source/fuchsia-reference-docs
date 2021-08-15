<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.net.interfaces.admin



## **PROTOCOLS**

## AddressStateProvider {#AddressStateProvider}
*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=104)*

<p>Offers state information about an IP address.</p>
<p>This protocol encodes the underlying object's lifetime in both directions;
the underlying object is alive iff both ends of the protocol are open. That
is:</p>
<ul>
<li>Closing the client end causes the object to be destroyed.</li>
<li>Observing a closure of the server end indicates the object no longer
exists.</li>
</ul>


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
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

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
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#AddressStateProvider.WatchAddressAssignmentState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>assignment_state</code></td>
            <td>
                <code><a class='link' href='#AddressAssignmentState'>AddressAssignmentState</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Empty  {#Empty data-text="Empty"}
*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### AddressAssignmentState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AddressAssignmentState}
Type: <code>uint32</code>

*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=64)*

<p>Assignment state of an IP address.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AddressAssignmentState.TENTATIVE">
            <td><code>TENTATIVE</code></td>
            <td><code>0</code></td>
            <td><p>Address assignment is in progress, e.g. Duplicate Address Detection
is being performed. The address cannot be used when in this state
(cannot bind to it yet or receive packets destined to it).</p>
<p>The Duplicate Address Detection mechanism is described in
<a href="https://tools.ietf.org/html/rfc4862#section-5.4">RFC 4862, section 5.4</a></p>

</td>
        </tr><tr id="AddressAssignmentState.ASSIGNED">
            <td><code>ASSIGNED</code></td>
            <td><code>1</code></td>
            <td><p>The address is assigned to an interface.</p>

</td>
        </tr><tr id="AddressAssignmentState.UNAVAILABLE">
            <td><code>UNAVAILABLE</code></td>
            <td><code>2</code></td>
            <td><p>The address is unavailable, e.g. if the interface holding the address
is offline.</p>

</td>
        </tr></table>

### AddressRemovalReason [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AddressRemovalReason}
Type: <code>uint32</code>

*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=82)*

<p>Reasons from IP address removal.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AddressRemovalReason.DAD_FAILED">
            <td><code>DAD_FAILED</code></td>
            <td><code>1</code></td>
            <td><p>Duplicate Address Detection failed.</p>
<p>A neighbor was found to hold the address.</p>

</td>
        </tr><tr id="AddressRemovalReason.ALREADY_ASSIGNED">
            <td><code>ALREADY_ASSIGNED</code></td>
            <td><code>2</code></td>
            <td><p>The address is already assigned on a local interface.</p>

</td>
        </tr><tr id="AddressRemovalReason.REMOVED">
            <td><code>REMOVED</code></td>
            <td><code>3</code></td>
            <td><p>The address was removed from the interface.</p>

</td>
        </tr></table>



## **TABLES**

### AddressParameters [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AddressParameters data-text="AddressParameters"}


*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=144)*

<p>Address assignment parameters.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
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
        </tr><tr id="AddressParameters.address_state_provider">
            <td>3</td>
            <td><code>address_state_provider</code></td>
            <td>
                <code>request&lt;<a class='link' href='#AddressStateProvider'>AddressStateProvider</a>&gt;</code>
            </td>
            <td><p>Used for exchanging state information about the address.</p>
<p>Optional.</p>

</td>
        </tr></table>

### AddressProperties  {#AddressProperties data-text="AddressProperties"}


*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=40)*

<p>Properties of an IP address.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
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



## **UNIONS**

### PreferredLifetimeInfo [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PreferredLifetimeInfo data-text="PreferredLifetimeInfo"}
*Defined in [fuchsia.net.interfaces.admin/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.interfaces.admin/address.fidl;l=11)*

<p>Information about the preferred lifetime of an IP address.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PreferredLifetimeInfo.preferred_lifetime_end">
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







