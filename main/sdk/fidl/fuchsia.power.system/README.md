<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.power.system

<p>The system activity governor (SAG) is a subsystem of the power framework
that manages the execution and suspend state of the hardware platform. It
also allows observers to watch for suspend/resume transitions of the
platform.</p>
<p>Other components influence SAG's behavior, including preventing system
suspension, through the leases described under "Usage" below.</p>
<p>The power elements that SAG creates and manages are as follows:
&#42; <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ExecutionState'>ExecutionState</a>
&#42; <code>ApplicationActivity</code>
&#42; <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#Cpu'>Cpu</a></p>
<h1>Internal Dependency Diagram</h1>
<pre><code>               +--------------------+                  +---------------------------------+
               | \&#42;\&#42;ExecutionState\&#42;\&#42; |                  |     \&#42;\&#42;ApplicationActivity\&#42;\&#42;     |
               +--------------------+                  +---------------------------------+
               |       ACTIVE       |&lt;-----------------|             ACTIVE              |
               +--------------------+                  +---------------------------------+
+--------------|     SUSPENDING     |                  |            INACTIVE             |
|              |                    |                  +---------------------------------+
|              +--------------------+
|              |      INACTIVE      |
|              +--------------------+
|
|    +---------------------------------+
|    |             \&#42;\&#42;CPU\&#42;\&#42;             |
|    +---------------------------------+
+---&gt;|             ACTIVE              |
     +---------------------------------+
     |            INACTIVE             |
     +---------------------------------+
</code></pre>
<h1>Usage</h1>
<p>To prevent system suspension, a component can call
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ActivityGovernor.AcquireWakeLease'>ActivityGovernor.AcquireWakeLease</a>.</p>
<p>To keep the system fully active, a component can call
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ActivityGovernor.TakeApplicationActivityLease'>ActivityGovernor.TakeApplicationActivityLease</a>.
While such a lease is held, the power level of <code>ApplicationActivity</code> is
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ApplicationActivityLevel.ACTIVE'>ApplicationActivityLevel.ACTIVE</a> and SAG will not
trigger system suspension.</p>
<p>SAG does not hand out a dependency token for <code>ApplicationActivity</code>: a
lease taken from SAG is the only way to raise it, so that SAG can account
for every holder. An element that <code>ApplicationActivity</code> should depend on
is registered with
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ExecutionStateManager.AddApplicationActivityDependency'>ExecutionStateManager.AddApplicationActivityDependency</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>


## **PROTOCOLS**

## ActivityGovernor {#ActivityGovernor}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=232)*
<p>A service for exposing events and power elements managed by the system
activity governor (SAG).</p>
<p>SAG is responsible for managing the execution state of the hardware
platform. The hardware platform consists of the components required to
execute code on the device. This typically includes the CPU, memory,
operating system, and other components required for these components to
function (clock trees, power domains, etc.).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>


### AcquireUnmonitoredWakeLease {#ActivityGovernor.AcquireUnmonitoredWakeLease}

<p>Creates an unmonitored lease that blocks suspension of the hardware platform.</p>
<p>The hardware platform will not suspend as long as a valid
<a class='link' href='#LeaseToken'>LeaseToken</a> exists.</p>
<p>This is intended for leases expected to be held for extended periods.
Unlike normal wake leases, the server does not monitor the duration
of an unmonitored wake lease and will not file a crash report if it exceeds
preconfigured alert thresholds.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#ActivityGovernor.AcquireUnmonitoredWakeLease_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
        </tr>
</table>


#### Response {#ActivityGovernor.AcquireUnmonitoredWakeLease_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_AcquireUnmonitoredWakeLease_Result'>ActivityGovernor_AcquireUnmonitoredWakeLease_Result</a></code>
            </td>
        </tr>
</table>

### AcquireWakeLease {#ActivityGovernor.AcquireWakeLease}

<p>Creates a lease that blocks suspension of the hardware platform.</p>
<p>The hardware platform will not suspend as long as a valid
<a class='link' href='#LeaseToken'>LeaseToken</a> exists.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#ActivityGovernor.AcquireWakeLease_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
        </tr>
</table>


#### Response {#ActivityGovernor.AcquireWakeLease_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_AcquireWakeLease_Result'>ActivityGovernor_AcquireWakeLease_Result</a></code>
            </td>
        </tr>
</table>

### AcquireWakeLease2 {#ActivityGovernor.AcquireWakeLease2}

<p>Creates a lease that blocks suspension of the hardware platform, optionally
associating it with a predecessor lease (<code>previous_client_token</code>).</p>
<p>WARNING: Suspension can only be considered blocked after the client
receives the response to this call, unless <code>previous_client_token</code> is
provided and actively blocking suspension. When <code>previous_client_token</code>
is provided, SAG retains the <code>previous_client_token</code> handle until the new
wake lease is registered to prevent suspension.</p>
<p>The hardware platform will remain resumed until <code>server_token</code> observes
<code>PEER_CLOSED</code>, indicating all handles to the client side of the
<code>LeaseToken</code> are closed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#ActivityGovernor.AcquireWakeLease2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernorAcquireWakeLease2Request'>ActivityGovernorAcquireWakeLease2Request</a></code>
            </td>
        </tr>
</table>


#### Response {#ActivityGovernor.AcquireWakeLease2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_AcquireWakeLease2_Result'>ActivityGovernor_AcquireWakeLease2_Result</a></code>
            </td>
        </tr>
</table>

### AcquireWakeLeaseWithToken {#ActivityGovernor.AcquireWakeLeaseWithToken}

<p>Creates a lease that blocks suspension of the hardware platform.
WARNING: Suspension can only be considered blocked after the client
receives the response to this call. This means, for example, an
interrupt should only be ack'ed or a different wake lease dropped only
<strong>after</strong> getting an error-free response.</p>
<p>The hardware platform will remain resumed until <code>server_token</code> observes
<code>PEER_CLOSED</code>, indicating all handles to the client side of the
<code>LeaseToken</code> are closed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#ActivityGovernor.AcquireWakeLeaseWithToken_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
        </tr>
        <tr>
            <td><code>server_token</code></td>
            <td>
                <code><a class='link' href='#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


#### Response {#ActivityGovernor.AcquireWakeLeaseWithToken_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_AcquireWakeLeaseWithToken_Result'>ActivityGovernor_AcquireWakeLeaseWithToken_Result</a></code>
            </td>
        </tr>
</table>

### GetPowerElements {#ActivityGovernor.GetPowerElements}

<p>Gets the power elements owned by the activity governor.</p>
<p>Deprecated: do not add new callers. No power element is exposed this
way any more, so the response is always an empty table; see
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#PowerElements'>PowerElements</a>. The response is sent once the
server has registered its power elements with the power broker.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span> <span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#ActivityGovernor.GetPowerElements_Request}

