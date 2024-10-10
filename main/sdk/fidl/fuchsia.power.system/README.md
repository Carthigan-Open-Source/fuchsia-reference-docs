<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.power.system

<p>The system activity governor (SAG) is a subsystem of the power framework
that manages the execution and suspend state of the hardware platform. It
also allows observers to watch for suspend/resume transitions of the
platform.</p>
<p>Other components can create dependencies on SAG's power elements with
<a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#ElementControl'>ElementControl</a> to influence SAG's behavior
including preventing system suspension and/or changing the platform resume
latency for the next suspension.</p>
<p>The power elements that SAG creates and manages are as follows:</p>
<ul>
<li><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ExecutionState'>ExecutionState</a></li>
<li><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ExecutionResumeLatency'>ExecutionResumeLatency</a></li>
<li><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#WakeHandling'>WakeHandling</a></li>
<li><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#FullWakeHandling'>FullWakeHandling</a></li>
<li><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ApplicationActivity'>ApplicationActivity</a></li>
<li><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#Cpu'>Cpu</a></li>
</ul>
<h1>Internal Dependency Diagram</h1>
<pre><code>               +--------------------+                  +---------------------------------+
               | **ExecutionState** |                  |     **ApplicationActivity**     |
               +--------------------+                  +---------------------------------+
               |       ACTIVE       |&lt;-----------------|             ACTIVE              |
               +--------------------+                  +---------------------------------+
+--------------|     SUSPENDING     |&lt;--------+        |            INACTIVE             |
|              |                    |&lt;------+ |        +---------------------------------+
|              +--------------------+       | |
|              |      INACTIVE      |       | |        +---------------------------------+
|              +--------------------+       | |        |         **WakeHandling**        |
|                                           | |        +---------------------------------+
|                                           | +--------|             ACTIVE              |
|                                           |          +---------------------------------+
|                                           |          |            INACTIVE             |
|                                           |          +---------------------------------+
|                                           |
|    +---------------------------------+    |
|    |             **CPU**             |    |
|    +---------------------------------+    |
+---&gt;|             ACTIVE              |    |
     +---------------------------------+    |
     |            INACTIVE             |    |
     +---------------------------------+    |
                                            |          +---------------------------------+
                                            |          |       **FullWakeHandling**      |
                                            |          +---------------------------------+
                                            +----------|             ACTIVE              |
                                                       +---------------------------------+
                                                       |            INACTIVE             |
                                                       +---------------------------------+

+---------------------------------+
|   **ExecutionResumeLatency**    |
+---------------------------------+
|         SUSPEND_STATE_N         |
+---------------------------------+
|               ...               |
+---------------------------------+
|         SUSPEND_STATE_1         |
+---------------------------------+
|         SUSPEND_STATE_0         |
+---------------------------------+
</code></pre>
<h1>Usage</h1>
<p>To prevent system suspension, a component can create an assertive dependency
using the <code>assertive_dependency_token</code> from <code>ApplicationActivity</code> or
<code>WakeHandling</code>. If the dependency causes the power level of
<code>ApplicationActivity</code> and/or <code>WakeHandling</code> to be raised to
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ApplicationActivityPowerLevel.ACTIVE'>ApplicationActivityPowerLevel.ACTIVE</a> and/or
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#WakeHandlingPowerLevel.ACTIVE'>WakeHandlingPowerLevel.ACTIVE</a>, respectively, SAG
will not trigger system suspension until their power levels drop to
<code>INACTIVE</code>.</p>
<p>To change the platform resume latency, a component can create an assertive
dependency using the <code>assertive_dependency_token</code> from
<code>ExecutionResumeLatency</code>. If the dependency causes the power level of
<code>ExecutionResumeLatency</code> to be raised, SAG will request a suspend state with
an appropriate resume latency for that power level.</p>
<p>If a component is managing a power element that requires the platform to be
in a specific state, an opportunistic dependency can be created on
<code>ExecutionState</code>. When <code>ExecutionState</code> changes its power level, all
dependent power elements will power down first. Ideally, this forces the
entire system into a configuration with a lower power consumption as the
power level of <code>ExecutionState</code> decreases.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## ActivityGovernor {#ActivityGovernor}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=271)*
<p>A service for exposing events and power elements managed by the system
activity governor (SAG).</p>
<p>SAG is responsible for managing the execution state and resume-from-suspend
latency of the hardware platform. The hardware platform consists of the
components required to execute code on the device. This typically includes
the CPU, memory, operating system, and other components required for these
components to function (clock trees, power domains, etc.).</p>


