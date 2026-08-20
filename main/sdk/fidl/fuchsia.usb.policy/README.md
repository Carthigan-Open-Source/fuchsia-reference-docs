<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.usb.policy

<p>The fuchsia.usb.policy interfaces provide mechanisms for clients to query and monitor
the overall state of USB devices and the USB subsystem, independent of the underlying
hardware driver implementations.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Configuration {#Configuration}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=36)*
<p>Protocol for querying and dynamically reconfiguring USB peripheral functions.</p>
<p>Enables policy managers and system command-line tools to inspect active USB peripheral
configurations and reconfigure the peripheral device function stack at runtime.</p>


### GetConfiguration {#Configuration.GetConfiguration}

<p>Retrieves the current USB device descriptor and active configuration descriptors.</p>
<h1>Errors</h1>
<ul>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: Peripheral function querying is not supported on the target
hardware.</li>
</ul>



#### Request {#Configuration.GetConfiguration_Request}

&lt;EMPTY&gt;


#### Response {#Configuration.GetConfiguration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Configuration_GetConfiguration_Result'>Configuration_GetConfiguration_Result</a></code>
            </td>
        </tr>
</table>

### SetConfiguration {#Configuration.SetConfiguration}

<p>Sets and activates a new USB peripheral function configuration.</p>
<p>Teardown of the previous peripheral function stack occurs before initializing
and binding the newly specified functions. The call completes once the peripheral
controller and underlying function drivers are registered and ready.</p>
<h1>Errors</h1>
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code>: Configuration parameters are invalid.</li>
<li><code>ZX_ERR_ALREADY_BOUND</code>: An existing peripheral configuration is locked or undergoing
transition.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The requested combination of functions cannot be supported
simultaneously.</li>
</ul>



#### Request {#Configuration.SetConfiguration_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>device_desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.peripheral/'>fuchsia.hardware.usb.peripheral</a>/<a class='link' href='../fuchsia.hardware.usb.peripheral/#DeviceDescriptor'>DeviceDescriptor</a></code>
            </td>
        </tr>
        <tr>
            <td><code>config_descriptors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.usb.peripheral/'>fuchsia.hardware.usb.peripheral</a>/<a class='link' href='../fuchsia.hardware.usb.peripheral/#ConfigurationDescriptor'>ConfigurationDescriptor</a>&gt;:5</code>
            </td>
        </tr>
</table>


#### Response {#Configuration.SetConfiguration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Configuration_SetConfiguration_Result'>Configuration_SetConfiguration_Result</a></code>
            </td>
        </tr>
</table>

## Health {#Health}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=20)*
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
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=27)*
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


## **STRUCTS**

### Configuration_GetConfiguration_Response  {#Configuration_GetConfiguration_Response data-text="Configuration_GetConfiguration_Response"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=43)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Configuration_GetConfiguration_Response.device_desc">
            <td><code>device_desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.peripheral/'>fuchsia.hardware.usb.peripheral</a>/<a class='link' href='../fuchsia.hardware.usb.peripheral/#DeviceDescriptor'>DeviceDescriptor</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Configuration_GetConfiguration_Response.config_descriptors">
            <td><code>config_descriptors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.usb.peripheral/'>fuchsia.hardware.usb.peripheral</a>/<a class='link' href='../fuchsia.hardware.usb.peripheral/#ConfigurationDescriptor'>ConfigurationDescriptor</a>&gt;:5</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Configuration_SetConfiguration_Response  {#Configuration_SetConfiguration_Response data-text="Configuration_SetConfiguration_Response"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=66)*

&lt;EMPTY&gt;



## **TABLES**

### HealthReport  {#HealthReport data-text="HealthReport"}


*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=11)*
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

### Configuration_GetConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Configuration_GetConfiguration_Result data-text="Configuration_GetConfiguration_Result"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=43)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Configuration_GetConfiguration_Result.response">
<td><h3 id="Configuration_GetConfiguration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Configuration_GetConfiguration_Response'>Configuration_GetConfiguration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_GetConfiguration_Result.err">
<td><h3 id="Configuration_GetConfiguration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_GetConfiguration_Result.framework_err">
<td><h3 id="Configuration_GetConfiguration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Configuration_SetConfiguration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Configuration_SetConfiguration_Result data-text="Configuration_SetConfiguration_Result"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=66)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Configuration_SetConfiguration_Result.response">
<td><h3 id="Configuration_SetConfiguration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Configuration_SetConfiguration_Response'>Configuration_SetConfiguration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_SetConfiguration_Result.err">
<td><h3 id="Configuration_SetConfiguration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_SetConfiguration_Result.framework_err">
<td><h3 id="Configuration_SetConfiguration_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Health_GetReport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Health_GetReport_Result data-text="Health_GetReport_Result"}
*Defined in [fuchsia.usb.policy/policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.usb.policy/policy.fidl;l=22)*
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



