<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.power.battery

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Battery {#Battery}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=203)*
<p>Diagnostic and telemetry interface for battery hardware.</p>
<p>This is a read-only protocol that supports multiple concurrent clients.</p>


### ConfigureWatch {#Battery.ConfigureWatch}

<p>Configures the fields of interest and wake triggers for this client connection.</p>
<p>The driver filters the requested masks against hardware capabilities and returns the
effective configuration in <code>effective_options</code>.</p>
<ul>
<li><strong>Partially supported options</strong>: If some requested fields are supported and others are not
(e.g., requesting passive fields like <code>voltage_uv</code> or <code>current_ua</code> that do not support
active interrupt notifications), the driver enables the supported fields and returns the
active subset in <code>effective_options</code>. The call succeeds (<code>Ok</code>).</li>
<li><strong>Fully unsupported options</strong>: If non-empty masks were specified but NONE of the requested
fields are supported, the driver returns <code>NOT_SUPPORTED</code>.</li>
</ul>
<p>If <code>ConfigureWatch</code> is never called, <code>Watch</code> defaults to returning on ANY supported field
change. The driver aggregates constraints across all clients to determine hardware reporting
rates.</p>
<p><code>ConfigureWatch</code> may be called at any time, including while a <code>Watch</code> is pending. The new
masks take effect immediately and apply to that pending call. Change detection continues to
compare against the status last delivered on this connection, so a field that changed
before the reconfiguration can still resolve the pending <code>Watch</code>.</p>
<p>Parameters:</p>
<ul>
<li><code>options</code>: Requested watch options. Both <code>interest</code> and <code>wake_on</code> are optional.</li>
</ul>
<p>Returns:</p>
<ul>
<li><code>effective_options</code>: The subset of requested options supported and enabled by the driver.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>NOT_SUPPORTED</code>: Non-empty options were requested, but none of the requested interest/wake
fields or periodic sampling are supported by the driver.</li>
</ul>
<p>On error the connection's configuration is left unchanged; a failed call never partially
applies.</p>



#### Request {#Battery.ConfigureWatch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#WatchOptions'>WatchOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Battery.ConfigureWatch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Battery_ConfigureWatch_Result'>Battery_ConfigureWatch_Result</a></code>
            </td>
        </tr>
</table>

### GetSpec {#Battery.GetSpec}

<p>Retrieves the static specification of the battery.</p>
<p>Returns:</p>
<ul>
<li><code>spec</code>: Static hardware characteristics and driver capabilities of the battery.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>NOT_SUPPORTED</code>: Hardware does not supply a static specification.</li>
<li><code>IO</code>: Communication failure with the fuel gauge hardware (e.g. I2C transfer failure).</li>
<li><code>INTERNAL</code>: Internal driver error.</li>
</ul>



#### Request {#Battery.GetSpec_Request}

&lt;EMPTY&gt;


#### Response {#Battery.GetSpec_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Battery_GetSpec_Result'>Battery_GetSpec_Result</a></code>
            </td>
        </tr>
</table>

### GetStatus {#Battery.GetStatus}

<p>Retrieves an instantaneous snapshot of the battery status.</p>
<p>Returns:</p>
<ul>
<li><code>status</code>: Complete current telemetry snapshot of battery metrics.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>IO</code>: Communication failure with the fuel gauge hardware (e.g. I2C transfer failure).</li>
<li><code>INTERNAL</code>: Internal driver error.</li>
</ul>



#### Request {#Battery.GetStatus_Request}

&lt;EMPTY&gt;


#### Response {#Battery.GetStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Battery_GetStatus_Result'>Battery_GetStatus_Result</a></code>
            </td>
        </tr>
</table>

### Watch {#Battery.Watch}

<p>Change notification for battery state using a hanging-get pattern.</p>
<p>The first call returns the full current hardware state immediately. Subsequent calls block
until a state change matches the masks in <a class='link' href='#ConfigureWatch'>ConfigureWatch</a> or the interval in
<code>max_interval</code> has elapsed. Each return contains a complete telemetry snapshot of all
current battery fields, not a sparse delta.</p>
<p>At most one <code>Watch</code> call may be outstanding per connection; concurrent calls fail with
<code>ALREADY_WATCHING</code>.</p>
<p>Parameters:</p>
<ul>
<li><code>lease</code>: An optional power lease token that keeps the system awake while the server
processes the call. If the call is answered immediately, as the first call always is, the
server hands it back as <code>wake_lease</code> unless it returns a wake lease of its own. If the
call is parked, the server drops it.</li>
</ul>
<p>Returns:</p>
<ul>
<li><code>status</code>: Complete current telemetry snapshot of the battery.</li>
<li><code>wake_lease</code>: An optional lease token that the client should hold while it handles
<code>status</code>: the client's <code>lease</code> handed back on an immediate reply, or a wake lease provided
if the change triggered a <code>wake_on</code> condition or a <code>max_interval</code> sample woke the system
for a client that set <code>wake_on_max_interval</code>. Omitted otherwise.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>ALREADY_WATCHING</code>: A <code>Watch</code> call is already pending on this connection.</li>
<li><code>IO</code>: Communication failure with the fuel gauge hardware (e.g. I2C transfer failure).</li>
<li><code>INTERNAL</code>: Internal driver error.</li>
</ul>



#### Request {#Battery.Watch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


#### Response {#Battery.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Battery_Watch_Result'>Battery_Watch_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Battery_ConfigureWatch_Response  {#Battery_ConfigureWatch_Response data-text="Battery_ConfigureWatch_Response"}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=264)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Battery_ConfigureWatch_Response.effective_options">
            <td><code>effective_options</code></td>
            <td>
                <code><a class='link' href='#WatchOptions'>WatchOptions</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Battery_GetSpec_Response  {#Battery_GetSpec_Response data-text="Battery_GetSpec_Response"}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=213)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Battery_GetSpec_Response.spec">
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#Spec'>Spec</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Battery_GetStatus_Response  {#Battery_GetStatus_Response data-text="Battery_GetStatus_Response"}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=225)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Battery_GetStatus_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Battery_Watch_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Battery_Watch_Response data-text="Battery_Watch_Response"}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=297)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Battery_Watch_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Battery_Watch_Response.wake_lease">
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

*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=11)*
<p>Errors returned by the battery protocol.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.INTERNAL">
<td><h3 id="Error.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>An unexpected error occurred within the driver.</p>
</td>
        </tr>
        <tr id="Error.NOT_SUPPORTED">
<td><h3 id="Error.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>2</code></td>
            <td><p>The requested operation, field, or mode is not supported by this hardware.</p>
</td>
        </tr>
        <tr id="Error.INVALID_ARGS">
<td><h3 id="Error.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>3</code></td>
            <td><p>One or more arguments provided to the method were invalid, or a requested value lies
outside the range the hardware can program.</p>
</td>
        </tr>
        <tr id="Error.IO">
<td><h3 id="Error.IO" class="add-link hide-from-toc">IO</h3></td>
            <td><code>4</code></td>
            <td><p>Communication with the battery hardware failed (e.g. a bus transfer error).</p>
</td>
        </tr>
        <tr id="Error.ALREADY_WATCHING">
<td><h3 id="Error.ALREADY_WATCHING" class="add-link hide-from-toc">ALREADY_WATCHING</h3></td>
            <td><code>5</code></td>
            <td><p>A <code>Watch</code> call is already pending on this connection.</p>
</td>
        </tr>
</table>

### HealthStatus [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HealthStatus data-text="HealthStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=33)*
<p>Battery health and safety status, including JEITA temperature regions and fault conditions.</p>
<p>Each value describes whether the pack may be charged and whether it can still supply power to
the system. Unless a value states otherwise, the battery can still supply power.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HealthStatus.GOOD">
<td><h3 id="HealthStatus.GOOD" class="add-link hide-from-toc">GOOD</h3></td>
            <td><code>1</code></td>
            <td><p>Normal operating temperature and healthy battery condition.
Both charging and discharging are permitted.</p>
</td>
        </tr>
        <tr id="HealthStatus.COLD">
<td><h3 id="HealthStatus.COLD" class="add-link hide-from-toc">COLD</h3></td>
            <td><code>2</code></td>
            <td><p>Battery temperature is below safe charging threshold (charging prohibited).
The battery can still supply power, though available capacity and peak current are
typically reduced.</p>
</td>
        </tr>
        <tr id="HealthStatus.COOL">
<td><h3 id="HealthStatus.COOL" class="add-link hide-from-toc">COOL</h3></td>
            <td><code>3</code></td>
            <td><p>Battery temperature is low (charging current or voltage may be restricted).
The battery can still supply power.</p>
</td>
        </tr>
        <tr id="HealthStatus.WARM">
<td><h3 id="HealthStatus.WARM" class="add-link hide-from-toc">WARM</h3></td>
            <td><code>4</code></td>
            <td><p>Battery temperature is elevated (charging current or voltage may be restricted).
The battery can still supply power.</p>
</td>
        </tr>
        <tr id="HealthStatus.HOT">
<td><h3 id="HealthStatus.HOT" class="add-link hide-from-toc">HOT</h3></td>
            <td><code>5</code></td>
            <td><p>Battery temperature exceeded safety threshold (charging prohibited).
The battery can usually still supply power, but hardware protection may open the discharge
path if the temperature continues to rise.</p>
</td>
        </tr>
        <tr id="HealthStatus.DEAD">
<td><h3 id="HealthStatus.DEAD" class="add-link hide-from-toc">DEAD</h3></td>
            <td><code>6</code></td>
            <td><p>Battery pack voltage is below operating threshold or cell is dead.
The battery cannot supply usable power to the system.</p>
</td>
        </tr>
        <tr id="HealthStatus.OVER_VOLTAGE">
<td><h3 id="HealthStatus.OVER_VOLTAGE" class="add-link hide-from-toc">OVER_VOLTAGE</h3></td>
            <td><code>7</code></td>
            <td><p>Battery voltage exceeded hardware safety limit (charging prohibited).
The battery can still supply power; discharging is the expected recovery path.</p>
</td>
        </tr>
        <tr id="HealthStatus.UNSPECIFIED_FAILURE">
<td><h3 id="HealthStatus.UNSPECIFIED_FAILURE" class="add-link hide-from-toc">UNSPECIFIED_FAILURE</h3></td>
            <td><code>8</code></td>
            <td><p>Unspecified hardware or fuel gauge safety fault.
Whether the pack may be charged, or can supply power at all, is indeterminate.</p>
</td>
        </tr>
</table>


## **TABLES**

### Spec  {#Spec data-text="Spec"}


*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=112)*
<p>Static hardware characteristics and driver capabilities.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Spec.design_capacity_uah">
<td><h3 id="Spec.design_capacity_uah" class="add-link hide-from-toc">1</h3></td>
            <td><code>design_capacity_uah</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional. Design capacity in microamp-hours.