### GetPowerElements {#ActivityGovernor.GetPowerElements}

<p>Gets the power elements owned by the activity governor.</p>
<p>If an error occurs while the server is registering a power element with
the power broker or an error occurs while creating a token for a power
element, then the channel to <code>ActivityGovernor</code> will be closed by the
server and no response will be returned.</p>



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

### RegisterListener {#ActivityGovernor.RegisterListener}

<p>Registers a listener for activity governor events.</p>
<p>If there is an error in registering the listener, then the given
<code>ActivityGovernorListener</code> channel will be closed before the response
is sent.</p>
<p>To unregister, close the <code>ActivityGovernorListener</code> channel.</p>



#### Request {#ActivityGovernor.RegisterListener_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernorRegisterListenerRequest'>ActivityGovernorRegisterListenerRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#ActivityGovernor.RegisterListener_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_RegisterListener_Result'>ActivityGovernor_RegisterListener_Result</a></code>
            </td>
        </tr>
</table>

### TakeApplicationActivityLease {#ActivityGovernor.TakeApplicationActivityLease}

<p>Creates a lease that blocks the system from dropping below the Application
Activity 'Active' state.</p>
<p>Note that when this lease is acquired for the first time, SAG will exit the
&quot;booting&quot; stage and begin enforcing the suspend power policy.</p>
<p>If an error occurs while creating a token for the activity lease, then the
channel to <code>ActivityGovernor</code> will be closed by the server and no
response will be returned.</p>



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

### TakeWakeLease {#ActivityGovernor.TakeWakeLease}

<p>Creates a lease that blocks suspension of the hardware platform.</p>
<p>The hardware platform will not suspend as long as a valid
<a class='link' href='#LeaseToken'>LeaseToken</a> exists.</p>
<p>If an error occurs while creating a token for the wake lease, then the
channel to <code>ActivityGovernor</code> will be closed by the server and no
response will be returned.</p>



#### Request {#ActivityGovernor.TakeWakeLease_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
        </tr>
</table>


#### Response {#ActivityGovernor.TakeWakeLease_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_TakeWakeLease_Result'>ActivityGovernor_TakeWakeLease_Result</a></code>
            </td>
        </tr>
</table>

## ActivityGovernorListener {#ActivityGovernorListener}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=239)*
<p>A listener for activity governor events.</p>


### OnResume {#ActivityGovernorListener.OnResume}

<p>Called when the activity governor detects a system resume.</p>
<p>This is only called when the wakeup reason returned by the platform
requires a full system resume.
The server is expected to respond once it has performed the operations
required to keep the system awake, if needed.</p>



#### Request {#ActivityGovernorListener.OnResume_Request}

&lt;EMPTY&gt;


#### Response {#ActivityGovernorListener.OnResume_Response}

&lt;EMPTY&gt;

### OnSuspendFail {#ActivityGovernorListener.OnSuspendFail}

<p>Called when the activity governor detects a suspend failure.</p>
<p>The server is expected to respond to this notification. The activity
governor will not attempt to suspend again until it receives the
respond.</p>



#### Request {#ActivityGovernorListener.OnSuspendFail_Request}

&lt;EMPTY&gt;


#### Response {#ActivityGovernorListener.OnSuspendFail_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernorListener_OnSuspendFail_Result'>ActivityGovernorListener_OnSuspendFail_Result</a></code>
            </td>
        </tr>
</table>

### OnSuspendStarted {#ActivityGovernorListener.OnSuspendStarted}

<p>Called before the activity governor initiates a system suspension.</p>
<p>The server is expected to respond once it has performed the operations
it needs to prepare itself for suspend, if any.</p>



#### Request {#ActivityGovernorListener.OnSuspendStarted_Request}

&lt;EMPTY&gt;


#### Response {#ActivityGovernorListener.OnSuspendStarted_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernorListener_OnSuspendStarted_Result'>ActivityGovernorListener_OnSuspendStarted_Result</a></code>
            </td>
        </tr>
