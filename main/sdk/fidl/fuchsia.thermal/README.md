<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.thermal

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## ClientStateConnector {#ClientStateConnector}
*Defined in [fuchsia.thermal/client_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/client_state.fidl;l=22)*
<p>Allows a client to connect a <a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a> to the thermal state of
a given <a class='link' href='#ClientType'>ClientType</a>.</p>


### Connect {#ClientStateConnector.Connect}

<p>Connects a <a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a> to the thermal state of the specified
<a class='link' href='#ClientType'>ClientType</a>.</p>
<p>A client may call this method and begin using the <a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a>
client endpoint immediately.</p>
<p>If <code>client_type</code> does not exactly (case-sensitive) match with a client
entry found in the central thermal configuration, then the request will
fail. On failure, both the <code>watcher</code> server endpoint as well as the
current <code>ClientStateConnector</code> connection will be terminated.</p>
<ul>
<li>
<p><code>client_type</code> specifies the client-specific thermal state to which
<code>watcher</code> should be connected. The value is valid iff it matches with a
client entry found in the central thermal configuration.</p>
</li>
<li>
<p><code>watcher</code> is the server endpoint of a <a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a> channel
that will be connected to the thermal state of <code>client_type</code>.</p>
</li>
</ul>



#### Request {#ClientStateConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>client_type</code></td>
            <td>
                <code><a class='link' href='#ClientType'>ClientType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a></code>
            </td>
        </tr>
</table>


## ClientStateWatcher {#ClientStateWatcher}
*Defined in [fuchsia.thermal/client_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/client_state.fidl;l=54)*
<p>Allows a client to watch for changes to its thermal state.</p>
<p>This protocol cannot be connected to the service directly. Instead, the
server endpoint of a <code>ClientStateWatcher</code> channel must be connected to the
thermal state of the desired client type using the
[<code>ClientStateConnector.Connect'] method. The client endpoint of a  </code>ClientStateWatcher` channel is only useful after it has been connected in
this way.</p>


### Watch {#ClientStateWatcher.Watch}

<p>Watches for changes to a client's thermal state.</p>
<p>A client's thermal state is determined according to the central thermal
configuration of its specific type. See the
<a href="/src/power/power-manager/thermal_config/README.md">README.md</a> for more
details.</p>
<p>On a given connection, the first call will return immediately with the
client's current thermal state. Subsequent <code>Watch</code> requests will only
return a new <code>state</code> if the client's thermal state has changed. This
follows the <a href="https://fuchsia.dev/fuchsia-src/concepts/api/fidl#hanging-get">hanging
get</a>
pattern.</p>
<ul>
<li><code>state</code> is an unsigned integer representing the client's thermal
state.</li>
</ul>



#### Request {#ClientStateWatcher.Watch_Request}

&lt;EMPTY&gt;


#### Response {#ClientStateWatcher.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>

## SensorManager {#SensorManager}
*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=54)*
<p>Interface that manages interactions and the working state of thermal sensors.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### ClearTemperatureOverride {#SensorManager.ClearTemperatureOverride}

<p>Clears the temperature override set by <code>SetTemperatureOverride</code>.
If no temperature override has been set, this interaction does nothing.</p>
<p>If a sensor with the given <code>name</code> is not found,
<code>ClearTemperatureOverrideError.SENSOR_NOT_FOUND</code> is returned.</p>



#### Request {#SensorManager.ClearTemperatureOverride_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.temperature/'>fuchsia.hardware.temperature</a>/<a class='link' href='../fuchsia.hardware.temperature/#SensorName'>SensorName</a></code>
            </td>
        </tr>
</table>


#### Response {#SensorManager.ClearTemperatureOverride_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SensorManager_ClearTemperatureOverride_Result'>SensorManager_ClearTemperatureOverride_Result</a></code>
            </td>
        </tr>
</table>

### Connect {#SensorManager.Connect}

<p>Connects to the thermal sensor with the given <code>name</code>.</p>
<p>If any required arguments are not provided,
<code>ConnectError.INVALID_ARGUMENTS</code> is returned.</p>
<p>If a sensor with the given <code>name</code> is not found,
<code>ConnectError.SENSOR_NOT_FOUND</code> is returned.</p>



#### Request {#SensorManager.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SensorManagerConnectRequest'>SensorManagerConnectRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#SensorManager.Connect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SensorManager_Connect_Result'>SensorManager_Connect_Result</a></code>
            </td>
        </tr>
</table>

### ListSensors {#SensorManager.ListSensors}

<p>Lists sensors that may be controlled and connected to by clients.</p>



#### Request {#SensorManager.ListSensors_Request}

&lt;EMPTY&gt;


#### Response {#SensorManager.ListSensors_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SensorManager_ListSensors_Result'>SensorManager_ListSensors_Result</a></code>
            </td>
        </tr>
</table>

### SetTemperatureOverride {#SensorManager.SetTemperatureOverride}

