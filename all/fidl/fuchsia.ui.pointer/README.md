[TOC]

# fuchsia.ui.pointer


## **PROTOCOLS**

## MouseEventSource {#MouseEventSource}
*Defined in [fuchsia.ui.pointer/mouse.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/mouse.fidl;l=26)*

<p>A method for a client to receive mouse pointer events.</p>
<p>The position of a pointer event is defined in the context of a viewport,
situated in the view. The dimensions of the view and viewport, and their
spatial relationship (defined with a transform matrix), are supplied
synchronously in a |ViewParameter| table. A view may retrieve a pointer's
position in its local coordinate system by applying the viewport-to-view
transform matrix.</p>
<p>The viewport is embedded in an independent and stable coordinate system,
suitable for interpreting pointer events in a scale-independent manner;
mouse movement will be observed at a constant scale, even under effects such
as magnification or panning. However, other effects, such as enlargening the
view's clip bounds, may trigger a change in the viewport extents.</p>

### Watch {#fuchsia.ui.pointer/MouseEventSource.Watch}

<p>A method for a client to receive mouse pointer events.</p>
<p>This call is formulated as a &quot;hanging get&quot; pattern: the client asks for
a set of recent events, and receives them via the callback. This
pull-based approach ensures that clients consume events at their own
pace; events don't clog up the channel in an unbounded manner.</p>
<p>Flow control. The caller is allowed at most one in-flight |Watch| call
at a time; it is a logical error to have concurrent calls to |Watch|.
Non-compliance results in channel closure.</p>
<p>Client pacing. The server will dispatch events to the caller on a FIFO,
lossless, best-effort basis, but the caller must allocate enough time to
keep up with new events.</p>
<p>Event times. The timestamps on each event in the event vector are <em>not</em>
guaranteed monotonic; events from different devices may be injected into
Scenic at different times. Generally, events from a single device are
expected to have monotonically increasing timestamps.</p>
<p>View parameters. Occasionally, changes in view or viewport require
notifying the client. If a |MouseEvent| carries |ViewParameters|, these
parameters apply to successive |MousePointerSample|s until the next
|ViewParameters|.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MouseEvent'>MouseEvent</a>&gt;[128]</code>
            </td>
        </tr></table>

## TouchEventSource {#TouchEventSource}
*Defined in [fuchsia.ui.pointer/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/touch.fidl;l=26)*

<p>A method for a client to receive touch pointer events and respond in a
global gesture disambiguation protocol.</p>
<p>The position of a pointer event is defined in the context of a viewport,
situated in the view. The dimensions of the view and viewport, and their
spatial relationship (defined with a transform matrix), are supplied
synchronously in a |ViewParameter| table. A view may retrieve a pointer's
position in its local coordinate system by applying the viewport-to-view
transform matrix.</p>
<p>The viewport is embedded in an independent and stable coordinate system,
suitable for interpreting pointer events in a scale-independent manner; a
swipe will be observed at a constant scale, even under effects such as
magnification or panning. However, other effects, such as enlargening the
view's clip bounds, may trigger a change in the viewport extents.</p>

### UpdateResponse {#fuchsia.ui.pointer/TouchEventSource.UpdateResponse}

<p>The gesture protocol allows a client to enact a &quot;hold&quot; on an event
stream, to prevent resolution of event stream ownership, even after the
stream has finished. This method updates the client's &quot;hold&quot; by
replacing it with a response that allows ownership resolution to
proceed.</p>
<p>Flow control. The caller is allowed at most one |UpdateResponse| call
per event stream, after the event stream has finished. It is a logical
error to call |UpdateResponse| when a normal response is possible with
the |Watch| call.</p>
<p>Validity. This TouchResponse must not be another &quot;hold&quot; response, and
the prior response is expected to be a &quot;hold&quot; response.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>stream</code></td>
            <td>
                <code><a class='link' href='#TouchEventStreamId'>TouchEventStreamId</a></code>
            </td>
        </tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TouchResponse'>TouchResponse</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Watch {#fuchsia.ui.pointer/TouchEventSource.Watch}

