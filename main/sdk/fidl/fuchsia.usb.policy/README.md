<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.usb.policy

<p>The fuchsia.usb.policy interfaces provide mechanisms for clients to query and monitor
the overall state of USB devices and the USB subsystem, independent of the underlying
hardware driver implementations.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Health {#Health}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=19)*
<p>Protocol for retrieving diagnostic and health information from the USB system.</p>


### GetReport {#Health.GetReport}

<p>Returns a snapshot of the current USB health and device state.</p>



#### Request {#Health.GetReport_Request}

&lt;EMPTY&gt;


#### Response {#Health.GetReport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Health_GetReport_Result'>Health_GetReport_Result</a></code>
            </td>
        </tr>
</table>

## PolicyProvider {#PolicyProvider}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=25)*
<p>An interface to monitor dynamic changes to the USB device state.</p>


### WatchDeviceState {#PolicyProvider.WatchDeviceState}

<p>Notify a client of an updated device state value via a hanging get.
The first time this is called, it will return right away with the
current state. Subsequent calls will hang until there is a change
to report.
Returns a table containing the updated device state.</p>



#### Request {#PolicyProvider.WatchDeviceState_Request}

&lt;EMPTY&gt;


#### Response {#PolicyProvider.WatchDeviceState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.policy/'>fuchsia.hardware.usb.policy</a>/<a class='link' href='../fuchsia.hardware.usb.policy/#DeviceStateWatcher_WatchDeviceState_Result'>DeviceStateWatcher_WatchDeviceState_Result</a></code>
            </td>
        </tr>
</table>




## **TABLES**

### HealthReport  {#HealthReport data-text="HealthReport"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=10)*
<p>A snapshot of the USB controller's current status and health.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HealthReport.state">
<td><h3 id="HealthReport.state" class="add-link hide-from-toc">1</h3></td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.policy/'>fuchsia.hardware.usb.policy</a>/<a class='link' href='../fuchsia.hardware.usb.policy/#DeviceState'>DeviceState</a></code>
            </td>
            <td><p>The current state of the device as defined by the USB 2.0 spec.</p>
</td>
        </tr>
        <tr id="HealthReport.address">
<td><h3 id="HealthReport.address" class="add-link hide-from-toc">2</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The address assigned to the USB device.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Health_GetReport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Health_GetReport_Result data-text="Health_GetReport_Result"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=21)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Health_GetReport_Result.response">
<td><h3 id="Health_GetReport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#HealthReport'>HealthReport</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Health_GetReport_Result.err">
<td><h3 id="Health_GetReport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Health_GetReport_Result.framework_err">
<td><h3 id="Health_GetReport_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=30)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="provider">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=32">provider</a></td>
            <td>
                <code>fuchsia.usb.policy/PolicyProvider</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