&lt;EMPTY&gt;


#### Response {#ActivityGovernor.GetPowerElements_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_GetPowerElements_Result'>ActivityGovernor_GetPowerElements_Result</a></code>
            </td>
        </tr>
</table>

### RegisterSuspendBlocker {#ActivityGovernor.RegisterSuspendBlocker}

<p>Registers a suspend blocker.</p>
<p>On successful registration, a wake lease token is returned. This token
prevents hardware platform suspension while it exists. Clients are
expected to perform any initialization of the given <code>suspend_blocker</code>
server while holding this token. Additionally, this means the first call
<code>suspend_blocker</code> will get is <code>BeforeSuspend</code>.</p>
<p>To unregister, close the <code>SuspendBlocker</code> channel.</p>
<p>If any required field of the table is missing, the error
<a class='link' href='#RegisterSuspendBlockerError.INVALID_ARGS'>RegisterSuspendBlockerError.INVALID_ARGS</a> is returned.</p>
<p>If an error occurs while registering <code>suspend_blocker</code>, it will be
dropped, closing the channel.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>



#### Request {#ActivityGovernor.RegisterSuspendBlocker_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernorRegisterSuspendBlockerRequest'>ActivityGovernorRegisterSuspendBlockerRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#ActivityGovernor.RegisterSuspendBlocker_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_RegisterSuspendBlocker_Result'>ActivityGovernor_RegisterSuspendBlocker_Result</a></code>
            </td>
        </tr>
</table>

### TakeApplicationActivityLease {#ActivityGovernor.TakeApplicationActivityLease}

<p>Creates a lease that blocks the system from dropping below the Application
Activity 'Active' state. In particular, this blocks suspension of the
hardware platform.</p>
<p>The response is sent once the lease is satisfied.</p>
<p>This method is <em>not</em> safe to call during SuspendBlocker.BeforeSuspend.</p>
<p>If an error occurs while creating a token for the activity lease, then the
channel to <code>ActivityGovernor</code> will be closed by the server and no
response will be returned.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#ActivityGovernor.TakeApplicationActivityLease_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
        </tr>
</table>


#### Response {#ActivityGovernor.TakeApplicationActivityLease_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_TakeApplicationActivityLease_Result'>ActivityGovernor_TakeApplicationActivityLease_Result</a></code>
            </td>
        </tr>
</table>

## BootControl {#BootControl}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=433)*
<p>A service that processes notification about the system boot state.</p>


### SetBootComplete {#BootControl.SetBootComplete}

<p>Notify the SAG that the system has booted. SAG will not suspend the
hardware platform until this method is called at least once per boot.</p>



#### Request {#BootControl.SetBootComplete_Request}

&lt;EMPTY&gt;


#### Response {#BootControl.SetBootComplete_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BootControl_SetBootComplete_Result'>BootControl_SetBootComplete_Result</a></code>
            </td>
        </tr>
</table>

## CpuElementManager {#CpuElementManager}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=442)*
<p>A service that provides access to CPU-related power elements.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### AddExecutionStateDependency {#CpuElementManager.AddExecutionStateDependency}

<p>Adds a dependency from the Execution State power element to the target
power element identified by <a class='link' href='#dependency_token'>dependency_token</a> at <a class='link' href='#power_level'>power_level</a>.</p>
<p>Once the Execution State power element is created, future calls will
return <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#AddExecutionStateDependencyError.BAD_STATE'>AddExecutionStateDependencyError.BAD_STATE</a>
and no changes to Execution State dependencies will be made.</p>
<p>If any required entries in the request are missing, the server will
return <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#AddExecutionStateDependencyError.INVALID_ARGS'>AddExecutionStateDependencyError.INVALID_ARGS</a>.</p>



#### Request {#CpuElementManager.AddExecutionStateDependency_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CpuElementManagerAddExecutionStateDependencyRequest'>CpuElementManagerAddExecutionStateDependencyRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#CpuElementManager.AddExecutionStateDependency_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CpuElementManager_AddExecutionStateDependency_Result'>CpuElementManager_AddExecutionStateDependency_Result</a></code>
            </td>
        </tr>
</table>

### GetCpuDependencyToken {#CpuElementManager.GetCpuDependencyToken}

<p>Gets the assertive dependency token for the CPU power element.</p>



#### Request {#CpuElementManager.GetCpuDependencyToken_Request}

&lt;EMPTY&gt;


#### Response {#CpuElementManager.GetCpuDependencyToken_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CpuElementManager_GetCpuDependencyToken_Result'>CpuElementManager_GetCpuDependencyToken_Result</a></code>
            </td>
        </tr>
</table>

## ExecutionStateManager {#ExecutionStateManager}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=409)*
<p>A service for exposing execution state management capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### AddApplicationActivityDependency {#ExecutionStateManager.AddApplicationActivityDependency}

<p>Adds a dependency from the Application Activity power element to the target
power element identified by <a class='link' href='#dependency_token'>dependency_token</a> at <a class='link' href='#power_level'>power_level</a>.
Be aware of the following client-side conditions:</p>
<ul>
<li>If SAG is not fully initialized, the call blocks until initialization is complete.</li>
<li>The call may block as required by <code>fuchsia.power.broker/ElementControl.AddDependency</code>,
which at time of writing may call <code>fuchsia.power.ElementControl.SetLevel</code> on the
associated power element.</li>
</ul>



#### Request {#ExecutionStateManager.AddApplicationActivityDependency_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ExecutionStateManagerAddApplicationActivityDependencyRequest'>ExecutionStateManagerAddApplicationActivityDependencyRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#ExecutionStateManager.AddApplicationActivityDependency_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ExecutionStateManager_AddApplicationActivityDependency_Result'>ExecutionStateManager_AddApplicationActivityDependency_Result</a></code>
            </td>
        </tr>
</table>

### GetExecutionStateDependencyToken {#ExecutionStateManager.GetExecutionStateDependencyToken}

<p>Gets the dependency token for the execution state power element. This will block if SAG
is not fully initialized.</p>



#### Request {#ExecutionStateManager.GetExecutionStateDependencyToken_Request}

&lt;EMPTY&gt;


#### Response {#ExecutionStateManager.GetExecutionStateDependencyToken_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ExecutionStateManager_GetExecutionStateDependencyToken_Result'>ExecutionStateManager_GetExecutionStateDependencyToken_Result</a></code>
            </td>
        </tr>
</table>

## SuspendBlocker {#SuspendBlocker}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=183)*
<p>An entity that blocks suspend until it handles transitions across hardware
platform suspend and resume.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>


### AfterResume {#SuspendBlocker.AfterResume}

