<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.thermal

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>

## **PROTOCOLS**

## Actor {#Actor}
*Defined in [fuchsia.thermal/thermal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/thermal.fidl;l=80)*
<p>The protocol to receive thermal state updates from the fuchsia.thermal/Controller.</p>

### SetThermalState {#Actor.SetThermalState}

<p>Sets the Actor's thermal state.</p>
<p>The Actor is expected to ACK each call before subsequent calls will be made. <code>state</code> is
defined as an index into the Actor's reported thermal ranges. The Actor's thermal ranges
are defined by dividing the normalized thermal limiting range [0 - <code>MAX_THERMAL_LOAD</code>] at
the locations specified by the <code>trip_points</code> argument to Subscribe. <code>state</code> is therefore in
the range [0 - len(trip_points)]. For each value of <code>state</code>, the subsystem should remain
operational. The value of <code>state</code> should be interpreted as:
0: &quot;normal operation&quot;
1..[len(trip_points) - 1]: The subsystem is operating in such a way that each state
produces less heat than the previous state
len(trip_points): max thermal limiting while still operational</p>
<p>As a simple example, consider that Subscribe was called with a vector of two trip points:
[50, 90]. We can think of these trip points as boundaries within the normalized range
[0 - <code>MAX_THERMAL_LOAD</code>] such that three thermal ranges are created: [0 - 49], [50 - 89],
and [90 - <code>MAX_THERMAL_LOAD</code>]. Now, as the Controller observes the system thermal load
increase through the normalized range, it calls SetThermalState at the specified trip
points and indicates the index of which thermal range is now active. In this example, the
Controller would initially call <code>SetThermalState(0)</code> when there is no thermal limiting
required. As the device heats up, the Controller would call <code>SetThermalState(1)</code> and finally
<code>SetThermalState(2)</code> as the Controller observes the system thermal load cross 50 and 90,
respectively.</p>
<ul>
<li>request <code>state</code> the new thermal state as an index into the Actor's reported thermal
ranges, which are defined based on the Actor's specified <code>trip_points</code>.</li>
</ul>

#### Request {#Actor.SetThermalState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Actor.SetThermalState_Response}

&lt;EMPTY&gt;

## ClientStateConnector {#ClientStateConnector}
*Defined in [fuchsia.thermal/client_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/client_state.fidl;l=22)*
<p>Allows a client to connect a <a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a> to the thermal state of
a given <a class='link' href='#ClientType'>ClientType</a>.</p>

### Connect {#ClientStateConnector.Connect}

<p>Connects a <a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a> to the thermal state of the specified
<a class='link' href='#ClientType'>ClientType</a>.</p>
<p>A client may call this method and begin using the <a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a>
client endpoint immediately.</p>
<p>If <code>client_type</code> does not exactly (case-sensitive) match with a client
entry found in the central thermal configuration, then the request will
fail. On failure, both the <code>watcher</code> server endpoint as well as the
current <code>ClientStateConnector</code> connection will be terminated.</p>
<ul>
<li>
<p><code>client_type</code> specifies the client-specific thermal state to which
<code>watcher</code> should be connected. The value is valid iff it matches with a
client entry found in the central thermal configuration.</p>
</li>
<li>
<p><code>watcher</code> is the server endpoint of a <a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a> channel
that will be connected to the thermal state of <code>client_type</code>.</p>
</li>
</ul>

#### Request {#ClientStateConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>client_type</code></td>
            <td>
                <code><a class='link' href='#ClientType'>ClientType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a>&gt;</code>
            </td>
        </tr>
</table>