Omitted if unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Spec.design_voltage_uv">
<td><h3 id="Spec.design_voltage_uv" class="add-link hide-from-toc">2</h3></td>
            <td><code>design_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional. Nominal design voltage in microvolts.
Omitted if unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Spec.chemistry">
<td><h3 id="Spec.chemistry" class="add-link hide-from-toc">3</h3></td>
            <td><code>chemistry</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Optional. Informational battery chemistry description (e.g. "Li-ion", "LiFePO4", "NiMH").
Omitted if unknown or unprogrammed in hardware.</p>
</td>
        </tr>
        <tr id="Spec.model">
<td><h3 id="Spec.model" class="add-link hide-from-toc">4</h3></td>
            <td><code>model</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Optional. Informational battery model string or manufacturer part number.
Omitted if unknown or unprogrammed in hardware.</p>
</td>
        </tr>
        <tr id="Spec.supported_options">
<td><h3 id="Spec.supported_options" class="add-link hide-from-toc">5</h3></td>
            <td><code>supported_options</code></td>
            <td>
                <code><a class='link' href='#WatchOptions'>WatchOptions</a></code>
            </td>
            <td><p>Required. The interest and wake options supported by this driver/hardware.</p>
<p>Drivers must populate this table so clients know which fields support active change
notifications. If omitted by the driver, clients should assume no active interrupt watching
is supported.</p>
<ul>
<li><code>supported_options.interest</code>: Telemetry fields that can actively trigger hanging-get watch
notifications on change. Fields omitted are passive measurements that do not generate
hardware interrupts; their freshest values are returned during active state changes or via
<a class='link' href='#Battery.GetStatus'>Battery.GetStatus</a>.</li>
<li><code>supported_options.wake_on</code>: Telemetry fields capable of actively waking the system from
suspend via hardware interrupt lines etc.</li>
<li><code>supported_options.max_interval</code>: Present if the server supports periodic sampling; its
value is the shortest interval the server will honor.</li>
<li><code>supported_options.wake_on_max_interval</code>: True if the server can wake the system from
suspend to take a <code>max_interval</code> sample.</li>
</ul>
</td>
        </tr>