<p>Called after system activity governor is aware that the hardware
platform has resumed.</p>
<p>For the duration of this call, ExecutionState is at level INACTIVE,
but all dependencies of <code>ExecutionStateLevel::SUSPENDING</code> are guaranteed
be satisified.</p>
<p>Consequently, a SuspendBlocker MUST NOT call
<code>ActivityGovernor.TakeApplicationActivityLease</code> nor perform any other
action that blocks on Execution State reaching a level other than
INACTIVE. Doing so will result in a deadlock. (However, AcquireWakeLease
does <em>not</em> block in this way and is safe to call.)</p>



#### Request {#SuspendBlocker.AfterResume_Request}

&lt;EMPTY&gt;


#### Response {#SuspendBlocker.AfterResume_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SuspendBlocker_AfterResume_Result'>SuspendBlocker_AfterResume_Result</a></code>
            </td>
        </tr>
</table>

### BeforeSuspend {#SuspendBlocker.BeforeSuspend}

<p>Called after system activity governor begins operations to suspend the
hardware platform.</p>
<p>The server is expected to respond once it has performed the operations
it needs to prepare itself for suspend, if any. All dependencies of
<code>ExecutionStateLevel::SUSPENDING</code> are guaranteed to be satisified for
the duration of this call and may be revoked once the server replies.</p>
<p>Operations to suspend the hardware platform may vary between different
hardware platforms and product configurations. At a minimum, the client
and server MUST assume that general code execution continues
until a reply to this call is received by the client. If the
SuspendBlocker wants to preempt suspend operations, it MUST call
<code>ActivityGovernor.AcquireWakeLease</code> before replying to this call.</p>
<p>ExecutionState will be at its SUSPENDING level for the duration of this
call. Consequently, a SuspendBlocker MUST NOT call
<code>ActivityGovernor.TakeApplicationActivityLease</code> nor perform any other
action that blocks on Execution State reaching a level other than
INACTIVE. Doing so will result in a deadlock. (However, AcquireWakeLease
does <em>not</em> block in this way and is safe to call.)</p>



#### Request {#SuspendBlocker.BeforeSuspend_Request}

&lt;EMPTY&gt;


#### Response {#SuspendBlocker.BeforeSuspend_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SuspendBlocker_BeforeSuspend_Result'>SuspendBlocker_BeforeSuspend_Result</a></code>
            </td>
        </tr>
</table>

