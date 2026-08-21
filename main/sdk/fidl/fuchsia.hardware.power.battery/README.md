<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.power.battery

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Battery {#Battery}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=72)*
<p>Protocol representing the Battery (acting as the Fuel Gauge).</p>
<p>This protocol focuses on reading the chemical telemetry of the cell pack.
Charging operations are managed separately via <a class='link' href='../fuchsia.hardware.power.charger/'>fuchsia.hardware.power.charger</a>/<a class='link' href='../fuchsia.hardware.power.charger/#Charger'>Charger</a>.</p>


### GetSpec {#Battery.GetSpec}

<p>Returns the spec immediately.</p>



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

<p>Returns the status immediately.</p>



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

<p>Hanging get for status updates.
See <a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Source.Watch'>Source.Watch</a> for semantics.</p>
<h1>Errors</h1>
<ul>
<li><code>ALREADY_BOUND</code> if <code>Watch</code> is called before the previous call completes.</li>
</ul>



#### Request {#Battery.Watch_Request}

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

### Battery_GetSpec_Response  {#Battery_GetSpec_Response data-text="Battery_GetSpec_Response"}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=74)*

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
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=79)*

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
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=93)*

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

### ChargeStatus [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ChargeStatus data-text="ChargeStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=12)*
<p>High-level charging status for clients.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ChargeStatus.NOT_CHARGING">
<td><h3 id="ChargeStatus.NOT_CHARGING" class="add-link hide-from-toc">NOT_CHARGING</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ChargeStatus.CHARGING">
<td><h3 id="ChargeStatus.CHARGING" class="add-link hide-from-toc">CHARGING</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ChargeStatus.DISCHARGING">
<td><h3 id="ChargeStatus.DISCHARGING" class="add-link hide-from-toc">DISCHARGING</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ChargeStatus.FULL">
<td><h3 id="ChargeStatus.FULL" class="add-link hide-from-toc">FULL</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### HealthStatus [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HealthStatus data-text="HealthStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=20)*
<p>Battery health status.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HealthStatus.GOOD">
<td><h3 id="HealthStatus.GOOD" class="add-link hide-from-toc">GOOD</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="HealthStatus.COLD">
<td><h3 id="HealthStatus.COLD" class="add-link hide-from-toc">COLD</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="HealthStatus.COOL">
<td><h3 id="HealthStatus.COOL" class="add-link hide-from-toc">COOL</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="HealthStatus.WARM">
<td><h3 id="HealthStatus.WARM" class="add-link hide-from-toc">WARM</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="HealthStatus.HOT">
<td><h3 id="HealthStatus.HOT" class="add-link hide-from-toc">HOT</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="HealthStatus.DEAD">
<td><h3 id="HealthStatus.DEAD" class="add-link hide-from-toc">DEAD</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="HealthStatus.OVER_VOLTAGE">
<td><h3 id="HealthStatus.OVER_VOLTAGE" class="add-link hide-from-toc">OVER_VOLTAGE</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="HealthStatus.UNSPECIFIED_FAILURE">
<td><h3 id="HealthStatus.UNSPECIFIED_FAILURE" class="add-link hide-from-toc">UNSPECIFIED_FAILURE</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### Spec  {#Spec data-text="Spec"}


*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=32)*
<p>Static hardware characteristics of the battery pack.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Spec.source_spec">
<td><h3 id="Spec.source_spec" class="add-link hide-from-toc">1</h3></td>
            <td><code>source_spec</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Spec'>Spec</a></code>
            </td>
            <td><p>Base spec from the underlying power source.</p>
</td>
        </tr>
        <tr id="Spec.design_capacity_uah">
<td><h3 id="Spec.design_capacity_uah" class="add-link hide-from-toc">2</h3></td>
            <td><code>design_capacity_uah</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Design capacity in microamp-hours.</p>
</td>
        </tr>
        <tr id="Spec.design_voltage_uv">
<td><h3 id="Spec.design_voltage_uv" class="add-link hide-from-toc">3</h3></td>
            <td><code>design_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Design voltage in microvolts.</p>
</td>
        </tr>
        <tr id="Spec.chemistry">
<td><h3 id="Spec.chemistry" class="add-link hide-from-toc">4</h3></td>
            <td><code>chemistry</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Battery chemistry description.</p>
</td>
        </tr>
</table>

### Status  {#Status data-text="Status"}


*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=45)*
<p>Dynamic status of the battery pack telemetry.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Status.source_status">
<td><h3 id="Status.source_status" class="add-link hide-from-toc">1</h3></td>
            <td><code>source_status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Status'>Status</a></code>
            </td>
            <td><p>Base status from the underlying power source.</p>
</td>
        </tr>
        <tr id="Status.charge_status">
<td><h3 id="Status.charge_status" class="add-link hide-from-toc">2</h3></td>
            <td><code>charge_status</code></td>
            <td>
                <code><a class='link' href='#ChargeStatus'>ChargeStatus</a></code>
            </td>
            <td><p>High-level charging status.</p>
</td>
        </tr>
        <tr id="Status.level_percent">
<td><h3 id="Status.level_percent" class="add-link hide-from-toc">3</h3></td>
            <td><code>level_percent</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Battery level percentage (0.0 to 100.0).</p>
</td>
        </tr>
        <tr id="Status.remaining_capacity_uah">
<td><h3 id="Status.remaining_capacity_uah" class="add-link hide-from-toc">4</h3></td>
            <td><code>remaining_capacity_uah</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Remaining capacity in microamp-hours.</p>
</td>
        </tr>
        <tr id="Status.full_charge_capacity_uah">
<td><h3 id="Status.full_charge_capacity_uah" class="add-link hide-from-toc">5</h3></td>
            <td><code>full_charge_capacity_uah</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Full charge capacity in microamp-hours.</p>
</td>
        </tr>
        <tr id="Status.health">
<td><h3 id="Status.health" class="add-link hide-from-toc">6</h3></td>
            <td><code>health</code></td>
            <td>
                <code><a class='link' href='#HealthStatus'>HealthStatus</a></code>
            </td>
            <td><p>Battery health status.</p>
</td>
        </tr>
        <tr id="Status.temperature_mc">
<td><h3 id="Status.temperature_mc" class="add-link hide-from-toc">7</h3></td>
            <td><code>temperature_mc</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Temperature in milli-Celsius.</p>
</td>
        </tr>
        <tr id="Status.cycle_count">
<td><h3 id="Status.cycle_count" class="add-link hide-from-toc">8</h3></td>
            <td><code>cycle_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of charge cycles.</p>
</td>
        </tr>
        <tr id="Status.time_remaining">
<td><h3 id="Status.time_remaining" class="add-link hide-from-toc">9</h3></td>
            <td><code>time_remaining</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Estimated time remaining until empty or full.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Battery_GetSpec_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Battery_GetSpec_Result data-text="Battery_GetSpec_Result"}
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=74)*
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
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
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
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=79)*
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
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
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
*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=93)*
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
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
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

*Defined in [fuchsia.hardware.power.battery/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=99)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="battery">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=100">battery</a></td>
            <td>
                <code>fuchsia.hardware.power.battery/Battery</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="power_source">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.battery/battery.fidl;l=101">power_source</a></td>
            <td>
                <code>fuchsia.hardware.power.source/Source</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