</table>

### Status  {#Status data-text="Status"}


*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=157)*
<p>Primary telemetry snapshot from the battery fuel gauge.</p>
<p>All fields are optional. Each returned <code>Status</code> represents a complete snapshot, not a sparse
delta; fields omitted by the driver indicate that the metric is unsupported by the hardware fuel
gauge or currently unavailable/indeterminate.</p>
<p>NOTE: Some fields (e.g. instantaneous <code>voltage_uv</code> and <code>current_ua</code>) may be passive measurements
that do not generate hardware interrupts on change. Refer to <a class='link' href='#Spec.supported_options'>Spec.supported_options</a> for the
options that can actively trigger change notifications.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Status.present">
<td><h3 id="Status.present" class="add-link hide-from-toc">1</h3></td>
            <td><code>present</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the battery pack is physically present and connected.
If false, the battery is detached/missing. Omitted if presence is indeterminate.</p>
</td>
        </tr>
        <tr id="Status.voltage_uv">
<td><h3 id="Status.voltage_uv" class="add-link hide-from-toc">2</h3></td>
            <td><code>voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Present terminal voltage in microvolts.
Omitted if unsupported by hardware or unavailable.</p>
</td>
        </tr>
        <tr id="Status.current_ua">
<td><h3 id="Status.current_ua" class="add-link hide-from-toc">3</h3></td>
            <td><code>current_ua</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Present current in microamps: positive (+) for charging, negative (-) for discharging.
