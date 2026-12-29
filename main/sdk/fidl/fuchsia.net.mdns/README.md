<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.net.mdns

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## HostNameResolver {#HostNameResolver}
*Defined in [fuchsia.net.mdns/host_name_resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/host_name_resolver.fidl;l=13)*
<p>Discoverable protocol for resolving host names to IP addresses.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>


### ResolveHostName {#HostNameResolver.ResolveHostName}

<p>Gets the addresses for the specified host.</p>
<ul>
<li>request <code>host</code> the simple name of the host.</li>
<li>request <code>timeout</code> specifies how long the service should wait before giving up when
waiting for a response to a resolution query. In typical use, a timeout of two or three
seconds is recommended.</li>
<li>request <code>options</code> options to be applied to the resolution.</li>
</ul>
<ul>
<li>response <code>addresses</code> the addresses of the specified host, if it was found, an empty vector
if not.</li>
</ul>



#### Request {#HostNameResolver.ResolveHostName_Request}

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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#HostNameResolutionOptions'>HostNameResolutionOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#HostNameResolver.ResolveHostName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HostAddress'>HostAddress</a>&gt;:64</code>
            </td>
        </tr>
</table>

## HostNameSubscriber {#HostNameSubscriber}
*Defined in [fuchsia.net.mdns/host_name_subscriber.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/host_name_subscriber.fidl;l=10)*
<p>Discoverable protocol for subscribing to address changes for given host names.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>


### SubscribeToHostName {#HostNameSubscriber.SubscribeToHostName}

<p>Gets the addresses for the specified host.</p>
<ul>
<li>request <code>host</code> the simple name of the host.</li>
<li>request <code>options</code> options to be applied to the subscription.</li>
<li>request <code>listener</code> client end of the <code>HostNameSubscriptionListener</code> channel.</li>
</ul>



#### Request {#HostNameSubscriber.SubscribeToHostName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>host</code></td>
            <td>
                <code><a class='link' href='#host_name'>host_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#HostNameSubscriptionOptions'>HostNameSubscriptionOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#HostNameSubscriptionListener'>HostNameSubscriptionListener</a></code>
            </td>
        </tr>
</table>


## HostNameSubscriptionListener {#HostNameSubscriptionListener}
*Defined in [fuchsia.net.mdns/host_name_subscriber.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/host_name_subscriber.fidl;l=45)*
<p>Client-implemented interface for subscribers. Method replies are used to
throttle traffic. The service won't necessarily wait for a reply before
calling another method.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>


### OnAddressesChanged {#HostNameSubscriptionListener.OnAddressesChanged}

<p>Notifies the subscriber that the addresses associated with a host name have changed.</p>



#### Request {#HostNameSubscriptionListener.OnAddressesChanged_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HostAddress'>HostAddress</a>&gt;:64</code>
            </td>
        </tr>
</table>


#### Response {#HostNameSubscriptionListener.OnAddressesChanged_Response}

&lt;EMPTY&gt;

## ProxyHostPublisher {#ProxyHostPublisher}
*Defined in [fuchsia.net.mdns/proxy_host_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/proxy_host_publisher.fidl;l=12)*
<p>Discoverable protocol for publishing on behalf of another host.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>


### PublishProxyHost {#ProxyHostPublisher.PublishProxyHost}

<p>Publishes a host name on behalf of a remote host and provides a <code>ServiceInstancePublisher</code>
for publishing service instances on behalf of that host.</p>
<ul>
<li>request <code>host</code> host name to publish.</li>
<li>request <code>addresses</code> addresses to publish for the host name. Each address must be a
routable, non-link-local unicast address. Unspecified, loopback, link-local, multicast,
reserved, broadcast, discard-only, deprecated site-local, and embedded-IPv4 (IPv4-mapped,
IPv4-translated, and deprecated IPv4-compatible) addresses are rejected by closing the
channel with <code>ZX_ERR_INVALID_ARGS</code>. An empty vector is permitted.</li>
<li>request <code>options</code> options to be applied to the publication.</li>
<li>request <code>service_instance_publisher</code> server end of the <code>ServiceInstancePublisher</code> for
the proxied host.</li>
</ul>
<p>This method causes the service to publish the host name at the specified addresses. The
actual host must not be present on any relevant links or there will be a conflict. A probe
is always performed to verify that the host name isn't otherwise published, even if the
<code>perform_probe</code> option is set to <code>false</code>.</p>
<p>The proxy host created by this method persists until the <code>ServiceInstancePublisher</code>
channel is closed.</p>



#### Request {#ProxyHostPublisher.PublishProxyHost_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>host</code></td>
            <td>
                <code><a class='link' href='#host_name'>host_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a>&gt;:64</code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ProxyHostPublicationOptions'>ProxyHostPublicationOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>service_instance_publisher</code></td>
            <td>
                <code>server_end:<a class='link' href='#ServiceInstancePublisher'>ServiceInstancePublisher</a></code>
            </td>
        </tr>
</table>


#### Response {#ProxyHostPublisher.PublishProxyHost_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProxyHostPublisher_PublishProxyHost_Result'>ProxyHostPublisher_PublishProxyHost_Result</a></code>
            </td>
        </tr>
</table>

## PublicationResponder {#PublicationResponder}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=106)*
<p>Client-supplied publication responder interface.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>


### OnPublication {#PublicationResponder.OnPublication}

<p>Provides instance information for initial announcements and query
responses relating to the service instance specified in
<code>ServiceInstancePublisher.PublishServiceInstance</code>.  If the publication relates to a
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
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a>&gt;:64</code>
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
                <code>vector&lt;<a class='link' href='#subtype_name'>subtype_name</a>&gt;:256</code>
            </td>
        </tr>
</table>

## Publisher {#Publisher}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=82)*
<p>Discoverable protocol for publishing service instances.
Deprecated: use ServiceInstancePublisher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>


