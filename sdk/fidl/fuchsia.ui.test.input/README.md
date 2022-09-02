<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.test.input

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

## **PROTOCOLS**

## Keyboard {#Keyboard}
*Defined in [fuchsia.ui.test.input/text.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.test.input/text.fidl;l=10)*
<p>A tool to inject keyboard events into Input Pipeline.</p>
<p>Please extend as necessary.</p>

### SimulateUsAsciiTextEntry {#Keyboard.SimulateUsAsciiTextEntry}

<p>Simulates input of the set of keystrokes required to type <code>text</code>,
as if on a US QWERTY keyboard.</p>
<p>US ASCII text get mapped to the corresponding key presses.
For example <code>a</code> gets mapped into a press and
a followup release of the key <code>a</code> on the US QWERTY keyboard.  Also,
<code>A</code> gets mapped into a press of the <code>Shift</code> key, followed by a press
and release of <code>a</code>.</p>
<p>For convenience, the <code>\n</code> and <code>\t</code> get converted into <code>Enter</code> and <code>Tab</code>
keys respectively.</p>

#### Request {#Keyboard.SimulateUsAsciiTextEntry_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#KeyboardSimulateUsAsciiTextEntryRequest'>KeyboardSimulateUsAsciiTextEntryRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Keyboard.SimulateUsAsciiTextEntry_Response}

&lt;EMPTY&gt;

## MediaButtonsDevice {#MediaButtonsDevice}
*Defined in [fuchsia.ui.test.input/media_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.test.input/media_buttons.fidl;l=12)*
<p>A tool to inject media button events into Input Pipeline.</p>
<p>Please extend as necessary.</p>

### SimulateButtonPress {#MediaButtonsDevice.SimulateButtonPress}

<p>Simulates a button press and release on the requested button on the
device.</p>

#### Request {#MediaButtonsDevice.SimulateButtonPress_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#MediaButtonsDeviceSimulateButtonPressRequest'>MediaButtonsDeviceSimulateButtonPressRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#MediaButtonsDevice.SimulateButtonPress_Response}

&lt;EMPTY&gt;

## Registry {#Registry}
*Defined in [fuchsia.ui.test.input/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.test.input/registry.fidl;l=12)*
<p>*** This protocol must not be used in production. ***</p>
<p>Enables clients to register fake input devices, which can be used to
inject input events directly into Input Pipeline.</p>

### RegisterKeyboard {#Registry.RegisterKeyboard}

<p>Enables the client to inject keyboard events using the corresponding
client end to <code>device</code>.</p>
<p>Clients are allowed at most one in-flight call at a time. Subsequent
calls must wait until the acknowledgment returns. Non-compliance
results in channel closure.</p>
<p>The <code>fuchsia.ui.test.input.Keyboard</code> channel will remain open even
if the <code>Registry</code> connection closes.</p>

#### Request {#Registry.RegisterKeyboard_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RegistryRegisterKeyboardRequest'>RegistryRegisterKeyboardRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Registry.RegisterKeyboard_Response}

&lt;EMPTY&gt;

### RegisterMediaButtonsDevice {#Registry.RegisterMediaButtonsDevice}

<p>Enables the client to inject media buttons events using the
corresponding client end to <code>device</code>.</p>
<p>Clients are allowed at most one in-flight call at a time. Subsequent
calls must wait until the acknowledgment returns. Non-compliance
results in channel closure.</p>
<p>The <code>fuchsia.ui.test.input.MediaButtonsDevice</code> channel will remain open
even if the <code>Registry</code> connection closes.</p>

#### Request {#Registry.RegisterMediaButtonsDevice_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RegistryRegisterMediaButtonsDeviceRequest'>RegistryRegisterMediaButtonsDeviceRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Registry.RegisterMediaButtonsDevice_Response}

&lt;EMPTY&gt;

### RegisterTouchScreen {#Registry.RegisterTouchScreen}

<p>Enables the client to inject touch events using the corresponding
client end to <code>device</code>.</p>
<p>Clients are allowed at most one in-flight call at a time. Subsequent
calls must wait until the acknowledgment returns. Non-compliance
results in channel closure.</p>
<p>The <code>fuchsia.ui.test.input.TouchScreen</code> channel will remain open even
if the <code>Registry</code> connection closes.</p>

