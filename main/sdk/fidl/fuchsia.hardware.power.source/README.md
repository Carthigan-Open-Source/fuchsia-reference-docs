<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.power.source

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Source {#Source}
*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=81)*


### GetSpec {#Source.GetSpec}

<p>Returns static hardware characteristics that do not change during operation.</p>



#### Request {#Source.GetSpec_Request}

&lt;EMPTY&gt;


#### Response {#Source.GetSpec_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Source_GetSpec_Result'>Source_GetSpec_Result</a></code>
            </td>
        </tr>
</table>

### GetStatus {#Source.GetStatus}

<p>Returns dynamic status of the source immediately.</p>



#### Request {#Source.GetStatus_Request}

&lt;EMPTY&gt;


#### Response {#Source.GetStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Source_GetStatus_Result'>Source_GetStatus_Result</a></code>
            </td>
        </tr>
</table>

### SetRole {#Source.SetRole}

<p>Set the role of this specific node.</p>
<p>Errors:</p>
<ul>
<li><code>INVALID_ARGS</code>: If the provided role is invalid.</li>
<li><code>NOT_SUPPORTED</code>: If the requested role is not supported by the hardware.</li>
<li><code>INTERNAL</code>: If an unexpected error occurred.</li>
</ul>



#### Request {#Source.SetRole_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='#Role'>Role</a></code>
            </td>
        </tr>
</table>


#### Response {#Source.SetRole_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Source_SetRole_Result'>Source_SetRole_Result</a></code>
            </td>
        </tr>
</table>

### Watch {#Source.Watch}

<p>Change notification for power source state using a "hanging-get" pattern.</p>
<p>The first call to this method returns the current hardware state immediately.
Subsequent calls block until a change occurs that matches the provided masks.</p>
<p>At most one <code>Watch</code> call may be outstanding at a time per connection.
Completing a call acknowledges that the client has received the previous update.</p>
<h3>Power Management and Suspend</h3>
<p>To prevent lost wakeups, the server (driver) must ensure that the <code>Watch</code> call
remains active (and hardware interrupts armed) while the system is suspended.</p>
<ul>
<li><strong>Interest Triggers</strong>: If a change in the <code>interest</code> mask occurs while the
system is suspended, the server MUST NOT complete the <code>Watch</code> call until
the system wakes for another reason (e.g., a <code>wake_on</code> event or external trigger).
This ensures the CPU remains asleep for non-critical updates.</li>
<li><strong>Wake-On Triggers</strong>: If a change in the <code>wake_on</code> mask occurs, the server
MUST wake the system and complete the call immediately with a <code>wake_lease</code>.</li>
</ul>
<p>As a result of this queuing behavior, if multiple changes occur while the
system is suspended, they may be merged into a single returned <code>status</code> table,
and intermediate state transitions may be lost.</p>
<ul>
<li><code>interest</code>: The client wants to be notified if any of the fields present
in this table change. If any field in <code>interest</code> changes, the method returns.</li>
<li><code>wake_on</code>: Similar to <code>interest</code>, but if a change occurs in these fields,
the server will attempt to keep the system awake using the provided <code>lease</code>
(or by returning a <code>wake_lease</code>) until the client acknowledges the update.</li>
<li><code>lease</code>: A power lease token used to coordinate handoff between the server
and client, ensuring the system does not suspend before the client can
process a critical power event.</li>
</ul>
<p>Returns:</p>
<ul>
<li><code>status</code>: The updated status table containing the fields that changed.</li>
<li><code>wake_lease</code>: An optional lease token provided if the change triggered
a <code>wake_on</code> condition and the server is maintaining system state.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>ALREADY_BOUND</code>: If the source is already being watched.</li>
</ul>



#### Request {#Source.Watch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>interest</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>wake_on</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


#### Response {#Source.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Source_Watch_Result'>Source_Watch_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Source_GetSpec_Response  {#Source_GetSpec_Response data-text="Source_GetSpec_Response"}
*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=83)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Source_GetSpec_Response.spec">
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#Spec'>Spec</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Source_GetStatus_Response  {#Source_GetStatus_Response data-text="Source_GetStatus_Response"}
*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=88)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Source_GetStatus_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Source_SetRole_Response  {#Source_SetRole_Response data-text="Source_SetRole_Response"}
*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=100)*

&lt;EMPTY&gt;

