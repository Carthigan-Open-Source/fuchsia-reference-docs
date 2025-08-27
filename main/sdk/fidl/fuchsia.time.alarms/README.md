<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.time.alarms

<p>APIs for scheduling tasks that are robust to suspend.</p>
<h1>Introduction</h1>
<p>This library provides APIs for scheduling alarms that are able to wake the
system from a suspended state. Wake alarms are alarms that can also wake the
system in case it is in a low power state.</p>
<p>Scheduled alarms do not persist across reboots.</p>
<p>The primary protocol in this library is <code>fuchsia.time.alarms.WakeAlarms</code>,
which allows clients to set, cancel, and wait for wake alarms.</p>
<h2>Concepts</h2>
<ul>
<li><strong>Wake Alarm</strong>: An alarm that can wake the system from a low-power state
in order to fire.</li>
<li><strong>Alarm ID</strong>: A unique identifier for an alarm within a single FIDL
connection.</li>
<li><strong>Deadline</strong>: The time at which the alarm is scheduled to fire, expressed
as a <code>zx.InstantBoot</code>.</li>
<li><strong>Keep-alive</strong>: A token that prevents the system from suspending while it
is held. This is used to ensure that the system remains awake while the
client is processing the alarm.</li>
</ul>
<h1>Usage</h1>
<p>To use the <code>WakeAlarms</code> protocol, a client must first connect to the
service. Once connected, the client can use the <code>SetAndWait</code> method to
schedule an alarm.</p>
<p>The <code>SetAndWait</code> method will return when the alarm fires. If the alarm is
canceled before it fires, the method will return a <code>DROPPED</code> error.</p>
<p>To cancel an alarm, the client can use the <code>Cancel</code> method. This method
takes an alarm ID and will cause the corresponding <code>SetAndWait</code> call to
return with a <code>DROPPED</code> error.</p>
<h1>Summary</h1>
<ul>
<li>[WakeAlarms]: Provides scheduling platform-wide wake alarms.  These alarms
can wake a suspended system if needed.  The ability to wake the system
must be supported by the platform to obtain the wake behavior.</li>
<li>[Notifier]: Used to notify when a wake alarm fires, when a separate API
is more convenient to the end user than the hanging-get approach used in
<code>SetAndWait</code>.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>


## **PROTOCOLS**

## Notifier {#Notifier}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=271)*
<p>[Notifier] is used to notify when a wake alarm fires.</p>
<p>A client-end channel of this protocol will be provided to the implementor of
[WakeAlarms.Set].</p>
<p>Dropping the server-end will cancel all alarms scheduled with [WakeAlarms.Set]
associated with this server instance.</p>


### Notify {#Notifier.Notify}

<p>Notifies when an alarm previously set by [WakeAlarms.Set] fires.</p>



#### Request {#Notifier.Notify_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>alarm_id</code></td>
            <td>
                <code><a class='link' href='#AlarmId'>AlarmId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>keep_alive</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


### NotifyError {#Notifier.NotifyError}

<p>Notifies when an alarm previously set by [WakeAlarms.Set] is unable to
fire due to an error.</p>



#### Request {#Notifier.NotifyError_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>alarm_id</code></td>
            <td>
                <code><a class='link' href='#AlarmId'>AlarmId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#WakeAlarmsError'>WakeAlarmsError</a></code>
            </td>
        </tr>
</table>


## WakeAlarms {#WakeAlarms}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=60)*
<p>Provides a mechanism for scheduling platform-wide wake alarms.</p>
<p>An alarm is a promise made by the system to the caller of the API to notify
the caller that <em>at least</em> the requested amount of time has expired. The
alarm may fire later than the requested amount of time at the discretion of
the server implementing this API.</p>
<p>When this notification happens, we say that the wake alarm has &quot;fired&quot;.</p>
<p>A &quot;wake&quot; alarm firing also ensures that the system comes back from a reduced
power state if needed, so that it can notify the caller.</p>
<p>The general shape of a wake alarm API has three parts:</p>
<ul>
<li>A specification of when a wake alarm is supposed to fire,</li>
<li>A way to notify the caller of an alarm that fired, and</li>
<li>A way to keep the system awake until both the caller and the callee have
completed work associated with the alarm.</li>
</ul>


### Cancel {#WakeAlarms.Cancel}

<p>Cancels the alarm specified by <code>alarm_id</code>.</p>
<p>Providing an <code>alarm_id</code> for an alarm that is not scheduled is a no-op.</p>



#### Request {#WakeAlarms.Cancel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>alarm_id</code></td>
            <td>
                <code><a class='link' href='#AlarmId'>AlarmId</a></code>
            </td>
        </tr>
</table>


### Set {#WakeAlarms.Set}

