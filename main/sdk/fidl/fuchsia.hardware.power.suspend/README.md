<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.power.suspend

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Suspender {#Suspender}
*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=45)*


### ForceLowestPowerMode {#Suspender.ForceLowestPowerMode}

<p>Forcibly puts the system into its lowest power mode.
TODO(b/454722784): Consider removing this in the future.</p>



#### Request {#Suspender.ForceLowestPowerMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SuspenderForceLowestPowerModeRequest'>SuspenderForceLowestPowerModeRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Suspender.ForceLowestPowerMode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Suspender_ForceLowestPowerMode_Result'>Suspender_ForceLowestPowerMode_Result</a></code>
            </td>
        </tr>
</table>

### GetSuspendStates {#Suspender.GetSuspendStates}

<p>Returns a list of <a class='link' href='../fuchsia.hardware.power.suspend/'>fuchsia.hardware.power.suspend</a>/<a class='link' href='../fuchsia.hardware.power.suspend/#SuspendState'>SuspendState</a> supported.
by the system. The system must return at least 1 suspend state which
corresponds to the &quot;suspend-to-idle&quot; state but may return up to
<a class='link' href='../fuchsia.hardware.power.suspend/'>fuchsia.hardware.power.suspend</a>/<a class='link' href='../fuchsia.hardware.power.suspend/#MAX_SUSPEND_STATES'>MAX_SUSPEND_STATES</a> states.
The suspend states must be ordered in order of decreasing
<code>resume_latency</code> (and thereby increasing power consumption).
A particular build of the system must always return the same set of
suspend states.</p>



#### Request {#Suspender.GetSuspendStates_Request}

&lt;EMPTY&gt;


#### Response {#Suspender.GetSuspendStates_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Suspender_GetSuspendStates_Result'>Suspender_GetSuspendStates_Result</a></code>
            </td>
        </tr>
</table>

### Suspend {#Suspender.Suspend}

<p>Instruct the system to suspend.
This call may return a ZX_ERR_&#42; if the system was unable to suspend.
If the call succeeds, it will not return until the system has resumed.
Being interrupted while suspending and resuming before fully suspending
is not an error however <code>suspend_duration</code> must be None if the suspend
was interrupted.</p>



#### Request {#Suspender.Suspend_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SuspenderSuspendRequest'>SuspenderSuspendRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Suspender.Suspend_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Suspender_Suspend_Result'>Suspender_Suspend_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Suspender_ForceLowestPowerMode_Response  {#Suspender_ForceLowestPowerMode_Response data-text="Suspender_ForceLowestPowerMode_Response"}
*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=89)*

&lt;EMPTY&gt;


## **ENUMS**

### WakeVectorType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WakeVectorType data-text="WakeVectorType"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=13)*
<p>Specifies the interpretation of <code>WakeReason.wake_vectors</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WakeVectorType.KOID">
<td><h3 id="WakeVectorType.KOID" class="add-link hide-from-toc">KOID</h3></td>
            <td><code>1</code></td>
            <td><p>Each element of <code>WakeReason.wake_vectors</code> is a koid.</p>
</td>
        </tr>
</table>


## **TABLES**

### SuspendState  {#SuspendState data-text="SuspendState"}


*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=18)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SuspendState.resume_latency">
<td><h3 id="SuspendState.resume_latency" class="add-link hide-from-toc">1</h3></td>
            <td><code>resume_latency</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The amount of time taken for the system to resume from this
suspend state.</p>
</td>
        </tr>
</table>

### SuspenderForceLowestPowerModeRequest  {#SuspenderForceLowestPowerModeRequest data-text="SuspenderForceLowestPowerModeRequest"}


*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=87)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SuspenderForceLowestPowerModeRequest.enable">
<td><h3 id="SuspenderForceLowestPowerModeRequest.enable" class="add-link hide-from-toc">1</h3></td>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### SuspenderSuspendRequest  {#SuspenderSuspendRequest data-text="SuspenderSuspendRequest"}


*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=64)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SuspenderSuspendRequest.state_index">
<td><h3 id="SuspenderSuspendRequest.state_index" class="add-link hide-from-toc">1</h3></td>
            <td><code>state_index</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>This index corresponds to an entry in the vector returned by
GetSuspendStates. Returns ZX_ERR_OUT_OF_RANGE if <code>state_index</code> is
greater than the number of supported suspend states. Returns
ZX_ERR_INVALID_ARGS if this field is unset.</p>
</td>
        </tr>
</table>

### Suspender_GetSuspendStates_Response  {#Suspender_GetSuspendStates_Response data-text="Suspender_GetSuspendStates_Response"}


*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=54)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Suspender_GetSuspendStates_Response.suspend_states">
<td><h3 id="Suspender_GetSuspendStates_Response.suspend_states" class="add-link hide-from-toc">1</h3></td>
            <td><code>suspend_states</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SuspendState'>SuspendState</a>&gt;:256</code>
            </td>
            <td></td>
        </tr>
</table>