<p>A method for a client to receive touch pointer events.</p>
<p>This call is formulated as a &quot;hanging get&quot; pattern: the client asks for
a set of recent events, and receives them via the callback. This
pull-based approach ensures that clients consume events at their own
pace; events don't clog up the channel in an unbounded manner.</p>
<p>Flow control. The caller is allowed at most one in-flight |Watch| call
at a time; it is a logical error to have concurrent calls to |Watch|.
Non-compliance results in channel closure.</p>
<p>Client pacing. The server will dispatch events to the caller on a FIFO,
lossless, best-effort basis, but the caller must allocate enough time to
keep up with new events. An unresponsive client may be categorized as
&quot;App Not Responding&quot; and targeted for channel closure.</p>
<p>Responses. The gesture disambiguation scheme relies on the server
receiving a |TouchResponse| for each |TouchEvent|.|TouchPointerSample|;
non-sample events should return an empty |TouchResponse| table to the
server. Responses for <em>previous</em> events are fed to the server on the
<em>next</em> call of |Watch| [1]. Each element in the |responses| vector is
interpreted as the pairwise response to the event in the previous
|events| vector; the vector lengths must match.</p>
<p>Initial response. The first call to |Watch| must be an empty vector.</p>
<p>Event times. The timestamps on each event in the event vector are <em>not</em>
guaranteed monotonic; pointer events from different devices may be
injected into Scenic at different times. Generally, events from a single
device are expected to have monotonically increasing timestamps.</p>
<p>View parameters. Occasionally, changes in view or viewport require
notifying the client. If a |TouchEvent| carries |ViewParameters|, these
parameters apply to successive |TouchPointerSample|s until the next
|ViewParameters|.</p>
<p>[1] The hanging get pattern enables straightforward API evolution, but
unfortunately does not admit an idiomatic matching of response to event.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>responses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TouchResponse'>TouchResponse</a>&gt;[128]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TouchEvent'>TouchEvent</a>&gt;[128]</code>
            </td>
        </tr></table>



## **STRUCTS**

### MouseEventStreamInfo {#MouseEventStreamInfo}
*Defined in [fuchsia.ui.pointer/mouse.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/mouse.fidl;l=136)*

<p>The status of a mouse event stream, sent from server to client.</p>
<p>Invariant: a client's mouse events are bracketed by ENTERED / EXITED.
(This information is provided separately from the EventPhase state machine,
because it's a property of the event stream interacting with the scene,
instead of a property of the mouse device.)</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MouseEventStreamInfo.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An identifier for the mouse device that issues a mouse event stream.</p>
</td>
            <td>No default</td>
        </tr><tr id="MouseEventStreamInfo.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#MouseViewStatus'>MouseViewStatus</a></code>
            </td>
            <td><p>The mouse event stream's enter/exit status, sent from server to client.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Rectangle {#Rectangle}
*Defined in [fuchsia.ui.pointer/view.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/view.fidl;l=17)*

<p>An axis-aligned rectangle. It is defined by its minimal and maximal extents
in a coordinate system.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Rectangle.min">
            <td><code>min</code></td>
            <td>
                <code><a class='link' href='#Point2'>Point2</a></code>
            </td>
            <td><p>The minimal extent of this rectangle, inclusive.</p>
<ul>
<li>Its coordinates are pairwise less than the maximal extent's
coordinates.</li>
</ul>
</td>
            <td>No default</td>
        </tr><tr id="Rectangle.max">
            <td><code>max</code></td>
            <td>
                <code><a class='link' href='#Point2'>Point2</a></code>
            </td>
            <td><p>The maximal extent of this rectangle, inclusive.</p>
<ul>
<li>Its coordinates are pairwise greater than the minimal extent's
coordinates.</li>
</ul>
</td>
            <td>No default</td>
        </tr>
</table>

### TouchEventStreamId {#TouchEventStreamId}
*Defined in [fuchsia.ui.pointer/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/touch.fidl;l=123)*