## ClientStateWatcher {#ClientStateWatcher}
*Defined in [fuchsia.thermal/client_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/client_state.fidl;l=54)*
<p>Allows a client to watch for changes to its thermal state.</p>
<p>This protocol cannot be connected to the service directly. Instead, the
server endpoint of a <code>ClientStateWatcher</code> channel must be connected to the
thermal state of the desired client type using the
[<code>ClientStateConnector.Connect'] method. The client endpoint of a </code>ClientStateWatcher` channel is only useful after it has been connected in
this way.</p>

### Watch {#ClientStateWatcher.Watch}

<p>Watches for changes to a client's thermal state.</p>
<p>A client's thermal state is determined according to the central thermal
configuration of its specific type. See the
<a href="/src/power/power-manager/thermal_config/README.md">README.md</a> for more
details.</p>
<p>On a given connection, the first call will return immediately with the
client's current thermal state. Subsequent <code>Watch</code> requests will only
return a new <code>state</code> if the client's thermal state has changed. This
follows the <a href="https://fuchsia.dev/fuchsia-src/concepts/api/fidl#hanging-get">hanging
get</a>
pattern.</p>
<ul>
<li><code>state</code> is an unsigned integer representing the client's thermal
state.</li>
</ul>

#### Request {#ClientStateWatcher.Watch_Request}

&lt;EMPTY&gt;


#### Response {#ClientStateWatcher.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>

## Controller {#Controller}
*Defined in [fuchsia.thermal/thermal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/thermal.fidl;l=47)*
<p>A protocol providing the API for a client service to subscribe to receive thermal state updates.</p>

### Subscribe {#Controller.Subscribe}

<p>Subscribes with the Controller to receive thermal state changes on the specified
[fuchsia.thermal/Actor] proxy handle.</p>
<p>The current thermal state will be sent immediately, with all subsequent state changes
occuring based on the changing system thermal load and specified <code>trip_points</code>.</p>
<p>A TripPoint is activated when the thermal load is greater than or equal to its <code>activate_at</code>
value and deactivated when the thermal load drops below its <code>deactivate_below</code> value. The
Actor's thermal state is set to 1 greater than the index of the highest active trip point,
or 0 if none are active.</p>
<ul>
<li>request <code>actor</code> a [fuchsia.thermal/Actor] proxy to handle the SetThermalState callbacks</li>
<li>request <code>actor_type</code> a [fuchsia.thermal/ActorType] value to indicate the type of
subsystem this actor is representing. The Controller may leverage this extra
information to thermally limit only specific subsystems as needed.</li>
<li>request <code>trip_points</code> a vector of <code>TripPoint</code>s specifying when the Actor should be
transitioned between thermal states. The vector must:
<ul>
<li>have length in the range [1 - MAX_TRIP_POINT_COUNT]</li>
<li>elementwise satisfy <code>low</code> &lt;= <code>high</code></li>
<li>be monotonically increasing: <code>high[i]</code> &lt; <code>low[i+1]</code></li>
<li>elementwise have <code>low</code> and <code>high</code> values in the range [1 - MAX_THERMAL_LOAD]
Failure to meet these conditions will cause [fuchsia.thermal/Error].INVALID_ARGUMENTS to
be returned.</li>
</ul>
</li>
</ul>
<ul>
<li>error a [fuchsia.thermal/Error] value indicating the reason (if any) that Subscribe failed</li>
</ul>

#### Request {#Controller.Subscribe_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>actor</code></td>
            <td>
                <code><a class='link' href='#Actor'>Actor</a></code>
            </td>
        </tr>
        <tr>
            <td><code>actor_type</code></td>
            <td>
                <code><a class='link' href='#ActorType'>ActorType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>trip_points</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TripPoint'>TripPoint</a>&gt;[100]</code>
            </td>
        </tr>
</table>


#### Response {#Controller.Subscribe_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_Subscribe_Result'>Controller_Subscribe_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Controller_Subscribe_Response  {#Controller_Subscribe_Response data-text="Controller_Subscribe_Response"}
*Defined in [fuchsia.thermal/thermal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/thermal.fidl;l=76)*

&lt;EMPTY&gt;

### TripPoint  {#TripPoint data-text="TripPoint"}
*Defined in [fuchsia.thermal/thermal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/thermal.fidl;l=37)*
<p>Configuration for a single trip point. The trip point will be activated when the thermal load
is greater than or equal to <code>activate_at</code>, and deactivated when it is less than
<code>deactivate_below</code>.</p>
<p>See [fuchsia.thermal/Controller.Subscribe] for the relationship between trip points and thermal
states.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TripPoint.deactivate_below">
            <td><code>deactivate_below</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The trip point will be deactivated when thermal load drops below this value.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TripPoint.activate_at">
            <td><code>activate_at</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The trip point will be activated when thermal load is greater than or equal to this value.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### ActorType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ActorType data-text="ActorType"}
Type: <code>uint32</code>

*Defined in [fuchsia.thermal/thermal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/thermal.fidl;l=8)*
<p>A value to indicate which type of subsystem an Actor connection represents. The Controller may
leverage this extra information to thermally limit only specific subsystems as needed.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ActorType.UNSPECIFIED">
<td><h3 id="ActorType.UNSPECIFIED" class="add-link hide-from-toc">UNSPECIFIED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ActorType.AUDIO">
<td><h3 id="ActorType.AUDIO" class="add-link hide-from-toc">AUDIO</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### Error [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.thermal/thermal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/thermal.fidl;l=14)*
<p>Error codes for the thermal protocol.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.INTERNAL">
<td><h3 id="Error.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>The component encountered an unspecified error while performing the operation.</p>
</td>
        </tr>
        <tr id="Error.INVALID_ARGUMENTS">
<td><h3 id="Error.INVALID_ARGUMENTS" class="add-link hide-from-toc">INVALID_ARGUMENTS</h3></td>
            <td><code>2</code></td>
            <td><p>At least one argument was invalid.</p>
</td>
        </tr>
</table>



## **UNIONS**

### Controller_Subscribe_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_Subscribe_Result data-text="Controller_Subscribe_Result"}
*Defined in [fuchsia.thermal/thermal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/thermal.fidl;l=76)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_Subscribe_Result.response">
<td><h3 id="Controller_Subscribe_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Subscribe_Response'>Controller_Subscribe_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_Subscribe_Result.err">
<td><h3 id="Controller_Subscribe_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_THERMAL_LOAD">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/thermal.fidl;l=29">MAX_THERMAL_LOAD</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum value of the normalized thermal load. This value bounds the width (and therefore
also the precision) of the normalized thermal limiting range starting from 0. Trip points must
be specified within this range.</p>
</td>
        </tr>
        <tr id="MAX_TRIP_POINT_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/thermal.fidl;l=24">MAX_TRIP_POINT_COUNT</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of trip points that may be specified in the <code>trip_points</code> vector argument to
<code>Subscribe</code>.</p>
</td>
        </tr>
</table>

## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ClientType">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/client_state.fidl;l=17">ClientType</a></td>
            <td>
                <code>string</code>[<code>8</code>]</td>
            <td><p>A string that represents the type of client using the protocol.</p>
<p><code>ClientType</code> is used as a parameter to <a class='link' href='#ClientStateConnector.Connect'>ClientStateConnector.Connect</a> to
connect a <a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a> to the thermal state of the desired client
type.</p>
<p>A <code>ClientType</code> value should describe the type of subsystem a client
represents and must exactly (case-sensitive) match with a client entry found
in the central thermal configuration. Typical examples include &quot;audio&quot;,
&quot;wifi&quot;, etc.</p>
</td>
        </tr>
</table>