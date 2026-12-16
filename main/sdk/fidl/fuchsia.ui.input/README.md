<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.input

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## DeviceIterator {#DeviceIterator}
*Defined in [fuchsia.ui.input/device_listener.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_listener.fidl;l=33)*
<p>Protocol for iterating over the initial set of active devices.</p>
<p>This iterator is returned upon registering a listener and is used to bootstrap
the client's state with the devices that are already present.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#DeviceIterator.GetNext}

<p>Returns the next batch of active devices.</p>
<p>Returns an empty vector when all existing devices have been iterated
through. The client should then close this channel and rely on the
<code>DeviceListener</code> for subsequent events.</p>



#### Request {#DeviceIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#DeviceIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceEvent'>DeviceEvent</a>&gt;</code>
            </td>
        </tr>
</table>

## DeviceListener {#DeviceListener}
*Defined in [fuchsia.ui.input/device_listener.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_listener.fidl;l=64)*
<p>Callback protocol implemented by clients to receive live device change events.</p>
<p>Events are sent to this listener only for changes occurring after registration
is complete.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### OnDeviceChanged {#DeviceListener.OnDeviceChanged}

<p>Called when a device change event occurs.</p>



#### Request {#DeviceListener.OnDeviceChanged_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#DeviceEvent'>DeviceEvent</a></code>
            </td>
        </tr>
</table>


## DeviceListenerRegistry {#DeviceListenerRegistry}
*Defined in [fuchsia.ui.input/device_listener.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_listener.fidl;l=47)*
<p>Registry service that allows clients to monitor input device changes.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### RegisterListener {#DeviceListenerRegistry.RegisterListener}

<p>Registers a listener to receive future device change events.</p>
<p>Returns a <code>DeviceIterator</code> which the client MUST use to drain the list
of devices that were already active at the time of registration.</p>



#### Request {#DeviceListenerRegistry.RegisterListener_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#DeviceListener'>DeviceListener</a></code>
            </td>
        </tr>
</table>


#### Response {#DeviceListenerRegistry.RegisterListener_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>client_end:<a class='link' href='#DeviceIterator'>DeviceIterator</a></code>
            </td>
        </tr>
</table>

## ImeService {#ImeService}
*Defined in [fuchsia.ui.input/ime_service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/ime_service.fidl;l=8)*
<p>The service provided by an IME</p>


### GetInputMethodEditor {#ImeService.GetInputMethodEditor}




#### Request {#ImeService.GetInputMethodEditor_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>keyboard_type</code></td>
            <td>
                <code><a class='link' href='#KeyboardType'>KeyboardType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#InputMethodAction'>InputMethodAction</a></code>
            </td>
        </tr>
        <tr>
            <td><code>initial_state</code></td>
            <td>
                <code><a class='link' href='#TextInputState'>TextInputState</a></code>
            </td>
        </tr>
        <tr>
            <td><code>client</code></td>
            <td>
                <code>client_end:<a class='link' href='#InputMethodEditorClient'>InputMethodEditorClient</a></code>
            </td>
        </tr>
        <tr>
            <td><code>editor</code></td>
            <td>
                <code>server_end:<a class='link' href='#InputMethodEditor'>InputMethodEditor</a></code>
            </td>
        </tr>
</table>


### HideKeyboard {#ImeService.HideKeyboard}




#### Request {#ImeService.HideKeyboard_Request}

&lt;EMPTY&gt;


### ShowKeyboard {#ImeService.ShowKeyboard}




#### Request {#ImeService.ShowKeyboard_Request}

&lt;EMPTY&gt;


## InputDevice {#InputDevice}
*Defined in [fuchsia.ui.input/input_device_registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_device_registry.fidl;l=20)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>


### DispatchReport {#InputDevice.DispatchReport}

<p>Dispatch an <code>InputReport</code> from the device <code>token</code></p>



#### Request {#InputDevice.DispatchReport_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>report</code></td>
            <td>
                <code><a class='link' href='#InputReport'>InputReport</a></code>
            </td>
        </tr>
</table>


## InputMethodEditor {#InputMethodEditor}
*Defined in [fuchsia.ui.input/text_input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/text_input.fidl;l=78)*
<p>A interface for interacting with a text input control.</p>


### DispatchKey3 {#InputMethodEditor.DispatchKey3}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 8</span></div>



#### Request {#InputMethodEditor.DispatchKey3_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input3/'>fuchsia.ui.input3</a>/<a class='link' href='../fuchsia.ui.input3/#KeyEvent'>KeyEvent</a></code>
            </td>
        </tr>
</table>


#### Response {#InputMethodEditor.DispatchKey3_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>

### Hide {#InputMethodEditor.Hide}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>



#### Request {#InputMethodEditor.Hide_Request}

&lt;EMPTY&gt;


### InjectInput {#InputMethodEditor.InjectInput}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 8</span></div>



#### Request {#InputMethodEditor.InjectInput_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#InputEvent'>InputEvent</a></code>
            </td>
        </tr>
</table>


### SetKeyboardType {#InputMethodEditor.SetKeyboardType}




#### Request {#InputMethodEditor.SetKeyboardType_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>keyboard_type</code></td>
            <td>
                <code><a class='link' href='#KeyboardType'>KeyboardType</a></code>
            </td>
        </tr>
</table>


### SetState {#InputMethodEditor.SetState}




#### Request {#InputMethodEditor.SetState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#TextInputState'>TextInputState</a></code>
            </td>
        </tr>
</table>


### Show {#InputMethodEditor.Show}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>



#### Request {#InputMethodEditor.Show_Request}

&lt;EMPTY&gt;


## InputMethodEditorClient {#InputMethodEditorClient}
*Defined in [fuchsia.ui.input/text_input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/text_input.fidl;l=110)*
<p>An interface to receive information from <code>TextInputService</code>.</p>


### DidUpdateState {#InputMethodEditorClient.DidUpdateState}




#### Request {#InputMethodEditorClient.DidUpdateState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#TextInputState'>TextInputState</a></code>
            </td>
        </tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#InputEvent'>InputEvent</a>?</code>
            </td>
        </tr>
</table>


### OnAction {#InputMethodEditorClient.OnAction}




#### Request {#InputMethodEditorClient.OnAction_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#InputMethodAction'>InputMethodAction</a></code>
            </td>
        </tr>
</table>



## **STRUCTS**

### Axis  {#Axis data-text="Axis"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=38)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Axis.range">
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Axis.resolution">
            <td><code>resolution</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>1</td>
        </tr>
        <tr id="Axis.scale">
            <td><code>scale</code></td>
            <td>
                <code><a class='link' href='#AxisScale'>AxisScale</a></code>
            </td>
            <td></td>
            <td><a class='link' href='#AxisScale.LINEAR'>AxisScale.LINEAR</a></td>
        </tr>
</table>

### AxisF  {#AxisF data-text="AxisF"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=47)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="AxisF.range">
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#RangeF'>RangeF</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="AxisF.resolution">
            <td><code>resolution</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>1</td>
        </tr>
        <tr id="AxisF.scale">
            <td><code>scale</code></td>
            <td>
                <code><a class='link' href='#AxisScale'>AxisScale</a></code>
            </td>
            <td></td>
            <td><a class='link' href='#AxisScale.LINEAR'>AxisScale.LINEAR</a></td>
        </tr>
</table>