<p>A unique identifier for a pointer event stream.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TouchEventStreamId.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An identifier for the pointer device that issues pointer event streams.
A device may own multiple pointers, each with its own |pointer_id|.</p>
</td>
            <td>No default</td>
        </tr><tr id="TouchEventStreamId.pointer_id">
            <td><code>pointer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An identifier of the pointer that issued this event. It is unique only
to a specific |device_id|. Each (device_id, pointer_id) pair issues at
most one pointer event stream at a time.</p>
</td>
            <td>No default</td>
        </tr><tr id="TouchEventStreamId.stream_id">
            <td><code>stream_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An identifier of the pointer event stream. It is unique only to a
specific (device_id, pointer_id) pair.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### TouchEventStreamInfo {#TouchEventStreamInfo}
*Defined in [fuchsia.ui.pointer/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/touch.fidl;l=152)*

<p>The status of a pointer event stream, sent from server to client.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TouchEventStreamInfo.stream">
            <td><code>stream</code></td>
            <td>
                <code><a class='link' href='#TouchEventStreamId'>TouchEventStreamId</a></code>
            </td>
            <td><p>The unique stream identifier that this pointer sample belongs to.</p>
</td>
            <td>No default</td>
        </tr><tr id="TouchEventStreamInfo.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#TouchEventStreamStatus'>TouchEventStreamStatus</a></code>
            </td>
            <td><p>The pointer event stream's disposition, sent from server to client.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ViewParameters {#ViewParameters}
*Defined in [fuchsia.ui.pointer/view.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/view.fidl;l=39)*

<p>The parameters of the associated view and viewport, sufficient to correctly
interpret the position and scale of pointer events dispatched to this view.</p>
<p>Ordering. These parameters arrive over the same channel as pointer events,
to provide synchronous context for interpreting the position of pointer
events in the view's local coordinate system.</p>
<p>Inter-protocol redundancy. Some of these parameters may also be sent over an
independent channel dedicated to view control; the client is responsible for
correct use of asynchronously received parameters.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ViewParameters.view">
            <td><code>view</code></td>
            <td>
                <code><a class='link' href='#Rectangle'>Rectangle</a></code>
            </td>
            <td><p>The view's area of content, placed in the coordinate system of the view.</p>
<p>The rectangle is defined by the parent view's setup of clipping on this
view.</p>
</td>
            <td>No default</td>
        </tr><tr id="ViewParameters.viewport">
            <td><code>viewport</code></td>
            <td>
                <code><a class='link' href='#Rectangle'>Rectangle</a></code>
            </td>
            <td><p>The viewport's area of interaction, placed in an independent coordinate
system.</p>
<p>A pointer event's position is defined in the coordinate system of this
viewport.</p>
<p>A change in viewport extents means the region for pointer interaction
has itself moved, or changed in size, or both.</p>
</td>
            <td>No default</td>
        </tr><tr id="ViewParameters.viewport_to_view_transform">
            <td><code>viewport_to_view_transform</code></td>
            <td>
                <code><a class='link' href='#Mat3'>Mat3</a></code>
            </td>
            <td><p>The transform matrix that relates a point's position in the viewport's
coordinate system to its position in the view's coordinate system.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### EventPhase {#EventPhase}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.pointer/state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/state.fidl;l=11)*

<p>The possible states of a pointer event stream's state machine.
A pointer event stream follows these state machines:
ADD - CHANGE* - REMOVE
ADD - CHANGE* - CANCEL</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EventPhase.ADD">
            <td><code>ADD</code></td>
            <td><code>1</code></td>
            <td><p>The device has started tracking the pointer.</p>
</td>
        </tr><tr id="EventPhase.CHANGE">
            <td><code>CHANGE</code></td>
            <td><code>2</code></td>
            <td><p>The device has reported an update to the pointer state.</p>
</td>
        </tr><tr id="EventPhase.REMOVE">
            <td><code>REMOVE</code></td>
            <td><code>3</code></td>
            <td><p>The device has stopped tracking the pointer.</p>
