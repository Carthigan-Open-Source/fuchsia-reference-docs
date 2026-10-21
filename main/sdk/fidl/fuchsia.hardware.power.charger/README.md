<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.power.charger

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Charger {#Charger}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=317)*
<p>Diagnostic and telemetry interface for charging hardware.</p>
<p>This is a read-only protocol that supports multiple concurrent clients.</p>


### ConfigureWatch {#Charger.ConfigureWatch}

<p>Configures the fields of interest and wake triggers for this client connection.</p>
<p>The driver filters the requested masks against hardware capabilities and returns the
effective configuration in <code>effective_options</code>.</p>
<ul>
<li><strong>Partially supported options</strong>: If some requested fields are supported and others are not
(e.g., requesting passive fields like <code>input_voltage_uv</code> or <code>input_current_ua</code> that do not
support active interrupt notifications), the driver enables the supported fields and
returns the active subset in <code>effective_options</code>. The call succeeds (<code>Ok</code>).</li>
<li><strong>Fully unsupported options</strong>: If non-empty masks were specified but NONE of the requested
fields are supported, the driver returns <code>NOT_SUPPORTED</code>.</li>
</ul>
<p>If <code>ConfigureWatch</code> is never called, <code>Watch</code> defaults to returning on ANY supported field
change. The driver aggregates constraints across all clients to determine hardware reporting
rates.</p>
<p>Calling <code>ConfigureWatch</code> while a <code>Watch</code> call is already pending takes effect immediately:
if the current hardware state already differs from the last-delivered snapshot on a newly
enabled field, the pending <code>Watch</code> resolves immediately; otherwise it remains pending under
the updated mask.</p>
<p>If <code>ConfigureWatch</code> returns an error, the connection's prior watch configuration remains
unchanged.</p>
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
<li><code>NOT_SUPPORTED</code>: Non-empty options were requested, but none of the requested
interest/wake fields or periodic sampling are supported by the driver.</li>
</ul>



#### Request {#Charger.ConfigureWatch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#WatchOptions'>WatchOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Charger.ConfigureWatch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Charger_ConfigureWatch_Result'>Charger_ConfigureWatch_Result</a></code>
            </td>
        </tr>
</table>

### GetSpec {#Charger.GetSpec}

<p>Retrieves the static specification of the charger.</p>
<p>Returns:</p>
<ul>
<li><code>spec</code>: Static hardware characteristics and driver capabilities of the charger.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>NOT_SUPPORTED</code>: Hardware does not supply a static specification.</li>
<li><code>IO</code>: Communication failure with the charger hardware (e.g. SPMI transfer failure).</li>
<li><code>INTERNAL</code>: Internal driver error.</li>
</ul>



#### Request {#Charger.GetSpec_Request}

&lt;EMPTY&gt;


#### Response {#Charger.GetSpec_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Charger_GetSpec_Result'>Charger_GetSpec_Result</a></code>
            </td>
        </tr>
</table>

### GetStatus {#Charger.GetStatus}

<p>Retrieves an instantaneous snapshot of the charger status.</p>
<p>Returns:</p>
<ul>
<li><code>status</code>: Complete current telemetry snapshot of the charging regulator and its inputs.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>IO</code>: Communication failure with the charger hardware (e.g. SPMI transfer failure).</li>
<li><code>INTERNAL</code>: Internal driver error.</li>
</ul>



#### Request {#Charger.GetStatus_Request}

&lt;EMPTY&gt;


#### Response {#Charger.GetStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Charger_GetStatus_Result'>Charger_GetStatus_Result</a></code>
            </td>
        </tr>
</table>

### Watch {#Charger.Watch}

<p>Watches for changes in charger state using a hanging-get pattern.</p>
<p>The first call returns the full current hardware state immediately. Subsequent calls block
until a state change matches the masks in <a class='link' href='#ConfigureWatch'>ConfigureWatch</a> or the interval in
<code>max_interval</code> has elapsed. Each return contains a complete telemetry snapshot of all
current charger fields, not a sparse delta.</p>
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
<li><code>status</code>: Complete current telemetry snapshot of the charger.</li>
<li><code>wake_lease</code>: An optional lease token that the client should hold while it handles
<code>status</code>: the client's <code>lease</code> handed back on an immediate reply, or a wake lease provided
if the change triggered a <code>wake_on</code> condition or a <code>max_interval</code> sample woke the system
for a client that set <code>wake_on_max_interval</code>. Omitted otherwise.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>ALREADY_WATCHING</code>: A <code>Watch</code> call is already pending on this connection.</li>
<li><code>IO</code>: Communication failure with the charger hardware (e.g. SPMI transfer failure).</li>
<li><code>INTERNAL</code>: Internal driver error.</li>
</ul>



#### Request {#Charger.Watch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


#### Response {#Charger.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Charger_Watch_Result'>Charger_Watch_Result</a></code>
            </td>
        </tr>
</table>

## Controller {#Controller}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=488)*
<p>Control interface for mutating charger hardware state.</p>
<h1>Single-Client Exclusivity (Hardware Driver) vs. Policy Arbitrator</h1>
<p>On a hardware charger driver, this protocol mutates shared hardware state and admits a single
active client: while one client is connected, a second connection attempt is closed immediately
with a <code>ZX_ERR_ALREADY_BOUND</code> epitaph before any request is served. When served by a userspace
policy arbitrator (such as <code>battery-manager</code>), multiple policy clients may connect concurrently;
each connection owns an independent vote that is aggregated using minimum selection on limit
fields and <code>Discharging &gt; Passthrough &gt; Charging</code> precedence on <code>operating_mode</code>.</p>
<h1>Connection-Scoped Lifetime (Revert on Close)</h1>
<p>The <code>Controller</code> channel encodes the lifetime of the constraints applied through it. When the
client closes the channel (or disconnects unexpectedly), all constraints set during that
session are withdrawn (equivalent to calling <code>ClearControl</code> with an empty <code>ControlOptions</code>).</p>
<h1>Debug Overrides</h1>
<p>Fields overridden through <a class='link' href='#Debug'>Debug</a> take precedence over this protocol. A request that sets an
overridden field is validated and accepted as usual, but the new constraint (like <code>ClearControl</code>
or revert on close) reaches the hardware only once the override is cleared. See <a class='link' href='#Debug'>Debug</a>.</p>


### ClearControl {#Controller.ClearControl}

<p>Withdraws constraints applied through this connection for the fields present in <code>options</code>.</p>
<p><code>options</code> acts as a field mask: only field presence (set vs. unset) is inspected, and the
field values themselves are ignored.</p>
<ul>
<li>If <code>options</code> is empty (no fields set), <strong>all</strong> constraints applied through this
connection are withdrawn.</li>
<li>If one or more fields are set in <code>options</code>, only the constraints corresponding to those
fields are withdrawn, leaving any other fields untouched.</li>
</ul>
<p>Each cleared field reverts to the next active constraint, if any, or otherwise to the
autonomous hardware / board-configured default that <a class='link' href='#Controller'>Controller</a> restores on close.
Succeeds without effect for any targeted field that is not currently constrained.</p>
<p>Parameters:</p>
<ul>
<li><code>options</code>: Mask of <code>ControlOptions</code> fields whose constraints should be withdrawn, or an
empty table to withdraw all constraints on this connection.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>IO</code>: Communication failure with the charger hardware. Fields that could not be reverted
retain their constraint, so the call can be retried.</li>
<li><code>INTERNAL</code>: Internal driver error.</li>
</ul>



#### Request {#Controller.ClearControl_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ControlOptions'>ControlOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Controller.ClearControl_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_ClearControl_Result'>Controller_ClearControl_Result</a></code>
            </td>
        </tr>
</table>

### SetControl {#Controller.SetControl}

<p>Applies operational and electrical constraints to the charger converter.</p>
<p>Validation is atomic: a request rejected with <code>NOT_SUPPORTED</code> or <code>INVALID_ARGS</code> leaves
hardware and session state untouched. The response is returned only after all corresponding
hardware register writes have completed and been acknowledged by the charger IC.</p>
<p>Parameters:</p>
<ul>
<li><code>options</code>: The constraints to apply. Present fields overwrite the constraints previously
set on this connection for those fields; omitted fields leave this connection's prior
constraints for those fields unchanged.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>NOT_SUPPORTED</code>: One or more requested constraints are not adjustable on this
hardware/arbiter, or the requested <code>operating_mode</code> is absent from <code>Spec.supported_modes</code>.</li>
<li><code>INVALID_ARGS</code>: A requested value is outside the range the hardware can program, or the
requested <code>operating_mode</code> conflicts with the active power path state (for example,
requesting <code>OperatingMode::OTG</code> while external input power is online on the same port).</li>
<li><code>IO</code>: Communication failure with the charger hardware (e.g. SPMI transfer failure).</li>
<li><code>INTERNAL</code>: Internal driver error.</li>
</ul>



#### Request {#Controller.SetControl_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ControlOptions'>ControlOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Controller.SetControl_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_SetControl_Result'>Controller_SetControl_Result</a></code>
            </td>
        </tr>
</table>

## Debug {#Debug}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=563)*
<p>Debug control interface for hardware battery chargers.</p>
<p>Composes <a class='link' href='#Controller'>Controller</a> without its single-client exclusivity or revert-on-close lifetime, so
command-line diagnostic utilities (such as <code>batteryutil</code>) and integration tests can apply sticky
charger overrides while the production policy client stays connected to <a class='link' href='#Controller'>Controller</a>. Only
reachable through <a class='link' href='#DebugService'>DebugService</a>.</p>
<h1>Override Precedence</h1>
<p>Each field set through <code>SetControl</code> becomes an override that takes precedence over
<a class='link' href='#Controller'>Controller</a> regardless of request order: a <a class='link' href='#Controller'>Controller</a> request that sets an overridden
field is validated and accepted, but takes effect only once the override is cleared, and a
<a class='link' href='#Controller'>Controller</a> revert on close leaves overridden fields untouched. Fields that are not
overridden stay under <a class='link' href='#Controller'>Controller</a> control.</p>
<h1>Sticky Lifetime (No Revert on Close)</h1>
<p>Overrides are not tied to the connection that applied them: closing the channel leaves them in
effect, so a utility can apply an override and exit. They remain in effect until
<code>ClearControl</code> is called on a <code>Debug</code> connection.</p>
<h1>Multiple Connections</h1>
<p>Any number of <code>Debug</code> connections may be open concurrently; connections are never rejected with
<code>ZX_ERR_ALREADY_BOUND</code>. All <code>Debug</code> connections share one set of <code>Debug</code> overrides: for each
field, the most recent <code>SetControl</code> wins, and <code>ClearControl</code> withdraws the targeted <code>Debug</code>
overrides.</p>


### ClearControl {#Debug.ClearControl}

<p>Withdraws constraints applied through this connection for the fields present in <code>options</code>.</p>
<p><code>options</code> acts as a field mask: only field presence (set vs. unset) is inspected, and the
field values themselves are ignored.</p>
<ul>
<li>If <code>options</code> is empty (no fields set), <strong>all</strong> constraints applied through this
connection are withdrawn.</li>
<li>If one or more fields are set in <code>options</code>, only the constraints corresponding to those
fields are withdrawn, leaving any other fields untouched.</li>
</ul>
<p>Each cleared field reverts to the next active constraint, if any, or otherwise to the
autonomous hardware / board-configured default that <a class='link' href='#Controller'>Controller</a> restores on close.
Succeeds without effect for any targeted field that is not currently constrained.</p>
<p>Parameters:</p>
<ul>
<li><code>options</code>: Mask of <code>ControlOptions</code> fields whose constraints should be withdrawn, or an
empty table to withdraw all constraints on this connection.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>IO</code>: Communication failure with the charger hardware. Fields that could not be reverted
retain their constraint, so the call can be retried.</li>
<li><code>INTERNAL</code>: Internal driver error.</li>
</ul>



#### Request {#Debug.ClearControl_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ControlOptions'>ControlOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Debug.ClearControl_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_ClearControl_Result'>Controller_ClearControl_Result</a></code>
            </td>
        </tr>
</table>

### SetControl {#Debug.SetControl}

<p>Applies operational and electrical constraints to the charger converter.</p>
<p>Validation is atomic: a request rejected with <code>NOT_SUPPORTED</code> or <code>INVALID_ARGS</code> leaves
hardware and session state untouched. The response is returned only after all corresponding
hardware register writes have completed and been acknowledged by the charger IC.</p>
<p>Parameters:</p>
<ul>
<li><code>options</code>: The constraints to apply. Present fields overwrite the constraints previously
set on this connection for those fields; omitted fields leave this connection's prior
constraints for those fields unchanged.</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>NOT_SUPPORTED</code>: One or more requested constraints are not adjustable on this
hardware/arbiter, or the requested <code>operating_mode</code> is absent from <code>Spec.supported_modes</code>.</li>
<li><code>INVALID_ARGS</code>: A requested value is outside the range the hardware can program, or the
requested <code>operating_mode</code> conflicts with the active power path state (for example,
requesting <code>OperatingMode::OTG</code> while external input power is online on the same port).</li>
<li><code>IO</code>: Communication failure with the charger hardware (e.g. SPMI transfer failure).</li>
<li><code>INTERNAL</code>: Internal driver error.</li>
</ul>



#### Request {#Debug.SetControl_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ControlOptions'>ControlOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Debug.SetControl_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_SetControl_Result'>Controller_SetControl_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Charger_ConfigureWatch_Response  {#Charger_ConfigureWatch_Response data-text="Charger_ConfigureWatch_Response"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=378)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Charger_ConfigureWatch_Response.effective_options">
            <td><code>effective_options</code></td>
            <td>
                <code><a class='link' href='#WatchOptions'>WatchOptions</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Charger_GetSpec_Response  {#Charger_GetSpec_Response data-text="Charger_GetSpec_Response"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=327)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Charger_GetSpec_Response.spec">
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#Spec'>Spec</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Charger_GetStatus_Response  {#Charger_GetStatus_Response data-text="Charger_GetStatus_Response"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=339)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Charger_GetStatus_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Charger_Watch_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Charger_Watch_Response data-text="Charger_Watch_Response"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=411)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Charger_Watch_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Charger_Watch_Response.wake_lease">
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Controller_ClearControl_Response  {#Controller_ClearControl_Response data-text="Controller_ClearControl_Response"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=536)*

&lt;EMPTY&gt;

### Controller_SetControl_Response  {#Controller_SetControl_Response data-text="Controller_SetControl_Response"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=510)*

&lt;EMPTY&gt;


## **ENUMS**

### ChargePhase [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ChargePhase data-text="ChargePhase"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=34)*
<p>Describes the active charging phase of the charger hardware.</p>
<p>Lithium-ion battery charging typically transitions across distinct stages:
Pre-conditioning/Trickle -&gt; Constant Current (Fast) -&gt; Constant Voltage (Taper) -&gt; Top-off -&gt;
Done.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ChargePhase.NONE">
<td><h3 id="ChargePhase.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>1</code></td>
            <td><p>The charger is idle, off, or not supplying charging power to the battery (including during
passthrough, bypass, or charge-inhibit mode).</p>
</td>
        </tr>
        <tr id="ChargePhase.TRICKLE">
<td><h3 id="ChargePhase.TRICKLE" class="add-link hide-from-toc">TRICKLE</h3></td>
            <td><code>2</code></td>
            <td><p>Pre-qualification / trickle charging phase.
Used when the battery is deeply depleted below the pre-charge voltage threshold; current is
limited to a small, safe level to restore cell voltage before fast charge.</p>
</td>
        </tr>
        <tr id="ChargePhase.FAST">
<td><h3 id="ChargePhase.FAST" class="add-link hide-from-toc">FAST</h3></td>
            <td><code>3</code></td>
            <td><p>Constant Current (CC) fast charging phase.
The charger acts as a regulated current source supplying maximum programmed fast charge
current.</p>
</td>
        </tr>
        <tr id="ChargePhase.TAPER">
<td><h3 id="ChargePhase.TAPER" class="add-link hide-from-toc">TAPER</h3></td>
            <td><code>4</code></td>
            <td><p>Constant Voltage (CV) taper phase.
The battery voltage has reached the regulation target limit; current naturally tapers down
as the cell saturates.</p>
</td>
        </tr>
        <tr id="ChargePhase.TOP_OFF">
<td><h3 id="ChargePhase.TOP_OFF" class="add-link hide-from-toc">TOP_OFF</h3></td>
            <td><code>5</code></td>
            <td><p>Top-off charging phase.
Low-current charging stage right after the CV termination threshold is reached, providing a
timed saturation before stopping.</p>
</td>
        </tr>
        <tr id="ChargePhase.DONE">
<td><h3 id="ChargePhase.DONE" class="add-link hide-from-toc">DONE</h3></td>
            <td><code>6</code></td>
            <td><p>Charge termination complete.
The charger has completed its charging cycle (e.g. top-off timer or termination-current
threshold reached) and has cut off charge current to the battery while continuing to supply
system load. The charger may automatically re-enter <code>FAST</code> if battery voltage decays below
the recharge threshold.</p>
</td>
        </tr>
</table>

### Error [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=11)*
<p>Errors returned by the charger protocols.</p>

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
            <td><p>One or more arguments provided to the method were invalid, or a requested value lies outside
the range the hardware can program.</p>
</td>
        </tr>
        <tr id="Error.IO">
<td><h3 id="Error.IO" class="add-link hide-from-toc">IO</h3></td>
            <td><code>4</code></td>
            <td><p>Communication with the charger hardware failed (e.g. a bus transfer error).</p>
</td>
        </tr>
        <tr id="Error.ALREADY_WATCHING">
<td><h3 id="Error.ALREADY_WATCHING" class="add-link hide-from-toc">ALREADY_WATCHING</h3></td>
            <td><code>5</code></td>
            <td><p>A <code>Watch</code> call is already pending on this connection.</p>
</td>
        </tr>
</table>

### Health [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Health data-text="Health"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=108)*
<p>Hardware health and fault conditions of the charging converter.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Health.GOOD">
<td><h3 id="Health.GOOD" class="add-link hide-from-toc">GOOD</h3></td>
            <td><code>1</code></td>
            <td><p>Normal operation; no faults or converter thermal throttling detected.</p>
</td>
        </tr>
        <tr id="Health.INPUT_OVER_VOLTAGE">
<td><h3 id="Health.INPUT_OVER_VOLTAGE" class="add-link hide-from-toc">INPUT_OVER_VOLTAGE</h3></td>
            <td><code>2</code></td>
            <td><p>Input voltage on the charger supply rail exceeds the over-voltage lockout (OVLO) limit.</p>
</td>
        </tr>
        <tr id="Health.INPUT_UNDER_VOLTAGE">
<td><h3 id="Health.INPUT_UNDER_VOLTAGE" class="add-link hide-from-toc">INPUT_UNDER_VOLTAGE</h3></td>
            <td><code>3</code></td>
            <td><p>Input voltage on the charger supply rail fell below the under-voltage lockout (UVLO)
operational floor.</p>
</td>
        </tr>
        <tr id="Health.THERMAL_WARNING">
<td><h3 id="Health.THERMAL_WARNING" class="add-link hide-from-toc">THERMAL_WARNING</h3></td>
            <td><code>4</code></td>
            <td><p>Internal charger die temperature reached the thermal regulation (TREG) threshold; the
converter is still operating but actively folding back current to limit die heating.</p>
</td>
        </tr>
        <tr id="Health.THERMAL_SHUTDOWN">
<td><h3 id="Health.THERMAL_SHUTDOWN" class="add-link hide-from-toc">THERMAL_SHUTDOWN</h3></td>
            <td><code>5</code></td>
            <td><p>Internal charger die or input connector temperature exceeded thermal shutdown (TSHDN)
protection limits and the converter has suspended operation.</p>
</td>
        </tr>
        <tr id="Health.SAFETY_TIMER_EXPIRED">
<td><h3 id="Health.SAFETY_TIMER_EXPIRED" class="add-link hide-from-toc">SAFETY_TIMER_EXPIRED</h3></td>
            <td><code>6</code></td>
            <td><p>Hardware charge safety timer expired before reaching the target charge state.</p>
</td>
        </tr>
        <tr id="Health.BATTERY_OVER_VOLTAGE">
<td><h3 id="Health.BATTERY_OVER_VOLTAGE" class="add-link hide-from-toc">BATTERY_OVER_VOLTAGE</h3></td>
            <td><code>7</code></td>
            <td><p>Voltage sensed at the charger output rail exceeded the converter's over-voltage threshold.</p>
</td>
        </tr>
        <tr id="Health.WATCHDOG_TIMER_EXPIRED">
<td><h3 id="Health.WATCHDOG_TIMER_EXPIRED" class="add-link hide-from-toc">WATCHDOG_TIMER_EXPIRED</h3></td>
            <td><code>8</code></td>
            <td><p>Hardware watchdog timer expired (<code>WDT</code>), suspending converter operation.</p>
</td>
        </tr>
        <tr id="Health.UNSPECIFIED_FAILURE">
<td><h3 id="Health.UNSPECIFIED_FAILURE" class="add-link hide-from-toc">UNSPECIFIED_FAILURE</h3></td>
            <td><code>9</code></td>
            <td><p>Unspecified charger hardware fault.</p>
</td>
        </tr>
</table>

### OperatingMode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#OperatingMode data-text="OperatingMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=74)*
<p>Describes the primary power converter operating state across the power path and battery
interface.</p>
<p>Reported as state in <code>Status</code> and requested as a target in <code>ControlOptions</code>. A requested mode
selects the converter configuration; the state subsequently reported also accounts for whether
external power is actually present, so a charger left in <code>CHARGING</code> reports <code>DISCHARGING</code> once
the input goes away.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="OperatingMode.CHARGING">
<td><h3 id="OperatingMode.CHARGING" class="add-link hide-from-toc">CHARGING</h3></td>
            <td><code>1</code></td>
            <td><p>Normal operation: External power supplies system rails and charges the battery.
Requesting this mode resumes normal charging after <code>PASSTHROUGH</code> or <code>DISCHARGING</code>.</p>
</td>
        </tr>
        <tr id="OperatingMode.PASSTHROUGH">
<td><h3 id="OperatingMode.PASSTHROUGH" class="add-link hide-from-toc">PASSTHROUGH</h3></td>
            <td><code>2</code></td>
            <td><p>Inhibit charge / passthrough: External power supplies system rails, but battery charging is
disabled (cell rests at current state of charge).</p>
</td>
        </tr>
        <tr id="OperatingMode.DISCHARGING">
<td><h3 id="OperatingMode.DISCHARGING" class="add-link hide-from-toc">DISCHARGING</h3></td>
            <td><code>3</code></td>
            <td><p>As a request: force discharge. External power draw is suspended; the system runs
exclusively on battery while external communication (e.g. USB data) remains active.</p>
<p>As reported state: the battery is supplying the system, either because discharge was
requested or because no external power is present. Use <code>Status.online</code> to tell these
apart. A configured <code>PASSTHROUGH</code> is not separately observable while offline.</p>
</td>
        </tr>
        <tr id="OperatingMode.OTG">
<td><h3 id="OperatingMode.OTG" class="add-link hide-from-toc">OTG</h3></td>
            <td><code>4</code></td>
            <td><p>OTG / Reverse Boost: Power is sourced outward from the battery to the external port.</p>
</td>
        </tr>
</table>

### SourceType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SourceType data-text="SourceType"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=96)*
<p>Describes the external power source type feeding the charger.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SourceType.AC">
<td><h3 id="SourceType.AC" class="add-link hide-from-toc">AC</h3></td>
            <td><code>1</code></td>
            <td><p>Standard wall-plug adapter or dedicated charger (e.g. BC1.2 DCP).</p>
</td>
        </tr>
        <tr id="SourceType.USB">
<td><h3 id="SourceType.USB" class="add-link hide-from-toc">USB</h3></td>
            <td><code>2</code></td>
            <td><p>Standard USB host or charging downstream port (e.g. BC1.2 SDP / CDP).</p>
</td>
        </tr>
        <tr id="SourceType.WIRELESS">
<td><h3 id="SourceType.WIRELESS" class="add-link hide-from-toc">WIRELESS</h3></td>
            <td><code>3</code></td>
            <td><p>Inductive or magnetic resonance wireless charging pad (e.g. WCIN / Qi).</p>
</td>
        </tr>
</table>


## **TABLES**

### ControlOptions  {#ControlOptions data-text="ControlOptions"}


*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=429)*
<p>Operational and electrical constraints applicable to the charger converter.</p>
<p>This is a partial update: only the fields present are applied, and any omitted field leaves the
corresponding hardware setting unchanged. While the <code>Controller</code> connection remains open, to
relax or withdraw a previously applied limit, set the field again to the desired value, call
<a class='link' href='#Controller.ClearControl'>Controller.ClearControl</a> with a mask of fields to withdraw, or close the <code>Controller</code>
channel to withdraw all constraints and restore driver defaults.</p>
<p>Values between discrete hardware register steps are rounded in the direction that honors the
constraint. Ceilings (current and voltage limits) round down, so a value below the lowest
programmable step is rejected with <code>Error::INVALID_ARGS</code>; the <code>input_voltage_limit_uv</code> floor
rounds up, so a value below the lowest programmable step is clamped to it.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControlOptions.operating_mode">
<td><h3 id="ControlOptions.operating_mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>operating_mode</code></td>
            <td>
                <code><a class='link' href='#OperatingMode'>OperatingMode</a></code>
            </td>
            <td><p>Desired operational mode of the power converter.</p>
</td>
        </tr>
        <tr id="ControlOptions.input_current_limit_ua">
<td><h3 id="ControlOptions.input_current_limit_ua" class="add-link hide-from-toc">2</h3></td>
            <td><code>input_current_limit_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Active Input Current Limit (ICL) programmed into the input power path, in microamps.
Values between discrete hardware register steps are rounded down to the nearest
programmable step so the requested ceiling is never exceeded.</p>
</td>
        </tr>
        <tr id="ControlOptions.charge_current_limit_ua">
<td><h3 id="ControlOptions.charge_current_limit_ua" class="add-link hide-from-toc">3</h3></td>
            <td><code>charge_current_limit_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Active Fast Charge Current (FCC) regulation limit for the battery, in microamps.
Values between discrete hardware register steps are rounded down to the nearest
programmable step so the requested ceiling is never exceeded.</p>
</td>
        </tr>
        <tr id="ControlOptions.float_voltage_uv">
<td><h3 id="ControlOptions.float_voltage_uv" class="add-link hide-from-toc">4</h3></td>
            <td><code>float_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Active float (constant voltage / CV) regulation target across the battery, in microvolts
(bounded by <code>Spec.max_charge_voltage_uv</code>).
Values between discrete hardware register steps are rounded down to the nearest
programmable step. Note that writing a float voltage target may cause the hardware charge
state machine to exit <code>ChargePhase::TOP_OFF</code> and re-evaluate CV regulation.</p>
</td>
        </tr>
        <tr id="ControlOptions.charge_term_current_ua">
<td><h3 id="ControlOptions.charge_term_current_ua" class="add-link hide-from-toc">5</h3></td>
            <td><code>charge_term_current_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Active charge termination (top-off / taper cutoff) current threshold, in microamps.
Values between discrete hardware register steps are rounded down to the nearest
programmable step.</p>
</td>
        </tr>
        <tr id="ControlOptions.input_voltage_limit_uv">
<td><h3 id="ControlOptions.input_voltage_limit_uv" class="add-link hide-from-toc">6</h3></td>
            <td><code>input_voltage_limit_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum input voltage regulation floor (VINDPM), in microvolts, below which the converter
throttles input current draw to prevent source collapse.
Values between discrete hardware register steps are rounded up to the nearest programmable
step so the input voltage never drops below the requested floor.</p>
</td>
        </tr>
        <tr id="ControlOptions.top_off_duration">
<td><h3 id="ControlOptions.top_off_duration" class="add-link hide-from-toc">7</h3></td>
            <td><code>top_off_duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>How long the charger stays in <code>ChargePhase::TOP_OFF</code>, after the charge current falls below
the termination threshold, before it enters <code>ChargePhase::DONE</code>. A shorter duration charges
less. Values between discrete hardware register steps are rounded down to the nearest
programmable step.</p>
</td>
        </tr>
</table>

### Spec  {#Spec data-text="Spec"}


*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=183)*
<p>Static hardware characteristics and driver capabilities.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Spec.max_charge_current_ua">
<td><h3 id="Spec.max_charge_current_ua" class="add-link hide-from-toc">1</h3></td>
            <td><code>max_charge_current_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional. Maximum current the charger hardware can supply to the battery, in microamps.
Omitted if unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Spec.max_charge_voltage_uv">
<td><h3 id="Spec.max_charge_voltage_uv" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_charge_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional. Maximum voltage the charger hardware can regulate across the battery, in
microvolts.
Omitted if unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Spec.max_input_current_ua">
<td><h3 id="Spec.max_input_current_ua" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_input_current_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional. Maximum input current the charger input power path can draw, in microamps.
Omitted if unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Spec.model">
<td><h3 id="Spec.model" class="add-link hide-from-toc">4</h3></td>
            <td><code>model</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Optional. Informational charger model string or manufacturer part number.
Omitted if unknown or unprogrammed in hardware.</p>
</td>
        </tr>
        <tr id="Spec.supported_modes">
<td><h3 id="Spec.supported_modes" class="add-link hide-from-toc">5</h3></td>
            <td><code>supported_modes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#OperatingMode'>OperatingMode</a>&gt;:16</code>
            </td>
            <td><p>Optional. List of operating modes supported by this charger hardware implementation.
Omitted if unsupported or unconfigurable by hardware.</p>
</td>
        </tr>
        <tr id="Spec.supported_options">
<td><h3 id="Spec.supported_options" class="add-link hide-from-toc">6</h3></td>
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
<a class='link' href='#Charger.GetStatus'>Charger.GetStatus</a>.</li>
<li><code>supported_options.wake_on</code>: Telemetry fields capable of actively waking the system from
suspend via hardware interrupt lines etc.</li>
<li><code>supported_options.max_interval</code>: Present if the server supports periodic sampling; its
value is the shortest interval the server will honor.</li>
<li><code>supported_options.wake_on_max_interval</code>: True if the server can wake the system from
suspend to take a <code>max_interval</code> sample.</li>
</ul>
</td>
        </tr>
        <tr id="Spec.precharge_current_ua">
<td><h3 id="Spec.precharge_current_ua" class="add-link hide-from-toc">7</h3></td>
            <td><code>precharge_current_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional. Trickle/precharge current supplied when battery voltage is below the fast-charge
threshold, in microamps.
Omitted if unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Spec.charge_term_current_ua">
<td><h3 id="Spec.charge_term_current_ua" class="add-link hide-from-toc">8</h3></td>
            <td><code>charge_term_current_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional. Default or minimum charge termination (top-off / taper cutoff) current threshold,
in microamps.
Omitted if unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Spec.recharge_voltage_uv">
<td><h3 id="Spec.recharge_voltage_uv" class="add-link hide-from-toc">9</h3></td>
            <td><code>recharge_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional. Battery voltage threshold (or drop below float voltage) at which the charger
automatically initiates a recharge cycle after reaching <code>ChargePhase::DONE</code>, in microvolts.
Omitted if unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Spec.min_input_voltage_uv">
<td><h3 id="Spec.min_input_voltage_uv" class="add-link hide-from-toc">10</h3></td>
            <td><code>min_input_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional. Minimum programmable input voltage regulation floor (VINDPM), in microvolts.
Omitted if unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Spec.max_input_voltage_uv">
<td><h3 id="Spec.max_input_voltage_uv" class="add-link hide-from-toc">11</h3></td>
            <td><code>max_input_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional. Maximum programmable input voltage regulation floor (VINDPM), in microvolts.
Omitted if unsupported by hardware.</p>
</td>
        </tr>
</table>

### Status  {#Status data-text="Status"}


*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=248)*
<p>Primary telemetry snapshot of the charging regulator and its power inputs.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Status.online">
<td><h3 id="Status.online" class="add-link hide-from-toc">1</h3></td>
            <td><code>online</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether an external power supply or adapter (e.g. VBUS / USB-C / wireless)