Omitted if unsupported by hardware or unavailable.</p>
</td>
        </tr>
        <tr id="Status.level_percent">
<td><h3 id="Status.level_percent" class="add-link hide-from-toc">4</h3></td>
            <td><code>level_percent</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>State of charge percentage in the range [0.0, 100.0].
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.temp_celsius">
<td><h3 id="Status.temp_celsius" class="add-link hide-from-toc">5</h3></td>
            <td><code>temp_celsius</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Internal battery temperature in Celsius.
Omitted if temperature sensing is unsupported or unavailable.</p>
</td>
        </tr>
        <tr id="Status.remaining_capacity_uah">
<td><h3 id="Status.remaining_capacity_uah" class="add-link hide-from-toc">6</h3></td>
            <td><code>remaining_capacity_uah</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Estimated remaining usable capacity in microamp-hours.
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.full_charge_capacity_uah">
<td><h3 id="Status.full_charge_capacity_uah" class="add-link hide-from-toc">7</h3></td>
            <td><code>full_charge_capacity_uah</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Estimated full charge capacity in microamp-hours, reflecting pack aging.
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.health">
<td><h3 id="Status.health" class="add-link hide-from-toc">8</h3></td>
            <td><code>health</code></td>
            <td>
                <code><a class='link' href='#HealthStatus'>HealthStatus</a></code>
            </td>
            <td><p>Health condition or safety trip status.
Omitted if health diagnostics are unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.cycle_count">
<td><h3 id="Status.cycle_count" class="add-link hide-from-toc">9</h3></td>
            <td><code>cycle_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Total charge-discharge cycle count.
Omitted if cycle tracking is unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.time_remaining">
<td><h3 id="Status.time_remaining" class="add-link hide-from-toc">10</h3></td>
            <td><code>time_remaining</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Estimated duration remaining until fully empty (discharging) or fully charged (charging).
Omitted if indeterminate, unsupported, or if the battery is idle.</p>
</td>
        </tr>
</table>

### WatchOptions  {#WatchOptions data-text="WatchOptions"}


*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=78)*
<p>Configuration options for battery state watching.</p>
<p><code>interest</code> and <code>wake_on</code> are optional masks: the actual field values within the <code>Status</code> table
are ignored; only field presence (set vs. unset) determines the mask.</p>
<p>An absent mask means "use this field's default"; a present but empty mask means "no fields".
The two defaults differ because the safe choice differs: <code>interest</code> defaults to everything the
driver supports watching, so a client that never configures anything still makes progress,
while <code>wake_on</code> defaults to nothing, since waking the system is a cost a client must opt into.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WatchOptions.interest">
<td><h3 id="WatchOptions.interest" class="add-link hide-from-toc">1</h3></td>
            <td><code>interest</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td><p>Fields the client wants to receive change notifications for.
