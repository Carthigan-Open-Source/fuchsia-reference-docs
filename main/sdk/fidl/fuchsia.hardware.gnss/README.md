<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.gnss

<p>Protocols and types related to GNSS locations.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=34)*
<p>Device protocol used to connect to a GPS device.</p>
<p>The GNSS (Global Navigation Satellite System) interface provides access to
location data obtained from GNSS receivers.</p>


### Disable {#Device.Disable}

<p>Disable GNSS device and reset to initial status.
Clears any cached fix available
Calling this while the GNSS device is already enabled is a no-op.</p>
<h2>Errors</h2>
<p>Returns <code>INTERNAL_ERROR</code> in case of any driver issue.</p>



#### Request {#Device.Disable_Request}

&lt;EMPTY&gt;


#### Response {#Device.Disable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Disable_Result'>Device_Disable_Result</a></code>
            </td>
        </tr>
</table>

### Enable {#Device.Enable}

<p>Enable GNSS device and reset to initial status.
Calling this while the GNSS device is already enabled is a no-op.</p>
<h2>Errors</h2>
<p>Returns MODEM_OFFLINE if modem is offline.
Returns INTERNAL_ERROR in case of any other driver issue.</p>



#### Request {#Device.Enable_Request}

&lt;EMPTY&gt;


#### Response {#Device.Enable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Enable_Result'>Device_Enable_Result</a></code>
            </td>
        </tr>
</table>

### GetCapabilities {#Device.GetCapabilities}

<p>Get the device's supported capabilities.</p>



#### Request {#Device.GetCapabilities_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetCapabilities_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetCapabilities_Result'>Device_GetCapabilities_Result</a></code>
            </td>
        </tr>
</table>

### GetLastFix {#Device.GetLastFix}

<p>Return location obtained in the most recent successful session.</p>
<h2>Errors</h2>
<p>Returns <code>GNSS_DISABLED</code> if GNSS is disabled.
Returns <code>NO_FIX_AVAILABLE</code> if no fix is available.</p>



#### Request {#Device.GetLastFix_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetLastFix_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetLastFix_Result'>Device_GetLastFix_Result</a></code>
            </td>
        </tr>
</table>

### GetSingleShotFix {#Device.GetSingleShotFix}

<p>Get a single shot time-limited position fix with a
specified accuracy.</p>
<h2>Errors</h2>
<p>Returns <code>GNSS_DISABLED</code> if GNSS is disabled.
Returns <code>MISSING_PARAMETERS</code> if all required fix parameters
are not provided in the request.
Returns <code>ACTIVE_SESSION_ONGOING</code> if an active session is ongoing.
Returns <code>NOT_SUPPORTED</code> if this feature is not supported.
Returns <code>INTERNAL_ERROR</code> in case of any other driver issue.</p>



#### Request {#Device.GetSingleShotFix_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#FixParams'>FixParams</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.GetSingleShotFix_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetSingleShotFix_Result'>Device_GetSingleShotFix_Result</a></code>
            </td>
        </tr>
</table>

### StartTimeBasedLocationTracking {#Device.StartTimeBasedLocationTracking}

<p>Start a location tracking session.</p>
<h2>Errors</h2>
<p>Returns <code>GNSS_DISABLED</code> if GNSS is disabled.
Returns <code>MISSING_PARAMETERS</code> if all required fix parameters
are not provided in the request.
Returns <code>ACTIVE_SESSION_ONGOING</code> if an active session is ongoing.
Returns <code>NOT_SUPPORTED</code> if this feature is not supported.
Returns <code>INTERNAL_ERROR</code> in case of any other driver issue.</p>



#### Request {#Device.StartTimeBasedLocationTracking_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#FixParams'>FixParams</a></code>
            </td>
        </tr>
        <tr>
            <td><code>interval_msec</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>server_end:<a class='link' href='#LocationListener'>LocationListener</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.StartTimeBasedLocationTracking_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_StartTimeBasedLocationTracking_Result'>Device_StartTimeBasedLocationTracking_Result</a></code>
            </td>
        </tr>
</table>

## LocationListener {#LocationListener}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=12)*
<p>Listener for location updates.</p>


### GetNextLocation {#LocationListener.GetNextLocation}

<p>Hanging-get to obtain next location in the tracking session.</p>
<p>This call blocks until a new location is is available.</p>
<h2>Errors</h2>
<p>Returns <code>GNSS_DISABLED</code> if GNSS is disabled.
Returns <code>TIMEOUT</code> if time out occurred before obtaining an initial
location of desired accuracy.
Returns <code>INTERNAL_ERROR</code> in case of any unspecified issue.
Returns <code>BAD_STATE</code> when there is a pending GetNextLocation call.</p>



#### Request {#LocationListener.GetNextLocation_Request}

&lt;EMPTY&gt;