## SuspendController {#SuspendController}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=592)*
<p>A service for a component that applies its own suspend policy on top of
SAG's, such as the runner or kernel of a Starnix container.</p>
<p>Connecting to this protocol makes the client a controller: SAG implicitly
holds an uncounted Application Activity lease (the <em>controller lease</em>) on
behalf of the connection from connect until disconnect, except while a
<code>Suspend</code> call on that connection is in progress (or after <code>Suspend</code> fails
to re-acquire it and closes the connection). The controller uses the
lease counters to learn when another component needs Application Activity
(and thus when a <code>Suspend</code> call will abort), and calls <code>Suspend</code> to give up
the controller lease.</p>
<p>Requests on one connection (both <code>GetLeaseCounters</code> and <code>Suspend</code>) are
queued until SAG has registered its power elements and this connection's
implicit controller lease is in effect: no hardware suspend is in
flight, the hardware platform will not suspend while the lease is held,
and Application Activity has been requested so it rises as soon as its
dependencies allow (it need not be active yet). After that, requests are
handled in order: a request sent while a <code>Suspend</code> call is in progress
is handled after that call has been answered.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetLeaseCounters {#SuspendController.GetLeaseCounters}

<p>Gets the lease counters. The returned handles can be read and waited
on, but not written.</p>
<p>This method also serves as a start-up barrier: because requests on the
connection are queued until SAG's power elements exist and the implicit
controller lease is in effect, the response confirms both.</p>
<h2>Error</h2>
<p>&#42; <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendControllerError.INTERNAL'>SuspendControllerError.INTERNAL</a>: Failed to
duplicate the counter handles. Does not release the controller lease
or close the connection. Does not return
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendControllerError.SHUTTING_DOWN'>SuspendControllerError.SHUTTING_DOWN</a>.</p>



#### Request {#SuspendController.GetLeaseCounters_Request}

&lt;EMPTY&gt;


#### Response {#SuspendController.GetLeaseCounters_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SuspendController_GetLeaseCounters_Result'>SuspendController_GetLeaseCounters_Result</a></code>
            </td>
        </tr>
</table>

### Suspend {#SuspendController.Suspend}

<p>Gives up the connection's implicit controller lease so that the system
can suspend, and replies once another component needs Application
Activity.</p>
<p>As with <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendController.GetLeaseCounters'>SuspendController.GetLeaseCounters</a>, a
call made before SAG's power elements exist and the connection's initial
controller lease is in effect is queued until both are ready.</p>
<p>If any counted Application Activity lease is active when SAG begins
handling the dequeued request (including a lease whose acquisition has
begun, matching <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseCounters.active'>LeaseCounters.active</a>), the call
returns at once with <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendOutcome.aborted'>SuspendOutcome.aborted</a>,
which names the leases. The controller lease is not released in that
case.</p>
<p>Otherwise SAG drops the controller lease. If nothing else keeps
Application Activity active, it falls to its inactive level and the
hardware platform suspends as usual. The call does not return merely
because the hardware platform resumed. It returns once a client begins
acquiring a counted Application Activity lease: SAG then requests the
controller lease again and replies with
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendOutcome.completed'>SuspendOutcome.completed</a>, which names the
counted leases whose acquisition began during the call.</p>
<p>SAG replies once the re-acquired controller lease is in effect. It does
<em>not</em> wait for the lease to be satisfied. When the reply arrives:</p>
<p>&#42; The hardware platform is not suspended, and it will not suspend
again before the next <code>Suspend</code> call on this connection, even if
the leases that ended the call have been dropped.
&#42; Application Activity has been requested on behalf of the
controller, and rises to its active level as soon as its
dependencies allow. It may not be active yet: drivers and other
dependencies of Application Activity may still be resuming.</p>
<p>A controller that needs Application Activity to be active has to wait
for it in some other way, for example by calling
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ActivityGovernor.TakeApplicationActivityLease'>ActivityGovernor.TakeApplicationActivityLease</a>,
awaiting its reply, and dropping the returned token before calling
<code>Suspend</code> again. Because closing that token delivers
<code>ZX_EVENTPAIR_PEER_CLOSED</code> out-of-band with <code>SuspendController</code>
requests, <code>LeaseCounters.active</code> stays positive until SAG observes it;
wait for <code>ZX_COUNTER_NON_POSITIVE</code> on <code>LeaseCounters.active</code> (or handle
<code>SuspendOutcome.aborted</code> naming that lease) before calling <code>Suspend</code>.
A controller whose subsystem is itself a dependency of Application
Activity, such as a Starnix kernel, is told to resume through its power
element and does not need to.</p>
<p>A controller may call <code>Suspend</code> again while the controller lease is
still waiting to be satisfied. SAG then drops the lease as it would a
satisfied one, and the system suspends again without Application
Activity having become active in between.</p>
<p>Leases that are not counted do not abort the call and do not end it:
wake leases and the implicit controller leases of other connections.
While one of them is held the hardware platform does not suspend, and
the call keeps waiting.</p>
<p>If shutdown has already begun when <code>Suspend</code> is handled, SAG returns
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendControllerError.SHUTTING_DOWN'>SuspendControllerError.SHUTTING_DOWN</a> (taking
precedence over <code>SuspendOutcome.aborted</code>) without releasing the
controller lease. If shutdown begins while a <code>Suspend</code> call is already
waiting with the controller lease released, the call does not return
unless a client requests a counted Application Activity lease; the
controller's subsystem remains suspended until shutdown terminates it.</p>
<h2>Error</h2>
<ul>
<li><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendControllerError.SHUTTING_DOWN'>SuspendControllerError.SHUTTING_DOWN</a>: The
system has begun to shut down when this request is handled. The
controller lease is not released.</li>
<li><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendControllerError.INTERNAL'>SuspendControllerError.INTERNAL</a>: An internal
error occurred while handling the request (for example, failing to
re-acquire the controller lease). If re-acquiring the controller lease
fails after it was dropped, no controller lease is held anymore (though
other active leases continue to block hardware suspension) and SAG
closes the connection after sending this error.</li>
</ul>



#### Request {#SuspendController.Suspend_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SuspendOptions'>SuspendOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#SuspendController.Suspend_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SuspendController_Suspend_Result'>SuspendController_Suspend_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ActivityGovernor_AcquireUnmonitoredWakeLease_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_AcquireUnmonitoredWakeLease_Response data-text="ActivityGovernor_AcquireUnmonitoredWakeLease_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=278)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ActivityGovernor_AcquireUnmonitoredWakeLease_Response.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>The token that blocks hardware platform suspension.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ActivityGovernor_AcquireWakeLease2_Response  {#ActivityGovernor_AcquireWakeLease2_Response data-text="ActivityGovernor_AcquireWakeLease2_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=348)*

&lt;EMPTY&gt;

### ActivityGovernor_AcquireWakeLeaseWithToken_Response  {#ActivityGovernor_AcquireWakeLeaseWithToken_Response data-text="ActivityGovernor_AcquireWakeLeaseWithToken_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=303)*

&lt;EMPTY&gt;

### ActivityGovernor_AcquireWakeLease_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_AcquireWakeLease_Response data-text="ActivityGovernor_AcquireWakeLease_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=257)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ActivityGovernor_AcquireWakeLease_Response.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>The token that blocks hardware platform suspension.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ActivityGovernor_RegisterSuspendBlocker_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_RegisterSuspendBlocker_Response data-text="ActivityGovernor_RegisterSuspendBlocker_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=400)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ActivityGovernor_RegisterSuspendBlocker_Response.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>The token that blocks hardware platform suspension.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ActivityGovernor_TakeApplicationActivityLease_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_TakeApplicationActivityLease_Response data-text="ActivityGovernor_TakeApplicationActivityLease_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=367)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ActivityGovernor_TakeApplicationActivityLease_Response.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>The token that blocks application activity from dropping below the
'Active' state.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### BootControl_SetBootComplete_Response  {#BootControl_SetBootComplete_Response data-text="BootControl_SetBootComplete_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=436)*

&lt;EMPTY&gt;

### CpuElementManager_AddExecutionStateDependency_Response  {#CpuElementManager_AddExecutionStateDependency_Response data-text="CpuElementManager_AddExecutionStateDependency_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=463)*

&lt;EMPTY&gt;

### ExecutionStateManager_AddApplicationActivityDependency_Response  {#ExecutionStateManager_AddApplicationActivityDependency_Response data-text="ExecutionStateManager_AddApplicationActivityDependency_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=428)*

&lt;EMPTY&gt;

### SuspendBlocker_AfterResume_Response  {#SuspendBlocker_AfterResume_Response data-text="SuspendBlocker_AfterResume_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=219)*

&lt;EMPTY&gt;

### SuspendBlocker_BeforeSuspend_Response  {#SuspendBlocker_BeforeSuspend_Response data-text="SuspendBlocker_BeforeSuspend_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=205)*

&lt;EMPTY&gt;


## **ENUMS**

### AcquireWakeLeaseError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AcquireWakeLeaseError data-text="AcquireWakeLeaseError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=72)*
<p>Errors returned by <code>ActivityGovernor/AcquireWakeLease</code> and <code>AcquireWakeLease2</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AcquireWakeLeaseError.INTERNAL">
<td><h3 id="AcquireWakeLeaseError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>The service encountered an error while attempting to issue a wake lease.</p>
</td>
        </tr>
        <tr id="AcquireWakeLeaseError.INVALID_NAME">
<td><h3 id="AcquireWakeLeaseError.INVALID_NAME" class="add-link hide-from-toc">INVALID_NAME</h3></td>
            <td><code>2</code></td>
            <td><p>The name for the wake lease is empty or invalid.</p>
</td>
        </tr>
        <tr id="AcquireWakeLeaseError.SERVER_TOKEN_REQUIRED">
<td><h3 id="AcquireWakeLeaseError.SERVER_TOKEN_REQUIRED" class="add-link hide-from-toc">SERVER_TOKEN_REQUIRED</h3></td>
            <td><code>3</code></td>
            <td><p>The required <code>server_token</code> argument was not provided.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="AcquireWakeLeaseError.INVALID_PREVIOUS_TOKEN">
<td><h3 id="AcquireWakeLeaseError.INVALID_PREVIOUS_TOKEN" class="add-link hide-from-toc">INVALID_PREVIOUS_TOKEN</h3></td>
            <td><code>4</code></td>
            <td><p>The <code>previous_client_token</code> argument is invalid (for example, it refers
to the same token pair as <code>server_token</code>).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### AddApplicationActivityDependencyError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AddApplicationActivityDependencyError data-text="AddApplicationActivityDependencyError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=161)*
<p>Error codes for responses from <code>AddApplicationActivityDependency</code> in
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ActivityGovernor'>ActivityGovernor</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AddApplicationActivityDependencyError.ALREADY_EXISTS">
<td><h3 id="AddApplicationActivityDependencyError.ALREADY_EXISTS" class="add-link hide-from-toc">ALREADY_EXISTS</h3></td>
            <td><code>1</code></td>
            <td><p>The dependency already exists.</p>
</td>
        </tr>
        <tr id="AddApplicationActivityDependencyError.INVALID">
<td><h3 id="AddApplicationActivityDependencyError.INVALID" class="add-link hide-from-toc">INVALID</h3></td>
            <td><code>2</code></td>
            <td><p>Required arguments are either not given or are not valid.</p>
</td>
        </tr>
        <tr id="AddApplicationActivityDependencyError.INTERNAL">
<td><h3 id="AddApplicationActivityDependencyError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>3</code></td>
            <td><p>The service encountered an error while attempting to add the dependency.</p>
</td>
        </tr>
</table>

### AddExecutionStateDependencyError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AddExecutionStateDependencyError data-text="AddExecutionStateDependencyError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=151)*
<p>Error codes for responses from <code>AddExecutionStateDependency</code> in
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#CpuElementManager'>CpuElementManager</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AddExecutionStateDependencyError.INVALID_ARGS">
<td><h3 id="AddExecutionStateDependencyError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>1</code></td>
            <td><p>Required arguments are either not given or are not valid.</p>
</td>
        </tr>
        <tr id="AddExecutionStateDependencyError.BAD_STATE">
<td><h3 id="AddExecutionStateDependencyError.BAD_STATE" class="add-link hide-from-toc">BAD_STATE</h3></td>
            <td><code>2</code></td>
            <td><p>The server is not in a state to handle the request.</p>
</td>
        </tr>
</table>

### ApplicationActivityLevel [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ApplicationActivityLevel data-text="ApplicationActivityLevel"}
Type: <code>uint8</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=126)*
<p>Application activity power levels</p>
<p>Components that need to keep the system fully active while they perform
work should hold a lease from
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ActivityGovernor.TakeApplicationActivityLease'>ActivityGovernor.TakeApplicationActivityLease</a>,
which holds the element at <code>ApplicationActivityLevel::ACTIVE</code>, and drop the
lease when they are done.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ApplicationActivityLevel.INACTIVE">
<td><h3 id="ApplicationActivityLevel.INACTIVE" class="add-link hide-from-toc">INACTIVE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="ApplicationActivityLevel.ACTIVE">
<td><h3 id="ApplicationActivityLevel.ACTIVE" class="add-link hide-from-toc">ACTIVE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### CpuLevel [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CpuLevel data-text="CpuLevel"}
Type: <code>uint8</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=113)*
<p>CPU power levels</p>
<p>Elements should take an assertive dependency on <code>CpuLevel::ACTIVE</code>
to ensure that the element will be suspended before the CPU suspends.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CpuLevel.INACTIVE">
<td><h3 id="CpuLevel.INACTIVE" class="add-link hide-from-toc">INACTIVE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CpuLevel.ACTIVE">
<td><h3 id="CpuLevel.ACTIVE" class="add-link hide-from-toc">ACTIVE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### ExecutionStateLevel [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ExecutionStateLevel data-text="ExecutionStateLevel"}
Type: <code>uint8</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=88)*
<p>Execution state power levels</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ExecutionStateLevel.INACTIVE">
<td><h3 id="ExecutionStateLevel.INACTIVE" class="add-link hide-from-toc">INACTIVE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="ExecutionStateLevel.SUSPENDING">
<td><h3 id="ExecutionStateLevel.SUSPENDING" class="add-link hide-from-toc">SUSPENDING</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ExecutionStateLevel.ACTIVE">
<td><h3 id="ExecutionStateLevel.ACTIVE" class="add-link hide-from-toc">ACTIVE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### RegisterSuspendBlockerError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RegisterSuspendBlockerError data-text="RegisterSuspendBlockerError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=173)*
<p>Error codes for responses from <code>RegisterSuspendBlocker</code> in
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ActivityGovernor'>ActivityGovernor</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RegisterSuspendBlockerError.INTERNAL">
<td><h3 id="RegisterSuspendBlockerError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>The service encountered an error while attempting to issue a wake lease.</p>
</td>
        </tr>
        <tr id="RegisterSuspendBlockerError.INVALID_ARGS">