is physically attached and supplying valid power.
If false, no external source is detected. Omitted if attachment status is indeterminate.</p>
</td>
        </tr>
        <tr id="Status.input_voltage_uv">
<td><h3 id="Status.input_voltage_uv" class="add-link hide-from-toc">2</h3></td>
            <td><code>input_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The measured input voltage from the external power source in microvolts.
Omitted if unsupported by hardware or unavailable.</p>
</td>
        </tr>
        <tr id="Status.input_current_ua">
<td><h3 id="Status.input_current_ua" class="add-link hide-from-toc">3</h3></td>
            <td><code>input_current_ua</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>The measured input current drawn from the external power source in microamps.
Positive (+) indicates current drawn into the charger from the external power source;
negative (-) indicates current sourced outward to the external port (e.g. during
<code>OperatingMode::OTG</code> reverse boost, if the hardware senses reverse port current).
Omitted if unsupported by hardware or unavailable.</p>
</td>
        </tr>
        <tr id="Status.operating_mode">
<td><h3 id="Status.operating_mode" class="add-link hide-from-toc">4</h3></td>
            <td><code>operating_mode</code></td>
            <td>
                <code><a class='link' href='#OperatingMode'>OperatingMode</a></code>
            </td>
            <td><p>Active operational mode of the power converter and battery interface.
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.charge_phase">
<td><h3 id="Status.charge_phase" class="add-link hide-from-toc">5</h3></td>
            <td><code>charge_phase</code></td>
            <td>
                <code><a class='link' href='#ChargePhase'>ChargePhase</a></code>
            </td>
            <td><p>Current charging phase.
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.input_current_limit_ua">
<td><h3 id="Status.input_current_limit_ua" class="add-link hide-from-toc">6</h3></td>
            <td><code>input_current_limit_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Active Input Current Limit (ICL) programmed into the input power path, in microamps.
