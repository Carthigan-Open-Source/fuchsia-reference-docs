<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.net.routes

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## RuleWatcherV4 {#RuleWatcherV4}
*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=140)*
<p>An observer protocol for changes in the system's IPv4 rules table.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Watch {#RuleWatcherV4.Watch}

<p>Hanging-Get style API for observing routing rule changes.</p>
<p>Clients must only have one pending <code>Watch</code> call at a time. Calling
<code>Watch</code> while a request is already pending will cause the protocol to
close.</p>
<p>The first N events will always be <code>existing</code> where N is the number of
IPv4 rules that already existed when the server-end of the protocol was
initialized. The following event will be <code>idle</code> signaling the end of the
<code>existing</code> events. At this point the client has watched all existing
state and will never again observe an <code>existing</code> event.</p>
<ul>
<li>response <code>events</code> A vector of at most <code>MAX_EVENTS</code> events.</li>
</ul>



#### Request {#RuleWatcherV4.Watch_Request}

&lt;EMPTY&gt;


#### Response {#RuleWatcherV4.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RuleEventV4'>RuleEventV4</a>&gt;:512</code>
            </td>
        </tr>
</table>

## RuleWatcherV6 {#RuleWatcherV6}
*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=140)*
<p>An observer protocol for changes in the system's IPv6 rules table.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Watch {#RuleWatcherV6.Watch}

<p>Hanging-Get style API for observing routing rule changes.</p>
<p>Clients must only have one pending <code>Watch</code> call at a time. Calling
<code>Watch</code> while a request is already pending will cause the protocol to
close.</p>
<p>The first N events will always be <code>existing</code> where N is the number of
IPv6 rules that already existed when the server-end of the protocol was
initialized. The following event will be <code>idle</code> signaling the end of the
<code>existing</code> events. At this point the client has watched all existing
state and will never again observe an <code>existing</code> event.</p>
<ul>
<li>response <code>events</code> A vector of at most <code>MAX_EVENTS</code> events.</li>
</ul>



#### Request {#RuleWatcherV6.Watch_Request}

&lt;EMPTY&gt;


#### Response {#RuleWatcherV6.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RuleEventV6'>RuleEventV6</a>&gt;:512</code>
            </td>
        </tr>
</table>

## State {#State}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=84)*
<p>Provides access to the system's routing state.</p>


### GetRouteTableName {#State.GetRouteTableName}

<p>Gets the route table name by its ID.</p>
<ul>
<li>request <code>table_id</code> the ID of the route table in question.</li>
</ul>
<ul>
<li>response <code>table_name</code> the name of the route table, if the route table
does not have a name, an empty string is returned.</li>
</ul>
<ul>
<li>error <code>NO_TABLE</code> if the route table does not exist.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#State.GetRouteTableName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>table_id</code></td>
            <td>
                <code><a class='link' href='#TableId'>TableId</a></code>
            </td>
        </tr>
</table>


#### Response {#State.GetRouteTableName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#State_GetRouteTableName_Result'>State_GetRouteTableName_Result</a></code>
            </td>
        </tr>
</table>

### Resolve {#State.Resolve}

<p>Resolves the route to a destination.</p>
<ul>
<li>request <code>destination</code> the IP address to resolve a route to. If the
unspecified address (all zeroes) is provided, the default route will
be returned. The variant of <code>destination</code> determines variant of
<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a> fields in the resolved route.</li>
</ul>
<ul>
<li>response <code>result</code> contains the resolved route to <code>destination</code>.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_ADDRESS_UNREACHABLE</code> if <code>destination</code> can't be resolved.</li>
</ul>



#### Request {#State.Resolve_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
        </tr>
</table>


#### Response {#State.Resolve_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#State_Resolve_Result'>State_Resolve_Result</a></code>
            </td>
        </tr>
</table>

### Resolve2 {#State.Resolve2}

<p>Resolves the route to a destination.</p>
<ul>
<li>request <code>destination</code> the IP address to resolve a route to. If the
unspecified address (all zeroes) is provided, the default route will
be returned. The variant of <code>destination</code> determines variant of
<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a> fields in the resolved route.</li>
<li>request <code>options</code> contains optional information used for the route resolution.</li>
</ul>
<ul>
<li>response <code>result</code> contains the resolved route to <code>destination</code>.</li>
</ul>
<ul>
<li>error <code>ADDRESS_UNREACHABLE</code> if <code>destination</code> can't be resolved.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#State.Resolve2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ResolveOptions'>ResolveOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#State.Resolve2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#State_Resolve2_Result'>State_Resolve2_Result</a></code>
            </td>
        </tr>
</table>

## StateV4 {#StateV4}
*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=56)*
<p>Provides observability to the system's IPv4 routing state.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetRuleWatcherV4 {#StateV4.GetRuleWatcherV4}

<p>Initialize a watcher for IPv4 rules state.</p>
<ul>
<li>request 'watcher' grants access to the <code>RuleWatcherV4</code> Protocol.</li>
<li>request <code>watch_options</code> specifies the behavior of the <code>RuleWatcherV4</code>.</li>
</ul>



#### Request {#StateV4.GetRuleWatcherV4_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#RuleWatcherV4'>RuleWatcherV4</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RuleWatcherOptionsV4'>RuleWatcherOptionsV4</a></code>
            </td>
        </tr>
</table>


### GetWatcherV4 {#StateV4.GetWatcherV4}

<p>Initialize a watcher for IPv4 routing state.</p>
<ul>
<li>request 'watcher' grants access to the <code>WatcherV4</code> Protocol.</li>
<li>request <code>watch_options</code> specifies the behavior of the <code>WatcherV4</code>.</li>
</ul>