<p>Sets a wake alarm with the provided parameters.</p>
<p>The caller may request multiple alarms concurrently. Re-requesting
an alarm that has the same <code>alarm_id</code> as an already scheduled alarm
causes that scheduled alarm to be canceled before the same alarm
is scheduled again.</p>
<h2>Return value</h2>
<p>This method will return when the alarm is scheduled.</p>
<h2>Protocol Errors</h2>
<ul>
<li>[UNSPECIFIED] you are observing a new failure mode which has not
been assigned an error code yet. Expect this failure mode to be
assigned a more specific error code in future versions of this API.
This is not a bug, but an indication that you may need to update the
API version.</li>
<li>[INTERNAL] is a bug: an internal fallible call (which is expected
to be unlikely to fail) has failed somehow. Please report this for
investigation.</li>
<li>[INVALID_ARGS]: a parameter provided by the user is not valid, such
as an empty <code>alarm_id</code>.</li>
</ul>



#### Request {#WakeAlarms.Set_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>notifier</code></td>
            <td>
                <code>client_end:<a class='link' href='#Notifier'>Notifier</a></code>
            </td>
        </tr>
        <tr>
            <td><code>deadline</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantBoot'>InstantBoot</a></code>
            </td>
        </tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#SetMode'>SetMode</a></code>
            </td>
        </tr>
        <tr>
            <td><code>alarm_id</code></td>
            <td>
                <code><a class='link' href='#AlarmId'>AlarmId</a></code>
            </td>
        </tr>
</table>


#### Response {#WakeAlarms.Set_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WakeAlarms_Set_Result'>WakeAlarms_Set_Result</a></code>
            </td>
        </tr>
</table>

### SetAndWait {#WakeAlarms.SetAndWait}

<p>Sets a wake alarm with the provided parameters, and waits for the alarm
to fire.</p>
<p>The caller may request multiple alarms concurrently. Re-requesting
an alarm that has the same <code>alarm_id</code> as an already scheduled alarm
causes that scheduled alarm to be canceled before the new alarm is
scheduled.</p>
<h2>Return value</h2>
<ul>
<li><code>keep_alive</code>: A handle that prevents the system from suspending as
long as it is held.</li>
</ul>
<p>The call to <code>SetAndWait</code> returns when the alarm fires, an error occurs,
or the alarm is canceled. This return style is required for some
clients, such as Starnix, which rely on FIDL response tallying to guide
their power management strategy.</p>
<p>As an example, under Starnix, a response to this request will cause a
Starnix container to be unsuspended (&quot;woken up&quot;). This is a critical
behavior for suspend correctness under Starnix. Using the [Notifier]
approach would side-step this mechanism and result in incorrect wake
behavior under Starnix.</p>
<h2>Protocol Errors</h2>
<ul>
<li><code>DROPPED</code>: The alarm was canceled by a call to <code>Cancel</code>.</li>
<li><code>UNSPECIFIED</code>: A new failure mode has been observed that has not
yet been assigned an error code. This indicates that the API
version may need to be updated.</li>
<li><code>INTERNAL</code> is a server-side bug: an internal fallible call (which is
expected to be unlikely to fail) has failed somehow. Please report this
for investigation.</li>
<li>[INVALID_ARGS]: a parameter provided by the user is not valid, such
as an empty <code>alarm_id</code>.</li>
</ul>



#### Request {#WakeAlarms.SetAndWait_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>deadline</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantBoot'>InstantBoot</a></code>
            </td>
        </tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#SetMode'>SetMode</a></code>
            </td>
        </tr>
        <tr>
            <td><code>alarm_id</code></td>
            <td>
                <code><a class='link' href='#AlarmId'>AlarmId</a></code>
            </td>
        </tr>
</table>


#### Response {#WakeAlarms.SetAndWait_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WakeAlarms_SetAndWait_Result'>WakeAlarms_SetAndWait_Result</a></code>
            </td>
        </tr>
</table>

### SetAndWaitUtc {#WakeAlarms.SetAndWaitUtc}

<p>Similar to [SetAndWait], except the alarm is scheduled on the UTC
timeline.</p>
<p>Refer to [SetAndWait] documentation for the functionality details, and
especially see the section &quot;Return value&quot; for the return value
subtleties.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>



#### Request {#WakeAlarms.SetAndWaitUtc_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>deadline</code></td>
            <td>
                <code><a class='link' href='#InstantUtc'>InstantUtc</a></code>
            </td>
        </tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#SetMode'>SetMode</a></code>
            </td>
        </tr>
        <tr>
            <td><code>alarm_id</code></td>
            <td>
                <code><a class='link' href='#AlarmId'>AlarmId</a></code>
            </td>
        </tr>
</table>


#### Response {#WakeAlarms.SetAndWaitUtc_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WakeAlarms_SetAndWaitUtc_Result'>WakeAlarms_SetAndWaitUtc_Result</a></code>
            </td>
        </tr>
