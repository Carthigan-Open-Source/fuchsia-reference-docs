[TOC]

# fuchsia.test.events


## **PROTOCOLS**

## EventSource {#EventSource}
*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#129)*

<p>Subscribe to events in component manager.</p>

### Subscribe {#Subscribe}

<p>Subscribes to the events of the provided EventTypes.</p>
<p>Returns a EventStreamSync which can be used
to expect the registered types.</p>
<p>Errors:</p>
<ul>
<li><code>RESOURCE_UNAVAILABLE</code> when the component hasn't been granted the capability to subscribe
to some event in the requested <code>event_types</code>.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event_types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EventType'>EventType</a>&gt;[8]</code>
            </td>
        </tr><tr>
            <td><code>stream</code></td>
            <td>
                <code><a class='link' href='#EventStream'>EventStream</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#EventSource_Subscribe_Result'>EventSource_Subscribe_Result</a></code>
            </td>
        </tr></table>

## EventSourceSync {#EventSourceSync}
*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#144)*

<p>Subscribe to events in component manager.</p>

### Subscribe {#Subscribe}

<p>Subscribes to the events of the provided EventTypes.</p>
<p>Returns a EventStreamSync which can be used
to expect the registered types.</p>
<p>Errors:</p>
<ul>
<li><code>RESOURCE_UNAVAILABLE</code> when the component hasn't been granted the capability to subscribe
to some event in the requested <code>event_types</code>.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event_types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EventType'>EventType</a>&gt;[8]</code>
            </td>
        </tr><tr>
            <td><code>stream</code></td>
            <td>
                <code><a class='link' href='#EventStream'>EventStream</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#EventSource_Subscribe_Result'>EventSource_Subscribe_Result</a></code>
            </td>
        </tr></table>

### StartComponentTree {#StartComponentTree}

<p>Resume the execution of components within the realm using a scoped
EventSourceSync.  This method is idempotent.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## EventStream {#EventStream}
*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#154)*

<p>Listener for events on the component hierarchy. The server won't wait for the client
to handle the request before sending more events.</p>

### OnEvent {#OnEvent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#Event'>Event</a></code>
            </td>
        </tr></table>



## Handler {#Handler}
*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#159)*

<p>Every Event supports this basic handler to allow resumption.</p>

### Resume {#Resume}

<p>Resumes/unblocks from an event.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## RoutingProtocol {#RoutingProtocol}
*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#166)*

<p>Allows injecting capabilities over FIDL.
Used by RouteFrameworkCapability and RouteBuiltinCapability</p>

### SetProvider {#SetProvider}