### PublishServiceInstance {#Publisher.PublishServiceInstance}

<p>Publishes a service instance. <code>publication_responder</code> is consulted via its
<code>OnPublication</code> method for initial announcements and to answer queries.
The service is published until the <code>publication_responder</code> channel closes. In
addition to announcements and queries for the service type, all queries
for subtypes are answered subject to filtering through the responder.
<code>perform_probe</code> is ignored; a probe for a conflicting instance is
always performed before publishing the instance, even when <code>false</code>, to
enforce RFC 6762 conflict resolution.</p>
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
                <code>client_end:<a class='link' href='#PublicationResponder'>PublicationResponder</a></code>
            </td>
        </tr>
</table>


#### Response {#Publisher.PublishServiceInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Publisher_PublishServiceInstance_Result'>Publisher_PublishServiceInstance_Result</a></code>
            </td>
        </tr>
</table>

## Resolver {#Resolver}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=20)*
<p>Discoverable protocol for resolving host names to IP addresses.
Deprecated: use HostNameResolver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>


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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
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

## ServiceInstancePublicationResponder {#ServiceInstancePublicationResponder}
*Defined in [fuchsia.net.mdns/service_instance_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_publisher.fidl;l=84)*
<p>Client-supplied publication responder interface.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>


### OnPublication {#ServiceInstancePublicationResponder.OnPublication}

<p>Provides instance information for initial announcements and query
responses relating to the service instance specified in
<code>ServiceInstancePublisher.PublishServiceInstance</code>.</p>
<ul>
<li>request <code>publication_cause</code> the action that motivates this publication.</li>
<li>request <code>subtype</code> the subtype if the publication relates to a subtype of the service,
otherwise null.</li>
<li>request <code>source_addresses</code> addresses from which queries arrived, if applicable.</li>
</ul>
<ul>
<li>response <code>publication</code> the desired publication. Strings in <code>publication.text</code> are sent
in the TXT resource.</li>
</ul>
<ul>
<li>error indicates the publication should not be sent.</li>
</ul>
<p>If no publication should be sent, this method should return a <code>DO_NOT_RESPOND</code> error.</p>



#### Request {#ServiceInstancePublicationResponder.OnPublication_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>publication_cause</code></td>
            <td>
                <code><a class='link' href='#ServiceInstancePublicationCause'>ServiceInstancePublicationCause</a></code>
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
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a>&gt;:64</code>
            </td>
        </tr>
</table>


#### Response {#ServiceInstancePublicationResponder.OnPublication_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ServiceInstancePublicationResponder_OnPublication_Result'>ServiceInstancePublicationResponder_OnPublication_Result</a></code>
            </td>
        </tr>
</table>

### Reannounce {#ServiceInstancePublicationResponder.Reannounce}

<p>Initiates reannouncement of the service instance due to a change in the
instance's port number or text strings. All announcements are filtered
through <code>OnPublication</code>, which replies with the new port and text
values.</p>




#### Response {#ServiceInstancePublicationResponder.Reannounce_Response}

&lt;EMPTY&gt;

### SetSubtypes {#ServiceInstancePublicationResponder.SetSubtypes}

<p>Sets the subtypes for the service instance. The specified subtypes will
be announced subject to filtering through the responder. The initial
subtype collection is empty.</p>




#### Response {#ServiceInstancePublicationResponder.SetSubtypes_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>subtypes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#subtype_name'>subtype_name</a>&gt;:256</code>
            </td>
        </tr>
</table>

## ServiceInstancePublisher {#ServiceInstancePublisher}
*Defined in [fuchsia.net.mdns/service_instance_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_publisher.fidl;l=13)*
<p>Discoverable protocol for publishing service instances.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>


### PublishServiceInstance {#ServiceInstancePublisher.PublishServiceInstance}

<p>Publishes a service instance. <code>publication_responder</code> is consulted via its
<code>OnPublication</code> method for initial announcements and to answer queries.
The service is published until the <code>publication_responder</code> channel closes. In
addition to announcements and queries for the service type, all queries
for subtypes are answered subject to filtering through the responder.</p>
<ul>
<li>request <code>service</code> name of the type of service to be published. For example, cast uses
'_googlecast._tcp.'.</li>
<li>request <code>instance</code> name of the instance to be published. This is often a descriptive name
such as <code>Office Printer</code> or a name containing a large random number.</li>
<li>request <code>options</code> options to be applied to the publication.</li>
<li>request <code>publication_responder</code> client end of the <code>ServiceInstancePublicationResponder</code>
channel consulted when formulating service instance announcements and query responses.</li>
</ul>
<ul>
<li>error reason the requested operation failed.</li>
</ul>
<p>If a service with the same service and instance names is already published, the
old publication will be terminated, and the responder channel for the old
publication will be closed.</p>



#### Request {#ServiceInstancePublisher.PublishServiceInstance_Request}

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
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ServiceInstancePublicationOptions'>ServiceInstancePublicationOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>publication_responder</code></td>
            <td>
                <code>client_end:<a class='link' href='#ServiceInstancePublicationResponder'>ServiceInstancePublicationResponder</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceInstancePublisher.PublishServiceInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ServiceInstancePublisher_PublishServiceInstance_Result'>ServiceInstancePublisher_PublishServiceInstance_Result</a></code>
            </td>
        </tr>
</table>

## ServiceInstanceResolver {#ServiceInstanceResolver}
*Defined in [fuchsia.net.mdns/service_instance_resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_resolver.fidl;l=11)*
<p>Discoverable protocol for resolving service instances.</p>


### ResolveServiceInstance {#ServiceInstanceResolver.ResolveServiceInstance}