<td><h3 id="RegisterSuspendBlockerError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>2</code></td>
            <td><p>Required arguments are either not given or are not valid.</p>
</td>
        </tr>
</table>

### SuspendControllerError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SuspendControllerError data-text="SuspendControllerError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=468)*
<p>Error codes for responses from <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendController'>SuspendController</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SuspendControllerError.INTERNAL">
<td><h3 id="SuspendControllerError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>The service encountered an error while handling the request.</p>
</td>
        </tr>
        <tr id="SuspendControllerError.SHUTTING_DOWN">
<td><h3 id="SuspendControllerError.SHUTTING_DOWN" class="add-link hide-from-toc">SHUTTING_DOWN</h3></td>
            <td><code>2</code></td>
            <td><p>The system is shutting down and will not suspend.</p>
</td>
        </tr>
</table>


## **TABLES**

### AbortedSuspendOutcome  {#AbortedSuspendOutcome data-text="AbortedSuspendOutcome"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=547)*
<p>Information returned when a suspend request was not attempted.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AbortedSuspendOutcome.reasons">
<td><h3 id="AbortedSuspendOutcome.reasons" class="add-link hide-from-toc">1</h3></td>
            <td><code>reasons</code></td>
            <td>
                <code>vector&lt;string:64&gt;:32</code>
            </td>
            <td><p>Names of the counted Application Activity leases that aborted