### Source_Watch_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Source_Watch_Response data-text="Source_Watch_Response"}
*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=145)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Source_Watch_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Source_Watch_Response.wake_lease">
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### Error [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=43)*
<p>General errors returned by power source protocols.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.INTERNAL">
<td><h3 id="Error.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>An unexpected error occurred within the driver or service.</p>
</td>
        </tr>
        <tr id="Error.NOT_SUPPORTED">
<td><h3 id="Error.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>2</code></td>
            <td><p>The requested operation or field is not supported by this hardware.</p>
</td>
        </tr>
        <tr id="Error.INVALID_ARGS">
<td><h3 id="Error.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>3</code></td>
            <td><p>One or more arguments provided to the method were invalid.</p>
</td>
        </tr>
        <tr id="Error.ALREADY_BOUND">
<td><h3 id="Error.ALREADY_BOUND" class="add-link hide-from-toc">ALREADY_BOUND</h3></td>
            <td><code>4</code></td>
            <td><p>Source is already being watched.</p>
</td>
        </tr>
</table>

### SourceType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SourceType data-text="SourceType"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=32)*
<p>The type of power source connected to the device.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SourceType.AC">
<td><h3 id="SourceType.AC" class="add-link hide-from-toc">AC</h3></td>
            <td><code>1</code></td>
            <td><p>Standard wall-plug or DC barrel-jack power. Typically uses the base
<a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Source'>Source</a> protocol.</p>
</td>
        </tr>
        <tr id="SourceType.BATTERY">
<td><h3 id="SourceType.BATTERY" class="add-link hide-from-toc">BATTERY</h3></td>
            <td><code>2</code></td>
            <td><p>Internal or external chemical battery. See <a class='link' href='../fuchsia.hardware.power.battery/'>fuchsia.hardware.power.battery</a>/<a class='link' href='../fuchsia.hardware.power.battery/#Battery'>Battery</a>.</p>
</td>
        </tr>
        <tr id="SourceType.USB">
<td><h3 id="SourceType.USB" class="add-link hide-from-toc">USB</h3></td>
            <td><code>3</code></td>
            <td><p>Power supplied over a USB connection. See <a class='link' href='../fuchsia.hardware.power.usb/'>fuchsia.hardware.power.usb</a>/<a class='link' href='../fuchsia.hardware.power.usb/#UsbSource'>UsbSource</a>.</p>
</td>
        </tr>
</table>


## **TABLES**

### Auto  {#Auto data-text="Auto"}


*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=17)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### Disconnected  {#Disconnected data-text="Disconnected"}


*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=9)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### SinkRole  {#SinkRole data-text="SinkRole"}


*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=11)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SinkRole.name">
<td><h3 id="SinkRole.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Name of the source it's drawing from.</p>
</td>
        </tr>
        <tr id="SinkRole.type">
<td><h3 id="SinkRole.type" class="add-link hide-from-toc">2</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#SourceType'>SourceType</a></code>
            </td>
            <td><p>What type of source it's drawing from.</p>
</td>
        </tr>
</table>

### SourceRole  {#SourceRole data-text="SourceRole"}


*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=10)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### Spec  {#Spec data-text="Spec"}


*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=55)*
<p>Static hardware characteristics of a power source.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Spec.name">
<td><h3 id="Spec.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Unique name of the source (e.g., "USB-C", "Main Battery").</p>
</td>
        </tr>
        <tr id="Spec.supported_roles">
<td><h3 id="Spec.supported_roles" class="add-link hide-from-toc">2</h3></td>
            <td><code>supported_roles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Role'>Role</a>&gt;</code>
            </td>
            <td><p>The roles this source is capable of performing.</p>
</td>
        </tr>
        <tr id="Spec.manufacturer">
<td><h3 id="Spec.manufacturer" class="add-link hide-from-toc">3</h3></td>
            <td><code>manufacturer</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the manufacturer of this hardware.</p>
</td>
        </tr>
        <tr id="Spec.model_name">
<td><h3 id="Spec.model_name" class="add-link hide-from-toc">4</h3></td>
            <td><code>model_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The model name or number assigned by the manufacturer.</p>
</td>
        </tr>
        <tr id="Spec.type">
<td><h3 id="Spec.type" class="add-link hide-from-toc">5</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#SourceType'>SourceType</a></code>
            </td>
            <td><p>The category of this power entity.</p>
