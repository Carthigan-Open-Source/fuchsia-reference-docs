<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.connector

<p>State of a physical USB connector (receptacle), as reported by the port controller that
manages it, such as a USB Type-C port controller (TCPC).</p>
<p>The port controller decides how the USB data side should behave from what is attached (for
example, Type-C CC state and BC1.2 charger detection), and USB drivers such as the PHY and
controller follow it. Power-related state (presence, current limits) is reported separately
through <code>fuchsia.hardware.power.usb</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Connector {#Connector}
*Defined in [fuchsia.hardware.usb.connector/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.connector/connector.fidl;l=62)*
<p>Protocol for querying static capabilities and watching dynamic state changes of a physical USB
connector.</p>


### GetSpec {#Connector.GetSpec}

<p>Returns static hardware characteristics of the USB connector that do not change during
operation.</p>



#### Request {#Connector.GetSpec_Request}

&lt;EMPTY&gt;


#### Response {#Connector.GetSpec_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Connector_GetSpec_Result'>Connector_GetSpec_Result</a></code>
            </td>
        </tr>
</table>

### Watch {#Connector.Watch}

<p>Hanging get for the connector state. Returns immediately on the first call, then when the
state has changed since the last returned value. State transitions are delivered in order
and not coalesced across calls (for example, <code>DEVICE -&gt; NONE -&gt; DEVICE</code> delivers <code>NONE</code> on
the next call and <code>DEVICE</code> on the following call).</p>
<p>If present, <code>setup_wake_lease</code> keeps the system awake while the server processes the call.
If the call is answered immediately, as the first call always is, the server hands it back
as <code>wake_lease</code> unless it returns a wake lease of its own. If the call is parked, the server
drops it.</p>
<p>If present, <code>wake_lease</code> is a wake lease that the client should hold while it handles the
returned state. On a suspend-capable system, the server must return a wake lease on every
transition of a field in <code>Spec.wake_on</code> (which must include <code>data_role</code>, including
transitions to <code>NONE</code> so downstream drivers can drain transfers and power down before
suspend), or hand back <code>setup_wake_lease</code> on an immediate reply when no server lease is
attached.</p>
<p>Returns:</p>
<ul>
<li><code>ZX_ERR_BAD_STATE</code>: A <code>Watch</code> call is already pending on this channel; the existing
pending call remains intact.</li>
</ul>



#### Request {#Connector.Watch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>setup_wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


#### Response {#Connector.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Connector_Watch_Result'>Connector_Watch_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Connector_GetSpec_Response  {#Connector_GetSpec_Response data-text="Connector_GetSpec_Response"}
*Defined in [fuchsia.hardware.usb.connector/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.connector/connector.fidl;l=65)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Connector_GetSpec_Response.spec">
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#Spec'>Spec</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Connector_Watch_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Connector_Watch_Response data-text="Connector_Watch_Response"}
*Defined in [fuchsia.hardware.usb.connector/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.connector/connector.fidl;l=91)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Connector_Watch_Response.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#ConnectorState'>ConnectorState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Connector_Watch_Response.wake_lease">
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### DataRole [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DataRole data-text="DataRole"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.connector/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.connector/connector.fidl;l=19)*
<p>The USB data role the controller behind a connector should operate in.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DataRole.NONE">
<td><h3 id="DataRole.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td><p>No USB data: nothing is attached, the partner provides no USB data (for example a
dedicated charger), or data is not yet allowed (for example charger detection is still
running on the port controller's own data switch; platforms whose charger detector
borrows the SoC PHY require a future <code>DETECTING</code> role or side channel rather than <code>NONE</code>).</p>
</td>
        </tr>
        <tr id="DataRole.DEVICE">
<td><h3 id="DataRole.DEVICE" class="add-link hide-from-toc">DEVICE</h3></td>
            <td><code>1</code></td>
            <td><p>Peripheral: the data lines are connected to a USB host.</p>
</td>
        </tr>
        <tr id="DataRole.HOST">
<td><h3 id="DataRole.HOST" class="add-link hide-from-toc">HOST</h3></td>
            <td><code>2</code></td>
            <td><p>Host: the data lines are connected to a USB device.</p>
</td>
        </tr>
</table>