Defaults to every field the driver supports watching, as reported by
<code>Spec.supported_options</code>. Pass an explicitly empty table to be notified only for the
fields named in <code>wake_on</code>.</p>
</td>
        </tr>
        <tr id="WatchOptions.wake_on">
<td><h3 id="WatchOptions.wake_on" class="add-link hide-from-toc">2</h3></td>
            <td><code>wake_on</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td><p>Fields that should actively wake the system from suspend.
Any field present in <code>wake_on</code> is implicitly included in <code>interest</code>.
Defaults to no fields: changes occurring during suspend are deferred until the next system
wakeup and do not wake the device.</p>
</td>
        </tr>
        <tr id="WatchOptions.max_interval">
<td><h3 id="WatchOptions.max_interval" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_interval</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Maximum time between <code>Watch</code> responses. When set, the server completes a pending <code>Watch</code>
with a freshly sampled <code>Status</code> once this much time has passed since the previous response,
even if no field in <code>interest</code> changed.
The time is measured on the boot timeline, so time spent suspended counts towards it.
Defaults to absent: <code>Watch</code> only completes on changes.
Servers that do not support periodic sampling omit this field from the effective options
returned by <code>ConfigureWatch</code> and from <code>Spec.supported_options</code>. Servers may clamp the value,
and report the interval they will honor in the effective options.
Samples do not wake the system from suspend unless <code>wake_on_max_interval</code> is set: a sample
that falls due while the system is suspended is taken once the system resumes.</p>
</td>
        </tr>
        <tr id="WatchOptions.wake_on_max_interval">
<td><h3 id="WatchOptions.wake_on_max_interval" class="add-link hide-from-toc">4</h3></td>
            <td><code>wake_on_max_interval</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether a <code>max_interval</code> sample that falls due while the system is suspended wakes the
system. Defaults to false; like <code>wake_on</code>, waking the system is a cost the client opts into.
Ignored if <code>max_interval</code> is absent.
Servers that cannot wake the system omit this field from the effective options returned by
<code>ConfigureWatch</code> and from <code>Spec.supported_options</code>.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Battery_ConfigureWatch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Battery_ConfigureWatch_Result data-text="Battery_ConfigureWatch_Result"}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=264)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Battery_ConfigureWatch_Result.response">
<td><h3 id="Battery_ConfigureWatch_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Battery_ConfigureWatch_Response'>Battery_ConfigureWatch_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Battery_ConfigureWatch_Result.err">
<td><h3 id="Battery_ConfigureWatch_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Battery_ConfigureWatch_Result.framework_err">
<td><h3 id="Battery_ConfigureWatch_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Battery_GetSpec_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Battery_GetSpec_Result data-text="Battery_GetSpec_Result"}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=213)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Battery_GetSpec_Result.response">
<td><h3 id="Battery_GetSpec_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Battery_GetSpec_Response'>Battery_GetSpec_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Battery_GetSpec_Result.err">
<td><h3 id="Battery_GetSpec_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Battery_GetSpec_Result.framework_err">
<td><h3 id="Battery_GetSpec_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Battery_GetStatus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Battery_GetStatus_Result data-text="Battery_GetStatus_Result"}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=225)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Battery_GetStatus_Result.response">
<td><h3 id="Battery_GetStatus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Battery_GetStatus_Response'>Battery_GetStatus_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Battery_GetStatus_Result.err">
<td><h3 id="Battery_GetStatus_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Battery_GetStatus_Result.framework_err">
<td><h3 id="Battery_GetStatus_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Battery_Watch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Battery_Watch_Result data-text="Battery_Watch_Result"}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=297)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Battery_Watch_Result.response">
<td><h3 id="Battery_Watch_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Battery_Watch_Response'>Battery_Watch_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Battery_Watch_Result.err">
<td><h3 id="Battery_Watch_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Battery_Watch_Result.framework_err">
<td><h3 id="Battery_Watch_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=303)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="battery">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=304">battery</a></td>
            <td>
                <code>fuchsia.hardware.power.battery/Battery</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