</td>
        </tr>
</table>

### Status  {#Status data-text="Status"}


*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=69)*
<p>Dynamic status of a power source.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Status.present">
<td><h3 id="Status.present" class="add-link hide-from-toc">1</h3></td>
            <td><code>present</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the power entity is currently physically present.</p>
</td>
        </tr>
        <tr id="Status.voltage_uv">
<td><h3 id="Status.voltage_uv" class="add-link hide-from-toc">2</h3></td>
            <td><code>voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The voltage at the node, in microvolts.</p>
</td>
        </tr>
        <tr id="Status.current_ua">
<td><h3 id="Status.current_ua" class="add-link hide-from-toc">3</h3></td>
            <td><code>current_ua</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>The current flowing at the node, in microamps.
Positive means flowing out (if Source) or in (if Sink).</p>
</td>
        </tr>
        <tr id="Status.current_role">
<td><h3 id="Status.current_role" class="add-link hide-from-toc">4</h3></td>
            <td><code>current_role</code></td>
            <td>
                <code><a class='link' href='#Role'>Role</a></code>
            </td>
            <td><p>The role the node is currently performing.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Role [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Role data-text="Role"}
*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=20)*
<p>The role a power node plays in the system.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Role.disconnected">
<td><h3 id="Role.disconnected" class="add-link hide-from-toc">1</h3></td>
            <td><code>disconnected</code></td>
            <td>
                <code><a class='link' href='#Disconnected'>Disconnected</a></code>
            </td>
            <td><p>The node is disconnected or isolated from the power system.</p>
</td>
        </tr>
        <tr id="Role.source">
<td><h3 id="Role.source" class="add-link hide-from-toc">2</h3></td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#SourceRole'>SourceRole</a></code>
            </td>
            <td><p>The node provides energy to the common system bus.</p>
</td>
        </tr>
        <tr id="Role.sink">
<td><h3 id="Role.sink" class="add-link hide-from-toc">3</h3></td>
            <td><code>sink</code></td>
            <td>
                <code><a class='link' href='#SinkRole'>SinkRole</a></code>
            </td>
            <td><p>The node consumes or stores energy from the common bus.</p>
</td>
        </tr>
        <tr id="Role.auto">
<td><h3 id="Role.auto" class="add-link hide-from-toc">4</h3></td>
            <td><code>auto</code></td>
            <td>
                <code><a class='link' href='#Auto'>Auto</a></code>
            </td>
            <td><p>The hardware automatically decides the role based on physical detection.</p>
</td>
        </tr>
</table>

### Source_GetSpec_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Source_GetSpec_Result data-text="Source_GetSpec_Result"}
*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=83)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Source_GetSpec_Result.response">
<td><h3 id="Source_GetSpec_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Source_GetSpec_Response'>Source_GetSpec_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Source_GetSpec_Result.err">
<td><h3 id="Source_GetSpec_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Source_GetSpec_Result.framework_err">
<td><h3 id="Source_GetSpec_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Source_GetStatus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Source_GetStatus_Result data-text="Source_GetStatus_Result"}
*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=88)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Source_GetStatus_Result.response">
<td><h3 id="Source_GetStatus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Source_GetStatus_Response'>Source_GetStatus_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Source_GetStatus_Result.err">
<td><h3 id="Source_GetStatus_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Source_GetStatus_Result.framework_err">
<td><h3 id="Source_GetStatus_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Source_SetRole_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Source_SetRole_Result data-text="Source_SetRole_Result"}
*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=100)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Source_SetRole_Result.response">
<td><h3 id="Source_SetRole_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Source_SetRole_Response'>Source_SetRole_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Source_SetRole_Result.err">
<td><h3 id="Source_SetRole_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Source_SetRole_Result.framework_err">
<td><h3 id="Source_SetRole_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Source_Watch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Source_Watch_Result data-text="Source_Watch_Result"}
*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=145)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Source_Watch_Result.response">
<td><h3 id="Source_Watch_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Source_Watch_Response'>Source_Watch_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Source_Watch_Result.err">
<td><h3 id="Source_Watch_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Source_Watch_Result.framework_err">
<td><h3 id="Source_Watch_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.power.source/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=151)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="source">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.source/source.fidl;l=152">source</a></td>
            <td>
                <code>fuchsia.hardware.power.source/Source</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
