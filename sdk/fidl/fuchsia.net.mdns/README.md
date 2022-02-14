<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.net.mdns


## **PROTOCOLS**

## PublicationResponder {#PublicationResponder}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=303)*
<p>Client-supplied publication responder interface.</p>

### OnPublication {#PublicationResponder.OnPublication}

<p>Provides instance information for initial announcements and query
responses relating to the service instance specified in
<code>Publisher.PublishServiceInstance</code>.  If the publication relates to a
subtype of the service, <code>subtype</code> contains the subtype, otherwise
it is null. If <code>publication</code> is null, no announcement or response is
transmitted. Strings in <code>text</code> are transmitted in the TXT record.</p>

#### Request {#PublicationResponder.OnPublication_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>publication_cause</code></td>
            <td>
                <code><a class='link' href='#PublicationCause'>PublicationCause</a></code>
            </td>
        </tr>
        <tr>
            <td><code>subtype</code></td>
            <td>
                <code><a class='link' href='#subtype_name'>subtype_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>source_addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a>&gt;[64]</code>
            </td>
        </tr>
</table>


#### Response {#PublicationResponder.OnPublication_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>publication</code></td>
            <td>
                <code><a class='link' href='#Publication'>Publication</a>?</code>
            </td>
        </tr>
</table>

### Reannounce {#PublicationResponder.Reannounce}

<p>Initiates reannouncement of the service instance due to a change in the
instance's port number or text strings. All announcements are filtered
through <code>OnPublication</code>, which replies with the new port and text
values.</p>


#### Response {#PublicationResponder.Reannounce_Response}

&lt;EMPTY&gt;

### SetSubtypes {#PublicationResponder.SetSubtypes}

<p>Sets the subtypes for the service instance. The specified subtypes will
be announced subject to filtering through the responder. The initial
subtype collection is empty.</p>


#### Response {#PublicationResponder.SetSubtypes_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>subtypes</code></td>
            <td>
                <code>vector&lt;string&gt;[256]</code>
            </td>
        </tr>
</table>

## PublicationResponder2 {#PublicationResponder2}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=347)*
<p>Client-supplied publication responder interface.</p>

### OnPublication {#PublicationResponder2.OnPublication}

<p>Provides instance information for initial announcements and query
responses relating to the service instance specified in
<code>Publisher.PublishServiceInstance</code>. <code>query</code> indicates whether data is
requested for an initial announcement (false) or in response to a query
(true). If the publication relates to a subtype of the service,
<code>subtype</code> contains the subtype, otherwise it is null. If <code>publication</code>
is null, no announcement or response is transmitted. Strings in <code>text</code>
are transmitted in the TXT record.</p>

#### Request {#PublicationResponder2.OnPublication_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>query</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>subtype</code></td>
            <td>
                <code><a class='link' href='#subtype_name'>subtype_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>source_addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a>&gt;[64]</code>
            </td>
        </tr>
</table>


#### Response {#PublicationResponder2.OnPublication_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>publication</code></td>
            <td>
                <code><a class='link' href='#Publication'>Publication</a>?</code>
            </td>
        </tr>
</table>

### Reannounce {#PublicationResponder2.Reannounce}

<p>Initiates reannouncement of the service instance due to a change in the
instance's port number or text strings. All announcements are filtered
through <code>OnPublication</code>, which replies with the new port and text
values.</p>


#### Response {#PublicationResponder2.Reannounce_Response}

&lt;EMPTY&gt;

### SetSubtypes {#PublicationResponder2.SetSubtypes}

<p>Sets the subtypes for the service instance. The specified subtypes will
be announced subject to filtering through the responder. The initial
subtype collection is empty.</p>


#### Response {#PublicationResponder2.SetSubtypes_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>subtypes</code></td>
            <td>
                <code>vector&lt;string&gt;[256]</code>
            </td>
        </tr>
</table>

## Publisher {#Publisher}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=94)*
<p>Discoverable protocol for publishing service instances.</p>

### PublishServiceInstance {#Publisher.PublishServiceInstance}