#### Request {#StateV4.GetWatcherV4_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#WatcherV4'>WatcherV4</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#WatcherOptionsV4'>WatcherOptionsV4</a></code>
            </td>
        </tr>
</table>


## StateV6 {#StateV6}
*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=56)*
<p>Provides observability to the system's IPv6 routing state.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetRuleWatcherV6 {#StateV6.GetRuleWatcherV6}

<p>Initialize a watcher for IPv6 rules state.</p>
<ul>
<li>request 'watcher' grants access to the <code>RuleWatcherV6</code> Protocol.</li>
<li>request <code>watch_options</code> specifies the behavior of the <code>RuleWatcherV6</code>.</li>
</ul>



#### Request {#StateV6.GetRuleWatcherV6_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#RuleWatcherV6'>RuleWatcherV6</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RuleWatcherOptionsV6'>RuleWatcherOptionsV6</a></code>
            </td>
        </tr>
</table>


### GetWatcherV6 {#StateV6.GetWatcherV6}

<p>Initialize a watcher for IPv6 routing state.</p>
<ul>
<li>request 'watcher' grants access to the <code>WatcherV6</code> Protocol.</li>
<li>request <code>watch_options</code> specifies the behavior of the <code>WatcherV6</code>.</li>
</ul>



#### Request {#StateV6.GetWatcherV6_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#WatcherV6'>WatcherV6</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#WatcherOptionsV6'>WatcherOptionsV6</a></code>
            </td>
        </tr>
</table>


## WatcherV4 {#WatcherV4}
*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=84)*
<p>An observer protocol for changes in system's IPv4 routing state.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Watch {#WatcherV4.Watch}

<p>Hanging-Get style API for observing routing changes.</p>
<p>Clients must only have one pending <code>Watch</code> call at a time. Calling
<code>Watch</code> while a request is already pending will cause the protocol to
close.</p>
<p>The first N events will always be <code>existing</code> where N is the number of
IPv4 routes that already existed when the server-end of the protocol was
initialized. The following event will be <code>idle</code> signaling the end of the
<code>existing</code> events. At this point the client has watched all existing
state and will never again observe an <code>existing</code> event.</p>
<p>Events are returned in batches of up to <code>MAX_EVENTS</code> events. There is no
correlation between the batch size/boundary and it's contents: it is
perfectly valid for the server to split the block of <code>existing</code> events,
across several batches. Clients should view this API as providing a
stream of events, where batches are used to reduce IPC load on the
system.</p>
<ul>
<li>response <code>events</code> A vector of at most <code>MAX_EVENTS</code> events.</li>
</ul>



#### Request {#WatcherV4.Watch_Request}

&lt;EMPTY&gt;


#### Response {#WatcherV4.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EventV4'>EventV4</a>&gt;:512</code>
            </td>
        </tr>
</table>

## WatcherV6 {#WatcherV6}
*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=84)*
<p>An observer protocol for changes in system's IPv6 routing state.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Watch {#WatcherV6.Watch}

<p>Hanging-Get style API for observing routing changes.</p>
<p>Clients must only have one pending <code>Watch</code> call at a time. Calling
<code>Watch</code> while a request is already pending will cause the protocol to
close.</p>
<p>The first N events will always be <code>existing</code> where N is the number of
IPv6 routes that already existed when the server-end of the protocol was
initialized. The following event will be <code>idle</code> signaling the end of the
<code>existing</code> events. At this point the client has watched all existing
state and will never again observe an <code>existing</code> event.</p>
<p>Events are returned in batches of up to <code>MAX_EVENTS</code> events. There is no
correlation between the batch size/boundary and it's contents: it is
perfectly valid for the server to split the block of <code>existing</code> events,
across several batches. Clients should view this API as providing a
stream of events, where batches are used to reduce IPC load on the
system.</p>
<ul>
<li>response <code>events</code> A vector of at most <code>MAX_EVENTS</code> events.</li>
</ul>



#### Request {#WatcherV6.Watch_Request}

&lt;EMPTY&gt;


#### Response {#WatcherV6.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EventV6'>EventV6</a>&gt;:512</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### All  {#All data-text="All"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=172)*

&lt;EMPTY&gt;

### Between  {#Between data-text="Between"}
*Defined in [fuchsia.net.routes/rules.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=51)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Between.start">
            <td><code>start</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>start of the range, inclusive.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Between.end">
            <td><code>end</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>end of the range, inclusive.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Empty  {#Empty data-text="Empty"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=26)*
<p>A placeholder for empty values.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

&lt;EMPTY&gt;

### InstalledRuleV4  {#InstalledRuleV4 data-text="InstalledRuleV4"}
*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=122)*
<p>An installed IPv4 routing rule.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InstalledRuleV4.rule_set_priority">
            <td><code>rule_set_priority</code></td>
            <td>
                <code><a class='link' href='#RuleSetPriority'>RuleSetPriority</a></code>
            </td>
            <td><p>Rule sets are ordered by the rule set priority, rule sets are disjoint
and don’t have interleaving rules among them.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="InstalledRuleV4.rule_index">
            <td><code>rule_index</code></td>
            <td>
                <code><a class='link' href='#RuleIndex'>RuleIndex</a></code>
            </td>
            <td><p>Rules within a rule set are locally ordered, together with the rule set
priority, this defines a global order for all installed rules.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="InstalledRuleV4.matcher">
            <td><code>matcher</code></td>
            <td>
                <code><a class='link' href='#RuleMatcherV4'>RuleMatcherV4</a></code>
            </td>
            <td><p>The matcher part of the rule, the rule is a no-op if the matcher does
not match the packet.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="InstalledRuleV4.action">
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#RuleAction'>RuleAction</a></code>
            </td>
            <td><p>The action part of the rule that describes what to do if the matcher