</td>
        </tr><tr id="EventPhase.CANCEL">
            <td><code>CANCEL</code></td>
            <td><code>4</code></td>
            <td><p>The event stream is no longer available.</p>
</td>
        </tr></table>

### MouseViewStatus {#MouseViewStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.pointer/mouse.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/mouse.fidl;l=145)*

<p>A description of mouse event stream's relationship to this view.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MouseViewStatus.ENTERED">
            <td><code>ENTERED</code></td>
            <td><code>1</code></td>
            <td><p>The mouse event stream is directed towards this view.</p>
</td>
        </tr><tr id="MouseViewStatus.EXITED">
            <td><code>EXITED</code></td>
            <td><code>2</code></td>
            <td><p>The mouse event stream is directed away from this view.</p>
</td>
        </tr></table>

### TouchEventStreamStatus {#TouchEventStreamStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.pointer/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/touch.fidl;l=161)*

<p>A description of the touch event stream's relationship to this client.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TouchEventStreamStatus.DENIED">
            <td><code>DENIED</code></td>
            <td><code>1</code></td>
            <td><p>The client has been denied ownership of the event stream.</p>
</td>
        </tr><tr id="TouchEventStreamStatus.GRANTED">
            <td><code>GRANTED</code></td>
            <td><code>2</code></td>
            <td><p>The client has been granted ownership of the event stream.</p>
</td>
        </tr></table>

### TouchResponseType {#TouchResponseType}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.pointer/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/touch.fidl;l=190)*

<p>The possible event stream dispositions that a client can respond with to a
given |TouchPointerSample|. Used as part of a gesture disambiguation scheme.</p>
<p>The responses revolve around the idea of an ownership claim on a pointer event
stream (i.e., current and future events of that event stream). Clients may
assert a claim of ownership on the current event stream, but only one
client's claim is granted by the server; other clients' claims are denied.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TouchResponseType.NO">
            <td><code>NO</code></td>
            <td><code>1</code></td>
            <td><p>The client has no further interest in this event stream; it declines
ownership of the event stream. The client will stop receiving events
from the pointer event stream.</p>
</td>
        </tr><tr id="TouchResponseType.MAYBE">
            <td><code>MAYBE</code></td>
            <td><code>2</code></td>
            <td><p>The client is interested in this event stream, but needs to see more
events to decide; the client has not yet claimed ownership of the event
stream.</p>
</td>
        </tr><tr id="TouchResponseType.MAYBE_PRIORITY">
            <td><code>MAYBE_PRIORITY</code></td>
            <td><code>3</code></td>
            <td><p>The client is interested in this event stream, but needs to see more
events to decide; the client has not yet claimed ownership of the event
stream. During ownership resolution, it exerts its priority over
lower-priority &quot;maybe&quot; claims, but always loses to a &quot;yes&quot; claim.</p>
</td>
        </tr><tr id="TouchResponseType.MAYBE_SUPPRESS">
            <td><code>MAYBE_SUPPRESS</code></td>
            <td><code>4</code></td>
            <td><p>The client is interested in this event stream, but needs to see more
events to decide; the client has not yet claimed ownership of the event
stream. Moreover, it suppresses lower-priority claims that try to
resolve stream ownership.</p>
</td>
        </tr><tr id="TouchResponseType.MAYBE_PRIORITY_SUPPRESS">
            <td><code>MAYBE_PRIORITY_SUPPRESS</code></td>
            <td><code>5</code></td>
            <td><p>The client is interested in this event stream, but needs to see more
events to decide; the client has not yet claimed ownership of the event
stream. Moreover, it suppresses lower-priority claims that try to
resolve stream ownership. During ownership resolution, it exerts its
priority over lower-priority &quot;maybe&quot; claims, but always loses to a &quot;yes&quot;
claim.</p>
</td>
        </tr><tr id="TouchResponseType.HOLD">
            <td><code>HOLD</code></td>
            <td><code>6</code></td>
            <td><p>The client is interested in this event stream, but needs to see a