<p>Publishes a service instance. <code>publication_responder</code> is consulted via its
<code>OnPublication</code> method for initial announcements and to answer queries.
The service is published until the <code>publication_responder</code> channel closes. In
addition to announcements and queries for the service type, all queries
for subtypes are answered subject to filtering through the responder.
<code>perform_probe</code> indicates whether a probe for a conflicting instance
should be performed before publishing the instance. This value should
be <code>true</code> unless the instance name is known to be unique.</p>
<p>If a service with the same service and instance names is already published, the
old publication will be terminated, and the responder channel for the old
publication will be closed.</p>

#### Request {#Publisher.PublishServiceInstance_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#service_name'>service_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#instance_name'>instance_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>media</code></td>
            <td>
                <code><a class='link' href='#Media'>Media</a></code>
            </td>
        </tr>
        <tr>
            <td><code>perform_probe</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>publication_responder</code></td>
            <td>
                <code><a class='link' href='#PublicationResponder'>PublicationResponder</a></code>
            </td>
        </tr>
</table>


#### Response {#Publisher.PublishServiceInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Publisher_PublishServiceInstance_Result'>Publisher_PublishServiceInstance_Result</a></code>
            </td>
        </tr>
</table>

### PublishServiceInstance2 {#Publisher.PublishServiceInstance2}

<p>Publishes a service instance. <code>publication_responder</code> is consulted via its
<code>OnPublication</code> method for initial announcements and to answer queries.
The service is published until the <code>publication_responder</code> channel closes. In
addition to announcements and queries for the service type, all queries
for subtypes are answered subject to filtering through the responder.
<code>perform_probe</code> indicates whether a probe for a conflicting instance
should be performed before publishing the instance. This value should
be <code>true</code> unless the instance name is known to be unique.</p>
<p>If a service with the same service and instance names is already published, the
old publication will be terminated, and the responder channel for the old
publication will be closed.</p>
<p><b>DEPRECATED </b></p>
#### Request {#Publisher.PublishServiceInstance2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#service_name'>service_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#instance_name'>instance_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>perform_probe</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>publication_responder</code></td>
            <td>
                <code><a class='link' href='#PublicationResponder2'>PublicationResponder2</a></code>
            </td>
        </tr>
</table>


#### Response {#Publisher.PublishServiceInstance2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Publisher_PublishServiceInstance2_Result'>Publisher_PublishServiceInstance2_Result</a></code>
            </td>
        </tr>
</table>

## Resolver {#Resolver}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=54)*
<p>Discoverable protocol for resolving host names to IP addresses.</p>

### ResolveHostName {#Resolver.ResolveHostName}

<p>Gets the addresses for the specified host. <code>timeout</code> specifies how long
the service should wait before giving up when waiting for a response to
a resolution query. In typical use, a timeout of two or three seconds
is recommended.</p>
<p>A successful resolution may return one or both addresses. An
unsuccessful resolution is indicated when both addresses are null.</p>

#### Request {#Resolver.ResolveHostName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>host</code></td>
            <td>
                <code><a class='link' href='#host_name'>host_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr>
</table>


#### Response {#Resolver.ResolveHostName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>v4_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a>?</code>
            </td>
        </tr>
        <tr>
            <td><code>v6_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6Address'>Ipv6Address</a>?</code>
            </td>
        </tr>
</table>

## ServiceInstanceResolver {#ServiceInstanceResolver}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=140)*
<p>Discoverable protocol for resolving service instances.</p>

### ResolveServiceInstance2 {#ServiceInstanceResolver.ResolveServiceInstance2}

<p>Resolves a specific service instance by sending an SRV query and returns
the endpoints, target and text records.</p>
<p>A successful resolution will return target and at least one endpoint.
Unsuccessful resolution occurs when either the service instance doesn't respond or
there is no endpoint (IP &amp; port).</p>

#### Request {#ServiceInstanceResolver.ResolveServiceInstance2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#service_name'>service_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#instance_name'>instance_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceInstanceResolver.ResolveServiceInstance2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ServiceInstanceResolver_ResolveServiceInstance2_Result'>ServiceInstanceResolver_ResolveServiceInstance2_Result</a></code>
            </td>
        </tr>
</table>

## ServiceSubscriber {#ServiceSubscriber}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=185)*
<p>Client-implemented interface for subscribers. Method replies are used to
throttle traffic. The service won't necessarily wait for a reply before
calling another method.</p>

