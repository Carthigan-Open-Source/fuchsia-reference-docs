<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.power.system

<p>The system activity governor (SAG) is a subsystem of the power framework
that manages the execution and suspend state of the hardware platform. It
also allows observers to watch for suspend/resume transitions of the
platform.</p>
<p>Other components can create dependencies on SAG's power elements with
<a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#ElementControl'>ElementControl</a> to influence SAG's behavior
including preventing system suspension.</p>
<p>The power elements that SAG creates and manages are as follows:</p>
<ul>
<li><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ExecutionState'>ExecutionState</a></li>
<li><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ApplicationActivity'>ApplicationActivity</a></li>
<li><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#Cpu'>Cpu</a></li>
</ul>
<h1>Internal Dependency Diagram</h1>
<pre><code>               +--------------------+                  +---------------------------------+
               | &#42;&#42;ExecutionState&#42;&#42; |                  |     &#42;&#42;ApplicationActivity&#42;&#42;     |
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
|    |             &#42;&#42;CPU&#42;&#42;             |
|    +---------------------------------+
+---&gt;|             ACTIVE              |
     +---------------------------------+
     |            INACTIVE             |
     +---------------------------------+
</code></pre>
<h1>Usage</h1>
<p>To prevent system suspension, a component can create an assertive dependency
using the <code>assertive_dependency_token</code> from <code>ApplicationActivity</code>. If the
dependency causes the power level of <code>ApplicationActivity</code> to be raised to
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ApplicationActivityPowerLevel.ACTIVE'>ApplicationActivityPowerLevel.ACTIVE</a>, SAG will not
trigger system suspension until their power levels drop to <code>INACTIVE</code>.</p>
<p>Alternatively, components can call <a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ActivityGovernor.AcquireWakeLease'>ActivityGovernor.AcquireWakeLease</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>


## **PROTOCOLS**

## ActivityGovernor {#ActivityGovernor}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=222)*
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
<p>If an error occurs while the server is registering a power element with
the power broker or an error occurs while creating a token for a power
element, then the channel to <code>ActivityGovernor</code> will be closed by the
server and no response will be returned.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=421)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=430)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=397)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=173)*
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


## **STRUCTS**

### ActivityGovernor_AcquireUnmonitoredWakeLease_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_AcquireUnmonitoredWakeLease_Response data-text="ActivityGovernor_AcquireUnmonitoredWakeLease_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=266)*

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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=336)*

&lt;EMPTY&gt;

### ActivityGovernor_AcquireWakeLeaseWithToken_Response  {#ActivityGovernor_AcquireWakeLeaseWithToken_Response data-text="ActivityGovernor_AcquireWakeLeaseWithToken_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=291)*

&lt;EMPTY&gt;

### ActivityGovernor_AcquireWakeLease_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_AcquireWakeLease_Response data-text="ActivityGovernor_AcquireWakeLease_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=245)*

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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=388)*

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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=355)*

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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=424)*

&lt;EMPTY&gt;

### CpuElementManager_AddExecutionStateDependency_Response  {#CpuElementManager_AddExecutionStateDependency_Response data-text="CpuElementManager_AddExecutionStateDependency_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=451)*

&lt;EMPTY&gt;

### ExecutionStateManager_AddApplicationActivityDependency_Response  {#ExecutionStateManager_AddApplicationActivityDependency_Response data-text="ExecutionStateManager_AddApplicationActivityDependency_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=416)*

&lt;EMPTY&gt;

### SuspendBlocker_AfterResume_Response  {#SuspendBlocker_AfterResume_Response data-text="SuspendBlocker_AfterResume_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=209)*

&lt;EMPTY&gt;

### SuspendBlocker_BeforeSuspend_Response  {#SuspendBlocker_BeforeSuspend_Response data-text="SuspendBlocker_BeforeSuspend_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=195)*

&lt;EMPTY&gt;


## **ENUMS**

### AcquireWakeLeaseError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AcquireWakeLeaseError data-text="AcquireWakeLeaseError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=66)*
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

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=151)*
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

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=141)*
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

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=127)*
<p>Application activity power levels</p>
<p>Elements that need to keep the system from suspending should take an assertive
dependency on <code>ApplicationActivityLevel::ACTIVE</code>. When these components are
performing work, they should request a lease to ensure the system remains
active, and drop the lease when they are done.</p>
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

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=107)*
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

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=82)*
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

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=163)*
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


## **TABLES**

### ActivityGovernorAcquireWakeLease2Request [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernorAcquireWakeLease2Request data-text="ActivityGovernorAcquireWakeLease2Request"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=306)*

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


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=377)*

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

### ApplicationActivity [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ApplicationActivity data-text="ApplicationActivity"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=116)*
<p>Holds tokens to the application activity power element.</p>
<p><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ApplicationActivityLevel'>ApplicationActivityLevel</a> defines the power levels supported by this power element.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ApplicationActivity.assertive_dependency_token">
<td><h3 id="ApplicationActivity.assertive_dependency_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>assertive_dependency_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#DependencyToken'>DependencyToken</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Cpu [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Cpu data-text="Cpu"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=92)*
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


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=443)*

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


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=98)*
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


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=409)*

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

### PowerElements [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerElements data-text="PowerElements"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=134)*
<p>A collection of power elements that are managed by the activity governor.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElements.application_activity">
<td><h3 id="PowerElements.application_activity" class="add-link hide-from-toc">3</h3></td>
            <td><code>application_activity</code></td>
            <td>
                <code><a class='link' href='#ApplicationActivity'>ApplicationActivity</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### ActivityGovernor_AcquireUnmonitoredWakeLease_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_AcquireUnmonitoredWakeLease_Result data-text="ActivityGovernor_AcquireUnmonitoredWakeLease_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=266)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=336)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=291)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=245)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=233)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=388)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=355)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=424)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=451)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=432)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=416)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=400)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=209)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=195)*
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



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_ELEMENT_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=62">MAX_ELEMENT_NAME_LEN</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LeaseToken">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=59">LeaseToken</a></td>
            <td>
                <code>zx/Handle</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>
</td>
        </tr>
</table>