<p>Resolves a specific service instance by sending an SRV query and returns
the endpoints, target and text records.</p>
<ul>
<li>request <code>service</code> name of the type of service to be resolved. For example, cast uses
'_googlecast._tcp.'.</li>
<li>request <code>instance</code> name of the instance to be resolved. This is often a descriptive name
such as <code>Office Printer</code> or a name containing a large random number.</li>
<li>request <code>timeout</code> specifies how long the service should wait before giving up when
waiting for a response to a resolution query.</li>
<li>request <code>options</code> options to be applied to the resolution.</li>
</ul>
<p>A successful resolution will return target and at least one endpoint.
Unsuccessful resolution occurs when either the service instance doesn't respond or
there is no endpoint (IP &amp; port).</p>



#### Request {#ServiceInstanceResolver.ResolveServiceInstance_Request}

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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ServiceInstanceResolutionOptions'>ServiceInstanceResolutionOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceInstanceResolver.ResolveServiceInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#ServiceInstance'>ServiceInstance</a></code>
            </td>
        </tr>
</table>

## ServiceSubscriber {#ServiceSubscriber}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=54)*
<p>Client-implemented interface for subscribers. Method replies are used to
throttle traffic. The service won't necessarily wait for a reply before
calling another method.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>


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
*Defined in [fuchsia.net.mdns/service_subscriber.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_subscriber.fidl;l=11)*
<p>Discoverable protocol for finding service instances.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>


### SubscribeToAllServices {#ServiceSubscriber2.SubscribeToAllServices}

<p>Subscribes to all services. The subscription lasts until <code>subscriber</code> is unbound.</p>
<ul>
<li>request <code>options</code> options to be applied to the subscription.</li>
<li>request <code>listener</code> client end of the <code>ServiceSubscriptionListener</code> channel.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>



#### Request {#ServiceSubscriber2.SubscribeToAllServices_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ServiceSubscriptionOptions'>ServiceSubscriptionOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#ServiceSubscriptionListener'>ServiceSubscriptionListener</a></code>
            </td>
        </tr>
</table>


### SubscribeToService {#ServiceSubscriber2.SubscribeToService}

<p>Subscribes to a service. The subscription lasts until <code>subscriber</code> is unbound.</p>
<ul>
<li>request <code>service</code> name of the type of service to which to subscribe. For example, cast
uses '_googlecast._tcp.'. If this value is not a valid service name, <code>subscriber</code> is
closed immediately and an error message is logged.</li>
<li>request <code>options</code> options to be applied to the subscription.</li>
<li>request <code>listener</code> client end of the <code>ServiceSubscriptionListener</code> channel.</li>
</ul>



#### Request {#ServiceSubscriber2.SubscribeToService_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#service_name'>service_name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ServiceSubscriptionOptions'>ServiceSubscriptionOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#ServiceSubscriptionListener'>ServiceSubscriptionListener</a></code>
            </td>
        </tr>
</table>


## ServiceSubscriptionListener {#ServiceSubscriptionListener}
*Defined in [fuchsia.net.mdns/service_subscriber.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_subscriber.fidl;l=59)*
<p>Client-implemented interface for subscribers. Method replies are used to
throttle traffic. The service won't necessarily wait for a reply before
calling another method.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>


### OnInstanceChanged {#ServiceSubscriptionListener.OnInstanceChanged}

<p>Notifies the subscriber that addresses or text for a known service
instance have changed.</p>



#### Request {#ServiceSubscriptionListener.OnInstanceChanged_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#ServiceInstance'>ServiceInstance</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceSubscriptionListener.OnInstanceChanged_Response}

&lt;EMPTY&gt;

### OnInstanceDiscovered {#ServiceSubscriptionListener.OnInstanceDiscovered}

<p>Notifies the subscriber that a service instance has been discovered.</p>



#### Request {#ServiceSubscriptionListener.OnInstanceDiscovered_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#ServiceInstance'>ServiceInstance</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceSubscriptionListener.OnInstanceDiscovered_Response}

&lt;EMPTY&gt;

### OnInstanceLost {#ServiceSubscriptionListener.OnInstanceLost}

<p>Notifies the subscriber that a known service instance has been lost.</p>



#### Request {#ServiceSubscriptionListener.OnInstanceLost_Request}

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


#### Response {#ServiceSubscriptionListener.OnInstanceLost_Response}

&lt;EMPTY&gt;

### OnQuery {#ServiceSubscriptionListener.OnQuery}

<p>Notifies the subscriber that a PTR query has been sent.</p>



#### Request {#ServiceSubscriptionListener.OnQuery_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>resource_type</code></td>
            <td>
                <code><a class='link' href='#ResourceType'>ResourceType</a></code>
            </td>
        </tr>
</table>


#### Response {#ServiceSubscriptionListener.OnQuery_Response}

&lt;EMPTY&gt;

## Subscriber {#Subscriber}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=41)*
<p>Discoverable protocol for finding service instances.
Deprecated: use ServiceInstanceSubscriber.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>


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
                <code>client_end:<a class='link' href='#ServiceSubscriber'>ServiceSubscriber</a></code>
            </td>
        </tr>
</table>



## **STRUCTS**

### HostAddress  {#HostAddress data-text="HostAddress"}
*Defined in [fuchsia.net.mdns/host_name_resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/host_name_resolver.fidl;l=53)*
<p>An IPv4 or IPv6 host address with the id of the interface through which the address was
received.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HostAddress.address">
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>IPv4 or IPv6 host address. In the case of the local host, this will be the address of the
interface idenfied by <code>interface</code>. In the case of local proxy hosts, this value will be a
non-link-local address.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="HostAddress.interface">
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceId'>InterfaceId</a></code>
            </td>
            <td><p>Interface through which the address was received. In the case of the local host, this will
be the interface id of the interface whose address is given by <code>address</code>. In the case of
local proxy hosts, this value will be zero.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="HostAddress.ttl">
            <td><code>ttl</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Time-to-live of the relevant A or AAAA resource. In the case of the local host or local
