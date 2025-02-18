<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.gnss

<p>Protocols and types related to GNSS locations.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=41)*
<p>Device protocol used to connect to a GPS device.</p>
<p>The GNSS (Global Navigation Satellite System) interface provides access to
location data obtained from GNSS receivers.</p>


### Disable {#Device.Disable}

<p>Disable GNSS device and reset to initial status.
Clears any cached fix available
Calling this while GNSS device already enabled is a no-op.</p>
<h2>Errors</h2>
<p>Returns <code>INTERNAL_ERROR</code> incase of any driver issue.</p>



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
Calling this while GNSS device already enabled is a no-op.</p>
<h2>Errors</h2>
<p>Returns MODEM_OFFLINE if modem is offline.
Returns INTERNAL_ERROR incase of any other driver issue.</p>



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
Returns <code>TIMEOUT</code> if time out occurred before obtaining a location
of desired accuracy.
Returns <code>ACTIVE_SESSION_ONGOING</code> if an active session is ongoing.
Returns <code>INTERNAL_ERROR</code> incase of any other driver issue.</p>



#### Request {#Device.GetSingleShotFix_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.gnss.types/'>fuchsia.gnss.types</a>/<a class='link' href='../fuchsia.gnss.types/#FixParams'>FixParams</a></code>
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


## **STRUCTS**

### Device_Disable_Response  {#Device_Disable_Response data-text="Device_Disable_Response"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=58)*

&lt;EMPTY&gt;

### Device_Enable_Response  {#Device_Enable_Response data-text="Device_Enable_Response"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=49)*

&lt;EMPTY&gt;

### Device_GetLastFix_Response  {#Device_GetLastFix_Response data-text="Device_GetLastFix_Response"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=86)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetLastFix_Response.location">
            <td><code>location</code></td>
            <td>
                <code><a class='link' href='../fuchsia.gnss.types/'>fuchsia.gnss.types</a>/<a class='link' href='../fuchsia.gnss.types/#Location'>Location</a></code>
            </td>
            <td><p>GNSS location</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetSingleShotFix_Response  {#Device_GetSingleShotFix_Response data-text="Device_GetSingleShotFix_Response"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=75)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetSingleShotFix_Response.location">
            <td><code>location</code></td>
            <td>
                <code><a class='link' href='../fuchsia.gnss.types/'>fuchsia.gnss.types</a>/<a class='link' href='../fuchsia.gnss.types/#Location'>Location</a></code>
            </td>
            <td><p>GNSS location</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### Error [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=12)*
<p>Errors returned in case of failures.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.MODEM_OFFLINE">
<td><h3 id="Error.MODEM_OFFLINE" class="add-link hide-from-toc">MODEM_OFFLINE</h3></td>
            <td><code>1</code></td>
            <td><p>Modem is offline.</p>
</td>
        </tr>
        <tr id="Error.GNSS_DISABLED">
<td><h3 id="Error.GNSS_DISABLED" class="add-link hide-from-toc">GNSS_DISABLED</h3></td>
            <td><code>2</code></td>
            <td><p>GNSS is disabled.</p>
</td>
        </tr>
        <tr id="Error.TIMEOUT">
<td><h3 id="Error.TIMEOUT" class="add-link hide-from-toc">TIMEOUT</h3></td>
            <td><code>3</code></td>
            <td><p>Timeout occurred while waiting for an action.</p>
</td>
        </tr>
        <tr id="Error.NO_FIX_AVAILABLE">
<td><h3 id="Error.NO_FIX_AVAILABLE" class="add-link hide-from-toc">NO_FIX_AVAILABLE</h3></td>
            <td><code>4</code></td>
            <td><p>No cached fix available.</p>
</td>
        </tr>
        <tr id="Error.INTERNAL_ERROR">
<td><h3 id="Error.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>5</code></td>
            <td><p>Failed due to driver issue,</p>
</td>
        </tr>
        <tr id="Error.ACTIVE_SESSION_ONGOING">
<td><h3 id="Error.ACTIVE_SESSION_ONGOING" class="add-link hide-from-toc">ACTIVE_SESSION_ONGOING</h3></td>
            <td><code>6</code></td>
            <td><p>Active location session is ongoing.</p>
</td>
        </tr>
        <tr id="Error.MISSING_PARAMETERS">
<td><h3 id="Error.MISSING_PARAMETERS" class="add-link hide-from-toc">MISSING_PARAMETERS</h3></td>
            <td><code>7</code></td>
            <td><p>All required parameters are not available.</p>
</td>
        </tr>
</table>



## **UNIONS**

### Device_Disable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Disable_Result data-text="Device_Disable_Result"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=58)*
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
                <code><a class='link' href='#Error'>Error</a></code>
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
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=49)*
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
                <code><a class='link' href='#Error'>Error</a></code>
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

### Device_GetLastFix_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetLastFix_Result data-text="Device_GetLastFix_Result"}
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=86)*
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
                <code><a class='link' href='#Error'>Error</a></code>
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
*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=75)*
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
                <code><a class='link' href='#Error'>Error</a></code>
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




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.gnss/gnss_device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=92)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gnss/gnss_device.fidl;l=93">device</a></td>
            <td>
                <code>fuchsia.hardware.gnss/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