matches the packet.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### InstalledRuleV6  {#InstalledRuleV6 data-text="InstalledRuleV6"}
*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=122)*
<p>An installed IPv6 routing rule.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InstalledRuleV6.rule_set_priority">
            <td><code>rule_set_priority</code></td>
            <td>
                <code><a class='link' href='#RuleSetPriority'>RuleSetPriority</a></code>
            </td>
            <td><p>Rule sets are ordered by the rule set priority, rule sets are disjoint
and don’t have interleaving rules among them.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="InstalledRuleV6.rule_index">
            <td><code>rule_index</code></td>
            <td>
                <code><a class='link' href='#RuleIndex'>RuleIndex</a></code>
            </td>
            <td><p>Rules within a rule set are locally ordered, together with the rule set
priority, this defines a global order for all installed rules.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="InstalledRuleV6.matcher">
            <td><code>matcher</code></td>
            <td>
                <code><a class='link' href='#RuleMatcherV6'>RuleMatcherV6</a></code>
            </td>
            <td><p>The matcher part of the rule, the rule is a no-op if the matcher does
not match the packet.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="InstalledRuleV6.action">
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#RuleAction'>RuleAction</a></code>
            </td>
            <td><p>The action part of the rule that describes what to do if the matcher
matches the packet.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Main  {#Main data-text="Main"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=170)*

&lt;EMPTY&gt;

### Marked  {#Marked data-text="Marked"}
*Defined in [fuchsia.net.routes/rules.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=47)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Marked.mask">
            <td><code>mask</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Mask to apply before comparing to the range in <code>between</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Marked.between">
            <td><code>between</code></td>
            <td>
                <code><a class='link' href='#Between'>Between</a></code>
            </td>
            <td><p>The mark is between the given range.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RouteTargetV4  {#RouteTargetV4 data-text="RouteTargetV4"}
*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=26)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RouteTargetV4.outbound_interface">
            <td><code>outbound_interface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceId'>InterfaceId</a></code>
            </td>
            <td><p>The interface ID of the target's outbound interface.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RouteTargetV4.next_hop">
            <td><code>next_hop</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a>?</code>
            </td>
            <td><p>The optional next-hop of the target. If provided, the address
must be a unicast address.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RouteTargetV6  {#RouteTargetV6 data-text="RouteTargetV6"}
*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=26)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RouteTargetV6.outbound_interface">
            <td><code>outbound_interface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceId'>InterfaceId</a></code>
            </td>
            <td><p>The interface ID of the target's outbound interface.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RouteTargetV6.next_hop">
            <td><code>next_hop</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6Address'>Ipv6Address</a>?</code>
            </td>
            <td><p>The optional next-hop of the target. If provided, the address
must be a unicast address.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RouteV4  {#RouteV4 data-text="RouteV4"}
*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=16)*
<p>A <code>RouteV4</code> specifies an IPv4 network route.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RouteV4.destination">
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4AddressWithPrefix'>Ipv4AddressWithPrefix</a></code>
            </td>
            <td><p>The destination subnet of the route. When making a routing decision
for a given packet the route whose destination forms the longest
matching prefix will be selected, with ties being broken by the route's
metric.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RouteV4.action">
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#RouteActionV4'>RouteActionV4</a></code>
            </td>
            <td><p>Packets matching this route will have the specified action applied to
them.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RouteV4.properties">
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#RoutePropertiesV4'>RoutePropertiesV4</a></code>
            </td>
            <td><p>The additional properties of the IPv4 route.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RouteV6  {#RouteV6 data-text="RouteV6"}
*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=16)*
<p>A <code>RouteV6</code> specifies an IPv6 network route.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RouteV6.destination">
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6AddressWithPrefix'>Ipv6AddressWithPrefix</a></code>
            </td>
            <td><p>The destination subnet of the route. When making a routing decision
for a given packet the route whose destination forms the longest
matching prefix will be selected, with ties being broken by the route's
metric.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RouteV6.action">
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#RouteActionV6'>RouteActionV6</a></code>
            </td>
            <td><p>Packets matching this route will have the specified action applied to
them.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RouteV6.properties">
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#RoutePropertiesV6'>RoutePropertiesV6</a></code>
            </td>
            <td><p>The additional properties of the IPv6 route.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### State_GetRouteTableName_Response  {#State_GetRouteTableName_Response data-text="State_GetRouteTableName_Response"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=157)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="State_GetRouteTableName_Response.table_name">
            <td><code>table_name</code></td>
            <td>
                <code><a class='link' href='#TableName'>TableName</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### State_Resolve2_Response  {#State_Resolve2_Response data-text="State_Resolve2_Response"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=132)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="State_Resolve2_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ResolveResult'>ResolveResult</a></code>
            </td>
            <td><p>A resolved route.</p>
<p>Contains the information for the &quot;next-hop&quot; or immediate-destination
that is the result of a route resolution. A resolved route is only
meaningful in the context of a requested destination.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### State_Resolve_Response  {#State_Resolve_Response data-text="State_Resolve_Response"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=95)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="State_Resolve_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Resolved'>Resolved</a></code>
            </td>
            <td><p>A resolved route.</p>
<p>Contains the information for the &quot;next-hop&quot; or immediate-destination
that is the result of a route resolution. A resolved route is only
meaningful in the context of a requested destination.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Unbound  {#Unbound data-text="Unbound"}
*Defined in [fuchsia.net.routes/rules.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=69)*

&lt;EMPTY&gt;

### Unmarked  {#Unmarked data-text="Unmarked"}
*Defined in [fuchsia.net.routes/rules.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=46)*

&lt;EMPTY&gt;

### Unreachable  {#Unreachable data-text="Unreachable"}
*Defined in [fuchsia.net.routes/rules.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=39)*

&lt;EMPTY&gt;


## **ENUMS**

### ResolveError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ResolveError data-text="ResolveError"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=145)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ResolveError.ADDRESS_UNREACHABLE">
<td><h3 id="ResolveError.ADDRESS_UNREACHABLE" class="add-link hide-from-toc">ADDRESS_UNREACHABLE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### State_GetRouteTableName_Error [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#State_GetRouteTableName_Error data-text="State_GetRouteTableName_Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=159)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="State_GetRouteTableName_Error.NO_TABLE">
<td><h3 id="State_GetRouteTableName_Error.NO_TABLE" class="add-link hide-from-toc">NO_TABLE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### BaseMatcher  {#BaseMatcher data-text="BaseMatcher"}


*Defined in [fuchsia.net.routes/rules.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=78)*
<p>The common matcher that can be matched to both IPv4 and IPv6 packets.</p>
<p>A matcher matches a packet if all of the present fields match the
corresponding properties.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BaseMatcher.locally_generated">
<td><h3 id="BaseMatcher.locally_generated" class="add-link hide-from-toc">1</h3></td>
            <td><code>locally_generated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Matches the packet iff the packet was locally generated.</p>
</td>
        </tr>
        <tr id="BaseMatcher.bound_device">
<td><h3 id="BaseMatcher.bound_device" class="add-link hide-from-toc">2</h3></td>
            <td><code>bound_device</code></td>
            <td>
                <code><a class='link' href='#InterfaceMatcher'>InterfaceMatcher</a></code>
            </td>
            <td><p>Matches the packet iff the packet is sent with <code>SO_BINDTODEVICE</code>.</p>
</td>
        </tr>
        <tr id="BaseMatcher.mark_1">
<td><h3 id="BaseMatcher.mark_1" class="add-link hide-from-toc">3</h3></td>
            <td><code>mark_1</code></td>
            <td>
                <code><a class='link' href='#MarkMatcher'>MarkMatcher</a></code>
            </td>
            <td><p>Matches the MARK_1 domain.</p>
</td>
        </tr>
        <tr id="BaseMatcher.mark_2">
<td><h3 id="BaseMatcher.mark_2" class="add-link hide-from-toc">4</h3></td>
            <td><code>mark_2</code></td>
            <td>
                <code><a class='link' href='#MarkMatcher'>MarkMatcher</a></code>
            </td>
            <td><p>Matches for the MARK_2 domain.</p>
</td>
        </tr>
</table>

### Destination  {#Destination data-text="Destination"}


*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=70)*
<p>Collection of addresses and identifiers describing a network destination.</p>
<p>A <code>Destination</code> is the &quot;next-hop&quot; for a routed packet.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Destination.address">
<td><h3 id="Destination.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>The IP address of the destination.</p>
</td>
        </tr>
        <tr id="Destination.mac">
<td><h3 id="Destination.mac" class="add-link hide-from-toc">2</h3></td>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>The MAC address of the destination. Only set if the destination is on a
link that requires a MAC address.</p>
</td>
        </tr>
        <tr id="Destination.interface_id">
<td><h3 id="Destination.interface_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>interface_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceId'>InterfaceId</a></code>
            </td>
            <td><p>The interface identifier over which the destination can be reached.</p>
</td>
        </tr>
        <tr id="Destination.source_address">
<td><h3 id="Destination.source_address" class="add-link hide-from-toc">4</h3></td>
            <td><code>source_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>The preferred local IP address used to communicate with the destination.</p>
</td>
        </tr>
</table>

### EffectiveRouteProperties  {#EffectiveRouteProperties data-text="EffectiveRouteProperties"}


*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=47)*
<p>The effective properties of a route installed in the system.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EffectiveRouteProperties.metric">
<td><h3 id="EffectiveRouteProperties.metric" class="add-link hide-from-toc">1</h3></td>
            <td><code>metric</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#RouteMetric'>RouteMetric</a></code>
            </td>
            <td><p>The route's effective metric, dependent on the value of the route's
