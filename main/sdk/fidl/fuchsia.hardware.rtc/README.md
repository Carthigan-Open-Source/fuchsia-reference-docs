<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.rtc

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.rtc/rtc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rtc/rtc.fidl;l=19)*


### Get {#Device.Get}

<p>Get the current RTC time.
If the driver detects that it does not have a valid time to report, then it will return an
<code>ZX_ERR_INTERNAL</code> error.</p>



#### Request {#Device.Get_Request}

&lt;EMPTY&gt;


#### Response {#Device.Get_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Get_Result'>Device_Get_Result</a></code>
            </td>
        </tr>
</table>

### Set {#Device.Set}

<p>Set the RTC time.
If the RTC time is not valid, the driver will return an <code>ZX_ERR_OUT_OF_RANGE</code> error.</p>



#### Request {#Device.Set_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>rtc</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.Set_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Set_Result'>Device_Set_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_Get_Response  {#Device_Get_Response data-text="Device_Get_Response"}
*Defined in [fuchsia.hardware.rtc/rtc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rtc/rtc.fidl;l=23)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_Get_Response.rtc">
            <td><code>rtc</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_Set_Response  {#Device_Set_Response data-text="Device_Set_Response"}
*Defined in [fuchsia.hardware.rtc/rtc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rtc/rtc.fidl;l=31)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_Set_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Time  {#Time data-text="Time"}
*Defined in [fuchsia.hardware.rtc/rtc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rtc/rtc.fidl;l=9)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Time.seconds">
            <td><code>seconds</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Time.minutes">
            <td><code>minutes</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Time.hours">
            <td><code>hours</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Time.day">
            <td><code>day</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Time.month">
            <td><code>month</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Time.year">
            <td><code>year</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### Device_Get_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Get_Result data-text="Device_Get_Result"}
*Defined in [fuchsia.hardware.rtc/rtc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rtc/rtc.fidl;l=23)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Get_Result.response">
<td><h3 id="Device_Get_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Get_Response'>Device_Get_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Get_Result.err">
<td><h3 id="Device_Get_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Get_Result.transport_err">
<td><h3 id="Device_Get_Result.transport_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>transport_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Set_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Set_Result data-text="Device_Set_Result"}
*Defined in [fuchsia.hardware.rtc/rtc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rtc/rtc.fidl;l=31)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Set_Result.response">
<td><h3 id="Device_Set_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Set_Response'>Device_Set_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Set_Result.">
<td><h3 id="Device_Set_Result." class="add-link hide-from-toc">2</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Set_Result.transport_err">
<td><h3 id="Device_Set_Result.transport_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>transport_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.rtc/rtc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rtc/rtc.fidl;l=36)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rtc/rtc.fidl;l=37">device</a></td>
            <td>
                <code>fuchsia.hardware.rtc/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