</table>

### SetUtc {#WakeAlarms.SetUtc}

<p>Sets a wake alarm with the provided parameters for an alarm tied to
the UTC timeline.</p>
<p>Similar to [Set] but uses the UTC timeline as a reference. The main
difference with respect to [Set] is that the UTC timeline is not
guaranteed to be monotonic or continuous. A scheduled alarm will match
the system's best estimate of the current UTC time.</p>
<p>The caller may request multiple alarms concurrently. Re-requesting
an alarm that has the same <code>alarm_id</code> as an already scheduled alarm
causes that scheduled alarm to be canceled before the same alarm
is scheduled again.</p>
<h2>Return value</h2>
<p>This method will return when the alarm is <em>scheduled</em>. The caller must
serve [Notifier] to get notified about alarm firing or any errors.</p>
<h2>Protocol Errors</h2>
<ul>
<li>[UNSPECIFIED] you are observing a new failure mode which has not
been assigned an error code yet. Expect this failure mode to be
assigned a more specific error code in future versions of this API.
This is not a bug, but an indication that you may need to update the
API version.</li>
<li>[INTERNAL] is a bug: an internal fallible call (which is expected
to be unlikely to fail) has failed somehow. Please report this for
investigation.</li>
<li>[INVALID_ARGS]: a parameter provided by the user is not valid, such
as an empty <code>alarm_id</code>.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>



#### Request {#WakeAlarms.SetUtc_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>notifier</code></td>
            <td>
                <code>client_end:<a class='link' href='#Notifier'>Notifier</a></code>
            </td>
        </tr>
        <tr>
            <td><code>deadline</code></td>
            <td>
                <code><a class='link' href='#InstantUtc'>InstantUtc</a></code>
            </td>
        </tr>
        <tr>
            <td><code>alarm_id</code></td>
            <td>
                <code><a class='link' href='#AlarmId'>AlarmId</a></code>
            </td>
        </tr>
</table>


#### Response {#WakeAlarms.SetUtc_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WakeAlarms_SetUtc_Result'>WakeAlarms_SetUtc_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### InstantUtc  {#InstantUtc data-text="InstantUtc"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=20)*
<p>A timestamp denoting an instant on the UTC timeline.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InstantUtc.timestamp_utc">
            <td><code>timestamp_utc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p><code>timestamp_utc</code> is the number of nanoseconds since the start of the Unix
epoch, relative to the UTC timezone.</p>
<p>Fuchsia FIDL library <code>zx</code> does not have a core type that denotes this
(in contrast to say <code>zx.Time</code>), so we use a custom type to try and make
it harder to provide a timestamp set on the wrong timeline.</p>
<h2>Usage note</h2>
<p>Timestamps that reference the UTC timeline are unusual. This is because
the UTC timeline is actively adjusted to match the external notion of
accurate UTC time, and can change the rate, or can even &quot;jump&quot; both
forwards or backwards. Adjusting the notion of the UTC time manually
can pull in or push out deadlines tied to this timeline.</p>
<p>This is why it is always recommended to use the UTC timeline only to
denote instants on the UTC timeline, and not use it to measure
durations.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WakeAlarms_SetAndWaitUtc_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WakeAlarms_SetAndWaitUtc_Response data-text="WakeAlarms_SetAndWaitUtc_Response"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=256)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WakeAlarms_SetAndWaitUtc_Response.keep_alive">
            <td><code>keep_alive</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>Used by the caller to ensure a minimum time slice for useful work,
before the system may suspend again.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WakeAlarms_SetAndWait_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WakeAlarms_SetAndWait_Response data-text="WakeAlarms_SetAndWait_Response"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=112)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WakeAlarms_SetAndWait_Response.keep_alive">
            <td><code>keep_alive</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>Used by the caller to ensure a minimum time slice for useful work,
before the system may suspend again.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WakeAlarms_SetUtc_Response  {#WakeAlarms_SetUtc_Response data-text="WakeAlarms_SetUtc_Response"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=231)*

&lt;EMPTY&gt;

### WakeAlarms_Set_Response  {#WakeAlarms_Set_Response data-text="WakeAlarms_Set_Response"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=176)*

&lt;EMPTY&gt;


## **ENUMS**

### WakeAlarmsError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WakeAlarmsError data-text="WakeAlarmsError"}
Type: <code>uint32</code>

*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=307)*
<p>Describes the error codes that can be returned from <code>WakeAlarms</code> API calls.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WakeAlarmsError.UNSPECIFIED">
<td><h3 id="WakeAlarmsError.UNSPECIFIED" class="add-link hide-from-toc">UNSPECIFIED</h3></td>
            <td><code>1</code></td>
            <td><p>A new failure mode has been observed that has not yet been assigned an
