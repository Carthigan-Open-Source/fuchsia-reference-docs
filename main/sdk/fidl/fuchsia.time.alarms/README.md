<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.time.alarms

<p>APIs for handling wake alarms.</p>
<p>Wake alarms are alarms that can also wake the system in case it is in a low
power state. They are used to ensure that a task is performed regardless if
a suspend intervenes.</p>
<p>Scheduled alarms do not persist across reboots.</p>
<h1>Summary</h1>
<ul>
<li>[WakeAlarms]: Provides scheduling platform-wide wake alarms.  These alarms
can wake a suspended system if needed.  The ability to wake the system
must be supported by the platform to obtain the wake behavior.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>


## **PROTOCOLS**

## Notifier {#Notifier}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=150)*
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
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=33)*
<p>[WakeAlarms] provides setting up platform-wide wake alarms.</p>
<p>An alarm is a promise made by the system to the caller of the API to notify
the caller that AT LEAST a certain amount of time has expired. The alarm
may fire later than the requested amount of time at the discretion of the
server implementing this API.</p>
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
<p>Providing an <code>alarm_id</code> of an alarm that is not scheduled quietly
succeeds.</p>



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
causes that scheduled alarm to be canceled before the same alarm
is scheduled again.</p>
<p>The call to <code>SetAndWait</code> returns when the alarm fires, or an error
occurs, or the alarm is canceled.</p>
<h2>Return value</h2>
<ul>
<li><code>keep_alive</code>: a handle which prevents system suspend so long as
it is held alive.</li>
</ul>
<h2>Protocol Errors</h2>
<ul>
<li>[DROPPED] if the alarm has been canceled by using
[Cancel].</li>
<li>[UNSPECIFIED] you are observing a new failure mode which has not
been assigned an error code yet. Expect this failure mode to be
assigned a more specific error code in future versions of this API.
This is not a bug, but an indication that you may need to update the
API version.</li>
<li>[INTERNAL] is a bug: an internal fallible call (which is expected
to be unlikely to fail) has failed somehow. Please report this for
investigation.</li>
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


## **STRUCTS**

### WakeAlarms_SetAndWait_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WakeAlarms_SetAndWait_Response data-text="WakeAlarms_SetAndWait_Response"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=77)*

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

### WakeAlarms_Set_Response  {#WakeAlarms_Set_Response data-text="WakeAlarms_Set_Response"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=140)*

&lt;EMPTY&gt;


## **ENUMS**

### WakeAlarmsError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WakeAlarmsError data-text="WakeAlarmsError"}
Type: <code>uint32</code>

*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=187)*
<p>WakeAlarmsError describes the error code that can be returned from wake
alarm API calls.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WakeAlarmsError.UNSPECIFIED">
<td><h3 id="WakeAlarmsError.UNSPECIFIED" class="add-link hide-from-toc">UNSPECIFIED</h3></td>
            <td><code>1</code></td>
            <td><p>Denotes new failure mode which has not been assigned an error code yet.</p>
<p>Expect this failure mode to be assigned a more specific error code in
the future versions of this API. This is not a bug, but an indication
that you may need to update the API version.</p>
</td>
        </tr>
        <tr id="WakeAlarmsError.DROPPED">
<td><h3 id="WakeAlarmsError.DROPPED" class="add-link hide-from-toc">DROPPED</h3></td>
            <td><code>2</code></td>
            <td><p>This alarm was canceled, or rescheduled by the API user.</p>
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
</table>



## **UNIONS**

### SetMode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SetMode data-text="SetMode"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=173)*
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

### WakeAlarms_SetAndWait_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WakeAlarms_SetAndWait_Result data-text="WakeAlarms_SetAndWait_Result"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=77)*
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

### WakeAlarms_Set_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WakeAlarms_Set_Result data-text="WakeAlarms_Set_Result"}
*Defined in [fuchsia.time.alarms/wake_alarms.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=140)*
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.alarms/wake_alarms.fidl;l=13">AlarmId</a></td>
            <td>
                <code>string</code>[<code>128</code>]</td>
            <td></td>
        </tr>
</table>
