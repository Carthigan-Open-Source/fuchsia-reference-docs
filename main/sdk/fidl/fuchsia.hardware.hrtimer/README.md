<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.hrtimer

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=139)*
<p>A driver providing high resolution timers support.
This API is intended for timers that are provided by hardware separate from the CPU
For instance this driver may abstract hardware provided by an SoC.</p>


### GetProperties {#Device.GetProperties}

<p>Get driver properties.</p>



#### Request {#Device.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetProperties_Result'>Device_GetProperties_Result</a></code>
            </td>
        </tr>
</table>

### GetTicksLeft {#Device.GetTicksLeft}

<p>Get the current time in ticks left in timer <code>id</code> until expiration.</p>
<p>If the specified <code>id</code> is invalid, then this call will return <code>INVALID_ARGS</code>.</p>



#### Request {#Device.GetTicksLeft_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetTicksLeft_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetTicksLeft_Result'>Device_GetTicksLeft_Result</a></code>
            </td>
        </tr>
</table>

### ReadClock {#Device.ReadClock}

<p>Read the current timer's clock value.</p>
<p>The returned ticks are in time-units relative to the given resolution.
Use <code>GetProperties()</code> to determine the available resolution(s).</p>
<p>Errors:
BAD_STATE: no clock is currently running.
INVALID_ARGS: <code>id</code> or <code>resolution</code> are invalid or unsupported values.
NOT_SUPPORTED: if <code>supports_read</code> is false, or the method is otherwise
not implemented.
INTERNAL_ERROR: internal runtime error.</p>



#### Request {#Device.ReadClock_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>resolution</code></td>
            <td>
                <code><a class='link' href='#Resolution'>Resolution</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.ReadClock_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadClock_Result'>Device_ReadClock_Result</a></code>
            </td>
        </tr>
</table>

### ReadTimer {#Device.ReadTimer}

<p>Read the current timer's set or timeout value.</p>
<p>The returned ticks are in time-units relative to the given resolution.
Use <code>GetProperties()</code> to determine the available resolution(s).</p>
<p>Errors:
BAD_STATE: no readable timer currently exists.
INVALID_ARGS: <code>id</code> or <code>resolution</code> are invalid or unsupported values.
NOT_SUPPORTED: if <code>supports_read</code> is false, or the method is otherwise
not implemented.
INTERNAL_ERROR: internal runtime error.</p>



#### Request {#Device.ReadTimer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>resolution</code></td>
            <td>
                <code><a class='link' href='#Resolution'>Resolution</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.ReadTimer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadTimer_Result'>Device_ReadTimer_Result</a></code>
            </td>
        </tr>
</table>

### SetEvent {#Device.SetEvent}

<p>Sets a Zircon Event to be notified of the timer expiration.</p>
<p>The timer expiration will be notified via the ZX_EVENT_SIGNALED signal.
The client is responsible for clearing the ZX_EVENT_SIGNALED signal.
Any previously event set for the specific <code>id</code> is replaced. Note that this may race with
the event signaling from the expiration of a timer already started.
To guarantee that an event is delivered upon timer expiration, this method must be
called before calling <code>Start</code>.</p>
<p>If the specified <code>id</code> is invalid, then this call will return <code>INVALID_ARGS</code>.
If this method is not supported for the given <code>id</code>, then this call will return
<code>NOT_SUPPORTED</code>.
If the driver encounters an internal error, then this call will return <code>INTERNAL_ERROR</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span></div>



#### Request {#Device.SetEvent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetEvent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetEvent_Result'>Device_SetEvent_Result</a></code>
            </td>
        </tr>
</table>

### Start {#Device.Start}

<p>Start the timer <code>id</code> to expire after <code>ticks</code>.</p>
<p>If <code>ticks</code> is 0 then the timer will expire in 0 ticks (immediately).
If the timer <code>id</code> was already started, then the previous <code>Start</code> is canceled and the driver
will restart the timer. Note that this may race with the expiration of the previous timer,
for instance the notification process may be already started and a new <code>Start</code> call won't
be able to stop a notification that is already in flight.
If the specified <code>id</code> is invalid, then this call will return <code>INVALID_ARGS</code>.
If the specified <code>resolution</code> is not supported per the <code>resolutions</code> provided by
<code>GetProperties</code>, then this call will return <code>INVALID_ARGS</code>.
If the specified <code>ticks</code> is beyond the range supported for the timer as provided by
<code>GetProperties</code>, then this call will return <code>INVALID_ARGS</code>.
If the driver encounters an internal error, then this call will return <code>INTERNAL_ERROR</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span></div>