suspension, oldest first. Each reason is an Application Activity lease
name (bounded by <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#MAX_ELEMENT_NAME_LEN'>MAX_ELEMENT_NAME_LEN</a>). These
are the counted leases whose acquisition had begun and whose tokens had
not yet closed when SAG began handling the dequeued request (matching
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseCounters.active'>LeaseCounters.active</a>). Repeated names are
listed once. If more than <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#MAX_SUSPEND_REASONS'>MAX_SUSPEND_REASONS</a>
distinct names occur, only the oldest <code>MAX_SUSPEND_REASONS</code> are included
and the rest are omitted.</p>
<p>Always set and non-empty.</p>
</td>
        </tr>
</table>

### ActivityGovernorAcquireWakeLease2Request [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernorAcquireWakeLease2Request data-text="ActivityGovernorAcquireWakeLease2Request"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=318)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernorAcquireWakeLease2Request.name">
<td><h3 id="ActivityGovernorAcquireWakeLease2Request.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>The name of the lease.</p>
<p>Required. The name cannot be empty but is not required to be globally unique.</p>
</td>
        </tr>
        <tr id="ActivityGovernorAcquireWakeLease2Request.server_token">
<td><h3 id="ActivityGovernorAcquireWakeLease2Request.server_token" class="add-link hide-from-toc">2</h3></td>
            <td><code>server_token</code></td>
            <td>
                <code><a class='link' href='#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>The server side of the token that blocks hardware platform
suspension.</p>
<p>Required. The caller should give out handles to the client side
of the <code>LeaseToken</code> which is peered to this <code>server_token</code>.</p>
</td>
        </tr>
        <tr id="ActivityGovernorAcquireWakeLease2Request.previous_client_token">
<td><h3 id="ActivityGovernorAcquireWakeLease2Request.previous_client_token" class="add-link hide-from-toc">3</h3></td>
            <td><code>previous_client_token</code></td>
            <td>
                <code><a class='link' href='#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>Optional predecessor client token for the lease being exchanged.</p>
<p>If present, SAG holds this handle until the new wake lease is
registered in SAG's internal tracking structures, and records in
Inspect that the new wake lease is associated with the predecessor
lease (<code>replaces_lease_id</code>). Providing <code>previous_client_token</code> does
not destroy the previous lease if other handles to its client token
remain open.</p>
</td>
        </tr>
        <tr id="ActivityGovernorAcquireWakeLease2Request.unmonitored">
<td><h3 id="ActivityGovernorAcquireWakeLease2Request.unmonitored" class="add-link hide-from-toc">4</h3></td>
            <td><code>unmonitored</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Optional flag indicating whether the wake lease is unmonitored.</p>
<p>If present and true, behaves like <code>AcquireUnmonitoredWakeLease</code>:
SAG does not monitor the duration of this lease and will not file a
crash report if it exceeds preconfigured alert thresholds.
Defaults to false if absent.</p>
</td>
        </tr>
</table>

### ActivityGovernorRegisterSuspendBlockerRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernorRegisterSuspendBlockerRequest data-text="ActivityGovernorRegisterSuspendBlockerRequest"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=389)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernorRegisterSuspendBlockerRequest.suspend_blocker">
<td><h3 id="ActivityGovernorRegisterSuspendBlockerRequest.suspend_blocker" class="add-link hide-from-toc">1</h3></td>
            <td><code>suspend_blocker</code></td>
            <td>
                <code>client_end:<a class='link' href='#SuspendBlocker'>SuspendBlocker</a></code>
            </td>
            <td><p>The client end of the SuspendBlocker service.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ActivityGovernorRegisterSuspendBlockerRequest.name">
<td><h3 id="ActivityGovernorRegisterSuspendBlockerRequest.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>The name of the suspend blocker.</p>
<p>Required.</p>
<p>The name cannot be empty but is not required to be globally unique.</p>
</td>
        </tr>
</table>

### CompletedSuspendOutcome  {#CompletedSuspendOutcome data-text="CompletedSuspendOutcome"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=521)*
<p>Information returned when a suspend request ran to completion.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CompletedSuspendOutcome.suspend_duration">
<td><h3 id="CompletedSuspendOutcome.suspend_duration" class="add-link hide-from-toc">1</h3></td>
            <td><code>suspend_duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The amount of time the hardware platform spent suspended during the
call, summed over every time it suspended. This is zero if Application
Activity was requested again before the hardware platform suspended, or
if something else, such as a wake lease, kept it from suspending. The
hardware platform is never suspended when the reply is sent, so the
value is complete.</p>
<p>Always set.</p>
</td>
        </tr>
        <tr id="CompletedSuspendOutcome.wake_reasons">
<td><h3 id="CompletedSuspendOutcome.wake_reasons" class="add-link hide-from-toc">2</h3></td>
            <td><code>wake_reasons</code></td>
            <td>
                <code>vector&lt;string:64&gt;:32</code>
            </td>
            <td><p>Names of the counted Application Activity leases that ended the
suspension, oldest first. Each reason is an Application Activity lease
name (bounded by <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#MAX_ELEMENT_NAME_LEN'>MAX_ELEMENT_NAME_LEN</a>). These
are the counted leases whose acquisition began between when SAG began
handling the dequeued request and when it replies. A lease is listed
even if it has already been dropped. Repeated names are listed once. If
more than <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#MAX_SUSPEND_REASONS'>MAX_SUSPEND_REASONS</a> distinct names
occur, only the oldest <code>MAX_SUSPEND_REASONS</code> are included and the rest
are omitted.</p>
<p>Always set and non-empty.</p>
</td>
        </tr>
</table>

### Cpu [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Cpu data-text="Cpu"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=98)*
<p>Holds tokens to the CPU power element.</p>
<p><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#CpuLevel'>CpuLevel</a> defines the power levels supported by this power element.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Cpu.assertive_dependency_token">
<td><h3 id="Cpu.assertive_dependency_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>assertive_dependency_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#DependencyToken'>DependencyToken</a></code>
            </td>
            <td></td>
        </tr>
</table>

### CpuElementManagerAddExecutionStateDependencyRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CpuElementManagerAddExecutionStateDependencyRequest data-text="CpuElementManagerAddExecutionStateDependencyRequest"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=455)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CpuElementManagerAddExecutionStateDependencyRequest.dependency_token">
<td><h3 id="CpuElementManagerAddExecutionStateDependencyRequest.dependency_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>dependency_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#DependencyToken'>DependencyToken</a></code>
            </td>
            <td><p>The assertive dependency token representing the target power element
of the dependency.
Required.</p>
</td>
        </tr>
        <tr id="CpuElementManagerAddExecutionStateDependencyRequest.power_level">
<td><h3 id="CpuElementManagerAddExecutionStateDependencyRequest.power_level" class="add-link hide-from-toc">2</h3></td>
            <td><code>power_level</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#PowerLevel'>PowerLevel</a></code>
            </td>
            <td><p>The power level of the target power element.
Required.</p>
</td>
        </tr>
</table>

### ExecutionState [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ExecutionState data-text="ExecutionState"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=104)*
<p>Holds the dependency token for the Execution State power element.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ExecutionState.dependency_token">
<td><h3 id="ExecutionState.dependency_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>dependency_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#DependencyToken'>DependencyToken</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ExecutionStateManagerAddApplicationActivityDependencyRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ExecutionStateManagerAddApplicationActivityDependencyRequest data-text="ExecutionStateManagerAddApplicationActivityDependencyRequest"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=421)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ExecutionStateManagerAddApplicationActivityDependencyRequest.dependency_token">
<td><h3 id="ExecutionStateManagerAddApplicationActivityDependencyRequest.dependency_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>dependency_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#DependencyToken'>DependencyToken</a></code>
            </td>
            <td><p>The dependency token representing the target power element of this dependency.
Required.</p>
</td>
        </tr>
        <tr id="ExecutionStateManagerAddApplicationActivityDependencyRequest.power_level">
<td><h3 id="ExecutionStateManagerAddApplicationActivityDependencyRequest.power_level" class="add-link hide-from-toc">2</h3></td>
            <td><code>power_level</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#PowerLevel'>PowerLevel</a></code>
            </td>
            <td><p>The power level of the target power element.
Required.</p>
</td>
        </tr>
</table>

### LeaseCounters [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LeaseCounters data-text="LeaseCounters"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=487)*
<p>Counters that describe the Application Activity leases held by clients of
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ActivityGovernor'>ActivityGovernor</a>.</p>
<p>The implicit controller lease held by SAG for each
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendController'>SuspendController</a> connection is not counted.</p>
<p>When a lease ends (either because every handle to its token was closed or
because acquisition failed), <code>completed</code> is incremented before <code>active</code> is
decremented. Readers must check <code>active</code> before reading <code>completed</code>, so
that observing <code>active</code> non-positive guarantees a subsequent read of
<code>completed</code> will not miss a transient lease.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LeaseCounters.active">
<td><h3 id="LeaseCounters.active" class="add-link hide-from-toc">1</h3></td>
            <td><code>active</code></td>
            <td>
                <code>handle&lt;counter&gt;</code>
            </td>
            <td><p>The number of Application Activity leases that are currently held.</p>
<p>A lease is counted from the moment SAG begins acquiring it, before the
request is answered, until every handle to its token is closed (or
acquisition fails). Wait for <code>ZX_COUNTER_POSITIVE</code> to learn that a
client needs Application Activity, and for <code>ZX_COUNTER_NON_POSITIVE</code> to
learn that no client does.
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendController.Suspend'>SuspendController.Suspend</a> aborts while this is
positive.</p>
<p>Always set.</p>
</td>
        </tr>
        <tr id="LeaseCounters.completed">
<td><h3 id="LeaseCounters.completed" class="add-link hide-from-toc">2</h3></td>
            <td><code>completed</code></td>
            <td>
                <code>handle&lt;counter&gt;</code>
            </td>
            <td><p>The number of Application Activity leases that have ended (dropped or
failed during acquisition). This value only increases.</p>
<p>Always set.</p>
</td>
        </tr>
</table>

### PowerElements [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerElements data-text="PowerElements"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=146)*
<p>A collection of power elements that are managed by the activity governor.</p>
<p>Deprecated: this table is empty and will be removed together with
<code>ActivityGovernor.GetPowerElements</code>.</p>
<p>It used to hold a dependency token for the Application Activity element
(ordinal 3, which should not be reused). The token was removed so that the
element can only be raised with a lease taken from
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ActivityGovernor'>ActivityGovernor</a>, which lets SAG account for
every holder.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span> <span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### SuspendOptions  {#SuspendOptions data-text="SuspendOptions"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=517)*
<p>Configuration options for system suspension. Provided for future
extensibility.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>


## **UNIONS**

### ActivityGovernor_AcquireUnmonitoredWakeLease_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_AcquireUnmonitoredWakeLease_Result data-text="ActivityGovernor_AcquireUnmonitoredWakeLease_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=278)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernor_AcquireUnmonitoredWakeLease_Result.response">
<td><h3 id="ActivityGovernor_AcquireUnmonitoredWakeLease_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_AcquireUnmonitoredWakeLease_Response'>ActivityGovernor_AcquireUnmonitoredWakeLease_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_AcquireUnmonitoredWakeLease_Result.err">
<td><h3 id="ActivityGovernor_AcquireUnmonitoredWakeLease_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AcquireWakeLeaseError'>AcquireWakeLeaseError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_AcquireUnmonitoredWakeLease_Result.framework_err">
<td><h3 id="ActivityGovernor_AcquireUnmonitoredWakeLease_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ActivityGovernor_AcquireWakeLease2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ActivityGovernor_AcquireWakeLease2_Result data-text="ActivityGovernor_AcquireWakeLease2_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=348)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernor_AcquireWakeLease2_Result.response">
<td><h3 id="ActivityGovernor_AcquireWakeLease2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_AcquireWakeLease2_Response'>ActivityGovernor_AcquireWakeLease2_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_AcquireWakeLease2_Result.err">
<td><h3 id="ActivityGovernor_AcquireWakeLease2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AcquireWakeLeaseError'>AcquireWakeLeaseError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_AcquireWakeLease2_Result.framework_err">
<td><h3 id="ActivityGovernor_AcquireWakeLease2_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ActivityGovernor_AcquireWakeLeaseWithToken_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ActivityGovernor_AcquireWakeLeaseWithToken_Result data-text="ActivityGovernor_AcquireWakeLeaseWithToken_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=303)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernor_AcquireWakeLeaseWithToken_Result.response">
<td><h3 id="ActivityGovernor_AcquireWakeLeaseWithToken_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_AcquireWakeLeaseWithToken_Response'>ActivityGovernor_AcquireWakeLeaseWithToken_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_AcquireWakeLeaseWithToken_Result.err">
<td><h3 id="ActivityGovernor_AcquireWakeLeaseWithToken_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AcquireWakeLeaseError'>AcquireWakeLeaseError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_AcquireWakeLeaseWithToken_Result.framework_err">
<td><h3 id="ActivityGovernor_AcquireWakeLeaseWithToken_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ActivityGovernor_AcquireWakeLease_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_AcquireWakeLease_Result data-text="ActivityGovernor_AcquireWakeLease_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=257)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernor_AcquireWakeLease_Result.response">
<td><h3 id="ActivityGovernor_AcquireWakeLease_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_AcquireWakeLease_Response'>ActivityGovernor_AcquireWakeLease_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_AcquireWakeLease_Result.err">
<td><h3 id="ActivityGovernor_AcquireWakeLease_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AcquireWakeLeaseError'>AcquireWakeLeaseError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_AcquireWakeLease_Result.framework_err">
<td><h3 id="ActivityGovernor_AcquireWakeLease_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ActivityGovernor_GetPowerElements_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_GetPowerElements_Result data-text="ActivityGovernor_GetPowerElements_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=245)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernor_GetPowerElements_Result.response">
<td><h3 id="ActivityGovernor_GetPowerElements_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PowerElements'>PowerElements</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_GetPowerElements_Result.framework_err">
<td><h3 id="ActivityGovernor_GetPowerElements_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ActivityGovernor_RegisterSuspendBlocker_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_RegisterSuspendBlocker_Result data-text="ActivityGovernor_RegisterSuspendBlocker_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=400)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernor_RegisterSuspendBlocker_Result.response">
<td><h3 id="ActivityGovernor_RegisterSuspendBlocker_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_RegisterSuspendBlocker_Response'>ActivityGovernor_RegisterSuspendBlocker_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_RegisterSuspendBlocker_Result.err">
<td><h3 id="ActivityGovernor_RegisterSuspendBlocker_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RegisterSuspendBlockerError'>RegisterSuspendBlockerError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_RegisterSuspendBlocker_Result.framework_err">
<td><h3 id="ActivityGovernor_RegisterSuspendBlocker_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ActivityGovernor_TakeApplicationActivityLease_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_TakeApplicationActivityLease_Result data-text="ActivityGovernor_TakeApplicationActivityLease_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=367)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernor_TakeApplicationActivityLease_Result.response">
<td><h3 id="ActivityGovernor_TakeApplicationActivityLease_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_TakeApplicationActivityLease_Response'>ActivityGovernor_TakeApplicationActivityLease_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_TakeApplicationActivityLease_Result.framework_err">
<td><h3 id="ActivityGovernor_TakeApplicationActivityLease_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### BootControl_SetBootComplete_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#BootControl_SetBootComplete_Result data-text="BootControl_SetBootComplete_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=436)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BootControl_SetBootComplete_Result.response">
<td><h3 id="BootControl_SetBootComplete_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BootControl_SetBootComplete_Response'>BootControl_SetBootComplete_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BootControl_SetBootComplete_Result.framework_err">
<td><h3 id="BootControl_SetBootComplete_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CpuElementManager_AddExecutionStateDependency_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CpuElementManager_AddExecutionStateDependency_Result data-text="CpuElementManager_AddExecutionStateDependency_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=463)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CpuElementManager_AddExecutionStateDependency_Result.response">
<td><h3 id="CpuElementManager_AddExecutionStateDependency_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CpuElementManager_AddExecutionStateDependency_Response'>CpuElementManager_AddExecutionStateDependency_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CpuElementManager_AddExecutionStateDependency_Result.err">
<td><h3 id="CpuElementManager_AddExecutionStateDependency_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AddExecutionStateDependencyError'>AddExecutionStateDependencyError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CpuElementManager_AddExecutionStateDependency_Result.framework_err">
<td><h3 id="CpuElementManager_AddExecutionStateDependency_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CpuElementManager_GetCpuDependencyToken_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CpuElementManager_GetCpuDependencyToken_Result data-text="CpuElementManager_GetCpuDependencyToken_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=444)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CpuElementManager_GetCpuDependencyToken_Result.response">
<td><h3 id="CpuElementManager_GetCpuDependencyToken_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Cpu'>Cpu</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CpuElementManager_GetCpuDependencyToken_Result.framework_err">
<td><h3 id="CpuElementManager_GetCpuDependencyToken_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ExecutionStateManager_AddApplicationActivityDependency_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ExecutionStateManager_AddApplicationActivityDependency_Result data-text="ExecutionStateManager_AddApplicationActivityDependency_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=428)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ExecutionStateManager_AddApplicationActivityDependency_Result.response">
<td><h3 id="ExecutionStateManager_AddApplicationActivityDependency_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ExecutionStateManager_AddApplicationActivityDependency_Response'>ExecutionStateManager_AddApplicationActivityDependency_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ExecutionStateManager_AddApplicationActivityDependency_Result.err">
<td><h3 id="ExecutionStateManager_AddApplicationActivityDependency_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AddApplicationActivityDependencyError'>AddApplicationActivityDependencyError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ExecutionStateManager_AddApplicationActivityDependency_Result.framework_err">
<td><h3 id="ExecutionStateManager_AddApplicationActivityDependency_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ExecutionStateManager_GetExecutionStateDependencyToken_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ExecutionStateManager_GetExecutionStateDependencyToken_Result data-text="ExecutionStateManager_GetExecutionStateDependencyToken_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=412)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ExecutionStateManager_GetExecutionStateDependencyToken_Result.response">
<td><h3 id="ExecutionStateManager_GetExecutionStateDependencyToken_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ExecutionState'>ExecutionState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ExecutionStateManager_GetExecutionStateDependencyToken_Result.framework_err">
<td><h3 id="ExecutionStateManager_GetExecutionStateDependencyToken_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SuspendBlocker_AfterResume_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SuspendBlocker_AfterResume_Result data-text="SuspendBlocker_AfterResume_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=219)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SuspendBlocker_AfterResume_Result.response">
<td><h3 id="SuspendBlocker_AfterResume_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SuspendBlocker_AfterResume_Response'>SuspendBlocker_AfterResume_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SuspendBlocker_AfterResume_Result.framework_err">
<td><h3 id="SuspendBlocker_AfterResume_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SuspendBlocker_BeforeSuspend_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SuspendBlocker_BeforeSuspend_Result data-text="SuspendBlocker_BeforeSuspend_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=205)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SuspendBlocker_BeforeSuspend_Result.response">
<td><h3 id="SuspendBlocker_BeforeSuspend_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SuspendBlocker_BeforeSuspend_Response'>SuspendBlocker_BeforeSuspend_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SuspendBlocker_BeforeSuspend_Result.framework_err">
<td><h3 id="SuspendBlocker_BeforeSuspend_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SuspendController_GetLeaseCounters_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SuspendController_GetLeaseCounters_Result data-text="SuspendController_GetLeaseCounters_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=606)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SuspendController_GetLeaseCounters_Result.response">
<td><h3 id="SuspendController_GetLeaseCounters_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LeaseCounters'>LeaseCounters</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SuspendController_GetLeaseCounters_Result.err">
<td><h3 id="SuspendController_GetLeaseCounters_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SuspendControllerError'>SuspendControllerError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SuspendController_GetLeaseCounters_Result.framework_err">
<td><h3 id="SuspendController_GetLeaseCounters_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SuspendController_Suspend_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SuspendController_Suspend_Result data-text="SuspendController_Suspend_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=685)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SuspendController_Suspend_Result.response">
<td><h3 id="SuspendController_Suspend_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SuspendOutcome'>SuspendOutcome</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SuspendController_Suspend_Result.err">
<td><h3 id="SuspendController_Suspend_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SuspendControllerError'>SuspendControllerError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SuspendController_Suspend_Result.framework_err">
<td><h3 id="SuspendController_Suspend_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SuspendOutcome [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SuspendOutcome data-text="SuspendOutcome"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=565)*
<p>The outcome of a <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendController.Suspend'>SuspendController.Suspend</a>
call.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SuspendOutcome.completed">
<td><h3 id="SuspendOutcome.completed" class="add-link hide-from-toc">1</h3></td>
            <td><code>completed</code></td>
            <td>
                <code><a class='link' href='#CompletedSuspendOutcome'>CompletedSuspendOutcome</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SuspendOutcome.aborted">
<td><h3 id="SuspendOutcome.aborted" class="add-link hide-from-toc">2</h3></td>
            <td><code>aborted</code></td>
            <td>
                <code><a class='link' href='#AbortedSuspendOutcome'>AbortedSuspendOutcome</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_ELEMENT_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=68">MAX_ELEMENT_NAME_LEN</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>
</td>
        </tr>
        <tr id="MAX_SUSPEND_REASONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=512">MAX_SUSPEND_REASONS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of reasons reported by one
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#SuspendController.Suspend'>SuspendController.Suspend</a> call. If more than
<code>MAX_SUSPEND_REASONS</code> distinct lease names occur, only the oldest
<code>MAX_SUSPEND_REASONS</code> are reported and any further names are omitted.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LeaseToken">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=65">LeaseToken</a></td>
            <td>
                <code>zx/Handle</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>
</td>
        </tr>
</table>