### Suspender_Suspend_Response  {#Suspender_Suspend_Response data-text="Suspender_Suspend_Response"}


*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=70)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Suspender_Suspend_Response.reason">
<td><h3 id="Suspender_Suspend_Response.reason" class="add-link hide-from-toc">1</h3></td>
            <td><code>reason</code></td>
            <td>
                <code><a class='link' href='#WakeReason'>WakeReason</a></code>
            </td>
            <td><p>The <code>WakeReason</code> that caused the system to resume.</p>
<p>See type <code>WakeReason</code> above for more details about wake reasons.</p>
</td>
        </tr>
        <tr id="Suspender_Suspend_Response.suspend_duration">
<td><h3 id="Suspender_Suspend_Response.suspend_duration" class="add-link hide-from-toc">2</h3></td>
            <td><code>suspend_duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The amount of time the system spent suspended. If the system is
interrupted during suspend this field is unset.</p>
</td>
        </tr>
        <tr id="Suspender_Suspend_Response.suspend_overhead">
<td><h3 id="Suspender_Suspend_Response.suspend_overhead" class="add-link hide-from-toc">3</h3></td>
            <td><code>suspend_overhead</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The amount of time it took for the system to suspend and resume not
including the duration that the system was suspended.</p>
</td>
        </tr>
</table>

### WakeReason  {#WakeReason data-text="WakeReason"}


*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=24)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WakeReason.wake_vectors">
<td><h3 id="WakeReason.wake_vectors" class="add-link hide-from-toc">1</h3></td>
            <td><code>wake_vectors</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td><p>A list of platform defined integers, each of which corresponds to
a physical interrupt vector on the system. The simplest such mapping
would be to map each interrupt number to a wake vector.</p>
<p>The interpretation of this list of numbers is encoded by
<code>wake_vectors_type</code>.</p>
</td>
        </tr>
        <tr id="WakeReason.soft_wake_vectors">
<td><h3 id="WakeReason.soft_wake_vectors" class="add-link hide-from-toc">2</h3></td>
            <td><code>soft_wake_vectors</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td><p>A list of platform defined integers, each of which corresponds to
a wake vector that is <em>not</em> backed by a hardware interrupt.</p>
</td>
        </tr>
        <tr id="WakeReason.wake_vectors_type">
<td><h3 id="WakeReason.wake_vectors_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>wake_vectors_type</code></td>
            <td>
                <code><a class='link' href='#WakeVectorType'>WakeVectorType</a></code>
            </td>
            <td><p>If set, clarifies the interpretation of <code>wake_vectors</code>.</p>
</td>
        </tr>
        <tr id="WakeReason.wake_vectors_overflow">
<td><h3 id="WakeReason.wake_vectors_overflow" class="add-link hide-from-toc">4</h3></td>
            <td><code>wake_vectors_overflow</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, we reported fewer than the actual number of wake
vectors.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Suspender_ForceLowestPowerMode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Suspender_ForceLowestPowerMode_Result data-text="Suspender_ForceLowestPowerMode_Result"}
*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=89)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Suspender_ForceLowestPowerMode_Result.response">
<td><h3 id="Suspender_ForceLowestPowerMode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Suspender_ForceLowestPowerMode_Response'>Suspender_ForceLowestPowerMode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Suspender_ForceLowestPowerMode_Result.err">
<td><h3 id="Suspender_ForceLowestPowerMode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Suspender_ForceLowestPowerMode_Result.framework_err">
<td><h3 id="Suspender_ForceLowestPowerMode_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Suspender_GetSuspendStates_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Suspender_GetSuspendStates_Result data-text="Suspender_GetSuspendStates_Result"}
*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=54)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Suspender_GetSuspendStates_Result.response">
<td><h3 id="Suspender_GetSuspendStates_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Suspender_GetSuspendStates_Response'>Suspender_GetSuspendStates_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Suspender_GetSuspendStates_Result.err">
<td><h3 id="Suspender_GetSuspendStates_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Suspender_GetSuspendStates_Result.framework_err">
<td><h3 id="Suspender_GetSuspendStates_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Suspender_Suspend_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Suspender_Suspend_Result data-text="Suspender_Suspend_Result"}
*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=70)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Suspender_Suspend_Result.response">
<td><h3 id="Suspender_Suspend_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Suspender_Suspend_Response'>Suspender_Suspend_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Suspender_Suspend_Result.err">
<td><h3 id="Suspender_Suspend_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Suspender_Suspend_Result.framework_err">
<td><h3 id="Suspender_Suspend_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="MAX_SUSPEND_STATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=10">MAX_SUSPEND_STATES</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of suspend states supported by the system.</p>
</td>
        </tr>
</table>

## **SERVICES**

### SuspendService {#SuspendService data-text="SuspendService"}

*Defined in [fuchsia.hardware.power.suspend/suspend.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=92)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="suspender">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.suspend/suspend.fidl;l=93">suspender</a></td>
            <td>
                <code>fuchsia.hardware.power.suspend/Suspender</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