#### Request {#Device.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>resolution</code></td>
            <td>
                <code><a class='link' href='#Resolution'>Resolution</a></code>
            </td>
        </tr>
        <tr>
            <td><code>ticks</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Device.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Start_Result'>Device_Start_Result</a></code>
            </td>
        </tr>
</table>

### StartAndWait {#Device.StartAndWait}

<p>Start the timer <code>id</code> to expire after <code>ticks</code> and waits until the timer expires with
support for preventing suspension via the Power Framework.</p>
<p>The driver will signal the <code>setup_event</code> event once the timer has been setup using the
ZX_EVENT_SIGNALED signal. This allows a client to know that it is safe to allow the
system to suspend. The client is responsible for clearing this event.</p>
<p>The driver will not respond to this call (hang) until the timer has triggered.
Calling <code>Stop</code> on the timer will abort this call and return <code>CANCELED</code>. Note that this
may race with the expiration of the timer.</p>
<p>A driver supporting this call must be able to get a lease on a power element that keeps
the system from suspending. This lease is returned to the client via the <code>keep_alive</code>
LeaseToken channel field. When <code>keep_alive</code> is closed, then the driver lease keeping the
system from suspending will be dropped. Hence, to guarantee that the system is not
suspended by the Power Framework a client must either keep this <code>keep_alive</code> token for
as long as the system needs to not suspend, or a client must get its own lease from the
Power Framework to prevent suspension before it drops <code>keep_alive</code>.</p>
<p>If the specified <code>id</code> is invalid, then this call will return <code>INVALID_ARGS</code>.
If this method is not supported for the given <code>id</code>, then this call will return
<code>NOT_SUPPORTED</code>.
If the driver does not have a <code>keep_alive</code> token to provide to the client, then this
call will return <code>BAD_STATE</code>.
If the driver encounters an internal error, then this call will return <code>INTERNAL_ERROR</code>.</p>



#### Request {#Device.StartAndWait_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>resolution</code></td>
            <td>
                <code><a class='link' href='#Resolution'>Resolution</a></code>
            </td>
        </tr>
        <tr>
            <td><code>ticks</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>setup_event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Device.StartAndWait_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_StartAndWait_Result'>Device_StartAndWait_Result</a></code>
            </td>
        </tr>
</table>

### StartAndWait2 {#Device.StartAndWait2}

<p>Start timer <code>id</code> and wait for it to expire after <code>ticks</code> ticks.</p>
<p>The driver will not respond to this call (hang) until the timer has triggered.
Calling <code>Stop</code> on the timer will abort this call and return <code>CANCELED</code>. Note that this
may race with the expiration of the timer.</p>
<p>This method keeps the system awake (prevents suspension) while the timer is setup using the
mandatory passed-in <code>setup_keep_alive</code> <code>LeaseToken</code>.
When the timer expires this method returns a second <code>expiration_keep_alive</code>
<code>LeaseToken</code> to prevent suspension at the time of expiration.
These keep alive wake lease tokens are provided by the Power Framework's System Activity
Governor. A driver supporting this call must be able to get <code>expiration_keep_alive</code> from
System Activity Governor.</p>
<p>When <code>expiration_keep_alive</code> is closed, then this driver created wake lease keeping the
system from suspending at the time of the timer expiration is dropped. Hence, to guarantee
that the system is not suspended by the Power Framework a client must either keep this
<code>expiration_keep_alive</code> for as long as the system needs to stay awake, or a client must
get its own wake lease from the Power Framework before it drops <code>expiration_keep_alive</code> to
prevent suspension.</p>
<p>Errors:</p>
<ul>
<li>INVALID_ARGS: The specified <code>id</code> is invalid.</li>
<li>NOT_SUPPORTED: This method is not supported for the given <code>id</code>.</li>
<li>BAD_STATE: The driver is in a bad state, for instance it does not have an
<code>expiration_keep_alive</code> token to provide to the client.</li>
<li>INTERNAL_ERROR: The driver encountered an internal error.</li>
</ul>