### OnInstanceChanged {#ServiceSubscriber.OnInstanceChanged}

<p>Notifies the subscriber that addresses or text for a known service
instance have changed.</p>

#### Request {#ServiceSubscriber.OnInstanceChanged_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#ServiceInstance'>ServiceInstance</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceSubscriber.OnInstanceChanged_Response}

&lt;EMPTY&gt;

### OnInstanceDiscovered {#ServiceSubscriber.OnInstanceDiscovered}

<p>Notifies the subscriber that a service instance has been discovered.</p>

#### Request {#ServiceSubscriber.OnInstanceDiscovered_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#ServiceInstance'>ServiceInstance</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceSubscriber.OnInstanceDiscovered_Response}

&lt;EMPTY&gt;

### OnInstanceLost {#ServiceSubscriber.OnInstanceLost}

<p>Notifies the subscriber that a known service instance has been lost.</p>

#### Request {#ServiceSubscriber.OnInstanceLost_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#service_name'>service_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#instance_name'>instance_name</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceSubscriber.OnInstanceLost_Response}

&lt;EMPTY&gt;

### OnQuery {#ServiceSubscriber.OnQuery}

<p>Notifies the subscriber that a PTR query has been sent.</p>

#### Request {#ServiceSubscriber.OnQuery_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>resource_type</code></td>
            <td>
                <code><a class='link' href='#ResourceType'>ResourceType</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceSubscriber.OnQuery_Response}

&lt;EMPTY&gt;

## ServiceSubscriber2 {#ServiceSubscriber2}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=212)*
<p>Client-implemented interface for subscribers. Method replies are used to
throttle traffic. The service won't necessarily wait for a reply before
calling another method.</p>

### OnInstanceChanged {#ServiceSubscriber2.OnInstanceChanged}

<p>Notifies the subscriber that addresses or text for a known service
instance have changed.</p>

#### Request {#ServiceSubscriber2.OnInstanceChanged_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#ServiceInstance2'>ServiceInstance2</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceSubscriber2.OnInstanceChanged_Response}

&lt;EMPTY&gt;

### OnInstanceDiscovered {#ServiceSubscriber2.OnInstanceDiscovered}

<p>Notifies the subscriber that a service instance has been discovered.</p>

#### Request {#ServiceSubscriber2.OnInstanceDiscovered_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#ServiceInstance2'>ServiceInstance2</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceSubscriber2.OnInstanceDiscovered_Response}

&lt;EMPTY&gt;

### OnInstanceLost {#ServiceSubscriber2.OnInstanceLost}

<p>Notifies the subscriber that a known service instance has been lost.</p>

#### Request {#ServiceSubscriber2.OnInstanceLost_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#service_name'>service_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#instance_name'>instance_name</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceSubscriber2.OnInstanceLost_Response}

&lt;EMPTY&gt;

### OnQuery {#ServiceSubscriber2.OnQuery}

<p>Notifies the subscriber that a PTR query has been sent.</p>

#### Request {#ServiceSubscriber2.OnQuery_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>resource_type</code></td>
            <td>
                <code><a class='link' href='#ResourceType'>ResourceType</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceSubscriber2.OnQuery_Response}

&lt;EMPTY&gt;

## Subscriber {#Subscriber}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=73)*
<p>Discoverable protocol for finding service instances.</p>

### SubscribeToService {#Subscriber.SubscribeToService}

<p>Subscribes to a service. The subscription lasts until <code>subscriber</code> is
unbound.</p>

#### Request {#Subscriber.SubscribeToService_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#service_name'>service_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>subscriber</code></td>
            <td>
                <code><a class='link' href='#ServiceSubscriber'>ServiceSubscriber</a></code>
            </td>
        </tr>
</table>


### SubscribeToService2 {#Subscriber.SubscribeToService2}

