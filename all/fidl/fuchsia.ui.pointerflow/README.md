[TOC]

# fuchsia.ui.pointerflow


## **PROTOCOLS**

## InjectorRegistry {#InjectorRegistry}
*Defined in [fuchsia.ui.pointerflow/inject.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.pointerflow/inject.fidl#61)*

<p>A coordination mechanism to clearly define the <em>injecting</em> of pointer events
into the scene (injection policy, injection context, etc), for <em>dispatching</em>
pointer events to UI clients (referenced by |fuchsia.ui.views.ViewRef|).</p>
<p>NOTE WELL! ONLY COMPONENTS IN THE TRUSTED COMPUTING BASE SHOULD BE GRANTED
ACCESS TO THIS PROTOCOL.
(1) The injector acts with the user's authority. UI clients cannot tell the
difference between a real user and an injector.
(2) The defined context is self-specified by the injector. An injector that
gains access to a sensitive context will operate in that scope.
(3) The injected events may be arbitrary. An injector can inject whatever
it wants to the clients it can reach.</p>
<p>This protocol sets up the defined context for an |Injector|, and directs the
|Injector| at a target. These parameters are set up in the |InjectorConfig|.
An |Injector| may <em>inject</em> pointer events on the specified target in the
scene, but the <em>dispatch</em> of pointer events to UI clients will depend on the
dispatch policy and the scene topology.</p>
<p>An |Injector| operates within a defined context; it serves two purposes:
(1) Scoping. It confirms the |Injector|'s ability to inject pointer events
on the specified target.
(2) Coordinate System. It provides the reference coordinate space to
interpret injected pointer events.</p>
<p>Guarantees. An |Injector| is directed at a specified target in the scene,
and such a target is afforded some guarantees against snooping and
interference from UI clients outside the target's view tree (&quot;non-target
clients&quot;).  Non-target clients never have injected events dispatched to
them: an |Injector| preserves <em>confidentiality</em> for target clients.
Non-target clients never block injected events from reaching the target on
injection, or from reaching target clients on dispatch: an |Injector|
preserves <em>integrity</em> and <em>availability</em> for target clients.  However, the
|Injector| itself is subject to disruption by ancestor views of the target
(see connectivity invariant, below).</p>
<p>Note. This protocol, and its policies, are <em>not</em> a sufficient guard against
UI redress attacks! The confidentiality, integrity, and availability
guarantees apply only with respect to non-target clients. Within a
target, UI redress attacks can still happen, between target clients.</p>
<p>Connectivity invariant.  An |Injector| operates in a stable view tree that
is connected to the root view.  When either the target, or both context and
target, are disconnected from the view tree by a UI client, the |Injector|
channel is closed.  If an event stream was in flight, the server dispatches
a final CANCEL event following channel closure; this CANCEL event is then
propagated according to dispatch policy.</p>

### Register {#Register}

<p>Sets up a defined context for an |Injector|, and directs it at a target.
These parameters are specified in an |InjectorConfig|.</p>
<p>If |config| is invalid (e.g., missing important data), the |injector|
request will be denied (i.e., the channel will be closed).</p>
<p>The return event tells the caller that (1) the server has processed the
call, and (2) the |injector| is connected.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#InjectorConfig'>InjectorConfig</a></code>
            </td>
        </tr><tr>
            <td><code>injector</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Injector'>Injector</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Injector {#Injector}