<a class='link' href='#SpecifiedRouteProperties'>SpecifiedRouteProperties</a>. If the <code>specified_metric</code> is
<code>explicit_metric</code>, this value will be identical to the provided value;
if the <code>specified_metric</code> is <code>inherited_from_interface</code> this value will
be the interface's routing metric.</p>
</td>
        </tr>
</table>

### InstalledRouteV4  {#InstalledRouteV4 data-text="InstalledRouteV4"}


*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=44)*
<p>An <code>InstalledRouteV4</code> specifies an IPv4 network route that is installed in
the system's routing table.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InstalledRouteV4.route">
<td><h3 id="InstalledRouteV4.route" class="add-link hide-from-toc">1</h3></td>
            <td><code>route</code></td>
            <td>
                <code><a class='link' href='#RouteV4'>RouteV4</a></code>
            </td>
            <td><p>The route.</p>
</td>
        </tr>
        <tr id="InstalledRouteV4.effective_properties">
<td><h3 id="InstalledRouteV4.effective_properties" class="add-link hide-from-toc">2</h3></td>
            <td><code>effective_properties</code></td>
            <td>
                <code><a class='link' href='#EffectiveRouteProperties'>EffectiveRouteProperties</a></code>
            </td>
            <td><p>The route's effective properties.</p>
</td>
        </tr>
        <tr id="InstalledRouteV4.table_id">
<td><h3 id="InstalledRouteV4.table_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>table_id</code></td>
            <td>
                <code><a class='link' href='#TableId'>TableId</a></code>
            </td>
            <td><p>The ID of the table to which this route belongs.</p>
</td>
        </tr>
</table>

### InstalledRouteV6  {#InstalledRouteV6 data-text="InstalledRouteV6"}