subsequent event stream to decide; the client has not yet claimed
ownership of the event stream. It prevents ownership resolution when the
stream ends.</p>
</td>
        </tr><tr id="TouchResponseType.HOLD_SUPPRESS">
            <td><code>HOLD_SUPPRESS</code></td>
            <td><code>7</code></td>
            <td><p>The client is interested in this event stream, but needs to see a
subsequent event stream to decide; the client has not yet claimed
ownership of the event stream. It prevents ownership resolution when the
stream ends. Moreover, it suppresses lower-priority claims that try to
resolve stream ownership.</p>
</td>
        </tr><tr id="TouchResponseType.YES">
            <td><code>YES</code></td>
            <td><code>8</code></td>
            <td><p>The client wishes exclusive access to the remaining events in this event
stream; it claims ownership of the event stream (but that claim may or
may not be granted). During ownership resolution, it yields its priority
to lower-priority &quot;yes&quot; claims.</p>
</td>
        </tr><tr id="TouchResponseType.YES_PRIORITY">
            <td><code>YES_PRIORITY</code></td>
            <td><code>9</code></td>
            <td><p>The client wishes exclusive access to the remaining events in this event
stream; it claims ownership of the event stream (but that claim may or
may not be granted). During ownership resolution, it exerts its priority
over lower-priority &quot;yes&quot; claims.</p>
</td>
        </tr></table>



## **TABLES**

### MouseDeviceInfo {#MouseDeviceInfo}


*Defined in [fuchsia.ui.pointer/mouse.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/mouse.fidl;l=91)*

<p>Information about a device that issues a mouse event stream.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MouseDeviceInfo.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An identifier for the mouse device that issues a mouse event stream.
Required.</p>
</td>
        </tr><tr id="MouseDeviceInfo.scroll_v_range">
            <td>2</td>
            <td><code>scroll_v_range</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input.report/'>fuchsia.input.report</a>/<a class='link' href='../fuchsia.input.report/#Axis'>Axis</a></code>
            </td>
            <td><p>Range of vertical scroll values issued by the device.</p>
</td>
        </tr><tr id="MouseDeviceInfo.scroll_h_range">
            <td>3</td>
            <td><code>scroll_h_range</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input.report/'>fuchsia.input.report</a>/<a class='link' href='../fuchsia.input.report/#Axis'>Axis</a></code>
            </td>
            <td><p>Range of horizontal scroll values issued by the device.</p>
</td>
        </tr><tr id="MouseDeviceInfo.buttons">
            <td>4</td>
            <td><code>buttons</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td><p>Button identifiers issued by the device.</p>
</td>
        </tr></table>

### MouseEvent {#MouseEvent}


*Defined in [fuchsia.ui.pointer/mouse.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/mouse.fidl;l=56)*

<p>The self-sufficient, self-consistent collection of pointer-related data,
sent from server to client.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MouseEvent.timestamp">
            <td>1</td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The time this event was observed.
Required.</p>
</td>
        </tr><tr id="MouseEvent.view_parameters">
            <td>2</td>
            <td><code>view_parameters</code></td>
            <td>
                <code><a class='link' href='#ViewParameters'>ViewParameters</a></code>
            </td>
            <td><p>The parameters of the associated view and viewport, sufficient to
correctly interpret the position, orientation, magnitude, and
inter-event distance of pointer events dispatched to a view.</p>
<ul>
<li>It is issued on connection and on change.</li>
</ul>
</td>
        </tr><tr id="MouseEvent.device_info">
            <td>3</td>
            <td><code>device_info</code></td>
            <td>
                <code><a class='link' href='#MouseDeviceInfo'>MouseDeviceInfo</a></code>
            </td>
            <td><p>A description of the mouse device, sufficient to correctly interpret
the capabilities and usage intent of the device.</p>
<ul>
<li>It is issued once per device.</li>
</ul>
</td>
        </tr><tr id="MouseEvent.pointer_sample">
            <td>4</td>
            <td><code>pointer_sample</code></td>
            <td>
                <code><a class='link' href='#MousePointerSample'>MousePointerSample</a></code>
            </td>
            <td><p>A description of each sampled data point in a mouse event stream.</p>