<p>Subscribes to a service. The subscription lasts until <code>subscriber</code> is
unbound.</p>
<p><b>DEPRECATED </b></p>
#### Request {#Subscriber.SubscribeToService2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#service_name'>service_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>subscriber</code></td>
            <td>
                <code><a class='link' href='#ServiceSubscriber2'>ServiceSubscriber2</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Publication  {#Publication data-text="Publication"}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=383)*
<p>Describes an initial instance announcement or query response. In typical
use, the default SRV priority, SRV weight and TTL values should be used. TTL
values are rounded down to the nearest second. TTL values less than one
second are not permitted and will result in the <code>PublicationResponder</code>
channel being closed.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Publication.port">
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The port at which the service instance is addressable.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Publication.text">
            <td><code>text</code></td>
            <td>
                <code>vector&lt;string&gt;[256]</code>
            </td>
            <td><p>Text strings describing the instance.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Publication.srv_priority">
            <td><code>srv_priority</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The priority of the SRV resource record for this publication. See
<a href="https://tools.ietf.org/html/rfc6763">RFC6763</a> for details.</p>
</td>
            <td><a class='link' href='#DEFAULT_SRV_PRIORITY'>DEFAULT_SRV_PRIORITY</a></td>
        </tr>
        <tr id="Publication.srv_weight">
            <td><code>srv_weight</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The weight of the SRV resource record for this publication. See
<a href="https://tools.ietf.org/html/rfc6763">RFC6763</a> for details.</p>
</td>
            <td><a class='link' href='#DEFAULT_SRV_WEIGHT'>DEFAULT_SRV_WEIGHT</a></td>
        </tr>
        <tr id="Publication.ptr_ttl">
            <td><code>ptr_ttl</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Time-to-live for PTR resource records.</p>
</td>
            <td><a class='link' href='#DEFAULT_PTR_TTL'>DEFAULT_PTR_TTL</a></td>
        </tr>
        <tr id="Publication.srv_ttl">
            <td><code>srv_ttl</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Time-to-live for SRV resource records.</p>
</td>
            <td><a class='link' href='#DEFAULT_SRV_TTL'>DEFAULT_SRV_TTL</a></td>
        </tr>
        <tr id="Publication.txt_ttl">
            <td><code>txt_ttl</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Time-to-live for TXT resource records.</p>
</td>
            <td><a class='link' href='#DEFAULT_TXT_TTL'>DEFAULT_TXT_TTL</a></td>
        </tr>
</table>

### Publisher_PublishServiceInstance2_Response  {#Publisher_PublishServiceInstance2_Response data-text="Publisher_PublishServiceInstance2_Response"}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=135)*

&lt;EMPTY&gt;

### Publisher_PublishServiceInstance_Response  {#Publisher_PublishServiceInstance_Response data-text="Publisher_PublishServiceInstance_Response"}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=114)*

&lt;EMPTY&gt;

### ServiceInstanceResolver_ResolveServiceInstance2_Response  {#ServiceInstanceResolver_ResolveServiceInstance2_Response data-text="ServiceInstanceResolver_ResolveServiceInstance2_Response"}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=151)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ServiceInstanceResolver_ResolveServiceInstance2_Response.instance">
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#ServiceInstance2'>ServiceInstance2</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

## **ENUMS**

### Error [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>int32</code>

*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=166)*
<p>Error values for instance publishing.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.INVALID_SERVICE_NAME">
<td><h3 id="Error.INVALID_SERVICE_NAME" class="add-link hide-from-toc">INVALID_SERVICE_NAME</h3></td>
            <td><code>1</code></td>
            <td><p>The specified service name is invalid.</p>
</td>
        </tr>
        <tr id="Error.INVALID_INSTANCE_NAME">
<td><h3 id="Error.INVALID_INSTANCE_NAME" class="add-link hide-from-toc">INVALID_INSTANCE_NAME</h3></td>
            <td><code>2</code></td>
            <td><p>The specified instance name is invalid.</p>
</td>
        </tr>
        <tr id="Error.ALREADY_PUBLISHED_ON_SUBNET">
<td><h3 id="Error.ALREADY_PUBLISHED_ON_SUBNET" class="add-link hide-from-toc">ALREADY_PUBLISHED_ON_SUBNET</h3></td>
            <td><code>4</code></td>
            <td><p>The specified service instance is already being published by another
host on the subnet. This result occurs when an initial probe discovers
a conflicting instance.</p>
</td>
        </tr>
        <tr id="Error.INVALID_MEDIA">
<td><h3 id="Error.INVALID_MEDIA" class="add-link hide-from-toc">INVALID_MEDIA</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
</table>