#### Request {#Device.StartAndWait2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>resolution</code></td>
            <td>
                <code><a class='link' href='#Resolution'>Resolution</a></code>
            </td>
        </tr>
        <tr>
            <td><code>ticks</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>setup_keep_alive</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.StartAndWait2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_StartAndWait2_Result'>Device_StartAndWait2_Result</a></code>
            </td>
        </tr>
</table>

### Stop {#Device.Stop}

<p>Stops the timer <code>id</code>.</p>
<p>Note that this may race with the expiration of the timer, for instance notification via
an event set with <code>SetEvent</code> may be already in flight.
If the specified <code>id</code> is invalid, then this call will return <code>INVALID_ARGS</code>.
If the driver encounters an internal error, then this call will return <code>INTERNAL_ERROR</code>.</p>



#### Request {#Device.Stop_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Device.Stop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Stop_Result'>Device_Stop_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_GetProperties_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetProperties_Response data-text="Device_GetProperties_Response"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=309)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetProperties_Response.properties">
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#Properties'>Properties</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetTicksLeft_Response  {#Device_GetTicksLeft_Response data-text="Device_GetTicksLeft_Response"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=214)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetTicksLeft_Response.ticks">
            <td><code>ticks</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ReadClock_Response  {#Device_ReadClock_Response data-text="Device_ReadClock_Response"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=195)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ReadClock_Response.ticks">
            <td><code>ticks</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ReadTimer_Response  {#Device_ReadTimer_Response data-text="Device_ReadTimer_Response"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=177)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ReadTimer_Response.ticks">
            <td><code>ticks</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_SetEvent_Response  {#Device_SetEvent_Response data-text="Device_SetEvent_Response"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=235)*

&lt;EMPTY&gt;

### Device_StartAndWait2_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_StartAndWait2_Response data-text="Device_StartAndWait2_Response"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=304)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_StartAndWait2_Response.expiration_keep_alive">
            <td><code>expiration_keep_alive</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_StartAndWait_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_StartAndWait_Response data-text="Device_StartAndWait_Response"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=267)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_StartAndWait_Response.keep_alive">
            <td><code>keep_alive</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_Start_Response  {#Device_Start_Response data-text="Device_Start_Response"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=161)*

&lt;EMPTY&gt;

### Device_Stop_Response  {#Device_Stop_Response data-text="Device_Stop_Response"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=207)*

&lt;EMPTY&gt;


## **ENUMS**

### DriverError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DriverError data-text="DriverError"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=17)*
<p>Errors that this driver may return.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DriverError.INTERNAL_ERROR">
<td><h3 id="DriverError.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>The driver encountered an otherwise unspecified error while performing the operation.</p>
</td>
        </tr>
        <tr id="DriverError.NOT_SUPPORTED">
<td><h3 id="DriverError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>2</code></td>
            <td><p>The operation is not implemented, supported, or enabled.</p>
</td>
        </tr>
        <tr id="DriverError.INVALID_ARGS">
<td><h3 id="DriverError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>3</code></td>
            <td><p>An argument is invalid.</p>
</td>
        </tr>
        <tr id="DriverError.BAD_STATE">
<td><h3 id="DriverError.BAD_STATE" class="add-link hide-from-toc">BAD_STATE</h3></td>
            <td><code>4</code></td>
            <td><p>The operation failed because the current state of the driver does not allow it, or a
precondition of the operation is not satisfied.</p>
</td>
        </tr>
        <tr id="DriverError.CANCELED">
<td><h3 id="DriverError.CANCELED" class="add-link hide-from-toc">CANCELED</h3></td>
            <td><code>5</code></td>
            <td><p>The in-progress operation has been canceled.</p>
</td>
        </tr>
</table>

### PowerUpState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PowerUpState data-text="PowerUpState"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=42)*
<p>Indicates the power-up state of the timer hardware at boot.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PowerUpState.UNKNOWN">
<td><h3 id="PowerUpState.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td><p>The power-up state is unknown or not reported by the hardware.</p>
</td>
        </tr>
        <tr id="PowerUpState.REGULAR">
<td><h3 id="PowerUpState.REGULAR" class="add-link hide-from-toc">REGULAR</h3></td>
            <td><code>1</code></td>
            <td><p>The hardware powered up normally (backup power was maintained).</p>
</td>
        </tr>
        <tr id="PowerUpState.BATTERY_DRAIN">
<td><h3 id="PowerUpState.BATTERY_DRAIN" class="add-link hide-from-toc">BATTERY_DRAIN</h3></td>
            <td><code>2</code></td>
            <td><p>The hardware powered up after a battery drain or full power loss
(backup domain registers were reset).</p>
</td>
        </tr>
</table>


## **TABLES**

### Properties [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Properties data-text="Properties"}


*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=120)*
<p>Driver properties.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Properties.timers_properties">
<td><h3 id="Properties.timers_properties" class="add-link hide-from-toc">1</h3></td>
            <td><code>timers_properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TimerProperties'>TimerProperties</a>&gt;:64</code>
            </td>
            <td><p>Retrieves the supported timers properties.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="Properties.driver_node_token">
<td><h3 id="Properties.driver_node_token" class="add-link hide-from-toc">2</h3></td>
            <td><code>driver_node_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>The driver's node token.</p>
<p>If the driver provides this value, the caller can use it to request
additional information about the driver.</p>
<p>Optional. The driver may not have a token to give.</p>
</td>
        </tr>
</table>

### TimerProperties  {#TimerProperties data-text="TimerProperties"}


*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=55)*
<p>Properties for a specific timer abstracted by the driver.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TimerProperties.id">
<td><h3 id="TimerProperties.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique identifier for this timer.</p>
<p>The <code>id</code> is stable for a given timer, i.e. it does not change across different clients
or different connections from the same client.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="TimerProperties.supported_resolutions">
<td><h3 id="TimerProperties.supported_resolutions" class="add-link hide-from-toc">2</h3></td>
            <td><code>supported_resolutions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Resolution'>Resolution</a>&gt;:64</code>
            </td>
            <td><p>Retrieves the resolutions supported by this timer.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="TimerProperties.max_ticks">
<td><h3 id="TimerProperties.max_ticks" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_ticks</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Range in ticks.</p>
<p>This is the maximum amount of time that can be set in terms of ticks when a timer is
started. The maximum range in actual time (e.g. nanoseconds) depends on the resolution used.</p>
<p>NOTE: The value reported here does not need to be identical to what
the hardware actually supports. The driver MAY provide the support for
the reported <code>max_ticks</code> that is greater than the largest value of ticks
that can be put into the device's hardware register. The driver supports
a greater value of <code>max_ticks</code> by re-programming the hardware counter multiple times
with its maximum supported interval, with an interrupt generated after
each re-programming. If you want as few re-programmings (and interrupts)
to happen as possible, as may be the case when using the hrtimer in a power-aware
context, select the coarsest available resolution from [supported_resolutions].
This will ensure the longest possible wall-clock time passes without a re-program.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="TimerProperties.supports_event">
<td><h3 id="TimerProperties.supports_event" class="add-link hide-from-toc">4</h3></td>
            <td><code>supports_event</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true then the <code>SetEvent</code> method is supported, if false or not present it is not
supported.</p>
<p>Optional.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span></div>
</td>
        </tr>
        <tr id="TimerProperties.supports_wait">
<td><h3 id="TimerProperties.supports_wait" class="add-link hide-from-toc">5</h3></td>
            <td><code>supports_wait</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true then the <code>StartAndWait</code> and <code>StartAndWait2</code> methods are supported, if false or
not present these methods are not supported.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="TimerProperties.supports_read">
<td><h3 id="TimerProperties.supports_read" class="add-link hide-from-toc">6</h3></td>
            <td><code>supports_read</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, then the <code>TimerRead</code> and <code>ClockRead</code> methods are supported, if
false or not present, these methods are not supported.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="TimerProperties.power_up_state">
<td><h3 id="TimerProperties.power_up_state" class="add-link hide-from-toc">7</h3></td>
            <td><code>power_up_state</code></td>
            <td>
                <code><a class='link' href='#PowerUpState'>PowerUpState</a></code>
            </td>
            <td><p>Indicates the power-up state of the timer hardware at boot.</p>
<p>If not present, the power-up state is <code>PowerUpState.UNKNOWN</code>.</p>
<p>Optional.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Device_GetProperties_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_GetProperties_Result data-text="Device_GetProperties_Result"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=309)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetProperties_Result.response">
<td><h3 id="Device_GetProperties_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetProperties_Response'>Device_GetProperties_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetProperties_Result.framework_err">
<td><h3 id="Device_GetProperties_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetTicksLeft_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetTicksLeft_Result data-text="Device_GetTicksLeft_Result"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=214)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetTicksLeft_Result.response">
<td><h3 id="Device_GetTicksLeft_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetTicksLeft_Response'>Device_GetTicksLeft_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetTicksLeft_Result.err">
<td><h3 id="Device_GetTicksLeft_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetTicksLeft_Result.framework_err">
<td><h3 id="Device_GetTicksLeft_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ReadClock_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadClock_Result data-text="Device_ReadClock_Result"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=195)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ReadClock_Result.response">
<td><h3 id="Device_ReadClock_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadClock_Response'>Device_ReadClock_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadClock_Result.err">
<td><h3 id="Device_ReadClock_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadClock_Result.framework_err">
<td><h3 id="Device_ReadClock_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ReadTimer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadTimer_Result data-text="Device_ReadTimer_Result"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=177)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ReadTimer_Result.response">
<td><h3 id="Device_ReadTimer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadTimer_Response'>Device_ReadTimer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadTimer_Result.err">
<td><h3 id="Device_ReadTimer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadTimer_Result.framework_err">
<td><h3 id="Device_ReadTimer_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetEvent_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetEvent_Result data-text="Device_SetEvent_Result"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=235)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetEvent_Result.response">
<td><h3 id="Device_SetEvent_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetEvent_Response'>Device_SetEvent_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetEvent_Result.err">
<td><h3 id="Device_SetEvent_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetEvent_Result.framework_err">
<td><h3 id="Device_SetEvent_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_StartAndWait2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_StartAndWait2_Result data-text="Device_StartAndWait2_Result"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=304)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_StartAndWait2_Result.response">
<td><h3 id="Device_StartAndWait2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_StartAndWait2_Response'>Device_StartAndWait2_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StartAndWait2_Result.err">
<td><h3 id="Device_StartAndWait2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StartAndWait2_Result.framework_err">
<td><h3 id="Device_StartAndWait2_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_StartAndWait_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_StartAndWait_Result data-text="Device_StartAndWait_Result"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=267)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_StartAndWait_Result.response">
<td><h3 id="Device_StartAndWait_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_StartAndWait_Response'>Device_StartAndWait_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StartAndWait_Result.err">
<td><h3 id="Device_StartAndWait_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StartAndWait_Result.framework_err">
<td><h3 id="Device_StartAndWait_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Start_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Start_Result data-text="Device_Start_Result"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=161)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Start_Result.response">
<td><h3 id="Device_Start_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Start_Response'>Device_Start_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Start_Result.err">
<td><h3 id="Device_Start_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Start_Result.framework_err">
<td><h3 id="Device_Start_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Stop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Stop_Result data-text="Device_Stop_Result"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=207)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Stop_Result.response">
<td><h3 id="Device_Stop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Stop_Response'>Device_Stop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Stop_Result.err">
<td><h3 id="Device_Stop_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DriverError'>DriverError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Stop_Result.framework_err">
<td><h3 id="Device_Stop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Resolution [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Resolution data-text="Resolution"}
*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=36)*
<p>Amount of time for one tick of a timer.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Resolution.duration">
<td><h3 id="Resolution.duration" class="add-link hide-from-toc">1</h3></td>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The resolution specified for one tick.</p>
</td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_COUNT_RESOLUTIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=14">MAX_COUNT_RESOLUTIONS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum count of resolutions supported by a given timer, arbitrary.</p>
</td>
        </tr>
        <tr id="MAX_COUNT_TIMERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=11">MAX_COUNT_TIMERS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum count of timers supported by this protocol, arbitrary.</p>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.hrtimer/hrtimer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=314)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.hrtimer/hrtimer.fidl;l=315">device</a></td>
            <td>
                <code>fuchsia.hardware.hrtimer/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