### Orientation [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Orientation data-text="Orientation"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.usb.connector/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.connector/connector.fidl;l=33)*
<p>Orientation of the plug in a USB Type-C receptacle, indicating which CC pin the partner is
attached on so a Type-C mux can route lanes according to the active mode.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Orientation.NORMAL">
<td><h3 id="Orientation.NORMAL" class="add-link hide-from-toc">NORMAL</h3></td>
            <td><code>1</code></td>
            <td><p>The partner is attached on CC1.</p>
</td>
        </tr>
        <tr id="Orientation.REVERSE">
<td><h3 id="Orientation.REVERSE" class="add-link hide-from-toc">REVERSE</h3></td>
            <td><code>2</code></td>
            <td><p>The partner is attached on CC2 (the plug is flipped).</p>
</td>
        </tr>
</table>


## **TABLES**

### ConnectorState  {#ConnectorState data-text="ConnectorState"}


*Defined in [fuchsia.hardware.usb.connector/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.connector/connector.fidl;l=41)*
<p>Dynamic state of a USB connector.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectorState.data_role">
<td><h3 id="ConnectorState.data_role" class="add-link hide-from-toc">1</h3></td>
            <td><code>data_role</code></td>
            <td>
                <code><a class='link' href='#DataRole'>DataRole</a></code>
            </td>
            <td><p>The data role the USB controller should operate in. Always set by the server.</p>
</td>
        </tr>
        <tr id="ConnectorState.orientation">
<td><h3 id="ConnectorState.orientation" class="add-link hide-from-toc">2</h3></td>
            <td><code>orientation</code></td>
            <td>
                <code><a class='link' href='#Orientation'>Orientation</a></code>
            </td>
            <td><p>The Type-C plug orientation, set whenever a partner's CC orientation is resolved
(independently of <code>data_role</code>) and omitted when unattached, unknown, or non-Type-C.</p>
</td>
        </tr>
</table>

### Spec  {#Spec data-text="Spec"}


*Defined in [fuchsia.hardware.usb.connector/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.connector/connector.fidl;l=50)*
<p>Static hardware characteristics and driver capabilities of a physical USB connector.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Spec.supported_data_roles">
<td><h3 id="Spec.supported_data_roles" class="add-link hide-from-toc">1</h3></td>
            <td><code>supported_data_roles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DataRole'>DataRole</a>&gt;</code>
            </td>
            <td><p>Data roles supported by this connector (for example <code>[DEVICE]</code> or <code>[DEVICE, HOST]</code>).</p>
</td>
        </tr>
        <tr id="Spec.wake_on">
<td><h3 id="Spec.wake_on" class="add-link hide-from-toc">2</h3></td>
            <td><code>wake_on</code></td>
            <td>
                <code><a class='link' href='#ConnectorState'>ConnectorState</a></code>
            </td>
            <td><p><code>ConnectorState</code> fields whose changes actively wake the system from suspend and return a
<code>wake_lease</code> on <code>Watch</code> (must include <code>data_role</code>). Only field presence (set vs. unset) is
significant; the actual values in the table are ignored.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Connector_GetSpec_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Connector_GetSpec_Result data-text="Connector_GetSpec_Result"}
*Defined in [fuchsia.hardware.usb.connector/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.connector/connector.fidl;l=65)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Connector_GetSpec_Result.response">
<td><h3 id="Connector_GetSpec_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Connector_GetSpec_Response'>Connector_GetSpec_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Connector_GetSpec_Result.err">
<td><h3 id="Connector_GetSpec_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Connector_GetSpec_Result.framework_err">
<td><h3 id="Connector_GetSpec_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Connector_Watch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Connector_Watch_Result data-text="Connector_Watch_Result"}
*Defined in [fuchsia.hardware.usb.connector/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.connector/connector.fidl;l=91)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Connector_Watch_Result.response">
<td><h3 id="Connector_Watch_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Connector_Watch_Response'>Connector_Watch_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Connector_Watch_Result.err">
<td><h3 id="Connector_Watch_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Connector_Watch_Result.framework_err">
<td><h3 id="Connector_Watch_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.usb.connector/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.connector/connector.fidl;l=98)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="connector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.connector/connector.fidl;l=99">connector</a></td>
            <td>
                <code>fuchsia.hardware.usb.connector/Connector</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