*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=44)*
<p>An <code>InstalledRouteV6</code> specifies an IPv6 network route that is installed in
the system's routing table.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InstalledRouteV6.route">
<td><h3 id="InstalledRouteV6.route" class="add-link hide-from-toc">1</h3></td>
            <td><code>route</code></td>
            <td>
                <code><a class='link' href='#RouteV6'>RouteV6</a></code>
            </td>
            <td><p>The route.</p>
</td>
        </tr>
        <tr id="InstalledRouteV6.effective_properties">
<td><h3 id="InstalledRouteV6.effective_properties" class="add-link hide-from-toc">2</h3></td>
            <td><code>effective_properties</code></td>
            <td>
                <code><a class='link' href='#EffectiveRouteProperties'>EffectiveRouteProperties</a></code>
            </td>
            <td><p>The route's effective properties.</p>
</td>
        </tr>
        <tr id="InstalledRouteV6.table_id">
<td><h3 id="InstalledRouteV6.table_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>table_id</code></td>
            <td>
                <code><a class='link' href='#TableId'>TableId</a></code>
            </td>
            <td><p>The ID of the table to which this route belongs.</p>
</td>
        </tr>
</table>

### ResolveOptions  {#ResolveOptions data-text="ResolveOptions"}


*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=123)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ResolveOptions.marks">
<td><h3 id="ResolveOptions.marks" class="add-link hide-from-toc">1</h3></td>
            <td><code>marks</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Marks'>Marks</a></code>
            </td>
            <td><p>The marks used for the route resolution.</p>
<p>For mark domains that are not present, the route resolution will
happen with no marks for the domain. This field is also optional.
If absent, all mark domains are considered to be unmarked for the
route resolution.</p>
</td>
        </tr>
</table>

### RoutePropertiesV4  {#RoutePropertiesV4 data-text="RoutePropertiesV4"}


*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=35)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RoutePropertiesV4.specified_properties">
<td><h3 id="RoutePropertiesV4.specified_properties" class="add-link hide-from-toc">1</h3></td>
            <td><code>specified_properties</code></td>
            <td>
                <code><a class='link' href='#SpecifiedRouteProperties'>SpecifiedRouteProperties</a></code>
            </td>
            <td><p>The route's specified properties.</p>
</td>
        </tr>
</table>

### RoutePropertiesV6  {#RoutePropertiesV6 data-text="RoutePropertiesV6"}


*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=35)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RoutePropertiesV6.specified_properties">
<td><h3 id="RoutePropertiesV6.specified_properties" class="add-link hide-from-toc">1</h3></td>
            <td><code>specified_properties</code></td>
            <td>
                <code><a class='link' href='#SpecifiedRouteProperties'>SpecifiedRouteProperties</a></code>
            </td>
            <td><p>The route's specified properties.</p>
</td>
        </tr>
</table>

### RuleMatcherV4  {#RuleMatcherV4 data-text="RuleMatcherV4"}


*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=174)*
<p>The matcher part of the rule that is used to match packets.</p>
<p>A matcher matches a packet if all of the present fields match the
corresponding properties.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RuleMatcherV4.from">
<td><h3 id="RuleMatcherV4.from" class="add-link hide-from-toc">1</h3></td>
            <td><code>from</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4AddressWithPrefix'>Ipv4AddressWithPrefix</a></code>
            </td>
            <td><p>Matches whether the source address of the packet is from the subnet.</p>
</td>
        </tr>
        <tr id="RuleMatcherV4.base">
<td><h3 id="RuleMatcherV4.base" class="add-link hide-from-toc">2</h3></td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BaseMatcher'>BaseMatcher</a></code>
            </td>
            <td><p>The rest of the matcher that is common between IP versions.</p>
<p>Interpreted as an empty table if absent.</p>
</td>
        </tr>
</table>

### RuleMatcherV6  {#RuleMatcherV6 data-text="RuleMatcherV6"}


*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=174)*
<p>The matcher part of the rule that is used to match packets.</p>
<p>A matcher matches a packet if all of the present fields match the
corresponding properties.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RuleMatcherV6.from">
<td><h3 id="RuleMatcherV6.from" class="add-link hide-from-toc">1</h3></td>
            <td><code>from</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6AddressWithPrefix'>Ipv6AddressWithPrefix</a></code>
            </td>
            <td><p>Matches whether the source address of the packet is from the subnet.</p>
</td>
        </tr>
        <tr id="RuleMatcherV6.base">
<td><h3 id="RuleMatcherV6.base" class="add-link hide-from-toc">2</h3></td>
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='#BaseMatcher'>BaseMatcher</a></code>
            </td>
            <td><p>The rest of the matcher that is common between IP versions.</p>
<p>Interpreted as an empty table if absent.</p>
</td>
        </tr>
</table>

### RuleWatcherOptionsV4  {#RuleWatcherOptionsV4 data-text="RuleWatcherOptionsV4"}


*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=78)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### RuleWatcherOptionsV6  {#RuleWatcherOptionsV6 data-text="RuleWatcherOptionsV6"}


*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=78)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### SpecifiedRouteProperties  {#SpecifiedRouteProperties data-text="SpecifiedRouteProperties"}


*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=31)*
<p>The properties of the route that were explicitly specified at the time the
route was created.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SpecifiedRouteProperties.metric">
<td><h3 id="SpecifiedRouteProperties.metric" class="add-link hide-from-toc">1</h3></td>
            <td><code>metric</code></td>
            <td>
                <code><a class='link' href='#SpecifiedMetric'>SpecifiedMetric</a></code>
            </td>
            <td><p>The route's effective metric will be determined by whichever value is
specified below.</p>
</td>
        </tr>
</table>

### WatcherOptionsV4  {#WatcherOptionsV4 data-text="WatcherOptionsV4"}


