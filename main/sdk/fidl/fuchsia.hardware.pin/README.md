<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.pin

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 25</span></div>


## **PROTOCOLS**

## Debug {#Debug}
*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=115)*


### ConnectGpio {#Debug.ConnectGpio}

<p>Returns ZX_ERR_NOT_SUPPORTED if the pin does not support GPIO.</p>



#### Request {#Debug.ConnectGpio_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>server</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.hardware.gpio/'>fuchsia.hardware.gpio</a>/<a class='link' href='../fuchsia.hardware.gpio/#Gpio'>Gpio</a></code>
            </td>
        </tr>
</table>


#### Response {#Debug.ConnectGpio_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Debug_ConnectGpio_Result'>Debug_ConnectGpio_Result</a></code>
            </td>
        </tr>
</table>

### ConnectPin {#Debug.ConnectPin}




#### Request {#Debug.ConnectPin_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>server</code></td>
            <td>
                <code>server_end:<a class='link' href='#Pin'>Pin</a></code>
            </td>
        </tr>
</table>


#### Response {#Debug.ConnectPin_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Debug_ConnectPin_Result'>Debug_ConnectPin_Result</a></code>
            </td>
        </tr>
</table>

### GetProperties {#Debug.GetProperties}

<p>Returns the static properties of a pin.</p>



#### Request {#Debug.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#Debug.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugGetPropertiesResponse'>DebugGetPropertiesResponse</a></code>
            </td>
        </tr>
</table>

## Pin {#Pin}
*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=77)*


### Configure {#Pin.Configure}

<p>Applies the configuration passed in <code>config</code>; see <code>Configuration</code> above. Fields not set in
<code>config</code> are not changed. The drive strength is rounded up or capped to a value that the
controller supports.</p>
<p><code>new_config</code> contains the configuration of the pin after all supported fields have been set.
<code>Configure()</code> can be called with an empty <code>config</code> to return the current configuration
without making any changes.</p>



#### Request {#Pin.Configure_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
        </tr>
</table>


#### Response {#Pin.Configure_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Pin_Configure_Result'>Pin_Configure_Result</a></code>
            </td>
        </tr>
</table>

## PinStates {#PinStates}
*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=93)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### SelectState {#PinStates.SelectState}

<p>Configures the pins to the state with the given name.</p>
<p>Errors:</p>
<ul>
<li><code>ZX_ERR_NOT_FOUND</code>: The state with the given name is not found.</li>
<li>Other errors may be returned if applying the pin configuration fails.
In case of failure, some pin configurations might have been applied,
leaving the pins in a partially configured state.</li>
</ul>



#### Request {#PinStates.SelectState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
        </tr>
</table>


#### Response {#PinStates.SelectState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PinStates_SelectState_Result'>PinStates_SelectState_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Debug_ConnectGpio_Response  {#Debug_ConnectGpio_Response data-text="Debug_ConnectGpio_Response"}
*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=131)*

&lt;EMPTY&gt;

### Debug_ConnectPin_Response  {#Debug_ConnectPin_Response data-text="Debug_ConnectPin_Response"}
*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=126)*

&lt;EMPTY&gt;

### PinStates_SelectState_Response  {#PinStates_SelectState_Response data-text="PinStates_SelectState_Response"}
*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=103)*

&lt;EMPTY&gt;

### Pin_Configure_Response  {#Pin_Configure_Response data-text="Pin_Configure_Response"}
*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=87)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Pin_Configure_Response.new_config">
            <td><code>new_config</code></td>
            <td>
                <code><a class='link' href='#Configuration'>Configuration</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### DriveType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DriveType data-text="DriveType"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=30)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DriveType.PUSH_PULL">
<td><h3 id="DriveType.PUSH_PULL" class="add-link hide-from-toc">PUSH_PULL</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="DriveType.OPEN_DRAIN">
<td><h3 id="DriveType.OPEN_DRAIN" class="add-link hide-from-toc">OPEN_DRAIN</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="DriveType.OPEN_SOURCE">
<td><h3 id="DriveType.OPEN_SOURCE" class="add-link hide-from-toc">OPEN_SOURCE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### Pull [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Pull data-text="Pull"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=22)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Pull.DOWN">
<td><h3 id="Pull.DOWN" class="add-link hide-from-toc">DOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="Pull.UP">
<td><h3 id="Pull.UP" class="add-link hide-from-toc">UP</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="Pull.NONE">
<td><h3 id="Pull.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="Pull.BUS_HOLD">
<td><h3 id="Pull.BUS_HOLD" class="add-link hide-from-toc">BUS_HOLD</h3></td>
            <td><code>3</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 30</span></div>
</td>
        </tr>
</table>


## **TABLES**

### Configuration  {#Configuration data-text="Configuration"}


*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=36)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Configuration.pull">
<td><h3 id="Configuration.pull" class="add-link hide-from-toc">1</h3></td>
            <td><code>pull</code></td>
            <td>
                <code><a class='link' href='#Pull'>Pull</a></code>
            </td>
            <td><p>Whether to enable the built-in pull-down resistor, pull-up resistor, or neither.</p>
</td>
        </tr>
        <tr id="Configuration.function">
<td><h3 id="Configuration.function" class="add-link hide-from-toc">2</h3></td>
            <td><code>function</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Configures the pin for an alternate function (I2C, SPI, etc). The interpretation of
<code>function</code> is controller dependent.
Either <code>function</code> or <code>function_name</code> can be specified, but not both.</p>
</td>
        </tr>
        <tr id="Configuration.drive_strength_ua">