</table>

## CpuElementManager {#CpuElementManager}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=339)*
<p>A service that provides access to CPU-related power elements.</p>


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


## **STRUCTS**

### ActivityGovernorListener_OnSuspendFail_Response  {#ActivityGovernorListener_OnSuspendFail_Response data-text="ActivityGovernorListener_OnSuspendFail_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=259)*

&lt;EMPTY&gt;

### ActivityGovernorListener_OnSuspendStarted_Response  {#ActivityGovernorListener_OnSuspendStarted_Response data-text="ActivityGovernorListener_OnSuspendStarted_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=252)*

&lt;EMPTY&gt;

### ActivityGovernor_RegisterListener_Response  {#ActivityGovernor_RegisterListener_Response data-text="ActivityGovernor_RegisterListener_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=334)*

&lt;EMPTY&gt;

### ActivityGovernor_TakeApplicationActivityLease_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_TakeApplicationActivityLease_Response data-text="ActivityGovernor_TakeApplicationActivityLease_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=315)*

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

### ActivityGovernor_TakeWakeLease_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_TakeWakeLease_Response data-text="ActivityGovernor_TakeWakeLease_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=296)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ActivityGovernor_TakeWakeLease_Response.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>The token that blocks hardware platform suspension.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### CpuElementManager_AddExecutionStateDependency_Response  {#CpuElementManager_AddExecutionStateDependency_Response data-text="CpuElementManager_AddExecutionStateDependency_Response"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=360)*

&lt;EMPTY&gt;


## **ENUMS**

### AddExecutionStateDependencyError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AddExecutionStateDependencyError data-text="AddExecutionStateDependencyError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=231)*
<p>Error codes for responses from <code>AddExecutionStateDependency</code> in
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#CpuElementManager'>CpuElementManager</a>.</p>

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

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=215)*
<p>Application activity power levels</p>
<p>Elements that need to keep the system from suspending should take an assertive
dependency on <code>ApplicationActivityLevel::ACTIVE</code>. When these components are
performing work, they should request a lease to ensure the system remains
active, and drop the lease when they are done.</p>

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

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=197)*
<p>CPU power levels</p>
<p>Elements should take an assertive dependency on <code>CpuLevel::ACTIVE</code>
to ensure that the element will be suspended before the CPU suspends.</p>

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

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=125)*
<p>Execution state power levels</p>
<p>Elements should take an opportunistic dependency on <code>ExecutionStateLevel::ACTIVE</code>
to ensure that the element will be suspended when the rest of the system
suspends.</p>
<p>Drivers can take an opportunistic dependency on either
<code>ExecutionStateLevel::SUSPENDING</code> or <code>ExecutionStateLevel::ACTIVE</code> and
request a persistent lease on this state to ensure that their element's
power level is always activated when the system comes out of a suspend
state.</p>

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

### FullWakeHandlingLevel [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FullWakeHandlingLevel data-text="FullWakeHandlingLevel"}
Type: <code>uint8</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=162)*
<p>Full wake handling power levels</p>
<p>Driver power elements should take an assertive dependency on
<code>FullWakeHandlingLevel::ACTIVE</code> if it expects the system to perform a full
wakeup. While the drivers are handling a wake event, they should request a
lease to pull the state to Active, and drop the release once the event is
fully handled.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FullWakeHandlingLevel.INACTIVE">
<td><h3 id="FullWakeHandlingLevel.INACTIVE" class="add-link hide-from-toc">INACTIVE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="FullWakeHandlingLevel.ACTIVE">
<td><h3 id="FullWakeHandlingLevel.ACTIVE" class="add-link hide-from-toc">ACTIVE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### WakeHandlingLevel [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WakeHandlingLevel data-text="WakeHandlingLevel"}
Type: <code>uint8</code>