*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=63)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WatcherOptionsV4.table_interest">
<td><h3 id="WatcherOptionsV4.table_interest" class="add-link hide-from-toc">1</h3></td>
            <td><code>table_interest</code></td>
            <td>
                <code><a class='link' href='#TableInterest'>TableInterest</a></code>
            </td>
            <td><p>Filter events on tables matching <code>table_interest</code>.</p>
<p>Interpreted as <code>all</code> if absent. The server does not validate if
<code>TableInterest</code> contains valid table IDs.</p>
</td>
        </tr>
</table>

### WatcherOptionsV6  {#WatcherOptionsV6 data-text="WatcherOptionsV6"}


*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=63)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WatcherOptionsV6.table_interest">
<td><h3 id="WatcherOptionsV6.table_interest" class="add-link hide-from-toc">1</h3></td>
            <td><code>table_interest</code></td>
            <td>
                <code><a class='link' href='#TableInterest'>TableInterest</a></code>
            </td>
            <td><p>Filter events on tables matching <code>table_interest</code>.</p>
<p>Interpreted as <code>all</code> if absent. The server does not validate if
<code>TableInterest</code> contains valid table IDs.</p>
</td>
        </tr>
</table>


## **UNIONS**

### EventV4 [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#EventV4 data-text="EventV4"}
*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=106)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="EventV4.existing">
<td><h3 id="EventV4.existing" class="add-link hide-from-toc">1</h3></td>
            <td><code>existing</code></td>
            <td>
                <code><a class='link' href='#InstalledRouteV4'>InstalledRouteV4</a></code>
            </td>
            <td><p>A route that already existed when watching started.</p>
</td>
        </tr>
        <tr id="EventV4.idle">
<td><h3 id="EventV4.idle" class="add-link hide-from-toc">2</h3></td>
            <td><code>idle</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Sentinel value indicating no more <code>existing</code> events will be
received.</p>
</td>
        </tr>
        <tr id="EventV4.added">
<td><h3 id="EventV4.added" class="add-link hide-from-toc">3</h3></td>
            <td><code>added</code></td>
            <td>
                <code><a class='link' href='#InstalledRouteV4'>InstalledRouteV4</a></code>
            </td>
            <td><p>A route that was added while watching.</p>
</td>
        </tr>
        <tr id="EventV4.removed">
<td><h3 id="EventV4.removed" class="add-link hide-from-toc">4</h3></td>
            <td><code>removed</code></td>
            <td>
                <code><a class='link' href='#InstalledRouteV4'>InstalledRouteV4</a></code>
            </td>
            <td><p>A route that was removed while watching.</p>
</td>
        </tr>
</table>

### EventV6 [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#EventV6 data-text="EventV6"}
*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=106)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="EventV6.existing">
<td><h3 id="EventV6.existing" class="add-link hide-from-toc">1</h3></td>
            <td><code>existing</code></td>
            <td>
                <code><a class='link' href='#InstalledRouteV6'>InstalledRouteV6</a></code>
            </td>
            <td><p>A route that already existed when watching started.</p>
</td>
        </tr>
        <tr id="EventV6.idle">
<td><h3 id="EventV6.idle" class="add-link hide-from-toc">2</h3></td>
            <td><code>idle</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Sentinel value indicating no more <code>existing</code> events will be
received.</p>
</td>
        </tr>
        <tr id="EventV6.added">
<td><h3 id="EventV6.added" class="add-link hide-from-toc">3</h3></td>
            <td><code>added</code></td>
            <td>
                <code><a class='link' href='#InstalledRouteV6'>InstalledRouteV6</a></code>
            </td>
            <td><p>A route that was added while watching.</p>
</td>
        </tr>
        <tr id="EventV6.removed">
<td><h3 id="EventV6.removed" class="add-link hide-from-toc">4</h3></td>
            <td><code>removed</code></td>
            <td>
                <code><a class='link' href='#InstalledRouteV6'>InstalledRouteV6</a></code>
            </td>
            <td><p>A route that was removed while watching.</p>
</td>
        </tr>
</table>

### InterfaceMatcher [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#InterfaceMatcher data-text="InterfaceMatcher"}
*Defined in [fuchsia.net.routes/rules.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=62)*
<p>Matches on the originating interface of the outgoing packet.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InterfaceMatcher.device_name">
<td><h3 id="InterfaceMatcher.device_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>device_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#Name'>Name</a></code>
            </td>
            <td><p>Matches the device iff the names match.</p>
<p>The name is not a pattern or regex, it needs to be an exact match for
the rule to be chosen.</p>
</td>
        </tr>
        <tr id="InterfaceMatcher.unbound">
<td><h3 id="InterfaceMatcher.unbound" class="add-link hide-from-toc">2</h3></td>
            <td><code>unbound</code></td>
            <td>
                <code><a class='link' href='#Unbound'>Unbound</a></code>
            </td>
            <td><p>Matches iff the outgoing traffic is not bound to a device.</p>
</td>
        </tr>
</table>

### MarkMatcher [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#MarkMatcher data-text="MarkMatcher"}
*Defined in [fuchsia.net.routes/rules.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=44)*
<p>Matches the mark value of a packet.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="MarkMatcher.unmarked">
<td><h3 id="MarkMatcher.unmarked" class="add-link hide-from-toc">1</h3></td>
            <td><code>unmarked</code></td>
            <td>
                <code><a class='link' href='#Unmarked'>Unmarked</a></code>
            </td>
            <td><p>This mark domain does not have a mark.</p>
</td>
        </tr>
        <tr id="MarkMatcher.marked">
<td><h3 id="MarkMatcher.marked" class="add-link hide-from-toc">2</h3></td>
            <td><code>marked</code></td>
            <td>
                <code><a class='link' href='#Marked'>Marked</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ResolveResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ResolveResult data-text="ResolveResult"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=138)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ResolveResult.direct">
