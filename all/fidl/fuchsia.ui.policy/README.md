[TOC]

# fuchsia.ui.policy


## **PROTOCOLS**

## DeviceListenerRegistry {#DeviceListenerRegistry}
*Defined in [fuchsia.ui.policy/device_listener.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.policy/device_listener.fidl;l=11)*

<p>Service for exposing state and events of devices, such as media buttons.</p>

### RegisterListener {#fuchsia.ui.policy/DeviceListenerRegistry.RegisterListener}

<p>Registers a listener to receive media button related events, such as
changes from volume buttons and mute switches.
On registration, the <code>listener</code> receives the last media button event that
occured, if one exists, and all media button events going forward.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#MediaButtonsListener'>MediaButtonsListener</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### RegisterMediaButtonsListener {#fuchsia.ui.policy/DeviceListenerRegistry.RegisterMediaButtonsListener}

<p>Registers a listener to receive media button related events, such as
changes from volume buttons and mute switches.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#MediaButtonsListener'>MediaButtonsListener</a></code>
            </td>
        </tr></table>



## DisplayBacklight {#DisplayBacklight}
*Defined in [fuchsia.ui.policy/display_backlight.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.policy/display_backlight.fidl;l=22)*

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

### SetMinimumRgb {#fuchsia.ui.policy/DisplayBacklight.SetMinimumRgb}

<p>Submits a new minimum color channel value for display backlight.</p>
<p>The valid range for a minimum value is [0, 255] (inclusive).  For a new
minimum value M, each color channel's range will be limited to [M, 255].</p>
<p>Flow control: The caller is allowed at most one in-flight
|SetMinimumRgb| at at time. Subsequent calls must wait until the
acknowledgment returns. Non-compliance results in channel closure.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>minimum_rgb</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## MediaButtonsListener {#MediaButtonsListener}
*Defined in [fuchsia.ui.policy/device_listener.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.policy/device_listener.fidl;l=29)*

<p>A listener for media buttons events. <code>DeviceListenerRegistry.RegisterMediaButtonsListener</code>
will consume this listener interface and call <code>OnMediaButtonsEvent</code> when the
registered media buttons event occurs.</p>

### OnEvent {#fuchsia.ui.policy/MediaButtonsListener.OnEvent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input/'>fuchsia.ui.input</a>/<a class='link' href='../fuchsia.ui.input/#MediaButtonsEvent'>MediaButtonsEvent</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnMediaButtonsEvent {#fuchsia.ui.policy/MediaButtonsListener.OnMediaButtonsEvent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input/'>fuchsia.ui.input</a>/<a class='link' href='../fuchsia.ui.input/#MediaButtonsEvent'>MediaButtonsEvent</a></code>
            </td>
        </tr></table>



## PointerCaptureListenerHACK {#PointerCaptureListenerHACK}
*Defined in [fuchsia.ui.policy/presentation.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.policy/presentation.fidl;l=11)*

<p><code>Presentation.CapturePointerEvent</code> will consume this listener interface and
call <code>OnEvent</code> when a pointer event occurs.</p>

### OnPointerEvent {#fuchsia.ui.policy/PointerCaptureListenerHACK.OnPointerEvent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input/'>fuchsia.ui.input</a>/<a class='link' href='../fuchsia.ui.input/#PointerEvent'>PointerEvent</a></code>
            </td>
        </tr></table>



## Presentation {#Presentation}
*Defined in [fuchsia.ui.policy/presentation.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.policy/presentation.fidl;l=18)*

<p>Allows clients of Presenter.Present() to control a presentation.
Experimental.</p>

### CapturePointerEventsHACK {#fuchsia.ui.policy/Presentation.CapturePointerEventsHACK}

<p>This call exists so that base shell can capture pointer events.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#PointerCaptureListenerHACK'>PointerCaptureListenerHACK</a></code>
            </td>
        </tr></table>



## Presenter {#Presenter}
*Defined in [fuchsia.ui.policy/presenter.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.policy/presenter.fidl;l=13)*

<p>The Presenter service provides a way for applications to ask that a view be
added to a view tree, leaving any window management concerns up to the
discretion of the presenter implementation.</p>

### PresentOrReplaceView {#fuchsia.ui.policy/Presenter.PresentOrReplaceView}

<p>Request that the View's contents be displayed on the screen as a <code>Presentation</code>.
Destroys any existing presentations and replaces them with the new one.
This is true whether the existing view was created by a call to
PresentView, PresentOrReplaceView or PresentOrReplaceView2.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
        </tr><tr>
            <td><code>presentation_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Presentation'>Presentation</a>&gt;?</code>
            </td>
        </tr></table>



### PresentOrReplaceView2 {#fuchsia.ui.policy/Presenter.PresentOrReplaceView2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
        </tr><tr>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr><tr>
            <td><code>presentation_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Presentation'>Presentation</a>&gt;?</code>
            </td>
        </tr></table>



### PresentView {#fuchsia.ui.policy/Presenter.PresentView}

<p>Request that the View's contents be displayed on the screen as a <code>Presentation</code>.
Each call to <code>PresentView</code> creates a new <code>Presentation</code>. Having more than one simultaneous
<code>Presentation</code> (i.e. calling <code>PresentView</code> more than once) is not allowed and will result</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
        </tr><tr>
            <td><code>presentation_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Presentation'>Presentation</a>&gt;?</code>
            </td>
        </tr></table>





## **STRUCTS**



## **ENUMS**

### DisplayUsage {#DisplayUsage}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.policy/display_usage.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.policy/display_usage.fidl;l=8)*

<p>Describes the intended usage of the display.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DisplayUsage.kUnknown">
            <td><code>kUnknown</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="DisplayUsage.kHandheld">
            <td><code>kHandheld</code></td>
            <td><code>1</code></td>
            <td><p>Display is held in one or both hands.</p>
</td>
        </tr><tr id="DisplayUsage.kClose">
            <td><code>kClose</code></td>
            <td><code>2</code></td>
            <td><p>Display is used well within arm's reach.</p>
</td>
        </tr><tr id="DisplayUsage.kNear">
            <td><code>kNear</code></td>
            <td><code>3</code></td>
            <td><p>Display is used at arm's reach.</p>
</td>
        </tr><tr id="DisplayUsage.kMidrange">
            <td><code>kMidrange</code></td>
            <td><code>4</code></td>
            <td><p>Display is used beyond arm's reach.</p>
</td>
        </tr><tr id="DisplayUsage.kFar">
            <td><code>kFar</code></td>
            <td><code>5</code></td>
            <td><p>Display is used well beyond arm's reach.</p>
</td>
        </tr></table>