#### Response {#LocationListener.GetNextLocation_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LocationListener_GetNextLocation_Result'>LocationListener_GetNextLocation_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_Disable_Response  {#Device_Disable_Response data-text="Device_Disable_Response"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=51)*

&lt;EMPTY&gt;

### Device_Enable_Response  {#Device_Enable_Response data-text="Device_Enable_Response"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=42)*

&lt;EMPTY&gt;

### Device_GetCapabilities_Response  {#Device_GetCapabilities_Response data-text="Device_GetCapabilities_Response"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=103)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetCapabilities_Response.capabilities">
            <td><code>capabilities</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#Capabilities'>Capabilities</a></code>
            </td>
            <td><p>Capability bit mask.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetLastFix_Response  {#Device_GetLastFix_Response data-text="Device_GetLastFix_Response"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=97)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetLastFix_Response.location">
            <td><code>location</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#Location'>Location</a></code>
            </td>
            <td><p>GNSS location.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetSingleShotFix_Response  {#Device_GetSingleShotFix_Response data-text="Device_GetSingleShotFix_Response"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=67)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetSingleShotFix_Response.location">
            <td><code>location</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#Location'>Location</a></code>
            </td>
            <td><p>GNSS location.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_StartTimeBasedLocationTracking_Response  {#Device_StartTimeBasedLocationTracking_Response data-text="Device_StartTimeBasedLocationTracking_Response"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=89)*

&lt;EMPTY&gt;

### LocationListener_GetNextLocation_Response  {#LocationListener_GetNextLocation_Response data-text="LocationListener_GetNextLocation_Response"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=23)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="LocationListener_GetNextLocation_Response.location">
            <td><code>location</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#Location'>Location</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### Device_Disable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Disable_Result data-text="Device_Disable_Result"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=51)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Disable_Result.response">
<td><h3 id="Device_Disable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Disable_Response'>Device_Disable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Disable_Result.err">
<td><h3 id="Device_Disable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Disable_Result.framework_err">
<td><h3 id="Device_Disable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Enable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Enable_Result data-text="Device_Enable_Result"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=42)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Enable_Result.response">
<td><h3 id="Device_Enable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Enable_Response'>Device_Enable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Enable_Result.err">
<td><h3 id="Device_Enable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Enable_Result.framework_err">
<td><h3 id="Device_Enable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetCapabilities_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetCapabilities_Result data-text="Device_GetCapabilities_Result"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=103)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetCapabilities_Result.response">
<td><h3 id="Device_GetCapabilities_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetCapabilities_Response'>Device_GetCapabilities_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetCapabilities_Result.framework_err">
<td><h3 id="Device_GetCapabilities_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetLastFix_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetLastFix_Result data-text="Device_GetLastFix_Result"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=97)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetLastFix_Result.response">
<td><h3 id="Device_GetLastFix_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetLastFix_Response'>Device_GetLastFix_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetLastFix_Result.err">
<td><h3 id="Device_GetLastFix_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetLastFix_Result.framework_err">
<td><h3 id="Device_GetLastFix_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetSingleShotFix_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetSingleShotFix_Result data-text="Device_GetSingleShotFix_Result"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=67)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetSingleShotFix_Result.response">
<td><h3 id="Device_GetSingleShotFix_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetSingleShotFix_Response'>Device_GetSingleShotFix_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetSingleShotFix_Result.err">
<td><h3 id="Device_GetSingleShotFix_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetSingleShotFix_Result.framework_err">
<td><h3 id="Device_GetSingleShotFix_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_StartTimeBasedLocationTracking_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_StartTimeBasedLocationTracking_Result data-text="Device_StartTimeBasedLocationTracking_Result"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=89)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_StartTimeBasedLocationTracking_Result.response">
<td><h3 id="Device_StartTimeBasedLocationTracking_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_StartTimeBasedLocationTracking_Response'>Device_StartTimeBasedLocationTracking_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StartTimeBasedLocationTracking_Result.err">
<td><h3 id="Device_StartTimeBasedLocationTracking_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_StartTimeBasedLocationTracking_Result.framework_err">
<td><h3 id="Device_StartTimeBasedLocationTracking_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### LocationListener_GetNextLocation_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#LocationListener_GetNextLocation_Result data-text="LocationListener_GetNextLocation_Result"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=23)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LocationListener_GetNextLocation_Result.response">
<td><h3 id="LocationListener_GetNextLocation_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LocationListener_GetNextLocation_Response'>LocationListener_GetNextLocation_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="LocationListener_GetNextLocation_Result.err">
<td><h3 id="LocationListener_GetNextLocation_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.location.gnss.types/'>fuchsia.location.gnss.types</a>/<a class='link' href='../fuchsia.location.gnss.types/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="LocationListener_GetNextLocation_Result.framework_err">
<td><h3 id="LocationListener_GetNextLocation_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=109)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=110">device</a></td>
            <td>
                <code>fuchsia.hardware.gnss/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