### PublicationCause [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PublicationCause}
Type: <code>int32</code>

*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=333)*
<p>Describes the cause of a publication.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PublicationCause.ANNOUNCEMENT">
<td><h3 id="PublicationCause.ANNOUNCEMENT" class="add-link hide-from-toc">ANNOUNCEMENT</h3></td>
            <td><code>1</code></td>
            <td><p>Indicates the publication is part of an initial announcement.</p>
</td>
        </tr>
        <tr id="PublicationCause.QUERY_MULTICAST_RESPONSE">
<td><h3 id="PublicationCause.QUERY_MULTICAST_RESPONSE" class="add-link hide-from-toc">QUERY_MULTICAST_RESPONSE</h3></td>
            <td><code>2</code></td>
            <td><p>Indicates the publication is in response to a question that requests a
multicast response.</p>
</td>
        </tr>
        <tr id="PublicationCause.QUERY_UNICAST_RESPONSE">
<td><h3 id="PublicationCause.QUERY_UNICAST_RESPONSE" class="add-link hide-from-toc">QUERY_UNICAST_RESPONSE</h3></td>
            <td><code>3</code></td>
            <td><p>Indicates the publication is in response to a question that requests a
unicast response.</p>
</td>
        </tr>
</table>

### ResourceType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ResourceType}
Type: <code>uint32</code>

*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=237)*
<p>DNS resource types.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ResourceType.PTR">
<td><h3 id="ResourceType.PTR" class="add-link hide-from-toc">PTR</h3></td>
            <td><code>12</code></td>
            <td><p>Domain name pointer.</p>
</td>
        </tr>
        <tr id="ResourceType.ANY">
<td><h3 id="ResourceType.ANY" class="add-link hide-from-toc">ANY</h3></td>
            <td><code>255</code></td>
            <td><p>Any (wildcard) type.</p>
</td>
        </tr>
</table>

## **TABLES**

### ServiceInstance  {#ServiceInstance data-text="ServiceInstance"}


*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=245)*
<p>Describes a service instance.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ServiceInstance.service">
<td><h3 id="ServiceInstance.service" class="add-link hide-from-toc">1</h3></td>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#service_name'>service_name</a></code>
            </td>
            <td><p>The name of the service.</p>
</td>
        </tr>
        <tr id="ServiceInstance.instance">
<td><h3 id="ServiceInstance.instance" class="add-link hide-from-toc">2</h3></td>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#instance_name'>instance_name</a></code>
            </td>
            <td><p>The name of the service instance.</p>
</td>
        </tr>
        <tr id="ServiceInstance.ipv4_endpoint">
<td><h3 id="ServiceInstance.ipv4_endpoint" class="add-link hide-from-toc">3</h3></td>
            <td><code>ipv4_endpoint</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4SocketAddress'>Ipv4SocketAddress</a></code>
            </td>
            <td><p>IPv4 socket address for the service. May be unset.</p>
</td>
        </tr>
        <tr id="ServiceInstance.ipv6_endpoint">
<td><h3 id="ServiceInstance.ipv6_endpoint" class="add-link hide-from-toc">4</h3></td>
            <td><code>ipv6_endpoint</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6SocketAddress'>Ipv6SocketAddress</a></code>
            </td>
            <td><p>IPv6 socket address for the service. May be unset.</p>
</td>
        </tr>
        <tr id="ServiceInstance.text">
<td><h3 id="ServiceInstance.text" class="add-link hide-from-toc">5</h3></td>
            <td><code>text</code></td>
            <td>
                <code>vector&lt;string&gt;[256]</code>
            </td>
            <td><p>Text strings describing the instance.</p>
</td>
        </tr>
        <tr id="ServiceInstance.srv_priority">
<td><h3 id="ServiceInstance.srv_priority" class="add-link hide-from-toc">6</h3></td>
            <td><code>srv_priority</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The priority of the SRV resource record for this publication. See
<a href="https://tools.ietf.org/html/rfc6763">RFC6763</a> for details.</p>
</td>
        </tr>
        <tr id="ServiceInstance.srv_weight">
<td><h3 id="ServiceInstance.srv_weight" class="add-link hide-from-toc">7</h3></td>
            <td><code>srv_weight</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The weight of the SRV resource record for this publication. See