<td><h3 id="ResolveResult.direct" class="add-link hide-from-toc">1</h3></td>
            <td><code>direct</code></td>
            <td>
                <code><a class='link' href='#Destination'>Destination</a></code>
            </td>
            <td><p>The requested destination is directly reachable.</p>
</td>
        </tr>
        <tr id="ResolveResult.gateway">
<td><h3 id="ResolveResult.gateway" class="add-link hide-from-toc">2</h3></td>
            <td><code>gateway</code></td>
            <td>
                <code><a class='link' href='#Destination'>Destination</a></code>
            </td>
            <td><p>The requested destination is reachable through a gateway, thus
the next hop is the gateway.</p>
</td>
        </tr>
</table>

### Resolved [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Resolved data-text="Resolved"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=101)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Resolved.direct">
<td><h3 id="Resolved.direct" class="add-link hide-from-toc">1</h3></td>
            <td><code>direct</code></td>
            <td>
                <code><a class='link' href='#Destination'>Destination</a></code>
            </td>
            <td><p>The requested destination is directly reachable.</p>
</td>
        </tr>
        <tr id="Resolved.gateway">
<td><h3 id="Resolved.gateway" class="add-link hide-from-toc">2</h3></td>
            <td><code>gateway</code></td>
            <td>
                <code><a class='link' href='#Destination'>Destination</a></code>
            </td>
            <td><p>The requested destination is reachable through a gateway, thus
the next hop is the gateway.</p>
</td>
        </tr>
</table>

### RouteActionV4 [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RouteActionV4 data-text="RouteActionV4"}
*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=24)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RouteActionV4.forward">
<td><h3 id="RouteActionV4.forward" class="add-link hide-from-toc">1</h3></td>
            <td><code>forward</code></td>
            <td>
                <code><a class='link' href='#RouteTargetV4'>RouteTargetV4</a></code>
            </td>
            <td><p>Forward the packet to the specified target.</p>
</td>
        </tr>
</table>

### RouteActionV6 [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RouteActionV6 data-text="RouteActionV6"}
*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=24)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RouteActionV6.forward">
<td><h3 id="RouteActionV6.forward" class="add-link hide-from-toc">1</h3></td>
            <td><code>forward</code></td>
            <td>
                <code><a class='link' href='#RouteTargetV6'>RouteTargetV6</a></code>
            </td>
            <td><p>Forward the packet to the specified target.</p>
</td>
        </tr>
</table>

### RuleAction [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RuleAction data-text="RuleAction"}
*Defined in [fuchsia.net.routes/rules.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=31)*
<p>Actions of a rule if the matcher matches.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RuleAction.lookup">
<td><h3 id="RuleAction.lookup" class="add-link hide-from-toc">1</h3></td>
            <td><code>lookup</code></td>
            <td>
                <code><a class='link' href='#TableId'>TableId</a></code>
            </td>
            <td><p>Look for a route in the indicated route table. If there is no matching
route in the target table, the lookup will continue to consider the
next rule.</p>
</td>
        </tr>
        <tr id="RuleAction.unreachable">
<td><h3 id="RuleAction.unreachable" class="add-link hide-from-toc">2</h3></td>
            <td><code>unreachable</code></td>
            <td>
                <code><a class='link' href='#Unreachable'>Unreachable</a></code>
            </td>
            <td><p>Return network is unreachable. This is contrary to if a <code>lookup</code> table
is empty or no matching routes, this decision is terminal and stops
the lookup process from continuing.</p>
</td>
        </tr>
</table>

### RuleEventV4 [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RuleEventV4 data-text="RuleEventV4"}
*Defined in [fuchsia.net.routes/ipv4.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv4.fidl;l=155)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RuleEventV4.existing">
<td><h3 id="RuleEventV4.existing" class="add-link hide-from-toc">1</h3></td>
            <td><code>existing</code></td>
            <td>
                <code><a class='link' href='#InstalledRuleV4'>InstalledRuleV4</a></code>
            </td>
            <td><p>A rule that already existed when watching started.</p>
</td>
        </tr>
        <tr id="RuleEventV4.idle">
<td><h3 id="RuleEventV4.idle" class="add-link hide-from-toc">2</h3></td>
            <td><code>idle</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Sentinel value indicating no more <code>existing</code> events will be
received.</p>
</td>
        </tr>
        <tr id="RuleEventV4.added">
<td><h3 id="RuleEventV4.added" class="add-link hide-from-toc">3</h3></td>
            <td><code>added</code></td>
            <td>
                <code><a class='link' href='#InstalledRuleV4'>InstalledRuleV4</a></code>
            </td>
            <td><p>A rule that was added while watching.</p>
</td>
        </tr>
        <tr id="RuleEventV4.removed">
<td><h3 id="RuleEventV4.removed" class="add-link hide-from-toc">4</h3></td>
            <td><code>removed</code></td>
            <td>
                <code><a class='link' href='#InstalledRuleV4'>InstalledRuleV4</a></code>
            </td>
            <td><p>A rule that was removed while watching.</p>
</td>
        </tr>
</table>

### RuleEventV6 [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RuleEventV6 data-text="RuleEventV6"}
*Defined in [fuchsia.net.routes/ipv6.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/ipv6.fidl;l=155)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RuleEventV6.existing">
<td><h3 id="RuleEventV6.existing" class="add-link hide-from-toc">1</h3></td>
            <td><code>existing</code></td>
            <td>
                <code><a class='link' href='#InstalledRuleV6'>InstalledRuleV6</a></code>
            </td>
            <td><p>A rule that already existed when watching started.</p>
</td>
        </tr>
        <tr id="RuleEventV6.idle">
<td><h3 id="RuleEventV6.idle" class="add-link hide-from-toc">2</h3></td>
            <td><code>idle</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Sentinel value indicating no more <code>existing</code> events will be