*Defined in [fuchsia.ui.pointerflow/inject.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.pointerflow/inject.fidl#79)*

<p>The channel for injecting pointer events into a target.
The associated |InjectorConfig| applies to injected pointer events.</p>
<p>An |Injector| may <em>inject</em> pointer events into a target in the scene, but
the <em>dispatch</em> of pointer events to UI clients within that target's view
tree will depend on the dispatch policy and the scene topology.</p>

### Inject {#Inject}

<p>Injects events into a target.</p>
<p>Batching: The caller is expected to batch-inject all events that share the
same timestamp (e.g., multiple finger samples). There may be multiple such
batches per injection call.</p>
<p>Flow control: The caller is allowed at most one in-flight |Inject| call
at at time: subsequent |Inject| calls must wait until the acknowledgment
returns.  Non-compliance results in channel closure.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Event'>Event</a>&gt;[128]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**



## **ENUMS**

### DispatchPolicy {#DispatchPolicy}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.pointerflow/inject.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.pointerflow/inject.fidl#168)*

<p>A specification of the UI clients that may have injected events dispatched
to them in an |InjectorTarget|. One is specified in |InjectorConfig|.</p>
<p>For a given pointer stream, zero or more clients may &quot;latch&quot; onto it: each
latched client is eligible to have the entire pointer stream dispatched to
it. A &quot;latch attempt&quot; determines which clients are latched, it succeeds when
at least one client is latched, and it fails when no clients are latched.</p>
<p>Note: A client's latch is not a guarantee that the entire pointer stream
<em>will</em> be dispatched to that client; other mechanisms may prematurely
end the pointer stream dispatched to that client.
Note: It's possible for a latch attempt to succeed on a hidden surface
(i.e., manipulate a surface that is invisible to the user), where the
occluding surface is owned by a client outside of |InjectorTarget|.
However, occluding clients cannot participate in a latch attempt,
because latched clients must be a sub-view of the |InjectorTarget|.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>EXCLUSIVE</code></td>
            <td><code>1</code></td>
            <td><p>A single client may latch onto a pointer stream, where:</p>
<ul>
<li>the pointer stream starts in the clip region of |InjectorTarget|,</li>
<li>the latch attempt is on the ADD phase of the pointer stream, and</li>
<li>the client is the |InjectorTarget| itself.</li>
</ul>
<p>Note: This policy guarantees confidentiality, integrity, and
availability of dispatch to the client, but by itself, does <em>not</em>
confer immunity against UI redress attacks.
Note: The client may be told that it owns exclusive dispatch.</p>
</td>
        </tr><tr>
            <td><code>TOP_HIT_ONLY</code></td>
            <td><code>2</code></td>
            <td><p>A single client may latch onto a pointer stream, where:</p>
<ul>
<li>the pointer stream starts in the clip region of |InjectorTarget|,</li>
<li>the latch attempt is on the ADD phase of the pointer stream,</li>
<li>the latch attempt hits one or more surfaces owned by a client,</li>
<li>one of those surfaces is top-most (in Z or paint order) in the view
tree rooted at |InjectorTarget|, and</li>
<li>the client is a sub-view of |InjectorTarget| (inclusive).</li>
</ul>
<p>Note: It's possible for the latch attempt to fail, by failing to hit any
surface in any sub-view of |InjectorTarget|.</p>
</td>
        </tr><tr>
            <td><code>ALL_HIT_PARALLEL</code></td>
            <td><code>3</code></td>
            <td><p>Multiple clients may latch onto a pointer stream, where:</p>
<ul>
<li>the pointer stream starts in the clip region of |InjectorTarget|,</li>
<li>the latch attempt is on the ADD phase of the pointer stream,</li>
<li>the latch attempt hits one or more surfaces owned by multiple clients,</li>
<li>each client is a sub-view of the |InjectorTarget| (inclusive).</li>
</ul>
<p>With multiple latches, a pointer stream is dispatched in parallel to
each latched client.</p>
<p>Note: It's possible for the latch attempt to fail, by failing to hit any
surface in any sub-view of |InjectorTarget|.</p>
</td>
        </tr></table>



## **TABLES**

### InjectorConfig {#InjectorConfig}


*Defined in [fuchsia.ui.pointerflow/inject.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.pointerflow/inject.fidl#93)*

<p>A specification for an |Injector|.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>device_config</code></td>
            <td>
                <code><a class='link' href='#DeviceConfig'>DeviceConfig</a></code>
            </td>
            <td><p>A specification of the pointer device.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>context</code></td>
            <td>
                <code><a class='link' href='#InjectorContext'>InjectorContext</a></code>
            </td>
            <td><p>The scope and coordinate system of the injector.</p>
<p>Note: To avoid circular injection scenarios, |context| must be a
strict ancestor of |target|.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#InjectorTarget'>InjectorTarget</a></code>
            </td>
            <td><p>The region where dispatch is attempted for injected events.</p>
<p>Note: To avoid circular injection scenarios, |target| must be a strict
descendant of |context|.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>dispatch_policy</code></td>
            <td>
                <code><a class='link' href='#DispatchPolicy'>DispatchPolicy</a></code>
            </td>
            <td><p>A specification of the UI clients in |target| that may have injected
events dispatched to them.</p>
<p>For example, if |dispatch_policy| is |EXCLUSIVE|, then only |target| may
have injected events dispatched to it, regardless of other factors, such
as surface occlusion by clients inside and outside of |target|.</p>
</td>
        </tr></table>

### DeviceConfig {#DeviceConfig}


*Defined in [fuchsia.ui.pointerflow/inject.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.pointerflow/inject.fidl#119)*

<p>A specification of the pointer device.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An identifier for the pointer device that issues pointer event streams.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>device_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input3/'>fuchsia.ui.input3</a>/<a class='link' href='../fuchsia.ui.input3/#PointerDeviceType'>PointerDeviceType</a></code>
            </td>
            <td><p>A characterization of the pointer device.</p>
</td>
        </tr></table>

### Event {#Event}


*Defined in [fuchsia.ui.pointerflow/inject.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.pointerflow/inject.fidl#207)*

<p>A description of each sampled data point for a pointer device.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The time when this event happened.
Required field.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>pointer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An identifier of the pointer that issued this event.
It is unique only to a given pointer device.
Required field.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>phase</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input3/'>fuchsia.ui.input3</a>/<a class='link' href='../fuchsia.ui.input3/#PointerEventPhase'>PointerEventPhase</a></code>
            </td>
            <td><p>The state of this event in the pointer event stream's state machine.
Required field.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>position_x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The horizontal position of this event, interpreted in the injector's
coordinate system.
Required field.</p>
</td>
        </tr><tr>
            <td>5</td>
            <td><code>position_y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The vertical position of this event, interpreted in the injector's
coordinate system.
Required field.</p>
</td>
        </tr><tr>
            <td>6</td>
            <td><code>trace_flow_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>An identifier to correlate this event's send/receive occurrence across
component boundaries or abstraction layers.</p>
</td>
        </tr></table>



## **UNIONS**

### InjectorContext {#InjectorContext}
*Defined in [fuchsia.ui.pointerflow/inject.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.pointerflow/inject.fidl#136)*

<p>The region from which injection is attempted for injected events.  As the
context, it serves two purposes:
(1) Scoping. It confirms the |Injector|'s ability to inject pointer events
on the specified target.  Specifically, the context must be a view-tree
ancestor of the target.
(2) Coordinate System. It provides the reference coordinate space to
interpret injected pointer events.  Specifically, the injector specifies
the location of injected events in its own coordinate system (instead of
the target's coordinate system).</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>view</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
            <td><p>A Scenic view from which injection is attempted for injected events.</p>
<ul>
<li>This view must be connected to the scene graph for injection.</li>
<li>Injected events are confined to this view and its sub-views.</li>
</ul>
</td>
        </tr></table>

### InjectorTarget {#InjectorTarget}
*Defined in [fuchsia.ui.pointerflow/inject.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.pointerflow/inject.fidl#145)*

<p>The region in which dispatch is attempted for injected events.
The particular dispatch policy is specified in |InjectorConfig|.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>view</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
            <td><p>A Scenic view in which dispatch is attempted for injected events.</p>
<ul>
<li>This view must be connected to the scene graph for dispatch.</li>
<li>Injected events are confined to this view and its sub-views.</li>
</ul>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_INJECT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.pointerflow/inject.fidl#11">MAX_INJECT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