<a href="https://tools.ietf.org/html/rfc6763">RFC6763</a> for details.</p>
</td>
        </tr>
        <tr id="ServiceInstance.target">
<td><h3 id="ServiceInstance.target" class="add-link hide-from-toc">8</h3></td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#host_name'>host_name</a></code>
            </td>
            <td><p>The domain name of the target host.</p>
</td>
        </tr>
</table>

### ServiceInstance2  {#ServiceInstance2 data-text="ServiceInstance2"}


*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=274)*
<p>Describes a service instance.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ServiceInstance2.service">
<td><h3 id="ServiceInstance2.service" class="add-link hide-from-toc">1</h3></td>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#service_name'>service_name</a></code>
            </td>
            <td><p>The name of the service.</p>
</td>
        </tr>
        <tr id="ServiceInstance2.instance">
<td><h3 id="ServiceInstance2.instance" class="add-link hide-from-toc">2</h3></td>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#instance_name'>instance_name</a></code>
            </td>
            <td><p>The name of the service instance.</p>
</td>
        </tr>
        <tr id="ServiceInstance2.ipv4_endpoint">
<td><h3 id="ServiceInstance2.ipv4_endpoint" class="add-link hide-from-toc">3</h3></td>
            <td><code>ipv4_endpoint</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4SocketAddress'>Ipv4SocketAddress</a></code>
            </td>
            <td><p>IPv4 socket address for the service. May be unset.</p>
</td>
        </tr>
        <tr id="ServiceInstance2.ipv6_endpoint">
<td><h3 id="ServiceInstance2.ipv6_endpoint" class="add-link hide-from-toc">4</h3></td>
            <td><code>ipv6_endpoint</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6SocketAddress'>Ipv6SocketAddress</a></code>
            </td>
            <td><p>IPv6 socket address for the service. May be unset.</p>
</td>
        </tr>
        <tr id="ServiceInstance2.text">
<td><h3 id="ServiceInstance2.text" class="add-link hide-from-toc">5</h3></td>
            <td><code>text</code></td>
            <td>
                <code>vector&lt;string&gt;[256]</code>
            </td>
            <td><p>Text strings describing the instance.</p>
</td>
        </tr>
        <tr id="ServiceInstance2.srv_priority">
<td><h3 id="ServiceInstance2.srv_priority" class="add-link hide-from-toc">6</h3></td>
            <td><code>srv_priority</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The priority of the SRV resource record for this publication. See
<a href="https://tools.ietf.org/html/rfc6763">RFC6763</a> for details.</p>
</td>
        </tr>
        <tr id="ServiceInstance2.srv_weight">
<td><h3 id="ServiceInstance2.srv_weight" class="add-link hide-from-toc">7</h3></td>
            <td><code>srv_weight</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The weight of the SRV resource record for this publication. See
<a href="https://tools.ietf.org/html/rfc6763">RFC6763</a> for details.</p>
</td>
        </tr>
        <tr id="ServiceInstance2.target">
<td><h3 id="ServiceInstance2.target" class="add-link hide-from-toc">8</h3></td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#host_name'>host_name</a></code>
            </td>
            <td><p>The domain name of the target host.</p>
</td>
        </tr>
</table>

## **UNIONS**

### Publisher_PublishServiceInstance2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Publisher_PublishServiceInstance2_Result data-text="Publisher_PublishServiceInstance2_Result"}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=135)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Publisher_PublishServiceInstance2_Result.response">
<td><h3 id="Publisher_PublishServiceInstance2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Publisher_PublishServiceInstance2_Response'>Publisher_PublishServiceInstance2_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Publisher_PublishServiceInstance2_Result.err">
<td><h3 id="Publisher_PublishServiceInstance2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Publisher_PublishServiceInstance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Publisher_PublishServiceInstance_Result data-text="Publisher_PublishServiceInstance_Result"}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=114)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Publisher_PublishServiceInstance_Result.response">
<td><h3 id="Publisher_PublishServiceInstance_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Publisher_PublishServiceInstance_Response'>Publisher_PublishServiceInstance_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Publisher_PublishServiceInstance_Result.err">
<td><h3 id="Publisher_PublishServiceInstance_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ServiceInstanceResolver_ResolveServiceInstance2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ServiceInstanceResolver_ResolveServiceInstance2_Result data-text="ServiceInstanceResolver_ResolveServiceInstance2_Result"}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=151)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ServiceInstanceResolver_ResolveServiceInstance2_Result.response">
<td><h3 id="ServiceInstanceResolver_ResolveServiceInstance2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ServiceInstanceResolver_ResolveServiceInstance2_Response'>ServiceInstanceResolver_ResolveServiceInstance2_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ServiceInstanceResolver_ResolveServiceInstance2_Result.err">
<td><h3 id="ServiceInstanceResolver_ResolveServiceInstance2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