*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=181)*
<p>Wake handling power levels</p>
<p>Driver power elements should take an assertive dependency on
<code>WakeHandlingLevel::ACTIVE</code> if it does NOT expect the system to
perform a full wakeup. While the drivers are handling a wake event, they
should request a lease to pull the state to Active, and drop the release
once the event is fully handled.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WakeHandlingLevel.INACTIVE">
<td><h3 id="WakeHandlingLevel.INACTIVE" class="add-link hide-from-toc">INACTIVE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="WakeHandlingLevel.ACTIVE">
<td><h3 id="WakeHandlingLevel.ACTIVE" class="add-link hide-from-toc">ACTIVE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### ActivityGovernorRegisterListenerRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernorRegisterListenerRequest data-text="ActivityGovernorRegisterListenerRequest"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=328)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernorRegisterListenerRequest.listener">
<td><h3 id="ActivityGovernorRegisterListenerRequest.listener" class="add-link hide-from-toc">1</h3></td>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#ActivityGovernorListener'>ActivityGovernorListener</a></code>
            </td>
            <td><p>The client end of the service that receives activity governor events.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### ApplicationActivity [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ApplicationActivity data-text="ApplicationActivity"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=205)*
<p>Holds tokens to the application activity power element.</p>
<p><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ApplicationActivityLevel'>ApplicationActivityLevel</a> defines the power levels supported by this power element.</p>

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


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=189)*
<p>Holds tokens to the CPU power element.</p>
<p><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#CpuLevel'>CpuLevel</a> defines the power levels supported by this power element.</p>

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


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=352)*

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

### ExecutionResumeLatency [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ExecutionResumeLatency data-text="ExecutionResumeLatency"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=142)*
<p>Holds tokens to the execution resume latency power element and its
supported resume latencies.</p>
<p>The execution resume latency power element represents the
suspension-to-resume delay that must be met by the hardware platform.</p>
<p>The execution resume latency power element's power levels are platform and
hardware dependent. The power levels supported by the power element match
the index of the resume latency in the table, i.e. The item at index 0 in
<code>resume_latencies</code> is represented by power level 0, the item at index 1 is
represented by power level 1, and so on.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ExecutionResumeLatency.opportunistic_dependency_token">
<td><h3 id="ExecutionResumeLatency.opportunistic_dependency_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>opportunistic_dependency_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#DependencyToken'>DependencyToken</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ExecutionResumeLatency.assertive_dependency_token">
<td><h3 id="ExecutionResumeLatency.assertive_dependency_token" class="add-link hide-from-toc">2</h3></td>
            <td><code>assertive_dependency_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#DependencyToken'>DependencyToken</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ExecutionResumeLatency.resume_latencies">
<td><h3 id="ExecutionResumeLatency.resume_latencies" class="add-link hide-from-toc">3</h3></td>
            <td><code>resume_latencies</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### ExecutionState [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ExecutionState data-text="ExecutionState"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=110)*
<p>Holds a token to the execution state power element.</p>
<p>Power elements intentionally cannot take assertive dependencies on this power
element. Elements that need to force the execution state to ACTIVE can use
ApplicationActivity which provides more semantic meaning to the
dependencies.</p>
<p><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ExecutionStateLevel'>ExecutionStateLevel</a> defines the power levels supported by this power element.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ExecutionState.opportunistic_dependency_token">
<td><h3 id="ExecutionState.opportunistic_dependency_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>opportunistic_dependency_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#DependencyToken'>DependencyToken</a></code>
            </td>
            <td></td>
        </tr>
</table>

### FullWakeHandling [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FullWakeHandling data-text="FullWakeHandling"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=151)*
<p>Holds tokens to the full wake handling power element.</p>
<p><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#FullWakeHandlingLevel'>FullWakeHandlingLevel</a> defines the power levels supported by this power element.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FullWakeHandling.assertive_dependency_token">
<td><h3 id="FullWakeHandling.assertive_dependency_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>assertive_dependency_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#DependencyToken'>DependencyToken</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PowerElements [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerElements data-text="PowerElements"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=221)*
<p>A collection of power elements that are managed by the activity governor.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElements.execution_state">
<td><h3 id="PowerElements.execution_state" class="add-link hide-from-toc">1</h3></td>
            <td><code>execution_state</code></td>
            <td>
                <code><a class='link' href='#ExecutionState'>ExecutionState</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElements.execution_resume_latency">
