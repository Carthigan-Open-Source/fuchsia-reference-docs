<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.power.charger

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Charger {#Charger}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=25)*


### GetSpec {#Charger.GetSpec}

<p>Returns static hardware characteristics of the charger.</p>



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

<p>Returns the current dynamic status of the charger immediately.</p>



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

### SetChargingEnabled {#Charger.SetChargingEnabled}

<p>Control methods.</p>
<p>Errors:</p>
<ul>
<li><code>NOT_SUPPORTED</code>: If the hardware does not support enabling/disabling charging.</li>
<li><code>INTERNAL</code>: If an unexpected error occurred.</li>
</ul>



#### Request {#Charger.SetChargingEnabled_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Charger.SetChargingEnabled_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Charger_SetChargingEnabled_Result'>Charger_SetChargingEnabled_Result</a></code>
            </td>
        </tr>
</table>

### Watch {#Charger.Watch}

<p>Change notification for charger state using a "hanging-get" pattern.</p>
<p>Follows the same semantics and power management rules as
<a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Source.Watch'>Source.Watch</a>.</p>
<h1>Errors</h1>
<ul>
<li><code>ALREADY_BOUND</code> if <code>Watch</code> is called before the previous call completes.</li>
</ul>



#### Request {#Charger.Watch_Request}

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


## **STRUCTS**

### Charger_GetSpec_Response  {#Charger_GetSpec_Response data-text="Charger_GetSpec_Response"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=27)*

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
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=32)*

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

### Charger_SetChargingEnabled_Response  {#Charger_SetChargingEnabled_Response data-text="Charger_SetChargingEnabled_Response"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=43)*

&lt;EMPTY&gt;

### Charger_Watch_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Charger_Watch_Response data-text="Charger_Watch_Response"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=57)*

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



## **TABLES**

### Spec  {#Spec data-text="Spec"}


*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=11)*
<p>Static characteristics of the charging hardware.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Spec.max_charge_current_ua">
<td><h3 id="Spec.max_charge_current_ua" class="add-link hide-from-toc">1</h3></td>
            <td><code>max_charge_current_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum current the charger can supply to the battery, in microamps.</p>
</td>
        </tr>
        <tr id="Spec.max_charge_voltage_uv">
<td><h3 id="Spec.max_charge_voltage_uv" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_charge_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum voltage the charger can supply to the battery, in microvolts.</p>
</td>
        </tr>
</table>

### Status  {#Status data-text="Status"}


*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=19)*
<p>Dynamic state of the charging regulator and its inputs.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Status.source_status">
<td><h3 id="Status.source_status" class="add-link hide-from-toc">1</h3></td>
            <td><code>source_status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Status'>Status</a></code>
            </td>
            <td><p>Base status from <a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Status'>Status</a>.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Charger_GetSpec_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Charger_GetSpec_Result data-text="Charger_GetSpec_Result"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=27)*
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
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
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
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=32)*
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
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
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

### Charger_SetChargingEnabled_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Charger_SetChargingEnabled_Result data-text="Charger_SetChargingEnabled_Result"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=43)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Charger_SetChargingEnabled_Result.response">
<td><h3 id="Charger_SetChargingEnabled_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Charger_SetChargingEnabled_Response'>Charger_SetChargingEnabled_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Charger_SetChargingEnabled_Result.err">
<td><h3 id="Charger_SetChargingEnabled_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Charger_SetChargingEnabled_Result.framework_err">
<td><h3 id="Charger_SetChargingEnabled_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Charger_Watch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Charger_Watch_Result data-text="Charger_Watch_Result"}
*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=57)*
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
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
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




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.power.charger/charger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=63)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="charger">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=64">charger</a></td>
            <td>
                <code>fuchsia.hardware.power.charger/Charger</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="power_source">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.charger/charger.fidl;l=65">power_source</a></td>
            <td>
                <code>fuchsia.hardware.power.source/Source</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
