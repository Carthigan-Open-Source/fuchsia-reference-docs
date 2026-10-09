<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.power.usb

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Debug {#Debug}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=64)*
<p>Protocol for test and debug control of the USB Type-C port (e.g. cable-breaker).</p>


### SetConnected {#Debug.SetConnected}

<p>Connects or disconnects the physical Type-C CC lines and USB data switch.</p>
<p>When <code>connected</code> is <code>false</code>, disables autonomous DRP toggling and opens CC1/CC2
terminations to simulate a physical cable unplug. When <code>connected</code> is <code>true</code>,
restores autonomous DRP Rp/Rd toggling and restarts connection detection; if
<code>wake_lease</code> is provided, the driver holds it across CC attach debounce and
BC1.2 detection so the system does not re-suspend before USB re-enumerates.</p>



#### Request {#Debug.SetConnected_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


#### Response {#Debug.SetConnected_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Debug_SetConnected_Result'>Debug_SetConnected_Result</a></code>
            </td>
        </tr>
</table>

## UsbSource {#UsbSource}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=25)*


### GetSpec {#UsbSource.GetSpec}

<p>Returns static hardware characteristics of the USB source immediately.</p>



#### Request {#UsbSource.GetSpec_Request}

&lt;EMPTY&gt;


#### Response {#UsbSource.GetSpec_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbSource_GetSpec_Result'>UsbSource_GetSpec_Result</a></code>
            </td>
        </tr>
</table>

### GetStatus {#UsbSource.GetStatus}

<p>Returns dynamic status of the USB source immediately.</p>



#### Request {#UsbSource.GetStatus_Request}

&lt;EMPTY&gt;


#### Response {#UsbSource.GetStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbSource_GetStatus_Result'>UsbSource_GetStatus_Result</a></code>
            </td>
        </tr>
</table>

### SetInputCurrentLimit {#UsbSource.SetInputCurrentLimit}

<p>Set the maximum current limit for this USB input.</p>



#### Request {#UsbSource.SetInputCurrentLimit_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>limit_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#UsbSource.SetInputCurrentLimit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbSource_SetInputCurrentLimit_Result'>UsbSource_SetInputCurrentLimit_Result</a></code>
            </td>
        </tr>
</table>

### Watch {#UsbSource.Watch}

<p>Hanging get for status updates.
See <a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Source.Watch'>Source.Watch</a> for semantics.</p>
<h1>Errors</h1>
<ul>
<li><code>ALREADY_BOUND</code> if <code>Watch</code> is called before the previous call completes.</li>
</ul>



#### Request {#UsbSource.Watch_Request}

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


#### Response {#UsbSource.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbSource_Watch_Result'>UsbSource_Watch_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Debug_SetConnected_Response  {#Debug_SetConnected_Response data-text="Debug_SetConnected_Response"}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=75)*

&lt;EMPTY&gt;

### UsbSource_GetSpec_Response  {#UsbSource_GetSpec_Response data-text="UsbSource_GetSpec_Response"}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=27)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbSource_GetSpec_Response.spec">
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#Spec'>Spec</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbSource_GetStatus_Response  {#UsbSource_GetStatus_Response data-text="UsbSource_GetStatus_Response"}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=32)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbSource_GetStatus_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbSource_SetInputCurrentLimit_Response  {#UsbSource_SetInputCurrentLimit_Response data-text="UsbSource_SetInputCurrentLimit_Response"}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=39)*

&lt;EMPTY&gt;

### UsbSource_Watch_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#UsbSource_Watch_Response data-text="UsbSource_Watch_Response"}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=51)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbSource_Watch_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UsbSource_Watch_Response.wake_lease">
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


*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=11)*
<p>Static hardware characteristics of the USB source.</p>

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
</table>

### Status  {#Status data-text="Status"}


*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=17)*
<p>Dynamic status of the USB source.</p>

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
        <tr id="Status.input_current_limit_ua">
<td><h3 id="Status.input_current_limit_ua" class="add-link hide-from-toc">2</h3></td>
            <td><code>input_current_limit_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The current settled input current limit, in microamps.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Debug_SetConnected_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Debug_SetConnected_Result data-text="Debug_SetConnected_Result"}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=75)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Debug_SetConnected_Result.response">
<td><h3 id="Debug_SetConnected_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Debug_SetConnected_Response'>Debug_SetConnected_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_SetConnected_Result.err">
<td><h3 id="Debug_SetConnected_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_SetConnected_Result.framework_err">
<td><h3 id="Debug_SetConnected_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbSource_GetSpec_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbSource_GetSpec_Result data-text="UsbSource_GetSpec_Result"}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=27)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbSource_GetSpec_Result.response">
<td><h3 id="UsbSource_GetSpec_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbSource_GetSpec_Response'>UsbSource_GetSpec_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbSource_GetSpec_Result.err">
<td><h3 id="UsbSource_GetSpec_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbSource_GetSpec_Result.framework_err">
<td><h3 id="UsbSource_GetSpec_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbSource_GetStatus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbSource_GetStatus_Result data-text="UsbSource_GetStatus_Result"}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=32)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbSource_GetStatus_Result.response">
<td><h3 id="UsbSource_GetStatus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbSource_GetStatus_Response'>UsbSource_GetStatus_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbSource_GetStatus_Result.err">
<td><h3 id="UsbSource_GetStatus_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbSource_GetStatus_Result.framework_err">
<td><h3 id="UsbSource_GetStatus_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbSource_SetInputCurrentLimit_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbSource_SetInputCurrentLimit_Result data-text="UsbSource_SetInputCurrentLimit_Result"}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=39)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbSource_SetInputCurrentLimit_Result.response">
<td><h3 id="UsbSource_SetInputCurrentLimit_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbSource_SetInputCurrentLimit_Response'>UsbSource_SetInputCurrentLimit_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbSource_SetInputCurrentLimit_Result.err">
<td><h3 id="UsbSource_SetInputCurrentLimit_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbSource_SetInputCurrentLimit_Result.framework_err">
<td><h3 id="UsbSource_SetInputCurrentLimit_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbSource_Watch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#UsbSource_Watch_Result data-text="UsbSource_Watch_Result"}
*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=51)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbSource_Watch_Result.response">
<td><h3 id="UsbSource_Watch_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbSource_Watch_Response'>UsbSource_Watch_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbSource_Watch_Result.err">
<td><h3 id="UsbSource_Watch_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.power.source/'>fuchsia.hardware.power.source</a>/<a class='link' href='../fuchsia.hardware.power.source/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbSource_Watch_Result.framework_err">
<td><h3 id="UsbSource_Watch_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### DebugService {#DebugService data-text="DebugService"}

*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=78)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="debug">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=79">debug</a></td>
            <td>
                <code>fuchsia.hardware.power.usb/Debug</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.power.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=57)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="usb">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=58">usb</a></td>
            <td>
                <code>fuchsia.hardware.power.usb/UsbSource</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="power_source">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.usb/usb.fidl;l=59">power_source</a></td>
            <td>
                <code>fuchsia.hardware.power.source/Source</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