#### Request {#Registry.RegisterTouchScreen_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RegistryRegisterTouchScreenRequest'>RegistryRegisterTouchScreenRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Registry.RegisterTouchScreen_Response}

&lt;EMPTY&gt;

## TouchScreen {#TouchScreen}
*Defined in [fuchsia.ui.test.input/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.test.input/touch.fidl;l=12)*
<p>A tool to inject touch events into Input Pipeline.</p>
<p>Please extend as necessary.</p>

### SimulateTap {#TouchScreen.SimulateTap}

<p>Simulates a tap at the requested location in the input device's logical
coordinate space, which spans [-1000, 1000] on both the x and y axes.</p>

#### Request {#TouchScreen.SimulateTap_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#TouchScreenSimulateTapRequest'>TouchScreenSimulateTapRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#TouchScreen.SimulateTap_Response}

&lt;EMPTY&gt;




## **TABLES**

### KeyboardSimulateUsAsciiTextEntryRequest  {#KeyboardSimulateUsAsciiTextEntryRequest data-text="KeyboardSimulateUsAsciiTextEntryRequest"}


*Defined in [fuchsia.ui.test.input/text.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.test.input/text.fidl;l=22)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="KeyboardSimulateUsAsciiTextEntryRequest.text">
<td><h3 id="KeyboardSimulateUsAsciiTextEntryRequest.text" class="add-link hide-from-toc">1</h3></td>
            <td><code>text</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td></td>
        </tr>
</table>

### MediaButtonsDeviceSimulateButtonPressRequest  {#MediaButtonsDeviceSimulateButtonPressRequest data-text="MediaButtonsDeviceSimulateButtonPressRequest"}


*Defined in [fuchsia.ui.test.input/media_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.test.input/media_buttons.fidl;l=15)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MediaButtonsDeviceSimulateButtonPressRequest.button">
<td><h3 id="MediaButtonsDeviceSimulateButtonPressRequest.button" class="add-link hide-from-toc">1</h3></td>
            <td><code>button</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input.report/'>fuchsia.input.report</a>/<a class='link' href='../fuchsia.input.report/#ConsumerControlButton'>ConsumerControlButton</a></code>
            </td>
            <td><p>The button receiving the button press.</p>
</td>
        </tr>
</table>

### RegistryRegisterKeyboardRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RegistryRegisterKeyboardRequest data-text="RegistryRegisterKeyboardRequest"}


*Defined in [fuchsia.ui.test.input/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.test.input/registry.fidl;l=49)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RegistryRegisterKeyboardRequest.device">
<td><h3 id="RegistryRegisterKeyboardRequest.device" class="add-link hide-from-toc">1</h3></td>
            <td><code>device</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#Keyboard'>Keyboard</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### RegistryRegisterMediaButtonsDeviceRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RegistryRegisterMediaButtonsDeviceRequest data-text="RegistryRegisterMediaButtonsDeviceRequest"}


*Defined in [fuchsia.ui.test.input/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.test.input/registry.fidl;l=36)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RegistryRegisterMediaButtonsDeviceRequest.device">
<td><h3 id="RegistryRegisterMediaButtonsDeviceRequest.device" class="add-link hide-from-toc">1</h3></td>
            <td><code>device</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#MediaButtonsDevice'>MediaButtonsDevice</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### RegistryRegisterTouchScreenRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RegistryRegisterTouchScreenRequest data-text="RegistryRegisterTouchScreenRequest"}


*Defined in [fuchsia.ui.test.input/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.test.input/registry.fidl;l=23)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RegistryRegisterTouchScreenRequest.device">
<td><h3 id="RegistryRegisterTouchScreenRequest.device" class="add-link hide-from-toc">1</h3></td>
            <td><code>device</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#TouchScreen'>TouchScreen</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### TouchScreenSimulateTapRequest  {#TouchScreenSimulateTapRequest data-text="TouchScreenSimulateTapRequest"}


*Defined in [fuchsia.ui.test.input/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.test.input/touch.fidl;l=15)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TouchScreenSimulateTapRequest.tap_location">
<td><h3 id="TouchScreenSimulateTapRequest.tap_location" class="add-link hide-from-toc">1</h3></td>
            <td><code>tap_location</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#Vec'>Vec</a></code>
            </td>
            <td><p>Location of the tap event, in the input device's logical coordinate space.</p>
</td>
        </tr>
</table>