<p>Sets an override temperature for the sensor with <code>name</code>.</p>
<p>When an override temperature is set, internal thermal policies will
use the override temperature. Temperature values retrieved from
sensor connections vended by <code>Connect</code> will also receive the override
temperature.</p>
<p>This interaction does not affect the thermal sensor itself.
Clients who connect directly to the sensor without <code>Connect</code> will
receive the real sensor value.</p>
<p>If a sensor with the given <code>name</code> is not found,
<code>SetTemperatureOverrideError.SENSOR_NOT_FOUND</code> is returned.</p>



#### Request {#SensorManager.SetTemperatureOverride_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.temperature/'>fuchsia.hardware.temperature</a>/<a class='link' href='../fuchsia.hardware.temperature/#SensorName'>SensorName</a></code>
            </td>
        </tr>
        <tr>
            <td><code>override_temperature</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr>
</table>


#### Response {#SensorManager.SetTemperatureOverride_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SensorManager_SetTemperatureOverride_Result'>SensorManager_SetTemperatureOverride_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### SensorManager_ClearTemperatureOverride_Response  {#SensorManager_ClearTemperatureOverride_Response data-text="SensorManager_ClearTemperatureOverride_Response"}
*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=85)*

&lt;EMPTY&gt;

### SensorManager_Connect_Response  {#SensorManager_Connect_Response data-text="SensorManager_Connect_Response"}
*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=100)*

&lt;EMPTY&gt;

### SensorManager_ListSensors_Response  {#SensorManager_ListSensors_Response data-text="SensorManager_ListSensors_Response"}
*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=56)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SensorManager_ListSensors_Response.sensors">
            <td><code>sensors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SensorInfo'>SensorInfo</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SensorManager_SetTemperatureOverride_Response  {#SensorManager_SetTemperatureOverride_Response data-text="SensorManager_SetTemperatureOverride_Response"}
*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=76)*

&lt;EMPTY&gt;


## **ENUMS**

### ClearTemperatureOverrideError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ClearTemperatureOverrideError data-text="ClearTemperatureOverrideError"}
Type: <code>uint32</code>

*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=38)*
<p>Errors returned from calls to <code>SensorManager.ClearTemperatureOverrideError</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ClearTemperatureOverrideError.INTERNAL">
<td><h3 id="ClearTemperatureOverrideError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ClearTemperatureOverrideError.SENSOR_NOT_FOUND">
<td><h3 id="ClearTemperatureOverrideError.SENSOR_NOT_FOUND" class="add-link hide-from-toc">SENSOR_NOT_FOUND</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### ConnectError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConnectError data-text="ConnectError"}
Type: <code>uint32</code>

*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=45)*
<p>Errors returned from calls to <code>SensorManager.ConnectError</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConnectError.INTERNAL">
<td><h3 id="ConnectError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ConnectError.INVALID_ARGUMENTS">
<td><h3 id="ConnectError.INVALID_ARGUMENTS" class="add-link hide-from-toc">INVALID_ARGUMENTS</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ConnectError.SENSOR_NOT_FOUND">
<td><h3 id="ConnectError.SENSOR_NOT_FOUND" class="add-link hide-from-toc">SENSOR_NOT_FOUND</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### SetTemperatureOverrideError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SetTemperatureOverrideError data-text="SetTemperatureOverrideError"}
Type: <code>uint32</code>

*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=31)*
<p>Errors returned from calls to <code>SensorManager.SetTemperatureOverride</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SetTemperatureOverrideError.INTERNAL">
<td><h3 id="SetTemperatureOverrideError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SetTemperatureOverrideError.SENSOR_NOT_FOUND">
<td><h3 id="SetTemperatureOverrideError.SENSOR_NOT_FOUND" class="add-link hide-from-toc">SENSOR_NOT_FOUND</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### SensorInfo  {#SensorInfo data-text="SensorInfo"}


*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=23)*
<p>Information about a sensor.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorInfo.name">
<td><h3 id="SensorInfo.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.temperature/'>fuchsia.hardware.temperature</a>/<a class='link' href='../fuchsia.hardware.temperature/#SensorName'>SensorName</a></code>
            </td>
            <td><p>Unique board-level sensor name/type identifier (for example, matched by client thermal
configurations and exposed as <code>thermal_zone&lt;N&gt;/type</code> in Starnix).</p>
</td>
        </tr>
</table>

### SensorManagerConnectRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SensorManagerConnectRequest data-text="SensorManagerConnectRequest"}


*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=94)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorManagerConnectRequest.name">
<td><h3 id="SensorManagerConnectRequest.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.temperature/'>fuchsia.hardware.temperature</a>/<a class='link' href='../fuchsia.hardware.temperature/#SensorName'>SensorName</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="SensorManagerConnectRequest.server_end">
<td><h3 id="SensorManagerConnectRequest.server_end" class="add-link hide-from-toc">2</h3></td>
            <td><code>server_end</code></td>
            <td>
                <code><a class='link' href='#SensorServer'>SensorServer</a></code>
            </td>
            <td><p>Required.