<p>Issuance policy. The stream can be &quot;latched&quot; to at most one client,
where the stream is dispatched fully and solely to that client,
regardless of view boundary, until unlatched. When &quot;unlatched&quot;, the
stream is dispatched in fragments to the visible client that each mouse
event &quot;hovers&quot; over.</p>
</td>
        </tr><tr id="MouseEvent.stream_info">
            <td>5</td>
            <td><code>stream_info</code></td>
            <td>
                <code><a class='link' href='#MouseEventStreamInfo'>MouseEventStreamInfo</a></code>
            </td>
            <td><p>The signal for view entry/exit on unlatched mouse events (&quot;hover&quot;).</p>
<ul>
<li>It is issued on unlatched entry into a view, and unlatched exit from a view.</li>
</ul>
</td>
        </tr><tr id="MouseEvent.trace_flow_id">
            <td>6</td>
            <td><code>trace_flow_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>An identifier to correlate this event's send/receive occurrence across
component boundaries or abstraction layers.</p>
</td>
        </tr></table>

### MousePointerSample {#MousePointerSample}


*Defined in [fuchsia.ui.pointer/mouse.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/mouse.fidl;l=107)*

<p>A description of each sampled data point in a mouse event stream.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MousePointerSample.device_id">
            <td>1</td>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An identifier for the mouse device that issues a mouse event stream.
Required.</p>
</td>
        </tr><tr id="MousePointerSample.phase">
            <td>2</td>
            <td><code>phase</code></td>
            <td>
                <code><a class='link' href='#EventPhase'>EventPhase</a></code>
            </td>
            <td><p>The state of this event in the mouse event stream's state machine.
Required.</p>
</td>
        </tr><tr id="MousePointerSample.position_in_viewport">
            <td>3</td>
            <td><code>position_in_viewport</code></td>
            <td>
                <code><a class='link' href='#Point2'>Point2</a></code>
            </td>
            <td><p>The position of this event, in the viewport's coordinate system.
Required.</p>
</td>
        </tr><tr id="MousePointerSample.scroll_v">
            <td>4</td>
            <td><code>scroll_v</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Relative vertical scrolling displacement.</p>
</td>
        </tr><tr id="MousePointerSample.scroll_h">
            <td>5</td>
            <td><code>scroll_h</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Relative horizontal scrolling displacement.</p>
</td>
        </tr><tr id="MousePointerSample.pressed_buttons">
            <td>6</td>
            <td><code>pressed_buttons</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td><p>Identifiers of currently pressed buttons.</p>
</td>
        </tr></table>

### TouchDeviceInfo {#TouchDeviceInfo}


*Defined in [fuchsia.ui.pointer/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/touch.fidl;l=115)*

<p>Information about a device that issues touch event streams.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TouchDeviceInfo.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An identifier for the touch device that issues touch event streams.
A device may own multiple pointers, each with its own pointer id.
Required.</p>
</td>
        </tr></table>

### TouchEvent {#TouchEvent}


*Defined in [fuchsia.ui.pointer/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/touch.fidl;l=85)*

<p>The self-sufficient, self-consistent collection of pointer-related data,
sent from server to client.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TouchEvent.timestamp">
            <td>1</td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The time this event was observed.
Required.</p>
</td>
        </tr><tr id="TouchEvent.view_parameters">
            <td>2</td>
            <td><code>view_parameters</code></td>
            <td>
                <code><a class='link' href='#ViewParameters'>ViewParameters</a></code>
            </td>
            <td><p>The parameters of the associated view and viewport, sufficient to
correctly interpret the position, orientation, magnitude, and
inter-event distance of pointer events dispatched to a view.</p>
<ul>
<li>It is issued on connection and on change.</li>
</ul>
</td>
        </tr><tr id="TouchEvent.device_info">
            <td>3</td>
            <td><code>device_info</code></td>
            <td>
                <code><a class='link' href='#TouchDeviceInfo'>TouchDeviceInfo</a></code>
            </td>
            <td><p>A description of the pointer device, sufficient to correctly interpret