<td><h3 id="Configuration.drive_strength_ua" class="add-link hide-from-toc">3</h3></td>
            <td><code>drive_strength_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The pin drive strength in microamps. Rounds up to the nearest supported drive strength.</p>
</td>
        </tr>
        <tr id="Configuration.drive_type">
<td><h3 id="Configuration.drive_type" class="add-link hide-from-toc">4</h3></td>
            <td><code>drive_type</code></td>
            <td>
                <code><a class='link' href='#DriveType'>DriveType</a></code>
            </td>
            <td><p>The pin drive type.</p>
</td>
        </tr>
        <tr id="Configuration.power_source">
<td><h3 id="Configuration.power_source" class="add-link hide-from-toc">5</h3></td>
            <td><code>power_source</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Selects the power source. Interpretation is controller dependent.</p>
</td>
        </tr>
        <tr id="Configuration.wake_vector">
<td><h3 id="Configuration.wake_vector" class="add-link hide-from-toc">6</h3></td>
            <td><code>wake_vector</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines whether the interrupt is wakeable or not.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 30</span></div>
</td>
        </tr>
        <tr id="Configuration.slew_rate">
<td><h3 id="Configuration.slew_rate" class="add-link hide-from-toc">7</h3></td>
            <td><code>slew_rate</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Configures how quickly the pin can transition between high and low states. The
interpretation of <code>slew_rate</code> is controller dependent.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 30</span></div>
</td>
        </tr>
        <tr id="Configuration.function_name">
<td><h3 id="Configuration.function_name" class="add-link hide-from-toc">8</h3></td>
            <td><code>function_name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>The name of the function to configure the pin for.
Either <code>function</code> or <code>function_name</code> can be specified, but not both.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="Configuration.drive_strength">
<td><h3 id="Configuration.drive_strength" class="add-link hide-from-toc">9</h3></td>
            <td><code>drive_strength</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The pin drive strength. Interpretation is controller dependent. Either <code>drive_strength_ua</code>
or <code>drive_strength</code> can be specified, but not both.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 33</span></div>
</td>
        </tr>
        <tr id="Configuration.input_buffer_enabled">
<td><h3 id="Configuration.input_buffer_enabled" class="add-link hide-from-toc">10</h3></td>
            <td><code>input_buffer_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Enable or disable the pin input buffer. <code>fuchsia.hardware.gpio/Gpio</code> methods (such as
<code>SetBufferMode()</code>) must not change this setting on controllers that support it. How a
disabled input buffer affects GPIO functionality (e.g. reading the value of the pin or
receiving pin interrupts) is controller dependent. <code>Configure()</code> returns
<code>ZX_ERR_NOT_SUPPORTED</code> if this field is set (to any value) and the controller does not
support configuring the input buffer.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### DebugGetPropertiesResponse  {#DebugGetPropertiesResponse data-text="DebugGetPropertiesResponse"}


*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=117)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugGetPropertiesResponse.pin">
<td><h3 id="DebugGetPropertiesResponse.pin" class="add-link hide-from-toc">1</h3></td>
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The platform-specific number of this pin, set as a bind property on the driver node.</p>
</td>
        </tr>
        <tr id="DebugGetPropertiesResponse.name">
<td><h3 id="DebugGetPropertiesResponse.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>The platform-specific name of this pin.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Debug_ConnectGpio_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Debug_ConnectGpio_Result data-text="Debug_ConnectGpio_Result"}
*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=131)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Debug_ConnectGpio_Result.response">
<td><h3 id="Debug_ConnectGpio_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Debug_ConnectGpio_Response'>Debug_ConnectGpio_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_ConnectGpio_Result.err">
<td><h3 id="Debug_ConnectGpio_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Debug_ConnectPin_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Debug_ConnectPin_Result data-text="Debug_ConnectPin_Result"}
*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=126)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Debug_ConnectPin_Result.response">
<td><h3 id="Debug_ConnectPin_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Debug_ConnectPin_Response'>Debug_ConnectPin_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_ConnectPin_Result.err">
<td><h3 id="Debug_ConnectPin_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PinStates_SelectState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PinStates_SelectState_Result data-text="PinStates_SelectState_Result"}
*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=103)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PinStates_SelectState_Result.response">
<td><h3 id="PinStates_SelectState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PinStates_SelectState_Response'>PinStates_SelectState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PinStates_SelectState_Result.err">
<td><h3 id="PinStates_SelectState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Pin_Configure_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Pin_Configure_Result data-text="Pin_Configure_Result"}
*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=87)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Pin_Configure_Result.response">
<td><h3 id="Pin_Configure_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Pin_Configure_Response'>Pin_Configure_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Pin_Configure_Result.err">
<td><h3 id="Pin_Configure_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_FUNCTION_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=15">MAX_FUNCTION_NAME_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of the function name.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="MAX_PIN_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=11">MAX_PIN_NAME_LEN</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of the pin name.</p>
</td>
        </tr>
        <tr id="MAX_STATE_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=19">MAX_STATE_NAME_LEN</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of the pin state name.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

## **SERVICES**

### DebugService {#DebugService data-text="DebugService"}

*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=134)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=135">device</a></td>
            <td>
                <code>fuchsia.hardware.pin/Debug</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### PinStatesService {#PinStatesService data-text="PinStatesService"}

*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=111)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=112">device</a></td>
            <td>
                <code>fuchsia.hardware.pin/PinStates</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.pin/pin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=106)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pin/pin.fidl;l=107">device</a></td>
            <td>
                <code>fuchsia.hardware.pin/Pin</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