<td><h3 id="PowerElements.execution_resume_latency" class="add-link hide-from-toc">2</h3></td>
            <td><code>execution_resume_latency</code></td>
            <td>
                <code><a class='link' href='#ExecutionResumeLatency'>ExecutionResumeLatency</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElements.application_activity">
<td><h3 id="PowerElements.application_activity" class="add-link hide-from-toc">3</h3></td>
            <td><code>application_activity</code></td>
            <td>
                <code><a class='link' href='#ApplicationActivity'>ApplicationActivity</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElements.full_wake_handling">
<td><h3 id="PowerElements.full_wake_handling" class="add-link hide-from-toc">4</h3></td>
            <td><code>full_wake_handling</code></td>
            <td>
                <code><a class='link' href='#FullWakeHandling'>FullWakeHandling</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElements.wake_handling">
<td><h3 id="PowerElements.wake_handling" class="add-link hide-from-toc">5</h3></td>
            <td><code>wake_handling</code></td>
            <td>
                <code><a class='link' href='#WakeHandling'>WakeHandling</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WakeHandling [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WakeHandling data-text="WakeHandling"}


*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=170)*
<p>Holds tokens to the wake handling power element.</p>
<p><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#WakeHandlingLevel'>WakeHandlingLevel</a> defines the power levels supported by this power element.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WakeHandling.assertive_dependency_token">
<td><h3 id="WakeHandling.assertive_dependency_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>assertive_dependency_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#DependencyToken'>DependencyToken</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### ActivityGovernorListener_OnSuspendFail_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ActivityGovernorListener_OnSuspendFail_Result data-text="ActivityGovernorListener_OnSuspendFail_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=259)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernorListener_OnSuspendFail_Result.response">
<td><h3 id="ActivityGovernorListener_OnSuspendFail_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernorListener_OnSuspendFail_Response'>ActivityGovernorListener_OnSuspendFail_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernorListener_OnSuspendFail_Result.framework_err">
<td><h3 id="ActivityGovernorListener_OnSuspendFail_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ActivityGovernorListener_OnSuspendStarted_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ActivityGovernorListener_OnSuspendStarted_Result data-text="ActivityGovernorListener_OnSuspendStarted_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=252)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernorListener_OnSuspendStarted_Result.response">
<td><h3 id="ActivityGovernorListener_OnSuspendStarted_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernorListener_OnSuspendStarted_Response'>ActivityGovernorListener_OnSuspendStarted_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernorListener_OnSuspendStarted_Result.framework_err">
<td><h3 id="ActivityGovernorListener_OnSuspendStarted_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ActivityGovernor_GetPowerElements_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_GetPowerElements_Result data-text="ActivityGovernor_GetPowerElements_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=281)*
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

### ActivityGovernor_RegisterListener_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ActivityGovernor_RegisterListener_Result data-text="ActivityGovernor_RegisterListener_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=334)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernor_RegisterListener_Result.response">
<td><h3 id="ActivityGovernor_RegisterListener_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_RegisterListener_Response'>ActivityGovernor_RegisterListener_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_RegisterListener_Result.framework_err">
<td><h3 id="ActivityGovernor_RegisterListener_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ActivityGovernor_TakeApplicationActivityLease_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_TakeApplicationActivityLease_Result data-text="ActivityGovernor_TakeApplicationActivityLease_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=315)*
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

### ActivityGovernor_TakeWakeLease_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ActivityGovernor_TakeWakeLease_Result data-text="ActivityGovernor_TakeWakeLease_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=296)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ActivityGovernor_TakeWakeLease_Result.response">
<td><h3 id="ActivityGovernor_TakeWakeLease_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ActivityGovernor_TakeWakeLease_Response'>ActivityGovernor_TakeWakeLease_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ActivityGovernor_TakeWakeLease_Result.framework_err">
<td><h3 id="ActivityGovernor_TakeWakeLease_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CpuElementManager_AddExecutionStateDependency_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CpuElementManager_AddExecutionStateDependency_Result data-text="CpuElementManager_AddExecutionStateDependency_Result"}
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=360)*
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
*Defined in [fuchsia.power.system/system.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=341)*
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




## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LeaseToken">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.system/system.fidl;l=100">LeaseToken</a></td>
            <td>
                <code>zx/Handle</code></td>
            <td></td>
        </tr>
</table>