<p>Set a CapabilityProvider. Invoking this method will replace
any existing provider.</p>
<p>When a component attempts to connect to a capability,
this method can be used to mock/inject that capability.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>client_end</code></td>
            <td>
                <code><a class='link' href='#CapabilityProvider'>CapabilityProvider</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ReplaceAndOpen {#ReplaceAndOpen}

<p>Replace the existing provider with the given client_end and
open the existing provider with given server end.</p>
<p>This method is used to interpose between a client and service:
Client &lt;---&gt; Interposer &lt;---&gt; Server</p>
<p>Opening the existing provider sets up Interposer &lt;---&gt; Server
Replacing the existing provider sets up Client &lt;---&gt; Interposer</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>client_end</code></td>
            <td>
                <code><a class='link' href='#CapabilityProvider'>CapabilityProvider</a></code>
            </td>
        </tr><tr>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## CapabilityProvider {#CapabilityProvider}
*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#186)*

<p>A FIDL-based version of a CapabilityProvider</p>

### Open {#Open}

<p>Called to bind a server end of a channel to the provided framework capability.
TODO(xbhatnag): provide all arguments (flags, mode, path) to this method.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### EventSource_Subscribe_Response {#EventSource_Subscribe_Response}
*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#139)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### EventType {#EventType}
Type: <code>uint32</code>

*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#21)*

<p>These EventTypes are used for the EventStream protocol.
They are FIDL versions of the EventType enum in hooks.rs and have
the same meaning.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>CAPABILITY_READY</code></td>
            <td><code>1</code></td>
            <td><p>A capability exposed to the framework by a component is available.</p>
</td>
        </tr><tr>
            <td><code>CAPABILITY_ROUTED</code></td>
            <td><code>2</code></td>
            <td><p>A capability is being requested by a component and its routing
has also been determined.
The event propagation system is used to supply the capability being requested.</p>
</td>
        </tr><tr>
            <td><code>DESTROYED</code></td>
            <td><code>3</code></td>
            <td><p>An instance was destroyed successfully. The instance is stopped and no longer
exists in the parent's realm.</p>
</td>
        </tr><tr>
            <td><code>DISCOVERED</code></td>
            <td><code>4</code></td>
            <td><p>A component instance was discovered. This is the first stage in the lifecycle
of components. Dispatched for dynamic children when they're created, for static
children when their parent is resolved, and for the root when the component manager
starts.</p>
</td>
        </tr><tr>
            <td><code>MARKED_FOR_DESTRUCTION</code></td>
            <td><code>5</code></td>
            <td><p>Destruction of an instance has begun. The instance may/may not be stopped by this point.
The instance still exists in the parent's realm but will soon be removed.
TODO(fxb/39417): Ensure the instance is stopped before this event.</p>
</td>
        </tr><tr>
            <td><code>RESOLVED</code></td>
            <td><code>6</code></td>
            <td><p>An instance's declaration was resolved successfully for the first time.</p>
</td>
        </tr><tr>
            <td><code>STARTED</code></td>
            <td><code>7</code></td>
            <td><p>This instance has started, according to component manager. However, if this is an
executable component, the runner has further work to do to launch the component.</p>
</td>
        </tr><tr>
            <td><code>STOPPED</code></td>
            <td><code>8</code></td>
            <td><p>An instance was stopped successfully.
This event must occur before Destroyed.</p>
</td>
        </tr></table>



## **TABLES**

### FrameworkCapability {#FrameworkCapability}


*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#68)*

<p>Describes a capability provided by the framework</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>scope_moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The moniker of the instance that this capability is scoped to.</p>
</td>
        </tr></table>

### ComponentCapability {#ComponentCapability}


*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#74)*

<p>Describes a capability provided by a component</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>source_moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The moniker of the instance that is providing this capability.</p>
</td>
        </tr></table>

### EventPayload {#EventPayload}


*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#80)*

<p>Encapsulates additional data/protocols for some event types.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>capability_ready</code></td>
            <td>
                <code><a class='link' href='#CapabilityReadyPayload'>CapabilityReadyPayload</a></code>
            </td>
            <td><p>Payload for CapabilityReady events</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>routing_payload</code></td>
            <td>
                <code><a class='link' href='#RoutingPayload'>RoutingPayload</a></code>
            </td>
            <td><p>Payload for CapabilityRouted events</p>
</td>
        </tr></table>

### CapabilityReadyPayload {#CapabilityReadyPayload}


*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#89)*

<p>Payload for CapabilityReady events</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The path of the capability.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>node</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a></code>
            </td>
            <td><p>Channel to the node exposed by the event source at <code>path</code>.</p>
</td>
        </tr></table>

### RoutingPayload {#RoutingPayload}


*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#98)*

<p>Payload for CapabilityRouted events</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>routing_protocol</code></td>
            <td>
                <code><a class='link' href='#RoutingProtocol'>RoutingProtocol</a></code>
            </td>
            <td><p>Allows setting a capability provider for
CapabilityRouted events</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>capability_id</code></td>
            <td>
                <code>string[50]</code>
            </td>
            <td><p>Identifier of capability being requested.
For a path-based capability, this is the path.
For a runner capability, this is the name.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#CapabilitySource'>CapabilitySource</a></code>
            </td>
            <td><p>Source of the capability that needs to be routed.</p>
</td>
        </tr></table>

### Event {#Event}


*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#113)*

<p>Contains all information about a single event</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>event_type</code></td>
            <td>
                <code><a class='link' href='#EventType'>EventType</a></code>
            </td>
            <td><p>Event type corresponding to the event</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>target_moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>Moniker of instance corresponding to the event</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#Handler'>Handler</a></code>
            </td>
            <td><p>Handler for resuming from event</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>event_payload</code></td>
            <td>
                <code><a class='link' href='#EventPayload'>EventPayload</a></code>
            </td>
            <td><p>Optional payload for some event types</p>
</td>
        </tr></table>



## **UNIONS**

### EventSource_Subscribe_Result {#EventSource_Subscribe_Result}
*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#139)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EventSource_Subscribe_Response'>EventSource_Subscribe_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### CapabilitySource {#CapabilitySource}
*Defined in [fuchsia.test.events/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#58)*

<p>Describes the source of a routed capability.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>framework</code></td>
            <td>
                <code><a class='link' href='#FrameworkCapability'>FrameworkCapability</a></code>
            </td>
            <td><p>The capability is provided by the framework and may be
scoped down to a component.</p>
</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code><a class='link' href='#ComponentCapability'>ComponentCapability</a></code>
            </td>
            <td><p>The capability is provided by another component.</p>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NUM_EVENT_TYPES_RECEIVED">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#12">MAX_NUM_EVENT_TYPES_RECEIVED</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of event types that a receiver can listen to.
This capacity should match the actual number of event types.</p>
</td>
        </tr>
    <tr id="MAX_CAPABILITY_ID_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/fidl/events.fidl#16">MAX_CAPABILITY_ID_LENGTH</a></td>
            <td>
                    <code>50</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum string length of a capability ID.
This value is currently set arbitrarily.</p>
</td>
        </tr>
    
</table>