Represents the maximum current the charger is permitted to draw from the external input.
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.charge_current_limit_ua">
<td><h3 id="Status.charge_current_limit_ua" class="add-link hide-from-toc">7</h3></td>
            <td><code>charge_current_limit_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Active Fast Charge Current (FCC) regulation limit programmed for the battery, in microamps.
Represents the target constant-current delivered to the battery terminals during fast charge.
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.float_voltage_uv">
<td><h3 id="Status.float_voltage_uv" class="add-link hide-from-toc">8</h3></td>
            <td><code>float_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Active float (constant voltage / CV) regulation target programmed for the battery, in
microvolts. Represents the maximum terminal voltage across the battery pack (as distinct
from the static hardware ceiling <code>Spec.max_charge_voltage_uv</code>).
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.source_type">
<td><h3 id="Status.source_type" class="add-link hide-from-toc">9</h3></td>
            <td><code>source_type</code></td>
            <td>
                <code><a class='link' href='#SourceType'>SourceType</a></code>
            </td>
            <td><p>The detected external power supply type feeding the charger.
Omitted if indeterminate or disconnected.</p>
</td>
        </tr>
        <tr id="Status.health">
<td><h3 id="Status.health" class="add-link hide-from-toc">10</h3></td>
            <td><code>health</code></td>
            <td>
                <code><a class='link' href='#Health'>Health</a></code>
            </td>
            <td><p>Hardware health and fault condition of the charging converter.
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.charge_term_current_ua">
<td><h3 id="Status.charge_term_current_ua" class="add-link hide-from-toc">11</h3></td>
            <td><code>charge_term_current_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Active charge termination (top-off / taper cutoff) current threshold programmed into the
