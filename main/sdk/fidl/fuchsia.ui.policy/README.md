<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.policy

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## DeviceListenerRegistry {#DeviceListenerRegistry}
*Defined in [fuchsia.ui.policy/device_listener.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.policy/device_listener.fidl;l=10)*
<p>Service for exposing state and events of devices, such as media buttons.</p>


### RegisterListener {#DeviceListenerRegistry.RegisterListener}

<p>Registers a listener to receive media button related events, such as
changes from volume buttons and mute switches.
On registration, the <code>listener</code> receives the last media button event that
occurred, if one exists, and all media button events going forward.</p>



#### Request {#DeviceListenerRegistry.RegisterListener_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#MediaButtonsListener'>MediaButtonsListener</a></code>
            </td>
        </tr>
</table>


#### Response {#DeviceListenerRegistry.RegisterListener_Response}

&lt;EMPTY&gt;

### RegisterMediaButtonsListener {#DeviceListenerRegistry.RegisterMediaButtonsListener}

<p>Registers a listener to receive media button related events, such as
changes from volume buttons and mute switches.</p>
<p><b>DEPRECATED </b>- Use RegisterListener() </p>


#### Request {#DeviceListenerRegistry.RegisterMediaButtonsListener_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#MediaButtonsListener'>MediaButtonsListener</a></code>
            </td>
        </tr>
</table>


### RegisterTouchButtonsListener {#DeviceListenerRegistry.RegisterTouchButtonsListener}

<p>Registers a listener to receive touch button related events.
On registration, the <code>listener</code> receives the last touch button event that
occurred, if one exists, and all touch button events going forward.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>



#### Request {#DeviceListenerRegistry.RegisterTouchButtonsListener_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#TouchButtonsListener'>TouchButtonsListener</a></code>
            </td>
        </tr>
</table>


#### Response {#DeviceListenerRegistry.RegisterTouchButtonsListener_Response}

&lt;EMPTY&gt;

## DisplayBacklight {#DisplayBacklight}
*Defined in [fuchsia.ui.policy/display_backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.policy/display_backlight.fidl;l=21)*
<p>Manipulates global policy for display backlight. Serves as the main &quot;front
end&quot; interface for usage by UX components; other protocols (such as
fuchsia.ui.scenic.Session and fuchsia.hardware.display.Controller) act as
implementation.</p>
<p>Global Scope. All displays, in all display controllers, are affected uniformly.</p>
<p>Effect Timing. This protocol does not guarantee a deadline by which the
minimum value is applied to a display; it is best effort.</p>
<p>Multiple clients. This protocol does not guarantee unique access to
manipulate display backlight functionality.</p>
<p>Reference. Related to fuchsia.hardware.display.Controller.</p>


### SetMinimumRgb {#DisplayBacklight.SetMinimumRgb}

<p>Submits a new minimum color channel value for display backlight.</p>
<p>The valid range for a minimum value is [0, 255] (inclusive).  For a new
minimum value M, each color channel's range will be limited to [M, 255].</p>
<p>Flow control: The caller is allowed at most one in-flight
|SetMinimumRgb| at at time. Subsequent calls must wait until the
acknowledgment returns. Non-compliance results in channel closure.</p>



#### Request {#DisplayBacklight.SetMinimumRgb_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>minimum_rgb</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#DisplayBacklight.SetMinimumRgb_Response}

&lt;EMPTY&gt;

## MediaButtonsListener {#MediaButtonsListener}
*Defined in [fuchsia.ui.policy/device_listener.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.policy/device_listener.fidl;l=40)*
<p>A listener for media buttons events.
<a class='link' href='../fuchsia.ui.policy/'>fuchsia.ui.policy</a>/<a class='link' href='../fuchsia.ui.policy/#DeviceListenerRegistry.RegisterMediaButtonsListener'>DeviceListenerRegistry.RegisterMediaButtonsListener</a>
will consume this listener interface and call <code>OnMediaButtonsEvent</code> when the
registered media buttons event occurs.</p>


### OnEvent {#MediaButtonsListener.OnEvent}




#### Request {#MediaButtonsListener.OnEvent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input/'>fuchsia.ui.input</a>/<a class='link' href='../fuchsia.ui.input/#MediaButtonsEvent'>MediaButtonsEvent</a></code>
            </td>
        </tr>
</table>


#### Response {#MediaButtonsListener.OnEvent_Response}

&lt;EMPTY&gt;

### OnMediaButtonsEvent {#MediaButtonsListener.OnMediaButtonsEvent}

<p><b>DEPRECATED </b>- Use OnEvent() </p>


#### Request {#MediaButtonsListener.OnMediaButtonsEvent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input/'>fuchsia.ui.input</a>/<a class='link' href='../fuchsia.ui.input/#MediaButtonsEvent'>MediaButtonsEvent</a></code>
            </td>
        </tr>
</table>


## TouchButtonsListener {#TouchButtonsListener}
*Defined in [fuchsia.ui.policy/device_listener.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.policy/device_listener.fidl;l=57)*
<p>A listener for touch buttons events.
<a class='link' href='../fuchsia.ui.policy/'>fuchsia.ui.policy</a>/<a class='link' href='../fuchsia.ui.policy/#DeviceListenerRegistry.RegisterTouchButtonsListener'>DeviceListenerRegistry.RegisterTouchButtonsListener</a>
will consume this listener interface and call <code>OnEvent</code> when the
registered touch buttons event occurs.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>


### OnEvent {#TouchButtonsListener.OnEvent}




#### Request {#TouchButtonsListener.OnEvent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input/'>fuchsia.ui.input</a>/<a class='link' href='../fuchsia.ui.input/#TouchButtonsEvent'>TouchButtonsEvent</a></code>
            </td>
        </tr>
</table>


#### Response {#TouchButtonsListener.OnEvent_Response}

&lt;EMPTY&gt;