### DeviceInfo  {#DeviceInfo data-text="DeviceInfo"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=259)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DeviceInfo.vendor_id">
            <td><code>vendor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.product_id">
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.version">
            <td><code>version</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceInfo.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FocusEvent  {#FocusEvent data-text="FocusEvent"}
*Defined in [fuchsia.ui.input/input_events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_events.fidl;l=155)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 10</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="FocusEvent.event_time">
            <td><code>event_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Time the event was delivered. The time is in nanoseconds and corresponds
to the monotonic time as determined by the zx_clock_get_monotonic syscall.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="FocusEvent.focused">
            <td><code>focused</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the view has gained input focused or not.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### InputReport  {#InputReport data-text="InputReport"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=280)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InputReport.event_time">
            <td><code>event_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="InputReport.keyboard">
            <td><code>keyboard</code></td>
            <td>
                <code><a class='link' href='#KeyboardReport'>KeyboardReport</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="InputReport.media_buttons">
            <td><code>media_buttons</code></td>
            <td>
                <code><a class='link' href='#MediaButtonsReport'>MediaButtonsReport</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="InputReport.mouse">
            <td><code>mouse</code></td>
            <td>
                <code><a class='link' href='#MouseReport'>MouseReport</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="InputReport.stylus">
            <td><code>stylus</code></td>
            <td>
                <code><a class='link' href='#StylusReport'>StylusReport</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="InputReport.touchscreen">
            <td><code>touchscreen</code></td>
            <td>
                <code><a class='link' href='#TouchscreenReport'>TouchscreenReport</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="InputReport.sensor">
            <td><code>sensor</code></td>
            <td>
                <code><a class='link' href='#SensorReport'>SensorReport</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="InputReport.trace_id">
            <td><code>trace_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>0</td>
        </tr>
</table>

### KeyboardEvent  {#KeyboardEvent data-text="KeyboardEvent"}
*Defined in [fuchsia.ui.input/input_events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_events.fidl;l=35)*
<p><code>KeyboardEvent</code> represents event generated by a user's interaction with a
keyboard.</p>
<p>Those events are triggered by distinct pressed state changes of the keys.</p>
<p>The state transitions should be as follows:
PRESSED -&gt; (REPEAT -&gt;) RELEASED
or
PRESSED -&gt; (REPEAT -&gt;) CANCELLED</p>
<p>The input system will repeat those events automatically when a code_point is
available.</p>
<p>DEPRECATED: Will be removed in favor of <code>fuchsia.ui.input.KeyEvent</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="KeyboardEvent.event_time">
            <td><code>event_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Time the event was delivered. The time is in nanoseconds and corresponds
to the monotonic time as determined by the zx_clock_get_monotonic syscall.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="KeyboardEvent.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="KeyboardEvent.phase">
            <td><code>phase</code></td>
            <td>
                <code><a class='link' href='#KeyboardEventPhase'>KeyboardEventPhase</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="KeyboardEvent.hid_usage">
            <td><code>hid_usage</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Keyboard HID Usage
See https://www.usb.org/sites/default/files/documents/hut1_12v2.pdf</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="KeyboardEvent.code_point">
            <td><code>code_point</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The unicode code point represented by this key event, if any.
Dead keys are represented as Unicode combining characters.</p>
<p>If there is no unicode code point, this value is zero.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="KeyboardEvent.modifiers">
            <td><code>modifiers</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Key modifiers as defined by the different kModifier constants such as
<code>kModifierCapsLock</code> currently pressed</p>
</td>
            <td>No default</td>
        </tr>
</table>

### KeyboardReport  {#KeyboardReport data-text="KeyboardReport"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=74)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="KeyboardReport.pressed_keys">
            <td><code>pressed_keys</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MediaButtonsDescriptor  {#MediaButtonsDescriptor data-text="MediaButtonsDescriptor"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=57)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="MediaButtonsDescriptor.buttons">
            <td><code>buttons</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MediaButtonsReport  {#MediaButtonsReport data-text="MediaButtonsReport"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=248)*
<p><code>MediaButtonsReport</code> describes the media buttons event delivered from the event stream.
Each bool in the report represents a single button where true means the button
is being pressed. A single report should be sent on every state change.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="MediaButtonsReport.volume_up">
            <td><code>volume_up</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="MediaButtonsReport.volume_down">
            <td><code>volume_down</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="MediaButtonsReport.mic_mute">
            <td><code>mic_mute</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="MediaButtonsReport.reset">
            <td><code>reset</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="MediaButtonsReport.pause">
            <td><code>pause</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="MediaButtonsReport.camera_disable">
            <td><code>camera_disable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MouseReport  {#MouseReport data-text="MouseReport"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=102)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="MouseReport.rel_x">
            <td><code>rel_x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="MouseReport.rel_y">
            <td><code>rel_y</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="MouseReport.rel_hscroll">
            <td><code>rel_hscroll</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="MouseReport.rel_vscroll">
            <td><code>rel_vscroll</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="MouseReport.pressed_buttons">
            <td><code>pressed_buttons</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PointerEvent  {#PointerEvent data-text="PointerEvent"}
*Defined in [fuchsia.ui.input/input_events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_events.fidl;l=121)*
<p>Pointers represent raw data about the user's interaction with the screen.</p>
<p>The state transitions should be as follows:
ADD (-&gt; HOVER) -&gt; DOWN -&gt; MOVE -&gt; UP (-&gt; HOVER) -&gt; REMOVE</p>
<p>At any point after the initial ADD, a transition to CANCEL is also possible.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 10</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PointerEvent.event_time">
            <td><code>event_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Time the event was delivered. The time is in nanoseconds and corresponds
to the monotonic time as determined by the zx_clock_get_monotonic syscall.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PointerEvent.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PointerEvent.pointer_id">
            <td><code>pointer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PointerEvent.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#PointerEventType'>PointerEventType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PointerEvent.phase">
            <td><code>phase</code></td>
            <td>
                <code><a class='link' href='#PointerEventPhase'>PointerEventPhase</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PointerEvent.x">
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p><code>x</code> and <code>y</code> are in the coordinate system of the View.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PointerEvent.y">
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PointerEvent.radius_major">
            <td><code>radius_major</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>0</td>
        </tr>
        <tr id="PointerEvent.radius_minor">
            <td><code>radius_minor</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>0</td>
        </tr>
        <tr id="PointerEvent.buttons">
            <td><code>buttons</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Currently pressed buttons as defined the kButton constants such as
<code>kMousePrimaryButton</code></p>
</td>
            <td>No default</td>
        </tr>
</table>

### Range  {#Range data-text="Range"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=19)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Range.min">
            <td><code>min</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Range.max">
            <td><code>max</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RangeF  {#RangeF data-text="RangeF"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=25)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RangeF.min">
            <td><code>min</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="RangeF.max">
            <td><code>max</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SendKeyboardInputCmd  {#SendKeyboardInputCmd data-text="SendKeyboardInputCmd"}
*Defined in [fuchsia.ui.input/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/commands.fidl;l=15)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 10</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SendKeyboardInputCmd.compositor_id">
            <td><code>compositor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SendKeyboardInputCmd.keyboard_event">
            <td><code>keyboard_event</code></td>
            <td>
                <code><a class='link' href='#KeyboardEvent'>KeyboardEvent</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SendPointerInputCmd  {#SendPointerInputCmd data-text="SendPointerInputCmd"}
*Defined in [fuchsia.ui.input/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/commands.fidl;l=21)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 10</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SendPointerInputCmd.compositor_id">
            <td><code>compositor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SendPointerInputCmd.pointer_event">
            <td><code>pointer_event</code></td>
            <td>
                <code><a class='link' href='#PointerEvent'>PointerEvent</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SensorAxis  {#SensorAxis data-text="SensorAxis"}
*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=65)*
<p>A <code>SensorAxis</code> is a normal <code>Axis</code> with an additional <code>SensorType</code> to describe what the
axis is measuring.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SensorAxis.axis">
            <td><code>axis</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SensorAxis.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#SensorType'>SensorType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SetHardKeyboardDeliveryCmd  {#SetHardKeyboardDeliveryCmd data-text="SetHardKeyboardDeliveryCmd"}
*Defined in [fuchsia.ui.input/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/commands.fidl;l=27)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 10</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SetHardKeyboardDeliveryCmd.delivery_request">
            <td><code>delivery_request</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SetParallelDispatchCmd  {#SetParallelDispatchCmd data-text="SetParallelDispatchCmd"}
*Defined in [fuchsia.ui.input/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/commands.fidl;l=32)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 10</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SetParallelDispatchCmd.parallel_dispatch">
            <td><code>parallel_dispatch</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StylusDescriptor  {#StylusDescriptor data-text="StylusDescriptor"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=119)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="StylusDescriptor.x">
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="StylusDescriptor.y">
            <td><code>y</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="StylusDescriptor.pressure">
            <td><code>pressure</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="StylusDescriptor.is_invertible">
            <td><code>is_invertible</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>false</td>
        </tr>
        <tr id="StylusDescriptor.buttons">
            <td><code>buttons</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StylusReport  {#StylusReport data-text="StylusReport"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=136)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="StylusReport.x">
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="StylusReport.y">
            <td><code>y</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="StylusReport.pressure">
            <td><code>pressure</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="StylusReport.is_in_contact">
            <td><code>is_in_contact</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="StylusReport.in_range">
            <td><code>in_range</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="StylusReport.is_inverted">
            <td><code>is_inverted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="StylusReport.pressed_buttons">
            <td><code>pressed_buttons</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TextInputState  {#TextInputState data-text="TextInputState"}
*Defined in [fuchsia.ui.input/text_input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/text_input.fidl;l=63)*
<p>The current text, selection, and composing state for editing a run of text.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TextInputState.revision">
            <td><code>revision</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Current state revision to avoid race conditions.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TextInputState.text">
            <td><code>text</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The current text being edited.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TextInputState.selection">
            <td><code>selection</code></td>
            <td>
                <code><a class='link' href='#TextSelection'>TextSelection</a></code>
            </td>
            <td><p>The range of text that is currently selected.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TextInputState.composing">
            <td><code>composing</code></td>
            <td>
                <code><a class='link' href='#TextRange'>TextRange</a></code>
            </td>
            <td><p>The range of text that is still being composed.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### TextRange  {#TextRange data-text="TextRange"}
*Defined in [fuchsia.ui.input/text_editing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/text_editing.fidl;l=34)*
<p>A range of characters in a string of text. Although strings in FIDL's wire
format are UTF-8 encoded, these indices are measured in UTF-16 code units
for legacy reasons. These text input APIs will eventually be replaced by
fuchsia.ui.text, which uses code points instead.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TextRange.start">
            <td><code>start</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The index of the first UTF-16 code unit in the range.</p>
<p>If <code>start</code> and <code>end</code> are both -1, the text range is empty.</p>
</td>
            <td>-1</td>
        </tr>
        <tr id="TextRange.end">
            <td><code>end</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The next index after the last UTF-16 code unit in this range.</p>
<p>If <code>start</code> and <code>end</code> are both -1, the text range is empty.</p>
</td>
            <td>-1</td>
        </tr>
</table>

### TextSelection  {#TextSelection data-text="TextSelection"}
*Defined in [fuchsia.ui.input/text_editing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/text_editing.fidl;l=55)*
<p>A range of text that represents a selection. Although strings in FIDL's wire
format are UTF-8 encoded, these indices are measured in UTF-16 code units
for legacy reasons. These text input APIs will eventually be replaced by
fuchsia.ui.text, which uses code points instead.</p>
<p>Text selection is always directional. Direction should be determined by
comparing base and extent.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TextSelection.base">
            <td><code>base</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The offset at which the selection originates, as measured in UTF-16 code units.</p>
<p>Might be larger than, smaller than, or equal to extent.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TextSelection.extent">
            <td><code>extent</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The offset at which the selection terminates, as measured in UTF-16 code units.</p>
<p>When the user uses the arrow keys to adjust the selection, this is the
value that changes. Similarly, if the current theme paints a caret on one
side of the selection, this is the location at which to paint the caret.</p>
<p>Might be larger than, smaller than, or equal to base.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TextSelection.affinity">
            <td><code>affinity</code></td>
            <td>
                <code><a class='link' href='#TextAffinity'>TextAffinity</a></code>
            </td>
            <td><p>If the text range is collapsed and has more than one visual location
(e.g., occurs at a line break), which of the two locations to use when
painting the caret.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Touch  {#Touch data-text="Touch"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=173)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Touch.finger_id">
            <td><code>finger_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Touch.x">
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Touch.y">
            <td><code>y</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Touch.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Touch.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TouchscreenDescriptor  {#TouchscreenDescriptor data-text="TouchscreenDescriptor"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=163)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TouchscreenDescriptor.x">
            <td><code>x</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="TouchscreenDescriptor.y">
            <td><code>y</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="TouchscreenDescriptor.max_finger_id">
            <td><code>max_finger_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TouchscreenReport  {#TouchscreenReport data-text="TouchscreenReport"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=191)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TouchscreenReport.touches">
            <td><code>touches</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Touch'>Touch</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### Action [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Action data-text="Action"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/device_listener.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_listener.fidl;l=8)*
<p>Describes the type of change that occurred to an input device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Action.ADDED">
<td><h3 id="Action.ADDED" class="add-link hide-from-toc">ADDED</h3></td>
            <td><code>1</code></td>
            <td><p>A new device was added.</p>
</td>
        </tr>
        <tr id="Action.UPDATED">
<td><h3 id="Action.UPDATED" class="add-link hide-from-toc">UPDATED</h3></td>
            <td><code>2</code></td>
            <td><p>An existing device was updated (e.g., properties changed).</p>
</td>
        </tr>
        <tr id="Action.REMOVED">
<td><h3 id="Action.REMOVED" class="add-link hide-from-toc">REMOVED</h3></td>
            <td><code>3</code></td>
            <td><p>A device was removed.</p>
</td>
        </tr>
</table>

### AxisScale [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AxisScale data-text="AxisScale"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=31)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AxisScale.LINEAR">
<td><h3 id="AxisScale.LINEAR" class="add-link hide-from-toc">LINEAR</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="AxisScale.LOGARITHMIC">
<td><h3 id="AxisScale.LOGARITHMIC" class="add-link hide-from-toc">LOGARITHMIC</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### InputMethodAction [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#InputMethodAction data-text="InputMethodAction"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/text_input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/text_input.fidl;l=36)*
<p>Determines what happens if the "action" key is pressed on the keyboard,
typically would either be the "Enter" key on a physical keyboard, or an
action button on a virtual keyboard, which is usually placed where Enter
would be, but with a custom label.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="InputMethodAction.UNSPECIFIED">
<td><h3 id="InputMethodAction.UNSPECIFIED" class="add-link hide-from-toc">UNSPECIFIED</h3></td>
            <td><code>0</code></td>
            <td><p>The method action was not specified at all.</p>
</td>
        </tr>
        <tr id="InputMethodAction.NONE">
<td><h3 id="InputMethodAction.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>1</code></td>
            <td><p>No special action is requested.</p>
</td>
        </tr>
        <tr id="InputMethodAction.GO">
<td><h3 id="InputMethodAction.GO" class="add-link hide-from-toc">GO</h3></td>
            <td><code>2</code></td>
            <td><p>The action is "Go", e.g. execute a command.</p>
</td>
        </tr>
        <tr id="InputMethodAction.SEARCH">
<td><h3 id="InputMethodAction.SEARCH" class="add-link hide-from-toc">SEARCH</h3></td>
            <td><code>3</code></td>
            <td><p>The action is to invoke a search.</p>
</td>
        </tr>
        <tr id="InputMethodAction.SEND">
<td><h3 id="InputMethodAction.SEND" class="add-link hide-from-toc">SEND</h3></td>
            <td><code>4</code></td>
            <td><p>The action is to invoke "send", e.g. if this is an email or a SMS
message.</p>
</td>
        </tr>
        <tr id="InputMethodAction.NEXT">
<td><h3 id="InputMethodAction.NEXT" class="add-link hide-from-toc">NEXT</h3></td>
            <td><code>5</code></td>
            <td><p>The action is to move to the next field in the focus sequence.</p>
</td>
        </tr>
        <tr id="InputMethodAction.DONE">
<td><h3 id="InputMethodAction.DONE" class="add-link hide-from-toc">DONE</h3></td>
            <td><code>6</code></td>
            <td><p>The action is to end the text editing.</p>
</td>
        </tr>
        <tr id="InputMethodAction.PREVIOUS">
<td><h3 id="InputMethodAction.PREVIOUS" class="add-link hide-from-toc">PREVIOUS</h3></td>
            <td><code>7</code></td>
            <td><p>The action is to move to the previous field in the focus sequence.</p>
</td>
        </tr>
        <tr id="InputMethodAction.NEWLINE">
<td><h3 id="InputMethodAction.NEWLINE" class="add-link hide-from-toc">NEWLINE</h3></td>
            <td><code>8</code></td>
            <td><p>Pressing the action key inserts a new line into the text field. In
contrast to other values, which all stop editing and invoke a specific
action.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 8</span></div>
</td>
        </tr>
</table>

### KeyboardEventPhase [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#KeyboardEventPhase data-text="KeyboardEventPhase"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/input_events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_events.fidl;l=9)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="KeyboardEventPhase.PRESSED">
<td><h3 id="KeyboardEventPhase.PRESSED" class="add-link hide-from-toc">PRESSED</h3></td>
            <td><code>0</code></td>
            <td><p>When key is pressed down.</p>
</td>
        </tr>
        <tr id="KeyboardEventPhase.RELEASED">
<td><h3 id="KeyboardEventPhase.RELEASED" class="add-link hide-from-toc">RELEASED</h3></td>
            <td><code>1</code></td>
            <td><p>When key is released.</p>
</td>
        </tr>
        <tr id="KeyboardEventPhase.CANCELLED">
<td><h3 id="KeyboardEventPhase.CANCELLED" class="add-link hide-from-toc">CANCELLED</h3></td>
            <td><code>2</code></td>
            <td><p>This key <code>PRESSED</code> is not directed to this input client anymore.</p>
</td>
        </tr>
        <tr id="KeyboardEventPhase.REPEAT">
<td><h3 id="KeyboardEventPhase.REPEAT" class="add-link hide-from-toc">REPEAT</h3></td>
            <td><code>3</code></td>
            <td><p>Whether this is an automatically generated key repeat</p>
</td>
        </tr>
</table>

### KeyboardType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#KeyboardType data-text="KeyboardType"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/text_input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/text_input.fidl;l=15)*
<p>Requests a specific keyboard type from the text editing subsystem.</p>
<p>This is most relevant for virtual keyboards which have some leeway in how
the keyboard is presented to the user, as well as which input is acceptable.</p>
<p>For example, a <code>NUMBER</code> keyboard type may only allow decimal numbers to be
entered.  In addition, a virtual keyboard might only show a numeric keypad
for text entry.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="KeyboardType.TEXT">
<td><h3 id="KeyboardType.TEXT" class="add-link hide-from-toc">TEXT</h3></td>
            <td><code>0</code></td>
            <td><p>Single-line text fields only.  Use MULTILINE below for multiline text.</p>
</td>
        </tr>
        <tr id="KeyboardType.NUMBER">
<td><h3 id="KeyboardType.NUMBER" class="add-link hide-from-toc">NUMBER</h3></td>
            <td><code>1</code></td>
            <td><p>A text field intended for entering numbers only.</p>
</td>
        </tr>
        <tr id="KeyboardType.PHONE">
<td><h3 id="KeyboardType.PHONE" class="add-link hide-from-toc">PHONE</h3></td>
            <td><code>2</code></td>
            <td><p>A text field for entering phone numbers only (e.g. digits, limited
punctuation, perhaps some validation).</p>
</td>
        </tr>
        <tr id="KeyboardType.DATETIME">
<td><h3 id="KeyboardType.DATETIME" class="add-link hide-from-toc">DATETIME</h3></td>
            <td><code>3</code></td>
            <td><p>A text field for entering date and time. For example, may have a
calendar widget on the side, to aid in date time entry.</p>
</td>
        </tr>
        <tr id="KeyboardType.MULTILINE">
<td><h3 id="KeyboardType.MULTILINE" class="add-link hide-from-toc">MULTILINE</h3></td>
            <td><code>4</code></td>
            <td><p>Multi-line text.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 8</span></div>
</td>
        </tr>
</table>

### LedType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LedType data-text="LedType"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=28)*
<p>An LedType represents an LED on a device that can be turned on or off.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LedType.NUM_LOCK">
<td><h3 id="LedType.NUM_LOCK" class="add-link hide-from-toc">NUM_LOCK</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="LedType.CAPS_LOCK">
<td><h3 id="LedType.CAPS_LOCK" class="add-link hide-from-toc">CAPS_LOCK</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="LedType.SCROLL_LOCK">
<td><h3 id="LedType.SCROLL_LOCK" class="add-link hide-from-toc">SCROLL_LOCK</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="LedType.COMPOSE">
<td><h3 id="LedType.COMPOSE" class="add-link hide-from-toc">COMPOSE</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="LedType.KANA">
<td><h3 id="LedType.KANA" class="add-link hide-from-toc">KANA</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
</table>

### PointerEventPhase [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PointerEventPhase data-text="PointerEventPhase"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/input_events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_events.fidl;l=75)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 10</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PointerEventPhase.ADD">
<td><h3 id="PointerEventPhase.ADD" class="add-link hide-from-toc">ADD</h3></td>
            <td><code>0</code></td>
            <td><p>The device has started tracking the pointer.</p>
<p>For example, the pointer might be hovering above the device, having not yet
made contact with the surface of the device.</p>
</td>
        </tr>
        <tr id="PointerEventPhase.HOVER">
<td><h3 id="PointerEventPhase.HOVER" class="add-link hide-from-toc">HOVER</h3></td>
            <td><code>1</code></td>
            <td><p>The pointer has moved with respect to the device while not in contact with
the device.</p>
</td>
        </tr>
        <tr id="PointerEventPhase.DOWN">
<td><h3 id="PointerEventPhase.DOWN" class="add-link hide-from-toc">DOWN</h3></td>
            <td><code>2</code></td>
            <td><p>The pointer has made contact with the device.</p>
<p>For <code>MOUSE</code> devices, this is triggered when the primary button is pressed
down to emulate a touch on the screen.</p>
</td>
        </tr>
        <tr id="PointerEventPhase.MOVE">
<td><h3 id="PointerEventPhase.MOVE" class="add-link hide-from-toc">MOVE</h3></td>
            <td><code>3</code></td>
            <td><p>The pointer has moved with respect to the device while in contact with the
device.</p>
</td>
        </tr>
        <tr id="PointerEventPhase.UP">
<td><h3 id="PointerEventPhase.UP" class="add-link hide-from-toc">UP</h3></td>
            <td><code>4</code></td>
            <td><p>The pointer has stopped making contact with the device.</p>
<p>For <code>MOUSE</code> devices, this is triggered when the primary button is
released.</p>
</td>
        </tr>
        <tr id="PointerEventPhase.REMOVE">
<td><h3 id="PointerEventPhase.REMOVE" class="add-link hide-from-toc">REMOVE</h3></td>
            <td><code>5</code></td>
            <td><p>The device is no longer tracking the pointer.</p>
<p>For example, the pointer might have drifted out of the device's hover
detection range or might have been disconnected from the system entirely.</p>
</td>
        </tr>
        <tr id="PointerEventPhase.CANCEL">
<td><h3 id="PointerEventPhase.CANCEL" class="add-link hide-from-toc">CANCEL</h3></td>
            <td><code>6</code></td>
            <td><p>The input from the pointer is no longer directed towards this receiver.</p>
</td>
        </tr>
</table>

### PointerEventType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PointerEventType data-text="PointerEventType"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/input_events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_events.fidl;l=60)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 10</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PointerEventType.TOUCH">
<td><h3 id="PointerEventType.TOUCH" class="add-link hide-from-toc">TOUCH</h3></td>
            <td><code>0</code></td>
            <td><p>A touch-based pointer device.</p>
</td>
        </tr>
        <tr id="PointerEventType.STYLUS">
<td><h3 id="PointerEventType.STYLUS" class="add-link hide-from-toc">STYLUS</h3></td>
            <td><code>1</code></td>
            <td><p>A pointer device with a stylus.</p>
</td>
        </tr>
        <tr id="PointerEventType.INVERTED_STYLUS">
<td><h3 id="PointerEventType.INVERTED_STYLUS" class="add-link hide-from-toc">INVERTED_STYLUS</h3></td>
            <td><code>2</code></td>
            <td><p>A pointer device with a stylus that has been inverted.</p>
</td>
        </tr>
        <tr id="PointerEventType.MOUSE">
<td><h3 id="PointerEventType.MOUSE" class="add-link hide-from-toc">MOUSE</h3></td>
            <td><code>3</code></td>
            <td><p>A pointer device without a stylus.</p>
</td>
        </tr>
</table>

### SensorLocation [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SensorLocation data-text="SensorLocation"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=208)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SensorLocation.UNKNOWN">
<td><h3 id="SensorLocation.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="SensorLocation.BASE">
<td><h3 id="SensorLocation.BASE" class="add-link hide-from-toc">BASE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SensorLocation.LID">
<td><h3 id="SensorLocation.LID" class="add-link hide-from-toc">LID</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### SensorType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SensorType data-text="SensorType"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=46)*
<p>Each sensor value has a corresponding SensorType, which explains what the
value is measuring in the world.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SensorType.ACCELEROMETER_X">
<td><h3 id="SensorType.ACCELEROMETER_X" class="add-link hide-from-toc">ACCELEROMETER_X</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.ACCELEROMETER_Y">
<td><h3 id="SensorType.ACCELEROMETER_Y" class="add-link hide-from-toc">ACCELEROMETER_Y</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.ACCELEROMETER_Z">
<td><h3 id="SensorType.ACCELEROMETER_Z" class="add-link hide-from-toc">ACCELEROMETER_Z</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.MAGNETOMETER_X">
<td><h3 id="SensorType.MAGNETOMETER_X" class="add-link hide-from-toc">MAGNETOMETER_X</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.MAGNETOMETER_Y">
<td><h3 id="SensorType.MAGNETOMETER_Y" class="add-link hide-from-toc">MAGNETOMETER_Y</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.MAGNETOMETER_Z">
<td><h3 id="SensorType.MAGNETOMETER_Z" class="add-link hide-from-toc">MAGNETOMETER_Z</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.GYROSCOPE_X">
<td><h3 id="SensorType.GYROSCOPE_X" class="add-link hide-from-toc">GYROSCOPE_X</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.GYROSCOPE_Y">
<td><h3 id="SensorType.GYROSCOPE_Y" class="add-link hide-from-toc">GYROSCOPE_Y</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.GYROSCOPE_Z">
<td><h3 id="SensorType.GYROSCOPE_Z" class="add-link hide-from-toc">GYROSCOPE_Z</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.LIGHT_ILLUMINANCE">
<td><h3 id="SensorType.LIGHT_ILLUMINANCE" class="add-link hide-from-toc">LIGHT_ILLUMINANCE</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.LIGHT_RED">
<td><h3 id="SensorType.LIGHT_RED" class="add-link hide-from-toc">LIGHT_RED</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.LIGHT_GREEN">
<td><h3 id="SensorType.LIGHT_GREEN" class="add-link hide-from-toc">LIGHT_GREEN</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="SensorType.LIGHT_BLUE">
<td><h3 id="SensorType.LIGHT_BLUE" class="add-link hide-from-toc">LIGHT_BLUE</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
</table>

### TextAffinity [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TextAffinity data-text="TextAffinity"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/text_editing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/text_editing.fidl;l=16)*
<p>Whether a TextPosition is visually upstream or downstream of its offset.</p>
<p>For example, when a text position exists at a line break, a single offset has
two visual positions, one prior to the line break (at the end of the first
line) and one after the line break (at the start of the second line). A text
affinity disambiguates between those cases. (Something similar happens with
between runs of bidirectional text.)</p>
<p>We do not expect new values to be added to this enum.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TextAffinity.UPSTREAM">
<td><h3 id="TextAffinity.UPSTREAM" class="add-link hide-from-toc">UPSTREAM</h3></td>
            <td><code>0</code></td>
            <td><p>The position has affinity for the upstream side of the text position.</p>
<p>For example, if the offset of the text position is a line break, the
position represents the end of the first line.</p>
</td>
        </tr>
        <tr id="TextAffinity.DOWNSTREAM">
<td><h3 id="TextAffinity.DOWNSTREAM" class="add-link hide-from-toc">DOWNSTREAM</h3></td>
            <td><code>1</code></td>
            <td><p>The position has affinity for the downstream side of the text position.</p>
<p>For example, if the offset of the text position is a line break, the
position represents the start of the second line.</p>
</td>
        </tr>
</table>

### TouchButton [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TouchButton data-text="TouchButton"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/input_events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_events.fidl;l=228)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TouchButton.PALM">
<td><h3 id="TouchButton.PALM" class="add-link hide-from-toc">PALM</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="TouchButton.SWIPE_UP">
<td><h3 id="TouchButton.SWIPE_UP" class="add-link hide-from-toc">SWIPE_UP</h3></td>
            <td><code>2</code></td>
            <td><p>Represents a swipe up gesture on the touchscreen.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="TouchButton.SWIPE_LEFT">
<td><h3 id="TouchButton.SWIPE_LEFT" class="add-link hide-from-toc">SWIPE_LEFT</h3></td>
            <td><code>3</code></td>
            <td><p>Represents a swipe left gesture on the touchscreen.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="TouchButton.SWIPE_RIGHT">
<td><h3 id="TouchButton.SWIPE_RIGHT" class="add-link hide-from-toc">SWIPE_RIGHT</h3></td>
            <td><code>4</code></td>
            <td><p>Represents a swipe right gesture on the touchscreen.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="TouchButton.SWIPE_DOWN">
<td><h3 id="TouchButton.SWIPE_DOWN" class="add-link hide-from-toc">SWIPE_DOWN</h3></td>
            <td><code>5</code></td>
            <td><p>Represents a swipe down gesture on the touchscreen.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
</table>

### TouchType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TouchType data-text="TouchType"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=38)*
<p>The device type from which the touch originated.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TouchType.TOUCHSCREEN">
<td><h3 id="TouchType.TOUCHSCREEN" class="add-link hide-from-toc">TOUCHSCREEN</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="TouchType.TOUCHPAD">
<td><h3 id="TouchType.TOUCHPAD" class="add-link hide-from-toc">TOUCHPAD</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### ConsumerControlDescriptor  {#ConsumerControlDescriptor data-text="ConsumerControlDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=207)*
<p>A Fuchsia ConsumerControl represents a device that changes values on the host.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConsumerControlDescriptor.input">
<td><h3 id="ConsumerControlDescriptor.input" class="add-link hide-from-toc">1</h3></td>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#ConsumerControlInputDescriptor'>ConsumerControlInputDescriptor</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ConsumerControlInputDescriptor  {#ConsumerControlInputDescriptor data-text="ConsumerControlInputDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=201)*
<p>Describes the format of the input report that will be sent from the
ConsumerControl device to the host.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConsumerControlInputDescriptor.buttons">
<td><h3 id="ConsumerControlInputDescriptor.buttons" class="add-link hide-from-toc">1</h3></td>
            <td><code>buttons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#ConsumerControlButton'>ConsumerControlButton</a>&gt;:255</code>
            </td>
            <td></td>
        </tr>
</table>

### ContactInputDescriptor  {#ContactInputDescriptor data-text="ContactInputDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=166)*
<p><code>ContactInputDescriptor</code> describes the fields associated with a touch on a touch device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ContactInputDescriptor.position_x">
<td><h3 id="ContactInputDescriptor.position_x" class="add-link hide-from-toc">1</h3></td>
            <td><code>position_x</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ContactInputDescriptor.position_y">
<td><h3 id="ContactInputDescriptor.position_y" class="add-link hide-from-toc">2</h3></td>
            <td><code>position_y</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ContactInputDescriptor.pressure">
<td><h3 id="ContactInputDescriptor.pressure" class="add-link hide-from-toc">3</h3></td>
            <td><code>pressure</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ContactInputDescriptor.contact_width">
<td><h3 id="ContactInputDescriptor.contact_width" class="add-link hide-from-toc">4</h3></td>
            <td><code>contact_width</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ContactInputDescriptor.contact_height">
<td><h3 id="ContactInputDescriptor.contact_height" class="add-link hide-from-toc">5</h3></td>
            <td><code>contact_height</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DeviceDescriptor  {#DeviceDescriptor data-text="DeviceDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=226)*
<p><code>DeviceDescriptor</code> describes a physical input device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceDescriptor.device_information">
<td><h3 id="DeviceDescriptor.device_information" class="add-link hide-from-toc">1</h3></td>
            <td><code>device_information</code></td>
            <td>
                <code><a class='link' href='#DeviceInformation'>DeviceInformation</a></code>
            </td>
            <td><p>Identifies the physical device.</p>
</td>
        </tr>
        <tr id="DeviceDescriptor.mouse">
<td><h3 id="DeviceDescriptor.mouse" class="add-link hide-from-toc">2</h3></td>
            <td><code>mouse</code></td>
            <td>
                <code><a class='link' href='#MouseDescriptor'>MouseDescriptor</a></code>
            </td>
            <td><p>Describes the mouse part of the device.</p>
</td>
        </tr>
        <tr id="DeviceDescriptor.sensor">
<td><h3 id="DeviceDescriptor.sensor" class="add-link hide-from-toc">3</h3></td>
            <td><code>sensor</code></td>
            <td>
                <code><a class='link' href='#SensorDescriptor'>SensorDescriptor</a></code>
            </td>
            <td><p>Describes the sensor part of the device.</p>
</td>
        </tr>
        <tr id="DeviceDescriptor.touch">
<td><h3 id="DeviceDescriptor.touch" class="add-link hide-from-toc">4</h3></td>
            <td><code>touch</code></td>
            <td>
                <code><a class='link' href='#TouchDescriptor'>TouchDescriptor</a></code>
            </td>
            <td><p>Describes the touch part of the device.</p>
</td>
        </tr>
        <tr id="DeviceDescriptor.keyboard">
<td><h3 id="DeviceDescriptor.keyboard" class="add-link hide-from-toc">5</h3></td>
            <td><code>keyboard</code></td>
            <td>
                <code><a class='link' href='#KeyboardDescriptor'>KeyboardDescriptor</a></code>
            </td>
            <td><p>Describes the keyboard part of the device.</p>
</td>
        </tr>
        <tr id="DeviceDescriptor.consumer_control">
<td><h3 id="DeviceDescriptor.consumer_control" class="add-link hide-from-toc">6</h3></td>
            <td><code>consumer_control</code></td>
            <td>
                <code><a class='link' href='#ConsumerControlDescriptor'>ConsumerControlDescriptor</a></code>
            </td>
            <td><p>Describes the consumer control part of the device.</p>
</td>
        </tr>
</table>

### DeviceEvent  {#DeviceEvent data-text="DeviceEvent"}


*Defined in [fuchsia.ui.input/device_listener.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_listener.fidl;l=19)*
<p>Represents an event associated with a change in the input devices.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceEvent.action">
<td><h3 id="DeviceEvent.action" class="add-link hide-from-toc">1</h3></td>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#Action'>Action</a></code>
            </td>
            <td><p>The action that triggered this event.</p>
</td>
        </tr>
        <tr id="DeviceEvent.device_id">
<td><h3 id="DeviceEvent.device_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The unique identifier of the device.</p>
</td>
        </tr>
        <tr id="DeviceEvent.descriptor">
<td><h3 id="DeviceEvent.descriptor" class="add-link hide-from-toc">3</h3></td>
            <td><code>descriptor</code></td>
            <td>
                <code><a class='link' href='#DeviceDescriptor'>DeviceDescriptor</a></code>
            </td>
            <td><p>The descriptor containing detailed information about the device.</p>
</td>
        </tr>
</table>

### DeviceInformation  {#DeviceInformation data-text="DeviceInformation"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=74)*
<p>DeviceInformation provides more information about the device and lets a
client distinguish between devices (e.g between two touchscreens that come
from different vendors).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceInformation.vendor_id">
<td><h3 id="DeviceInformation.vendor_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>vendor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="DeviceInformation.product_id">
<td><h3 id="DeviceInformation.product_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="DeviceInformation.version">
<td><h3 id="DeviceInformation.version" class="add-link hide-from-toc">3</h3></td>
            <td><code>version</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional.</p>
</td>
        </tr>
        <tr id="DeviceInformation.polling_rate">
<td><h3 id="DeviceInformation.polling_rate" class="add-link hide-from-toc">4</h3></td>
            <td><code>polling_rate</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The time interval between each poll of the device.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="DeviceInformation.manufacturer_name">
<td><h3 id="DeviceInformation.manufacturer_name" class="add-link hide-from-toc">5</h3></td>
            <td><code>manufacturer_name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Human-readable name of the manufacturer. Optional.
Must be non-empty if present.</p>
</td>
        </tr>
        <tr id="DeviceInformation.product_name">
<td><h3 id="DeviceInformation.product_name" class="add-link hide-from-toc">6</h3></td>
            <td><code>product_name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Human-readable name of the product. Optional.
Must be non-empty if present.</p>
</td>
        </tr>
        <tr id="DeviceInformation.serial_number">
<td><h3 id="DeviceInformation.serial_number" class="add-link hide-from-toc">7</h3></td>
            <td><code>serial_number</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Serial number of the device. Optional.
Must be non-empty if present.</p>
</td>
        </tr>
        <tr id="DeviceInformation.physical_location">
<td><h3 id="DeviceInformation.physical_location" class="add-link hide-from-toc">8</h3></td>
            <td><code>physical_location</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Physical location of the device (e.g., Linux <code>phys</code> string). Optional.
Must be non-empty if present.</p>
</td>
        </tr>
        <tr id="DeviceInformation.bus_type">
<td><h3 id="DeviceInformation.bus_type" class="add-link hide-from-toc">9</h3></td>
            <td><code>bus_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#BusType'>BusType</a></code>
            </td>
            <td><p>Bus type of the device. Optional; when omitted, the bus type is unspecified.</p>
</td>
        </tr>
</table>

### KeyboardDescriptor  {#KeyboardDescriptor data-text="KeyboardDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=159)*
<p>The capabilities of a keyboard device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="KeyboardDescriptor.input">
<td><h3 id="KeyboardDescriptor.input" class="add-link hide-from-toc">1</h3></td>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#KeyboardInputDescriptor'>KeyboardInputDescriptor</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="KeyboardDescriptor.output">
<td><h3 id="KeyboardDescriptor.output" class="add-link hide-from-toc">2</h3></td>
            <td><code>output</code></td>
            <td>
                <code><a class='link' href='#KeyboardOutputDescriptor'>KeyboardOutputDescriptor</a></code>
            </td>
            <td></td>
        </tr>
</table>

### KeyboardInputDescriptor  {#KeyboardInputDescriptor data-text="KeyboardInputDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=145)*
<p>Describes the format of the input report that will be sent from the keyboard
to the device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="KeyboardInputDescriptor.keys">
<td><h3 id="KeyboardInputDescriptor.keys" class="add-link hide-from-toc">1</h3></td>
            <td><code>keys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Key'>Key</a>&gt;:256</code>
            </td>
            <td><p>The list of keys that this keyboard contains.</p>
</td>
        </tr>
</table>

### KeyboardOutputDescriptor  {#KeyboardOutputDescriptor data-text="KeyboardOutputDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=152)*
<p>Describes the format of the output report that can be sent to the keyboard.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="KeyboardOutputDescriptor.leds">
<td><h3 id="KeyboardOutputDescriptor.leds" class="add-link hide-from-toc">1</h3></td>
            <td><code>leds</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LedType'>LedType</a>&gt;:256</code>
            </td>
            <td><p>The list of keyboard LEDs that can be toggled.</p>
</td>
        </tr>
</table>

### MediaButtonsEvent [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MediaButtonsEvent data-text="MediaButtonsEvent"}


*Defined in [fuchsia.ui.input/input_events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_events.fidl;l=179)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MediaButtonsEvent.volume">
<td><h3 id="MediaButtonsEvent.volume" class="add-link hide-from-toc">1</h3></td>
            <td><code>volume</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Net volume change direction: +1 when volume up is pressed, -1 when
volume down is pressed, and 0 when neither or both are pressed.
Prefer <code>volume_up</code> and <code>volume_down</code> when discrete button states are
needed (for example, to detect simultaneous presses).</p>
</td>
        </tr>
        <tr id="MediaButtonsEvent.mic_mute">
<td><h3 id="MediaButtonsEvent.mic_mute" class="add-link hide-from-toc">2</h3></td>
            <td><code>mic_mute</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="MediaButtonsEvent.pause">
<td><h3 id="MediaButtonsEvent.pause" class="add-link hide-from-toc">3</h3></td>
            <td><code>pause</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="MediaButtonsEvent.camera_disable">
<td><h3 id="MediaButtonsEvent.camera_disable" class="add-link hide-from-toc">4</h3></td>
            <td><code>camera_disable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="MediaButtonsEvent.power">
<td><h3 id="MediaButtonsEvent.power" class="add-link hide-from-toc">5</h3></td>
            <td><code>power</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="MediaButtonsEvent.function">
<td><h3 id="MediaButtonsEvent.function" class="add-link hide-from-toc">6</h3></td>
            <td><code>function</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="MediaButtonsEvent.device_id">
<td><h3 id="MediaButtonsEvent.device_id" class="add-link hide-from-toc">7</h3></td>
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="MediaButtonsEvent.wake_lease">
<td><h3 id="MediaButtonsEvent.wake_lease" class="add-link hide-from-toc">8</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>Optional wake lease for power baton passing.</p>
</td>
        </tr>
        <tr id="MediaButtonsEvent.trace_flow_id">
<td><h3 id="MediaButtonsEvent.trace_flow_id" class="add-link hide-from-toc">9</h3></td>
            <td><code>trace_flow_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Optional trace flow ID to connect the event flow.</p>
</td>
        </tr>
        <tr id="MediaButtonsEvent.volume_up">
<td><h3 id="MediaButtonsEvent.volume_up" class="add-link hide-from-toc">10</h3></td>
            <td><code>volume_up</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the volume up button is pressed. Unlike <code>volume</code> (field 1),
which sums volume up (+1) and volume down (-1) and cancels out to 0
when both are pressed simultaneously, <code>volume_up</code> and <code>volume_down</code>
report each button's state independently.</p>
</td>
        </tr>
        <tr id="MediaButtonsEvent.volume_down">
<td><h3 id="MediaButtonsEvent.volume_down" class="add-link hide-from-toc">11</h3></td>
            <td><code>volume_down</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the volume down button is pressed. See <code>volume_up</code> and <code>volume</code>
(field 1) for how this relates to the net volume field.</p>
</td>
        </tr>
</table>

### MouseDescriptor  {#MouseDescriptor data-text="MouseDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=137)*
<p>The capabilities of a mouse device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MouseDescriptor.input">
<td><h3 id="MouseDescriptor.input" class="add-link hide-from-toc">1</h3></td>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#MouseInputDescriptor'>MouseInputDescriptor</a></code>
            </td>
            <td><p>Describes the input capabilities of the device.</p>
</td>
        </tr>
</table>

### MouseInputDescriptor  {#MouseInputDescriptor data-text="MouseInputDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=112)*
<p>Describes the format of the input report that will be sent from the mouse
to the device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MouseInputDescriptor.movement_x">
<td><h3 id="MouseInputDescriptor.movement_x" class="add-link hide-from-toc">1</h3></td>
            <td><code>movement_x</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td><p>The range of relative X movement.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.movement_y">
<td><h3 id="MouseInputDescriptor.movement_y" class="add-link hide-from-toc">2</h3></td>
            <td><code>movement_y</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td><p>The range of relative Y movement.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.scroll_v">
<td><h3 id="MouseInputDescriptor.scroll_v" class="add-link hide-from-toc">3</h3></td>
            <td><code>scroll_v</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td><p>The range of relative vertical scroll.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.scroll_h">
<td><h3 id="MouseInputDescriptor.scroll_h" class="add-link hide-from-toc">4</h3></td>
            <td><code>scroll_h</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td><p>The range of relative horizontal scroll.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.buttons">
<td><h3 id="MouseInputDescriptor.buttons" class="add-link hide-from-toc">5</h3></td>
            <td><code>buttons</code></td>
            <td>
                <code>vector&lt;uint8&gt;:32</code>
            </td>
            <td><p>IDs of the mouse buttons.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.position_x">
<td><h3 id="MouseInputDescriptor.position_x" class="add-link hide-from-toc">6</h3></td>
            <td><code>position_x</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td><p>The range of the position of X.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.position_y">
<td><h3 id="MouseInputDescriptor.position_y" class="add-link hide-from-toc">7</h3></td>
            <td><code>position_y</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Axis'>Axis</a></code>
            </td>
            <td><p>The range of the position of Y.</p>
</td>
        </tr>
</table>

### SensorDescriptor  {#SensorDescriptor data-text="SensorDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=220)*
<p>The capabilities of a sensor device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorDescriptor.input">
<td><h3 id="SensorDescriptor.input" class="add-link hide-from-toc">1</h3></td>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#SensorInputDescriptor'>SensorInputDescriptor</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SensorInputDescriptor  {#SensorInputDescriptor data-text="SensorInputDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=214)*
<p>Describes the format of the input report that will be sent from the sensor
to the device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorInputDescriptor.values">
<td><h3 id="SensorInputDescriptor.values" class="add-link hide-from-toc">1</h3></td>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SensorAxis'>SensorAxis</a>&gt;:100</code>
            </td>
            <td></td>
        </tr>
</table>

### TouchButtonsEvent [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TouchButtonsEvent data-text="TouchButtonsEvent"}


*Defined in [fuchsia.ui.input/input_events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_events.fidl;l=256)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TouchButtonsEvent.event_time">
<td><h3 id="TouchButtonsEvent.event_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>event_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantMono'>InstantMono</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TouchButtonsEvent.device_info">
<td><h3 id="TouchButtonsEvent.device_info" class="add-link hide-from-toc">2</h3></td>
            <td><code>device_info</code></td>
            <td>
                <code><a class='link' href='#TouchDeviceInfo'>TouchDeviceInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TouchButtonsEvent.pressed_buttons">
<td><h3 id="TouchButtonsEvent.pressed_buttons" class="add-link hide-from-toc">3</h3></td>
            <td><code>pressed_buttons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TouchButton'>TouchButton</a>&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="TouchButtonsEvent.wake_lease">
<td><h3 id="TouchButtonsEvent.wake_lease" class="add-link hide-from-toc">4</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>Optional wake lease for power baton passing.</p>
</td>
        </tr>
        <tr id="TouchButtonsEvent.trace_flow_id">
<td><h3 id="TouchButtonsEvent.trace_flow_id" class="add-link hide-from-toc">5</h3></td>
            <td><code>trace_flow_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Optional trace flow ID to connect the event flow.</p>
</td>
        </tr>
</table>

### TouchDescriptor  {#TouchDescriptor data-text="TouchDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=193)*
<p>The capabilities of a touch device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TouchDescriptor.input">
<td><h3 id="TouchDescriptor.input" class="add-link hide-from-toc">1</h3></td>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#TouchInputDescriptor'>TouchInputDescriptor</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TouchDescriptor.feature">
<td><h3 id="TouchDescriptor.feature" class="add-link hide-from-toc">2</h3></td>
            <td><code>feature</code></td>
            <td>
                <code><a class='link' href='#TouchFeatureDescriptor'>TouchFeatureDescriptor</a></code>
            </td>
            <td></td>
        </tr>
</table>

### TouchDeviceInfo  {#TouchDeviceInfo data-text="TouchDeviceInfo"}


*Defined in [fuchsia.ui.input/input_events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_events.fidl;l=221)*
<p>Information about a device that issues touch event streams.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TouchDeviceInfo.id">
<td><h3 id="TouchDeviceInfo.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An identifier for the touch device that issues touch events.
Required.</p>
</td>
        </tr>
</table>

### TouchFeatureDescriptor  {#TouchFeatureDescriptor data-text="TouchFeatureDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=186)*
<p>Describes the format of the touchpad configuration's feature report.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TouchFeatureDescriptor.supports_input_mode">
<td><h3 id="TouchFeatureDescriptor.supports_input_mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>supports_input_mode</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="TouchFeatureDescriptor.supports_selective_reporting">
<td><h3 id="TouchFeatureDescriptor.supports_selective_reporting" class="add-link hide-from-toc">2</h3></td>
            <td><code>supports_selective_reporting</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### TouchInputDescriptor  {#TouchInputDescriptor data-text="TouchInputDescriptor"}


*Defined in [fuchsia.ui.input/device_descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=177)*
<p>Describes the format of the input report that will be sent from the touch device
to the host.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TouchInputDescriptor.contacts">
<td><h3 id="TouchInputDescriptor.contacts" class="add-link hide-from-toc">1</h3></td>
            <td><code>contacts</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ContactInputDescriptor'>ContactInputDescriptor</a>&gt;:10</code>
            </td>
            <td></td>
        </tr>
        <tr id="TouchInputDescriptor.max_contacts">
<td><h3 id="TouchInputDescriptor.max_contacts" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_contacts</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="TouchInputDescriptor.touch_type">
<td><h3 id="TouchInputDescriptor.touch_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>touch_type</code></td>
            <td>
                <code><a class='link' href='#TouchType'>TouchType</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TouchInputDescriptor.buttons">
<td><h3 id="TouchInputDescriptor.buttons" class="add-link hide-from-toc">4</h3></td>
            <td><code>buttons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TouchButton'>TouchButton</a>&gt;:10</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### Command [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Command data-text="Command"}
*Defined in [fuchsia.ui.input/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/commands.fidl;l=7)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 10</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Command.send_keyboard_input">
<td><h3 id="Command.send_keyboard_input" class="add-link hide-from-toc">1</h3></td>
            <td><code>send_keyboard_input</code></td>
            <td>
                <code><a class='link' href='#SendKeyboardInputCmd'>SendKeyboardInputCmd</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Command.send_pointer_input">
<td><h3 id="Command.send_pointer_input" class="add-link hide-from-toc">2</h3></td>
            <td><code>send_pointer_input</code></td>
            <td>
                <code><a class='link' href='#SendPointerInputCmd'>SendPointerInputCmd</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Command.set_hard_keyboard_delivery">
<td><h3 id="Command.set_hard_keyboard_delivery" class="add-link hide-from-toc">3</h3></td>
            <td><code>set_hard_keyboard_delivery</code></td>
            <td>
                <code><a class='link' href='#SetHardKeyboardDeliveryCmd'>SetHardKeyboardDeliveryCmd</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Command.set_parallel_dispatch">
<td><h3 id="Command.set_parallel_dispatch" class="add-link hide-from-toc">4</h3></td>
            <td><code>set_parallel_dispatch</code></td>
            <td>
                <code><a class='link' href='#SetParallelDispatchCmd'>SetParallelDispatchCmd</a></code>
            </td>
            <td></td>
        </tr>
</table>

### InputEvent [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#InputEvent data-text="InputEvent"}
*Defined in [fuchsia.ui.input/input_events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_events.fidl;l=210)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InputEvent.pointer">
<td><h3 id="InputEvent.pointer" class="add-link hide-from-toc">1</h3></td>
            <td><code>pointer</code></td>
            <td>
                <code><a class='link' href='#PointerEvent'>PointerEvent</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 10</span></div>
</td>
        </tr>
        <tr id="InputEvent.keyboard">
<td><h3 id="InputEvent.keyboard" class="add-link hide-from-toc">2</h3></td>
            <td><code>keyboard</code></td>
            <td>
                <code><a class='link' href='#KeyboardEvent'>KeyboardEvent</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="InputEvent.focus">
<td><h3 id="InputEvent.focus" class="add-link hide-from-toc">3</h3></td>
            <td><code>focus</code></td>
            <td>
                <code><a class='link' href='#FocusEvent'>FocusEvent</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 10</span></div>
</td>
        </tr>
</table>

### SensorReport [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SensorReport data-text="SensorReport"}
*Defined in [fuchsia.ui.input/input_reports.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_reports.fidl;l=239)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorReport.vector">
<td><h3 id="SensorReport.vector" class="add-link hide-from-toc">1</h3></td>
            <td><code>vector</code></td>
            <td>
                <code>array&lt;int16,&nbsp;3&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="SensorReport.scalar">
<td><h3 id="SensorReport.scalar" class="add-link hide-from-toc">2</h3></td>
            <td><code>scalar</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CONSUMER_CONTROL_MAX_NUM_BUTTONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=22">CONSUMER_CONTROL_MAX_NUM_BUTTONS</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#CONSUMER_CONTROL_MAX_NUM_BUTTONS'>CONSUMER_CONTROL_MAX_NUM_BUTTONS</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="KEYBOARD_MAX_NUM_KEYS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=14">KEYBOARD_MAX_NUM_KEYS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="KEYBOARD_MAX_NUM_LEDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=16">KEYBOARD_MAX_NUM_LEDS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=10">MAX_NAME_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MOUSE_MAX_NUM_BUTTONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=12">MOUSE_MAX_NUM_BUTTONS</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#MOUSE_MAX_NUM_BUTTONS'>MOUSE_MAX_NUM_BUTTONS</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="SENSOR_MAX_VALUES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=24">SENSOR_MAX_VALUES</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="TOUCH_MAX_CONTACTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=18">TOUCH_MAX_CONTACTS</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#TOUCH_MAX_CONTACTS'>TOUCH_MAX_CONTACTS</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="TOUCH_MAX_NUM_BUTTONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/device_descriptor.fidl;l=20">TOUCH_MAX_NUM_BUTTONS</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#TOUCH_MAX_NUM_BUTTONS'>TOUCH_MAX_NUM_BUTTONS</a></code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="kModifierAlt">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=28">kModifierAlt</a></td>
                <td>
                    <code>96</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierCapsLock">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=10">kModifierCapsLock</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierControl">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=22">kModifierControl</a></td>
                <td>
                    <code>24</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierLeftAlt">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=24">kModifierLeftAlt</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierLeftControl">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=18">kModifierLeftControl</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierLeftShift">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=12">kModifierLeftShift</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierLeftSuper">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=30">kModifierLeftSuper</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierNone">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=8">kModifierNone</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Keyboard modifiers</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierRightAlt">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=26">kModifierRightAlt</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierRightControl">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=20">kModifierRightControl</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierRightShift">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=14">kModifierRightShift</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierRightSuper">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=32">kModifierRightSuper</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierShift">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=16">kModifierShift</a></td>
                <td>
                    <code>6</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
        <tr id="kModifierSuper">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.input/input_event_constants.fidl;l=34">kModifierSuper</a></td>
                <td>
                    <code>384</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>
</td>
        </tr>
</table>