error code.</p>
<p>This indicates that the API version may need to be updated.</p>
</td>
        </tr>
        <tr id="WakeAlarmsError.DROPPED">
<td><h3 id="WakeAlarmsError.DROPPED" class="add-link hide-from-toc">DROPPED</h3></td>
            <td><code>2</code></td>
            <td><p>The alarm was canceled or rescheduled by the API user.</p>
</td>
        </tr>
        <tr id="WakeAlarmsError.INTERNAL">
<td><h3 id="WakeAlarmsError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>3</code></td>
            <td><p>The server end encountered an error internal to its code, which should
not ever happen in normal operation. Receiving this error means that the
server end of the connection has a bug that must be fixed.</p>
</td>
        </tr>
        <tr id="WakeAlarmsError.INVALID_ARGS">
<td><h3 id="WakeAlarmsError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>4</code></td>
            <td><p>A parameter provided by the user is incorrect. For example, providing
an empty value for <code>alarm_id</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>



## **UNIONS**

### SetMode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SetMode data-text="SetMode"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=294)*
<p>A mode of notification for when an alarm has been scheduled.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SetMode.keep_alive">
<td><h3 id="SetMode.keep_alive" class="add-link hide-from-toc">1</h3></td>
            <td><code>keep_alive</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>This lease is dropped as immediately after the alarm is scheduled
(or an error occurs during scheduling), thus guaranteeing that the
alarm is scheduled before the system is suspended.</p>
</td>
        </tr>
        <tr id="SetMode.notify_setup_done">
<td><h3 id="SetMode.notify_setup_done" class="add-link hide-from-toc">2</h3></td>
            <td><code>notify_setup_done</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>The callee signals this event (with ZX_EVENT_SIGNALED) once the alarm
is scheduled. This indicates that the caller can drop any pending wake
leases related to this call.</p>
</td>
        </tr>
</table>

### WakeAlarms_SetAndWaitUtc_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WakeAlarms_SetAndWaitUtc_Result data-text="WakeAlarms_SetAndWaitUtc_Result"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=256)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WakeAlarms_SetAndWaitUtc_Result.response">
<td><h3 id="WakeAlarms_SetAndWaitUtc_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WakeAlarms_SetAndWaitUtc_Response'>WakeAlarms_SetAndWaitUtc_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WakeAlarms_SetAndWaitUtc_Result.err">
<td><h3 id="WakeAlarms_SetAndWaitUtc_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#WakeAlarmsError'>WakeAlarmsError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WakeAlarms_SetAndWaitUtc_Result.framework_err">
<td><h3 id="WakeAlarms_SetAndWaitUtc_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WakeAlarms_SetAndWait_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WakeAlarms_SetAndWait_Result data-text="WakeAlarms_SetAndWait_Result"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=112)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WakeAlarms_SetAndWait_Result.response">
<td><h3 id="WakeAlarms_SetAndWait_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WakeAlarms_SetAndWait_Response'>WakeAlarms_SetAndWait_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WakeAlarms_SetAndWait_Result.err">
<td><h3 id="WakeAlarms_SetAndWait_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#WakeAlarmsError'>WakeAlarmsError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WakeAlarms_SetAndWait_Result.framework_err">
<td><h3 id="WakeAlarms_SetAndWait_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WakeAlarms_SetUtc_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WakeAlarms_SetUtc_Result data-text="WakeAlarms_SetUtc_Result"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=231)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WakeAlarms_SetUtc_Result.response">
<td><h3 id="WakeAlarms_SetUtc_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WakeAlarms_SetUtc_Response'>WakeAlarms_SetUtc_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WakeAlarms_SetUtc_Result.err">
<td><h3 id="WakeAlarms_SetUtc_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#WakeAlarmsError'>WakeAlarmsError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WakeAlarms_SetUtc_Result.framework_err">
<td><h3 id="WakeAlarms_SetUtc_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WakeAlarms_Set_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WakeAlarms_Set_Result data-text="WakeAlarms_Set_Result"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=176)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WakeAlarms_Set_Result.response">
<td><h3 id="WakeAlarms_Set_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WakeAlarms_Set_Response'>WakeAlarms_Set_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WakeAlarms_Set_Result.err">
<td><h3 id="WakeAlarms_Set_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#WakeAlarmsError'>WakeAlarmsError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WakeAlarms_Set_Result.framework_err">
<td><h3 id="WakeAlarms_Set_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AlarmId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=16">AlarmId</a></td>
            <td>
                <code>string</code>[<code>128</code>]</td>
            <td><p>A unique identifier for an alarm.</p>
<p>This alias is used to identify alarms within a single <code>WakeAlarms</code>
connection. It is the client's responsibility to ensure that the IDs are
unique for all active alarms.</p>
</td>
        </tr>
</table>