proxy hosts, this value will be 2 minutes, the default A/AAAA TTL.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ProxyHostPublisher_PublishProxyHost_Response  {#ProxyHostPublisher_PublishProxyHost_Response data-text="ProxyHostPublisher_PublishProxyHost_Response"}
*Defined in [fuchsia.net.mdns/proxy_host_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/proxy_host_publisher.fidl;l=38)*

&lt;EMPTY&gt;

### Publication  {#Publication data-text="Publication"}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=156)*
<p>Describes an initial instance announcement or query response. In typical
use, the default SRV priority, SRV weight and TTL values should be used. TTL
values are rounded down to the nearest second. TTL values less than one
second are not permitted and will result in the <code>PublicationResponder</code>
channel being closed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>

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
                <code>vector&lt;<a class='link' href='#txt_string'>txt_string</a>&gt;:256</code>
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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Time-to-live for PTR resource records.</p>
</td>
            <td><a class='link' href='#DEFAULT_PTR_TTL'>DEFAULT_PTR_TTL</a></td>
        </tr>
        <tr id="Publication.srv_ttl">
            <td><code>srv_ttl</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Time-to-live for SRV resource records.</p>
</td>
            <td><a class='link' href='#DEFAULT_SRV_TTL'>DEFAULT_SRV_TTL</a></td>
        </tr>
        <tr id="Publication.txt_ttl">
            <td><code>txt_ttl</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Time-to-live for TXT resource records.</p>
</td>
            <td><a class='link' href='#DEFAULT_TXT_TTL'>DEFAULT_TXT_TTL</a></td>
        </tr>
</table>

### Publisher_PublishServiceInstance_Response  {#Publisher_PublishServiceInstance_Response data-text="Publisher_PublishServiceInstance_Response"}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=101)*

&lt;EMPTY&gt;

### ServiceInstancePublicationResponder_OnPublication_Response  {#ServiceInstancePublicationResponder_OnPublication_Response data-text="ServiceInstancePublicationResponder_OnPublication_Response"}
*Defined in [fuchsia.net.mdns/service_instance_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_publisher.fidl;l=102)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ServiceInstancePublicationResponder_OnPublication_Response.publication">
            <td><code>publication</code></td>
            <td>
                <code><a class='link' href='#ServiceInstancePublication'>ServiceInstancePublication</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ServiceInstancePublisher_PublishServiceInstance_Response  {#ServiceInstancePublisher_PublishServiceInstance_Response data-text="ServiceInstancePublisher_PublishServiceInstance_Response"}
*Defined in [fuchsia.net.mdns/service_instance_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_publisher.fidl;l=37)*

&lt;EMPTY&gt;


## **ENUMS**

### Error [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=199)*
<p>Error values for instance publishing.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>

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

### OnPublicationError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#OnPublicationError data-text="OnPublicationError"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.mdns/service_instance_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_publisher.fidl;l=123)*
<p>Error values for <code>ServiceInstancePublicationResponder.OnPublication</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="OnPublicationError.DO_NOT_RESPOND">
<td><h3 id="OnPublicationError.DO_NOT_RESPOND" class="add-link hide-from-toc">DO_NOT_RESPOND</h3></td>
            <td><code>1</code></td>
            <td><p>Indicates the publisher should not respond to this publication request.</p>
</td>
        </tr>
</table>

### PublicationCause [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PublicationCause data-text="PublicationCause"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=137)*
<p>Describes the cause of a publication.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>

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

### PublishProxyHostError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PublishProxyHostError data-text="PublishProxyHostError"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.mdns/proxy_host_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/proxy_host_publisher.fidl;l=61)*
<p>Error values for <code>ProxyHostPublisher.PublishProxyHost</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PublishProxyHostError.ALREADY_PUBLISHED_LOCALLY">
<td><h3 id="PublishProxyHostError.ALREADY_PUBLISHED_LOCALLY" class="add-link hide-from-toc">ALREADY_PUBLISHED_LOCALLY</h3></td>
            <td><code>1</code></td>
            <td><p>The specified host name is already being published by the mDNS local implementation.</p>
</td>
        </tr>
        <tr id="PublishProxyHostError.ALREADY_PUBLISHED_ON_SUBNET">
<td><h3 id="PublishProxyHostError.ALREADY_PUBLISHED_ON_SUBNET" class="add-link hide-from-toc">ALREADY_PUBLISHED_ON_SUBNET</h3></td>
            <td><code>2</code></td>
            <td><p>The specified host name is already being published by another host on the subnet.
This result occurs when an initial probe discovers a conflicting host name.</p>
</td>
        </tr>
</table>

### PublishServiceInstanceError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PublishServiceInstanceError data-text="PublishServiceInstanceError"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.mdns/service_instance_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_publisher.fidl;l=73)*
<p>Error values for <code>ServiceInstancePublisher.PublishServiceInstance</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PublishServiceInstanceError.ALREADY_PUBLISHED_LOCALLY">
<td><h3 id="PublishServiceInstanceError.ALREADY_PUBLISHED_LOCALLY" class="add-link hide-from-toc">ALREADY_PUBLISHED_LOCALLY</h3></td>
            <td><code>1</code></td>
            <td><p>The specified service instance is already being published by the mDNS local implementation.</p>
</td>
        </tr>
        <tr id="PublishServiceInstanceError.ALREADY_PUBLISHED_ON_SUBNET">
<td><h3 id="PublishServiceInstanceError.ALREADY_PUBLISHED_ON_SUBNET" class="add-link hide-from-toc">ALREADY_PUBLISHED_ON_SUBNET</h3></td>
            <td><code>2</code></td>
            <td><p>The specified service instance is already being published by another host on the subnet.
This result occurs when an initial probe discovers a conflicting service instance.</p>
</td>
        </tr>
</table>

### ResourceType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ResourceType data-text="ResourceType"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.mdns/service_subscriber.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_subscriber.fidl;l=85)*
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

### ServiceInstancePublicationCause [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ServiceInstancePublicationCause data-text="ServiceInstancePublicationCause"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.mdns/service_instance_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_publisher.fidl;l=131)*
<p>Describes the cause of a publication.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ServiceInstancePublicationCause.ANNOUNCEMENT">
<td><h3 id="ServiceInstancePublicationCause.ANNOUNCEMENT" class="add-link hide-from-toc">ANNOUNCEMENT</h3></td>
            <td><code>1</code></td>
            <td><p>Indicates the publication is part of an initial announcement.</p>
</td>
        </tr>
        <tr id="ServiceInstancePublicationCause.QUERY_MULTICAST_RESPONSE">
<td><h3 id="ServiceInstancePublicationCause.QUERY_MULTICAST_RESPONSE" class="add-link hide-from-toc">QUERY_MULTICAST_RESPONSE</h3></td>
            <td><code>2</code></td>
            <td><p>Indicates the publication is in response to a question that requests a
multicast response.</p>
</td>
        </tr>
        <tr id="ServiceInstancePublicationCause.QUERY_UNICAST_RESPONSE">
<td><h3 id="ServiceInstancePublicationCause.QUERY_UNICAST_RESPONSE" class="add-link hide-from-toc">QUERY_UNICAST_RESPONSE</h3></td>
            <td><code>3</code></td>
            <td><p>Indicates the publication is in response to a question that requests a
unicast response.</p>
</td>
        </tr>
</table>


## **TABLES**

### HostNameResolutionOptions  {#HostNameResolutionOptions data-text="HostNameResolutionOptions"}


*Defined in [fuchsia.net.mdns/host_name_resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/host_name_resolver.fidl;l=34)*
<p>Options for <code>HostNameResolver.ResolveHostName</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HostNameResolutionOptions.media">
<td><h3 id="HostNameResolutionOptions.media" class="add-link hide-from-toc">1</h3></td>
            <td><code>media</code></td>
            <td>
                <code><a class='link' href='#Media'>Media</a></code>
            </td>
            <td><p>The media (wired, wireless, both) of the interfaces on which the host name should be
resolved. The default is both wired and wireless media.</p>
</td>
        </tr>
        <tr id="HostNameResolutionOptions.ip_versions">
<td><h3 id="HostNameResolutionOptions.ip_versions" class="add-link hide-from-toc">2</h3></td>
            <td><code>ip_versions</code></td>
            <td>
                <code><a class='link' href='#IpVersions'>IpVersions</a></code>
            </td>
            <td><p>The IP versions (V4, V6, both) with which the host name should resolved. The default
value is both IPv4 and IPv6.</p>
</td>
        </tr>
        <tr id="HostNameResolutionOptions.exclude_local">
<td><h3 id="HostNameResolutionOptions.exclude_local" class="add-link hide-from-toc">3</h3></td>
            <td><code>exclude_local</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="HostNameResolutionOptions.exclude_local_proxies">
<td><h3 id="HostNameResolutionOptions.exclude_local_proxies" class="add-link hide-from-toc">4</h3></td>
            <td><code>exclude_local_proxies</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### HostNameSubscriptionOptions  {#HostNameSubscriptionOptions data-text="HostNameSubscriptionOptions"}


*Defined in [fuchsia.net.mdns/host_name_subscriber.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/host_name_subscriber.fidl;l=25)*
<p>Options for <code>HostNameSubscriber.SubscribeToHostName</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HostNameSubscriptionOptions.media">
<td><h3 id="HostNameSubscriptionOptions.media" class="add-link hide-from-toc">1</h3></td>
            <td><code>media</code></td>
            <td>
                <code><a class='link' href='#Media'>Media</a></code>
            </td>
            <td><p>The media (wired, wireless, both) of the interfaces on which the host name should be
subscribed to. The default is both wired and wireless media.</p>
</td>
        </tr>
        <tr id="HostNameSubscriptionOptions.ip_versions">
<td><h3 id="HostNameSubscriptionOptions.ip_versions" class="add-link hide-from-toc">2</h3></td>
            <td><code>ip_versions</code></td>
            <td>
                <code><a class='link' href='#IpVersions'>IpVersions</a></code>
            </td>
            <td><p>The IP versions (V4, V6, both) with which the host name should subscribe to. The default
value is both IPv4 and IPv6.</p>
</td>
        </tr>
        <tr id="HostNameSubscriptionOptions.exclude_local">
<td><h3 id="HostNameSubscriptionOptions.exclude_local" class="add-link hide-from-toc">3</h3></td>
            <td><code>exclude_local</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="HostNameSubscriptionOptions.exclude_local_proxies">
<td><h3 id="HostNameSubscriptionOptions.exclude_local_proxies" class="add-link hide-from-toc">4</h3></td>
            <td><code>exclude_local_proxies</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### ProxyHostPublicationOptions  {#ProxyHostPublicationOptions data-text="ProxyHostPublicationOptions"}


*Defined in [fuchsia.net.mdns/proxy_host_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/proxy_host_publisher.fidl;l=43)*
<p>Options for <code>ProxyHostPublisher.PublishProxyHost</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProxyHostPublicationOptions.media">
<td><h3 id="ProxyHostPublicationOptions.media" class="add-link hide-from-toc">1</h3></td>
            <td><code>media</code></td>
            <td>
                <code><a class='link' href='#Media'>Media</a></code>
            </td>
            <td><p>The media (wired, wireless, both) of the interfaces on which the host name should be
published. If this value is not supplied, the host name will be published on wired and
wireless media.</p>
</td>
        </tr>
        <tr id="ProxyHostPublicationOptions.ip_versions">
<td><h3 id="ProxyHostPublicationOptions.ip_versions" class="add-link hide-from-toc">2</h3></td>
            <td><code>ip_versions</code></td>
            <td>
                <code><a class='link' href='#IpVersions'>IpVersions</a></code>
            </td>
            <td><p>The IP versions (V4, V6, both) of the interfaces on which the host name should be published.
If this value is not supplied, the host name will be published on interfaces of both IP
versions.</p>
</td>
        </tr>
        <tr id="ProxyHostPublicationOptions.perform_probe">
<td><h3 id="ProxyHostPublicationOptions.perform_probe" class="add-link hide-from-toc">3</h3></td>
            <td><code>perform_probe</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Ignored. Probing for conflicting host names is always performed prior to publishing the
host name, even if this field is set to <code>false</code>, to enforce RFC 6762 conflict resolution.</p>
</td>
        </tr>
</table>

### ServiceInstance  {#ServiceInstance data-text="ServiceInstance"}


*Defined in [fuchsia.net.mdns/common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/common.fidl;l=60)*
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
            <td><p>IPv4 socket address for the service. May be empty. Deprecated: use <code>addresses</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
<p><b>DEPRECATED </b></p></td>
        </tr>
        <tr id="ServiceInstance.ipv6_endpoint">
<td><h3 id="ServiceInstance.ipv6_endpoint" class="add-link hide-from-toc">4</h3></td>
            <td><code>ipv6_endpoint</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6SocketAddress'>Ipv6SocketAddress</a></code>
            </td>
            <td><p>IPv6 socket address for the service. May be empty. Deprecated: use <code>addresses</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
<p><b>DEPRECATED </b></p></td>
        </tr>
        <tr id="ServiceInstance.text">
<td><h3 id="ServiceInstance.text" class="add-link hide-from-toc">5</h3></td>
            <td><code>text</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#txt_string'>txt_string</a>&gt;:256</code>
            </td>
            <td><p>Text strings describing the instance. Deprecated: use <code>text_strings</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
<p><b>DEPRECATED </b></p></td>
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
        <tr id="ServiceInstance.addresses">
<td><h3 id="ServiceInstance.addresses" class="add-link hide-from-toc">9</h3></td>
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>&gt;:64</code>
            </td>
            <td><p>The socket addresses for the service instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>
</td>
        </tr>
        <tr id="ServiceInstance.text_strings">
<td><h3 id="ServiceInstance.text_strings" class="add-link hide-from-toc">10</h3></td>
            <td><code>text_strings</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#txt_character_string'>txt_character_string</a>&gt;:256</code>
            </td>
            <td><p>Text strings describing the instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>
</td>
        </tr>
</table>

### ServiceInstancePublication  {#ServiceInstancePublication data-text="ServiceInstancePublication"}


*Defined in [fuchsia.net.mdns/service_instance_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_publisher.fidl;l=150)*
<p>Describes an initial instance announcement or query response. In typical
use, the default SRV priority, SRV weight and TTL values should be used. TTL
values are rounded down to the nearest second. TTL values less than one
second are not permitted and will result in the <code>ServiceInstancePublicationResponder</code>
channel being closed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ServiceInstancePublication.port">
<td><h3 id="ServiceInstancePublication.port" class="add-link hide-from-toc">1</h3></td>
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The port at which the service instance is addressable. This value is required.</p>
</td>
        </tr>
        <tr id="ServiceInstancePublication.text">
<td><h3 id="ServiceInstancePublication.text" class="add-link hide-from-toc">2</h3></td>
            <td><code>text</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#txt_character_string'>txt_character_string</a>&gt;:256</code>
            </td>
            <td><p>Text strings describing the instance. If this value is not supplied, no text strings are
associated with the instance in this publication.</p>
</td>
        </tr>
        <tr id="ServiceInstancePublication.srv_priority">
<td><h3 id="ServiceInstancePublication.srv_priority" class="add-link hide-from-toc">3</h3></td>
            <td><code>srv_priority</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The priority of the SRV resource record for this publication. See
<a href="https://tools.ietf.org/html/rfc6763">RFC6763</a> for details. If this value is not supplied,
the default SRV priority of 0 is used.</p>
</td>
        </tr>
        <tr id="ServiceInstancePublication.srv_weight">
<td><h3 id="ServiceInstancePublication.srv_weight" class="add-link hide-from-toc">4</h3></td>
            <td><code>srv_weight</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The weight of the SRV resource record for this publication. See
<a href="https://tools.ietf.org/html/rfc6763">RFC6763</a> for details. If this value is not supplied,
the default SRV weight of 0 is used.</p>
</td>
        </tr>
        <tr id="ServiceInstancePublication.ptr_ttl">
<td><h3 id="ServiceInstancePublication.ptr_ttl" class="add-link hide-from-toc">5</h3></td>
            <td><code>ptr_ttl</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Time-to-live for PTR resource records. If this value is not supplied, the default PTR TTL
of 2 minutes is used. This value is rounded down to the nearest second.</p>
</td>
        </tr>
        <tr id="ServiceInstancePublication.srv_ttl">
<td><h3 id="ServiceInstancePublication.srv_ttl" class="add-link hide-from-toc">6</h3></td>
            <td><code>srv_ttl</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Time-to-live for SRV resource records. If this value is not supplied, the default SRV TTL
of 2 minutes is used. This value is rounded down to the nearest second.</p>
</td>
        </tr>
        <tr id="ServiceInstancePublication.txt_ttl">
<td><h3 id="ServiceInstancePublication.txt_ttl" class="add-link hide-from-toc">7</h3></td>
            <td><code>txt_ttl</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Time-to-live for TXT resource records. If this value is not supplied, the default TXT TTL
of 75 minutes is used. This value is rounded down to the nearest second.</p>
</td>
        </tr>
</table>

### ServiceInstancePublicationOptions  {#ServiceInstancePublicationOptions data-text="ServiceInstancePublicationOptions"}


*Defined in [fuchsia.net.mdns/service_instance_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_publisher.fidl;l=42)*
<p>Options for <code>ServiceInstancePublisher.PublishServiceInstance</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ServiceInstancePublicationOptions.media">
<td><h3 id="ServiceInstancePublicationOptions.media" class="add-link hide-from-toc">1</h3></td>
            <td><code>media</code></td>
            <td>
                <code><a class='link' href='#Media'>Media</a></code>
            </td>
            <td><p>The media (wired, wireless, both) of the interfaces on which the service instance should
be published. The default <code>media</code> value depends on whether the <code>ServiceInstancePublisher</code>
is associated with a proxy host. If so, the default matches the <code>media</code> value of the
<code>ProxyHostPublicationOptions</code> for the proxy host. If not, the default is both wired and
wireless media.</p>
</td>
        </tr>
        <tr id="ServiceInstancePublicationOptions.ip_versions">
<td><h3 id="ServiceInstancePublicationOptions.ip_versions" class="add-link hide-from-toc">2</h3></td>
            <td><code>ip_versions</code></td>
            <td>
                <code><a class='link' href='#IpVersions'>IpVersions</a></code>
            </td>
            <td><p>The IP versions (V4, V6, both) with which the service instance should
be published. The default <code>ip_versions</code> value depends on whether the
<code>ServiceInstancePublisher</code> is associated with a proxy host. If so, the default matches the
<code>ip_versions</code> value of the <code>ProxyHostPublicationOptions</code> for the proxy host. If not, the
default value is both IPv4 and IPv6.</p>
</td>
        </tr>
        <tr id="ServiceInstancePublicationOptions.perform_probe">
<td><h3 id="ServiceInstancePublicationOptions.perform_probe" class="add-link hide-from-toc">3</h3></td>
            <td><code>perform_probe</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Ignored. Probing for conflicting instances is always performed prior to
publishing the instance, even if this field is set to <code>false</code>, to
enforce RFC 6762 conflict resolution.</p>
<h1>Deprecation</h1>
<p>Omit this field. Probing is always performed, and this field will be
removed in a future API level.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: NEXT</span></div>
</td>
        </tr>
</table>

### ServiceInstanceResolutionOptions  {#ServiceInstanceResolutionOptions data-text="ServiceInstanceResolutionOptions"}


*Defined in [fuchsia.net.mdns/service_instance_resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_resolver.fidl;l=37)*
<p>Options for <code>ServiceInstanceResolver.ResolveServiceInstance</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ServiceInstanceResolutionOptions.media">
<td><h3 id="ServiceInstanceResolutionOptions.media" class="add-link hide-from-toc">1</h3></td>
            <td><code>media</code></td>
            <td>
                <code><a class='link' href='#Media'>Media</a></code>
            </td>
            <td><p>The media (wired, wireless, both) of the interfaces on which the service instance should be
resolved. The default is both wired and wireless media.</p>
</td>
        </tr>
        <tr id="ServiceInstanceResolutionOptions.ip_versions">
<td><h3 id="ServiceInstanceResolutionOptions.ip_versions" class="add-link hide-from-toc">2</h3></td>
            <td><code>ip_versions</code></td>
            <td>
                <code><a class='link' href='#IpVersions'>IpVersions</a></code>
            </td>
            <td><p>The IP versions (V4, V6, both) with which the service instance should resolved. The default
value is both IPv4 and IPv6.</p>
</td>
        </tr>
        <tr id="ServiceInstanceResolutionOptions.exclude_local">
<td><h3 id="ServiceInstanceResolutionOptions.exclude_local" class="add-link hide-from-toc">3</h3></td>
            <td><code>exclude_local</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>
</td>
        </tr>
        <tr id="ServiceInstanceResolutionOptions.exclude_local_proxies">
<td><h3 id="ServiceInstanceResolutionOptions.exclude_local_proxies" class="add-link hide-from-toc">4</h3></td>
            <td><code>exclude_local_proxies</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>
</td>
        </tr>
</table>

### ServiceSubscriptionOptions  {#ServiceSubscriptionOptions data-text="ServiceSubscriptionOptions"}


*Defined in [fuchsia.net.mdns/service_subscriber.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_subscriber.fidl;l=38)*
<p>Options for <code>ServiceSubscriber.SubscribeToService</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ServiceSubscriptionOptions.media">
<td><h3 id="ServiceSubscriptionOptions.media" class="add-link hide-from-toc">1</h3></td>
            <td><code>media</code></td>
            <td>
                <code><a class='link' href='#Media'>Media</a></code>
            </td>
            <td><p>The media (wired, wireless, both) of the interfaces on which the service should be
susbsribed. The default is both wired and wireless media.</p>
</td>
        </tr>
        <tr id="ServiceSubscriptionOptions.ip_versions">
<td><h3 id="ServiceSubscriptionOptions.ip_versions" class="add-link hide-from-toc">2</h3></td>
            <td><code>ip_versions</code></td>
            <td>
                <code><a class='link' href='#IpVersions'>IpVersions</a></code>
            </td>
            <td><p>The IP versions (V4, V6, both) with which the service should subscribed. The default value
is both IPv4 and IPv6.</p>
</td>
        </tr>
        <tr id="ServiceSubscriptionOptions.exclude_local">
<td><h3 id="ServiceSubscriptionOptions.exclude_local" class="add-link hide-from-toc">3</h3></td>
            <td><code>exclude_local</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="ServiceSubscriptionOptions.exclude_local_proxies">
<td><h3 id="ServiceSubscriptionOptions.exclude_local_proxies" class="add-link hide-from-toc">4</h3></td>
            <td><code>exclude_local_proxies</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### ProxyHostPublisher_PublishProxyHost_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProxyHostPublisher_PublishProxyHost_Result data-text="ProxyHostPublisher_PublishProxyHost_Result"}
*Defined in [fuchsia.net.mdns/proxy_host_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/proxy_host_publisher.fidl;l=38)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProxyHostPublisher_PublishProxyHost_Result.response">
<td><h3 id="ProxyHostPublisher_PublishProxyHost_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProxyHostPublisher_PublishProxyHost_Response'>ProxyHostPublisher_PublishProxyHost_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProxyHostPublisher_PublishProxyHost_Result.err">
<td><h3 id="ProxyHostPublisher_PublishProxyHost_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PublishProxyHostError'>PublishProxyHostError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Publisher_PublishServiceInstance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Publisher_PublishServiceInstance_Result data-text="Publisher_PublishServiceInstance_Result"}
*Defined in [fuchsia.net.mdns/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=101)*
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

### ServiceInstancePublicationResponder_OnPublication_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ServiceInstancePublicationResponder_OnPublication_Result data-text="ServiceInstancePublicationResponder_OnPublication_Result"}
*Defined in [fuchsia.net.mdns/service_instance_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_publisher.fidl;l=102)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ServiceInstancePublicationResponder_OnPublication_Result.response">
<td><h3 id="ServiceInstancePublicationResponder_OnPublication_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ServiceInstancePublicationResponder_OnPublication_Response'>ServiceInstancePublicationResponder_OnPublication_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ServiceInstancePublicationResponder_OnPublication_Result.err">
<td><h3 id="ServiceInstancePublicationResponder_OnPublication_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#OnPublicationError'>OnPublicationError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ServiceInstancePublisher_PublishServiceInstance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ServiceInstancePublisher_PublishServiceInstance_Result data-text="ServiceInstancePublisher_PublishServiceInstance_Result"}
*Defined in [fuchsia.net.mdns/service_instance_publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/service_instance_publisher.fidl;l=37)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ServiceInstancePublisher_PublishServiceInstance_Result.response">
<td><h3 id="ServiceInstancePublisher_PublishServiceInstance_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ServiceInstancePublisher_PublishServiceInstance_Response'>ServiceInstancePublisher_PublishServiceInstance_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ServiceInstancePublisher_PublishServiceInstance_Result.err">
<td><h3 id="ServiceInstancePublisher_PublishServiceInstance_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PublishServiceInstanceError'>PublishServiceInstanceError</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### IpVersions [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#IpVersions data-text="IpVersions"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.mdns/common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/common.fidl;l=51)*
<p>Specifies IP versions on which a service instance should be published.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="IpVersions.V4">
<td><h3 id="IpVersions.V4" class="add-link hide-from-toc">V4</h3></td>
            <td>1</td>
            <td><p>Specifies IPv4.</p>
</td>
        </tr>
        <tr id="IpVersions.V6">
<td><h3 id="IpVersions.V6" class="add-link hide-from-toc">V6</h3></td>
            <td>2</td>
            <td><p>Specifies IPv6.</p>
</td>
        </tr>
</table>

### Media [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Media data-text="Media"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.mdns/common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/common.fidl;l=41)*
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=191">DEFAULT_PTR_TTL</a></td>
                <td>
                    <code>120000000000</code>
                </td>
                <td><code>int64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
</td>
        </tr>
        <tr id="DEFAULT_SRV_PRIORITY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=187">DEFAULT_SRV_PRIORITY</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
</td>
        </tr>
        <tr id="DEFAULT_SRV_TTL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=193">DEFAULT_SRV_TTL</a></td>
                <td>
                    <code>120000000000</code>
                </td>
                <td><code>int64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
</td>
        </tr>
        <tr id="DEFAULT_SRV_WEIGHT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=189">DEFAULT_SRV_WEIGHT</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
</td>
        </tr>
        <tr id="DEFAULT_TXT_TTL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=195">DEFAULT_TXT_TTL</a></td>
                <td>
                    <code>4500000000000</code>
                </td>
                <td><code>int64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
</td>
        </tr>
        <tr id="MAX_ADDRESSES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/common.fidl;l=103">MAX_ADDRESSES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_SUBTYPES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/common.fidl;l=104">MAX_SUBTYPES</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_TEXT_STRINGS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/common.fidl;l=102">MAX_TEXT_STRINGS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="host_name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/common.fidl;l=13">host_name</a></td>
            <td>
                <code>string</code>[<code>255</code>]</td>
            <td><p>Identifies a host. Host names consist of one or more labels separated by
'.'s. A host name must not end with a '.'. Labels must each be 63 characters
or less (not including the separator) and are UTF-8-encoded. A complete host
name, including separators, must be 255 characters or less.</p>
</td>
        </tr>
        <tr id="instance_name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/common.fidl;l=26">instance_name</a></td>
            <td>
                <code>string</code>[<code>63</code>]</td>
            <td><p>Identifies a specific instance of a service being published. Instance names
consist of a single label, which is at most 63 characters long. Instance names
are UTF-8-encoded. An instance name may contain any number of '.'s.</p>
</td>
        </tr>
        <tr id="service_name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/common.fidl;l=21">service_name</a></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/common.fidl;l=31">subtype_name</a></td>
            <td>
                <code>string</code>[<code>63</code>]</td>
            <td><p>Identifies a subtype of a service. Subtype names consist of a single label,
which is at most 63 characters long and which contains no '.'s. Subtype
names are UTF-8-encoded.</p>
</td>
        </tr>
        <tr id="txt_character_string">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/common.fidl;l=37">txt_character_string</a></td>
            <td>
                <code>vector</code>[<code>255</code>]</td>
            <td><p>Provides description relating to a service instance. In typical use, TXT
strings consist of a key and value separated by '='. TXT strings must be
at most 255 characters long and are UTF-8-encoded.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>
</td>
        </tr>
        <tr id="txt_string">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.mdns/mdns.fidl;l=14">txt_string</a></td>
            <td>
                <code>string</code>[<code>255</code>]</td>
            <td><p>Provides description relating to a service instance. In typical use, TXT
strings consist of a key and value separated by '='. TXT strings must be
at most 255 characters long and are UTF-8-encoded.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
</td>
        </tr>
</table>