Selects which protocol interface (<code>temperature</code> or <code>trippoint</code>) to connect on the sensor.</p>
</td>
        </tr>
</table>


## **UNIONS**

### SensorManager_ClearTemperatureOverride_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SensorManager_ClearTemperatureOverride_Result data-text="SensorManager_ClearTemperatureOverride_Result"}
*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=85)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorManager_ClearTemperatureOverride_Result.response">
<td><h3 id="SensorManager_ClearTemperatureOverride_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SensorManager_ClearTemperatureOverride_Response'>SensorManager_ClearTemperatureOverride_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SensorManager_ClearTemperatureOverride_Result.err">
<td><h3 id="SensorManager_ClearTemperatureOverride_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ClearTemperatureOverrideError'>ClearTemperatureOverrideError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SensorManager_ClearTemperatureOverride_Result.framework_err">
<td><h3 id="SensorManager_ClearTemperatureOverride_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SensorManager_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SensorManager_Connect_Result data-text="SensorManager_Connect_Result"}
*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=100)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorManager_Connect_Result.response">
<td><h3 id="SensorManager_Connect_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SensorManager_Connect_Response'>SensorManager_Connect_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SensorManager_Connect_Result.err">
<td><h3 id="SensorManager_Connect_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ConnectError'>ConnectError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SensorManager_Connect_Result.framework_err">
<td><h3 id="SensorManager_Connect_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SensorManager_ListSensors_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SensorManager_ListSensors_Result data-text="SensorManager_ListSensors_Result"}
*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=56)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorManager_ListSensors_Result.response">
<td><h3 id="SensorManager_ListSensors_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SensorManager_ListSensors_Response'>SensorManager_ListSensors_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SensorManager_ListSensors_Result.framework_err">
<td><h3 id="SensorManager_ListSensors_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SensorManager_SetTemperatureOverride_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SensorManager_SetTemperatureOverride_Result data-text="SensorManager_SetTemperatureOverride_Result"}
*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=76)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorManager_SetTemperatureOverride_Result.response">
<td><h3 id="SensorManager_SetTemperatureOverride_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SensorManager_SetTemperatureOverride_Response'>SensorManager_SetTemperatureOverride_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SensorManager_SetTemperatureOverride_Result.err">
<td><h3 id="SensorManager_SetTemperatureOverride_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SetTemperatureOverrideError'>SetTemperatureOverrideError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SensorManager_SetTemperatureOverride_Result.framework_err">
<td><h3 id="SensorManager_SetTemperatureOverride_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SensorServer [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SensorServer data-text="SensorServer"}
*Defined in [fuchsia.thermal/sensor_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/sensor_manager.fidl;l=11)*
<p>The server end for a thermal sensor connection.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorServer.temperature">
<td><h3 id="SensorServer.temperature" class="add-link hide-from-toc">1</h3></td>
            <td><code>temperature</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.hardware.temperature/'>fuchsia.hardware.temperature</a>/<a class='link' href='../fuchsia.hardware.temperature/#Device'>Device</a></code>
            </td>
            <td><p>Connects to the sensor's <code>fuchsia.hardware.temperature.Device</code> protocol.</p>
</td>
        </tr>
        <tr id="SensorServer.trippoint">
<td><h3 id="SensorServer.trippoint" class="add-link hide-from-toc">2</h3></td>
            <td><code>trippoint</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.hardware.trippoint/'>fuchsia.hardware.trippoint</a>/<a class='link' href='../fuchsia.hardware.trippoint/#TripPoint'>TripPoint</a></code>
            </td>
            <td><p>Connects to the sensor's <code>fuchsia.hardware.trippoint.TripPoint</code> protocol.</p>
<p>Trip point configuration (<code>SetTripPoints</code>, <code>GetTripPointDescriptors</code>, and
<code>WaitForAnyTripPoint</code>) is shared across all clients connected to the same sensor.</p>
</td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_THERMAL_LOAD">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/thermal.fidl;l=41">MAX_THERMAL_LOAD</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum value of the normalized thermal load. This value bounds the width (and therefore
also the precision) of the normalized thermal limiting range starting from 0. Trip points must
be specified within this range.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ClientType">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.thermal/client_state.fidl;l=17">ClientType</a></td>
            <td>
                <code>string</code>[<code>8</code>]</td>
            <td><p>A string that represents the type of client using the protocol.</p>
<p><code>ClientType</code> is used as a parameter to <a class='link' href='#ClientStateConnector.Connect'>ClientStateConnector.Connect</a> to
connect a <a class='link' href='#ClientStateWatcher'>ClientStateWatcher</a> to the thermal state of the desired client
type.</p>
<p>A <code>ClientType</code> value should describe the type of subsystem a client
represents and must exactly (case-sensitive) match with a client entry found
in the central thermal configuration. Typical examples include "audio",
"wifi", etc.</p>
</td>
        </tr>
</table>
