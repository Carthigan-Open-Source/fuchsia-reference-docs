<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.powerlevel

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## PowerLevel {#PowerLevel}
*Defined in [fuchsia.hardware.powerlevel/powerlevel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerlevel/powerlevel.fidl;l=25)*


### GetPowerLevel {#PowerLevel.GetPowerLevel}

<p>Gets the current power level of the device.
Returns NOT_SUPPORTED if this device does not support reading the power level.
Returns LEVEL_UNKNOWN if the current power level could not be determined.
Returns INTERNAL_ERROR if an internal driver or hardware error occurs.</p>



#### Request {#PowerLevel.GetPowerLevel_Request}

&lt;EMPTY&gt;


#### Response {#PowerLevel.GetPowerLevel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PowerLevel_GetPowerLevel_Result'>PowerLevel_GetPowerLevel_Result</a></code>
            </td>
        </tr>
</table>

### SetPowerLevel {#PowerLevel.SetPowerLevel}

<p>Set the power level for this device to a specific value.
Returns NOT_SUPPORTED if this device does not support setting a power level.
Returns INVALID_ARGS if the power level requested is not valid.
Returns INTERNAL_ERROR if the requested power level could not be achieved. In this case the
final power level of the device is undefined.</p>



#### Request {#PowerLevel.SetPowerLevel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>level</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#PowerLevel.SetPowerLevel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PowerLevel_SetPowerLevel_Result'>PowerLevel_SetPowerLevel_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### PowerLevel_GetPowerLevel_Response  {#PowerLevel_GetPowerLevel_Response data-text="PowerLevel_GetPowerLevel_Response"}
*Defined in [fuchsia.hardware.powerlevel/powerlevel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerlevel/powerlevel.fidl;l=39)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PowerLevel_GetPowerLevel_Response.out_level">
            <td><code>out_level</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PowerLevel_SetPowerLevel_Response  {#PowerLevel_SetPowerLevel_Response data-text="PowerLevel_SetPowerLevel_Response"}
*Defined in [fuchsia.hardware.powerlevel/powerlevel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerlevel/powerlevel.fidl;l=33)*

&lt;EMPTY&gt;


## **ENUMS**

### PowerLevelError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PowerLevelError data-text="PowerLevelError"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.powerlevel/powerlevel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerlevel/powerlevel.fidl;l=7)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PowerLevelError.INTERNAL_ERROR">
<td><h3 id="PowerLevelError.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>1</code></td>
            <td><p>The driver encountered an otherwise unspecified error while performing the operation</p>
</td>
        </tr>
        <tr id="PowerLevelError.NOT_SUPPORTED">
<td><h3 id="PowerLevelError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>2</code></td>
            <td><p>The requested operation is not supported.</p>
</td>
        </tr>
        <tr id="PowerLevelError.INVALID_ARGS">
<td><h3 id="PowerLevelError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>3</code></td>
            <td><p>The method was provided illegal arguments. For example, the power level provided is not
supported.</p>
</td>
        </tr>
        <tr id="PowerLevelError.LEVEL_UNKNOWN">
<td><h3 id="PowerLevelError.LEVEL_UNKNOWN" class="add-link hide-from-toc">LEVEL_UNKNOWN</h3></td>
            <td><code>4</code></td>
            <td><p>The power level of the device could not be determined because of the state of the hardware.
Possibly because it has not been configured or because the device is in a state where its
power level could not be determined.</p>
</td>
        </tr>
</table>



## **UNIONS**

### PowerLevel_GetPowerLevel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PowerLevel_GetPowerLevel_Result data-text="PowerLevel_GetPowerLevel_Result"}
*Defined in [fuchsia.hardware.powerlevel/powerlevel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerlevel/powerlevel.fidl;l=39)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerLevel_GetPowerLevel_Result.response">
<td><h3 id="PowerLevel_GetPowerLevel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PowerLevel_GetPowerLevel_Response'>PowerLevel_GetPowerLevel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerLevel_GetPowerLevel_Result.err">
<td><h3 id="PowerLevel_GetPowerLevel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PowerLevelError'>PowerLevelError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerLevel_GetPowerLevel_Result.framework_err">
<td><h3 id="PowerLevel_GetPowerLevel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PowerLevel_SetPowerLevel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PowerLevel_SetPowerLevel_Result data-text="PowerLevel_SetPowerLevel_Result"}
*Defined in [fuchsia.hardware.powerlevel/powerlevel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerlevel/powerlevel.fidl;l=33)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerLevel_SetPowerLevel_Result.response">
<td><h3 id="PowerLevel_SetPowerLevel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PowerLevel_SetPowerLevel_Response'>PowerLevel_SetPowerLevel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerLevel_SetPowerLevel_Result.err">
<td><h3 id="PowerLevel_SetPowerLevel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PowerLevelError'>PowerLevelError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerLevel_SetPowerLevel_Result.framework_err">
<td><h3 id="PowerLevel_SetPowerLevel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### PowerLevelService {#PowerLevelService data-text="PowerLevelService"}

*Defined in [fuchsia.hardware.powerlevel/powerlevel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerlevel/powerlevel.fidl;l=44)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="power_setter">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerlevel/powerlevel.fidl;l=45">power_setter</a></td>
            <td>
                <code>fuchsia.hardware.powerlevel/PowerLevel</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