charger, in microamps.
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.input_voltage_limit_uv">
<td><h3 id="Status.input_voltage_limit_uv" class="add-link hide-from-toc">12</h3></td>
            <td><code>input_voltage_limit_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Active minimum input voltage regulation floor (VINDPM) programmed into the input power
path, in microvolts.
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
        <tr id="Status.top_off_duration">
<td><h3 id="Status.top_off_duration" class="add-link hide-from-toc">13</h3></td>
            <td><code>top_off_duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Active top-off duration programmed into the charger: how long it stays in
<code>ChargePhase::TOP_OFF</code> before entering <code>ChargePhase::DONE</code>.
Omitted if indeterminate or unsupported by hardware.</p>
</td>
        </tr>
</table>

### WatchOptions  {#WatchOptions data-text="WatchOptions"}


*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=149)*
<p>Configuration options for charger state watching.</p>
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

### Charger_ConfigureWatch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Charger_ConfigureWatch_Result data-text="Charger_ConfigureWatch_Result"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=378)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Charger_ConfigureWatch_Result.response">
<td><h3 id="Charger_ConfigureWatch_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Charger_ConfigureWatch_Response'>Charger_ConfigureWatch_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Charger_ConfigureWatch_Result.err">
<td><h3 id="Charger_ConfigureWatch_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Charger_ConfigureWatch_Result.framework_err">
<td><h3 id="Charger_ConfigureWatch_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Charger_GetSpec_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Charger_GetSpec_Result data-text="Charger_GetSpec_Result"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=327)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Charger_GetSpec_Result.response">
<td><h3 id="Charger_GetSpec_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Charger_GetSpec_Response'>Charger_GetSpec_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Charger_GetSpec_Result.err">
<td><h3 id="Charger_GetSpec_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Charger_GetSpec_Result.framework_err">
<td><h3 id="Charger_GetSpec_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Charger_GetStatus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Charger_GetStatus_Result data-text="Charger_GetStatus_Result"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=339)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Charger_GetStatus_Result.response">
<td><h3 id="Charger_GetStatus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Charger_GetStatus_Response'>Charger_GetStatus_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Charger_GetStatus_Result.err">
<td><h3 id="Charger_GetStatus_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Charger_GetStatus_Result.framework_err">
<td><h3 id="Charger_GetStatus_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Charger_Watch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Charger_Watch_Result data-text="Charger_Watch_Result"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=411)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Charger_Watch_Result.response">
<td><h3 id="Charger_Watch_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Charger_Watch_Response'>Charger_Watch_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Charger_Watch_Result.err">
<td><h3 id="Charger_Watch_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Charger_Watch_Result.framework_err">
<td><h3 id="Charger_Watch_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_ClearControl_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_ClearControl_Result data-text="Controller_ClearControl_Result"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=536)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_ClearControl_Result.response">
<td><h3 id="Controller_ClearControl_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_ClearControl_Response'>Controller_ClearControl_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_ClearControl_Result.err">
<td><h3 id="Controller_ClearControl_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_ClearControl_Result.framework_err">
<td><h3 id="Controller_ClearControl_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_SetControl_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_SetControl_Result data-text="Controller_SetControl_Result"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=510)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_SetControl_Result.response">
<td><h3 id="Controller_SetControl_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_SetControl_Response'>Controller_SetControl_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_SetControl_Result.err">
<td><h3 id="Controller_SetControl_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_SetControl_Result.framework_err">
<td><h3 id="Controller_SetControl_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### DebugService {#DebugService data-text="DebugService"}

*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=576)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="debug">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=577">debug</a></td>
            <td>
                <code>fuchsia.hardware.power.charger/Debug</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=567)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="charger">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=568">charger</a></td>
            <td>
                <code>fuchsia.hardware.power.charger/Charger</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="controller">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=569">controller</a></td>
            <td>
                <code>fuchsia.hardware.power.charger/Controller</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