the capabilities and usage intent of the device.</p>
<ul>
<li>It is issued once per device.</li>
</ul>
</td>
        </tr><tr id="TouchEvent.pointer_sample">
            <td>4</td>
            <td><code>pointer_sample</code></td>
            <td>
                <code><a class='link' href='#TouchPointerSample'>TouchPointerSample</a></code>
            </td>
            <td><p>A description of each sampled data point in a pointer event stream.</p>
<ul>
<li>It is issued on every sample in the pointer event stream.</li>
</ul>
</td>
        </tr><tr id="TouchEvent.stream_info">
            <td>5</td>
            <td><code>stream_info</code></td>
            <td>
                <code><a class='link' href='#TouchEventStreamInfo'>TouchEventStreamInfo</a></code>
            </td>
            <td><p>The result of gesture disambiguation for a pointer event stream.</p>
<ul>
<li>It is issued once per pointer event stream.</li>
</ul>
</td>
        </tr><tr id="TouchEvent.trace_flow_id">
            <td>6</td>
            <td><code>trace_flow_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>An identifier to correlate this event's send/receive occurrence across
component boundaries or abstraction layers.</p>
</td>
        </tr></table>

### TouchPointerSample {#TouchPointerSample}


*Defined in [fuchsia.ui.pointer/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/touch.fidl;l=140)*

<p>A description of each sampled data point in a pointer event stream.
All fields are required.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TouchPointerSample.stream">
            <td>1</td>
            <td><code>stream</code></td>
            <td>
                <code><a class='link' href='#TouchEventStreamId'>TouchEventStreamId</a></code>
            </td>
            <td><p>The unique stream identifier that this pointer sample belongs to.</p>
</td>
        </tr><tr id="TouchPointerSample.phase">
            <td>2</td>
            <td><code>phase</code></td>
            <td>
                <code><a class='link' href='#EventPhase'>EventPhase</a></code>
            </td>
            <td><p>The state of this event in the pointer event stream's state machine.</p>
</td>
        </tr><tr id="TouchPointerSample.position_in_viewport">
            <td>3</td>
            <td><code>position_in_viewport</code></td>
            <td>
                <code><a class='link' href='#Point2'>Point2</a></code>
            </td>
            <td><p>The position of this event, in the viewport's coordinate system.</p>
</td>
        </tr></table>

### TouchResponse {#TouchResponse}


*Defined in [fuchsia.ui.pointer/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/touch.fidl;l=173)*

<p>A feedback event per |Event|, sent from client to server.</p>
<p>Only |TouchPointerSample| requires a |TouchResponseType|; for other events, an empty
|Response| table is sent to the server.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TouchResponse.response_type">
            <td>1</td>
            <td><code>response_type</code></td>
            <td>
                <code><a class='link' href='#TouchResponseType'>TouchResponseType</a></code>
            </td>
            <td><p>The event stream disposition that a client responds with for a given
|TouchPointerSample|.</p>
</td>
        </tr><tr id="TouchResponse.trace_flow_id">
            <td>2</td>
            <td><code>trace_flow_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>An identifier to correlate this response's send/receive occurrence across
component boundaries or abstraction layers.</p>
</td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MOUSE_MAX_EVENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/mouse.fidl;l=10">MOUSE_MAX_EVENT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="TOUCH_MAX_EVENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/touch.fidl;l=9">TOUCH_MAX_EVENT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Mat3">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/view.fidl;l=9">Mat3</a></td>
            <td>
                <code>array</code>[<code>9</code>]</td>
            <td><p>A floating-point 3x3 matrix.</p>
<ul>
<li>The values are placed in column-major order.</li>
</ul>
</td>
        </tr><tr id="Point2">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer/view.fidl;l=13">Point2</a></td>
            <td>
                <code>array</code>[<code>2</code>]</td>
            <td><p>A floating-point two-dimensional point.</p>
<ul>
<li>The values are placed in (x, y) order.</li>
</ul>
</td>
        </tr></table>