## **BITS**

### Media [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Media}
Type: <code>uint32</code>

*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=157)*
<p>Specifies network media on which a service instance should be published.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Media.WIRED">
<td><h3 id="Media.WIRED" class="add-link hide-from-toc">WIRED</h3></td>
            <td>1</td>
            <td><p>Specifies wired interfaces.</p>
</td>
        </tr>
        <tr id="Media.WIRELESS">
<td><h3 id="Media.WIRELESS" class="add-link hide-from-toc">WIRELESS</h3></td>
            <td>2</td>
            <td><p>Specifies wireless interfaces.</p>
</td>
        </tr>
</table>

## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="DEFAULT_PTR_TTL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=410">DEFAULT_PTR_TTL</a></td>
                <td>
                    <code>120000000000</code>
                </td>
                <td><code>int64</code></td>
            <td></td>
        </tr>
        <tr id="DEFAULT_SRV_PRIORITY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=408">DEFAULT_SRV_PRIORITY</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="DEFAULT_SRV_TTL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=411">DEFAULT_SRV_TTL</a></td>
                <td>
                    <code>120000000000</code>
                </td>
                <td><code>int64</code></td>
            <td></td>
        </tr>
        <tr id="DEFAULT_SRV_WEIGHT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=409">DEFAULT_SRV_WEIGHT</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="DEFAULT_TXT_TTL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=412">DEFAULT_TXT_TTL</a></td>
                <td>
                    <code>4500000000000</code>
                </td>
                <td><code>int64</code></td>
            <td></td>
        </tr>
        <tr id="MAX_SUBTYPES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=414">MAX_SUBTYPES</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_TEXT_STRINGS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=413">MAX_TEXT_STRINGS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>
## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="host_name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=27">host_name</a></td>
            <td>
                <code>string</code>[<code>255</code>]</td>
            <td><p>Identifies a host. Host names consist of one or more labels separated by
'.'s. A host name must not end with a '.'. Labels must each be 63 characters
or less (not including the separator) and are UTF-8-encoded. A complete host
name, including separators, must be 255 characters or less.</p>
</td>
        </tr>
        <tr id="instance_name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=40">instance_name</a></td>
            <td>
                <code>string</code>[<code>63</code>]</td>
            <td><p>Identifies a specific instance of a service being published. Instance names
consist of a single label, which is at most 63 characters long and which
contains no '.'s. Instance names are UTF-8-encoded.</p>
</td>
        </tr>
        <tr id="service_name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=35">service_name</a></td>
            <td>
                <code>string</code>[<code>22</code>]</td>
            <td><p>Identifies a (type of) service being published. Service names consist of
two labels, both terminated with a '.'. The first label must start with an
underscore and be 16 characters or less, including the underscore. The
second label must be either '_tcp' or '_udp'. Labels do not contain '.'s.
With underscores and terminators, that makes for a maximum of 22 characters.
Service names are UTF-8-encoded.</p>
</td>
        </tr>
        <tr id="subtype_name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=45">subtype_name</a></td>
            <td>
                <code>string</code>[<code>63</code>]</td>
            <td><p>Identifies a subtype of a service. Subtype names consist of a single label,
which is at most 63 characters long and which contains no '.'s. Subtype
names are UTF-8-encoded.</p>
</td>
        </tr>
        <tr id="txt_string">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=50">txt_string</a></td>
            <td>
                <code>string</code>[<code>255</code>]</td>
            <td><p>Provides description relating to a service instance. In typical use, TXT
strings consist of a key and value separated by '='. TXT strings must be
at most 255 characters long and are UTF-8-encoded.</p>
</td>
        </tr>
</table>