received.</p>
</td>
        </tr>
        <tr id="RuleEventV6.added">
<td><h3 id="RuleEventV6.added" class="add-link hide-from-toc">3</h3></td>
            <td><code>added</code></td>
            <td>
                <code><a class='link' href='#InstalledRuleV6'>InstalledRuleV6</a></code>
            </td>
            <td><p>A rule that was added while watching.</p>
</td>
        </tr>
        <tr id="RuleEventV6.removed">
<td><h3 id="RuleEventV6.removed" class="add-link hide-from-toc">6</h3></td>
            <td><code>removed</code></td>
            <td>
                <code><a class='link' href='#InstalledRuleV6'>InstalledRuleV6</a></code>
            </td>
            <td><p>A rule that was removed while watching.</p>
</td>
        </tr>
</table>

### SpecifiedMetric [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SpecifiedMetric data-text="SpecifiedMetric"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=34)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SpecifiedMetric.explicit_metric">
<td><h3 id="SpecifiedMetric.explicit_metric" class="add-link hide-from-toc">1</h3></td>
            <td><code>explicit_metric</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#RouteMetric'>RouteMetric</a></code>
            </td>
            <td><p>The route's metric will be this explicitly specified value.</p>
</td>
        </tr>
        <tr id="SpecifiedMetric.inherited_from_interface">
<td><h3 id="SpecifiedMetric.inherited_from_interface" class="add-link hide-from-toc">2</h3></td>
            <td><code>inherited_from_interface</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>The route's metric is inherited from its outbound interface, and
will track this value as it changes throughout the route's lifetime.
Clients may prefer this approach if they wish to offload the
responsibility of &quot;which route is best&quot; to the system.</p>
</td>
        </tr>
</table>

### State_GetRouteTableName_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#State_GetRouteTableName_Result data-text="State_GetRouteTableName_Result"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=157)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="State_GetRouteTableName_Result.response">
<td><h3 id="State_GetRouteTableName_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#State_GetRouteTableName_Response'>State_GetRouteTableName_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="State_GetRouteTableName_Result.err">
<td><h3 id="State_GetRouteTableName_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#State_GetRouteTableName_Error'>State_GetRouteTableName_Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### State_Resolve2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#State_Resolve2_Result data-text="State_Resolve2_Result"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=132)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="State_Resolve2_Result.response">
<td><h3 id="State_Resolve2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#State_Resolve2_Response'>State_Resolve2_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="State_Resolve2_Result.err">
<td><h3 id="State_Resolve2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ResolveError'>ResolveError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### State_Resolve_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#State_Resolve_Result data-text="State_Resolve_Result"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=95)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="State_Resolve_Result.response">
<td><h3 id="State_Resolve_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#State_Resolve_Response'>State_Resolve_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="State_Resolve_Result.err">
<td><h3 id="State_Resolve_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### TableInterest [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TableInterest data-text="TableInterest"}
*Defined in [fuchsia.net.routes/routes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=166)*
<p>Specifies which table(s) the watcher is interested in.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TableInterest.only">
<td><h3 id="TableInterest.only" class="add-link hide-from-toc">1</h3></td>
            <td><code>only</code></td>
            <td>
                <code><a class='link' href='#TableId'>TableId</a></code>
            </td>
            <td><p>Only watch for events on the specified table.</p>
</td>
        </tr>
        <tr id="TableInterest.main">
<td><h3 id="TableInterest.main" class="add-link hide-from-toc">2</h3></td>
            <td><code>main</code></td>
            <td>
                <code><a class='link' href='#Main'>Main</a></code>
            </td>
            <td><p>Watches on the main table without knowing the table ID.</p>
</td>
        </tr>
        <tr id="TableInterest.all">
<td><h3 id="TableInterest.all" class="add-link hide-from-toc">3</h3></td>
            <td><code>all</code></td>
            <td>
                <code><a class='link' href='#All'>All</a></code>
            </td>
            <td><p>Watches for all routing tables.</p>
</td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="DEFAULT_RULE_SET_PRIORITY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=20">DEFAULT_RULE_SET_PRIORITY</a></td>
                <td>
                    <code>4294967295</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A reserved rule set priority for the netstack.</p>
<p>This is used by the network stack for installing default rules.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_EVENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=65">MAX_EVENTS</a></td>
                <td>
                    <code>512</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The maximum number of events that can be returned by one call to <code>Watch()</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_TABLE_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=18">MAX_TABLE_NAME_LEN</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum length of a table name.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RuleIndex">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=27">RuleIndex</a></td>
            <td>
                <code>uint32</code></td>
            <td><p>The index of a rule within a provided rule set.</p>
<p>Rules within the same <code>RuleSet</code> are oredered based on the index. Rule at
index 0 is evaluated first among the entire set.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="RuleSetPriority">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/rules.fidl;l=14">RuleSetPriority</a></td>
            <td>
                <code>uint32</code></td>
            <td><p>The priority of the rule set, all rule sets are linearized based on this.</p>
<p>Rules of a <code>RuleSet</code> with a smaller <a class='link' href='#RuleSetPriority'>RuleSetPriority</a> are executed before
rules of a <code>RuleSet</code> with a larger <a class='link' href='#RuleSetPriority'>RuleSetPriority</a>. That is, <code>RuleSet</code>
with priority 0 has the top priority.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="TableId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=14">TableId</a></td>
            <td>
                <code>uint32</code></td>
            <td><p>The ID of a route table.</p>
<p><code>TableId</code>s are globally unique non-reusable identifiers for a route table.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="TableName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.routes/routes.fidl;l=22">TableName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_TABLE_NAME_LEN'>MAX_TABLE_NAME_LEN</a></code>]</td>
            <td><p>The name of a route table.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
