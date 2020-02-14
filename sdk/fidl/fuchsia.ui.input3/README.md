[TOC]

# fuchsia.ui.input3


## **PROTOCOLS**

## Keyboard {#Keyboard}
*Defined in [fuchsia.ui.input3/keyboard.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.input3/keyboard.fidl#12)*

<p>Components may request this service from their namespace to be notified of
physical key events.</p>

### AddListener {#AddListener}

<p>Add a key event listener for the specified View.
If multiple listeners are added, each will receive key events independently and
should respond with a <code>Status</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr><tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#KeyboardListener'>KeyboardListener</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## KeyboardListener {#KeyboardListener}
*Defined in [fuchsia.ui.input3/keyboard.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.input3/keyboard.fidl#20)*

<p>Client should implement this protocol to get notified of key events.</p>

### OnKeyEvent {#OnKeyEvent}

<p>Called when a key event takes place, such as key press or release.
Protocol implementers must respond to acknowledge the event by returning Status
in a timely manner, i.e. not introducing significant delays to the
input pipeline (typically 10s of milliseconds).
Returning <code>NOT_HANDLED</code> means the event will propagate to another client or listener.
Clients that do not acknowledge their events will eventually be disconnected.
Notification is only dispatched when the View is focused (ViewRef is on FocusChain).
Parent Views receive the notification first, child Views last.
Returning <code>HANDLED</code> will stop event propagation to other clients and listeners.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#KeyEvent'>KeyEvent</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### KeyEventType {#KeyEventType}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input3/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.input3/events.fidl#10)*

<p>Type of the keyboard key input event.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>PRESSED</code></td>
            <td><code>1</code></td>
            <td><p>Key is pressed down.</p>
</td>
        </tr><tr>
            <td><code>RELEASED</code></td>
            <td><code>2</code></td>
            <td><p>Key is released.</p>
</td>
        </tr><tr>
            <td><code>SYNC</code></td>
            <td><code>3</code></td>
            <td><p>Key was pressed while the client wasn't able to receive it, e.g new device connected
with a key held down or before system was started.
Client should not handle this as a key press.</p>
</td>
        </tr><tr>
            <td><code>CANCEL</code></td>
            <td><code>4</code></td>
            <td><p>Key was released while the client wasn't able to receive it, e.g device was disconnected
or focus lost.
Client should not handle this as a key release.</p>
</td>
        </tr></table>

### Status {#Status}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input3/keyboard.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.input3/keyboard.fidl#34)*

<p>Return type for clients key events listener.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>HANDLED</code></td>
            <td><code>1</code></td>
            <td><p>The key event was handled and its further propagation should be stopped.</p>
</td>
        </tr><tr>
            <td><code>NOT_HANDLED</code></td>
            <td><code>2</code></td>
            <td><p>The key event wasn't handled and should be delivered to other clients or listeners.</p>
</td>
        </tr></table>

### Key {#Key}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.input3/keys.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.input3/keys.fidl#17)*

<p>A Fuchsia key represents a control that can be pressed or released such as a key or
a button on a keyboard or another input device.</p>
<p>Ordinal index for enum elements is derived from the USB HID Usage Tables at the time
of definition and is a 32 bit unsigned integer representing the USB HID Usage
where the low 16 bits are the USB HID Usage ID and the high 16 bits are the
USB HID Usage Page.</p>
<p>The descriptions for each value in the enum assume a US English keyboard layout.
Actual behavior varies by layout.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>A</code></td>
            <td><code>458756</code></td>
            <td><p>Keyboard a and A</p>
</td>
        </tr><tr>
            <td><code>B</code></td>
            <td><code>458757</code></td>
            <td><p>Keyboard b and B</p>
</td>
        </tr></table>



## **TABLES**

### KeyEvent {#KeyEvent}


*Defined in [fuchsia.ui.input3/events.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.input3/events.fidl#29)*

<p>Keyboard event is generated to reflect key input.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>Time in nanoseconds when the event was recorded, in the <code>CLOCK_MONOTONIC</code> time base.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#KeyEventType'>KeyEventType</a></code>
            </td>
            <td><p>Type of event.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#Key'>Key</a></code>
            </td>
            <td><p>Identifies the key ignoring modifiers, layout, prior key events, etc.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>modifiers</code></td>
            <td>
                <code><a class='link' href='#Modifiers'>Modifiers</a></code>
            </td>
            <td><p>Modifiers in effect at the time of the event.
Example:
CapsLock is off, user presses CapsLock, then A, then releases both.
Event sequence is as follows:</p>
<ol>
<li>type: Pressed, key: CapsLock, modifiers: None</li>
<li>type: Pressed, key: A, modifiers: CapsLock</li>
<li>type: Released, key: CapsLock, modifiers: CapsLock</li>
<li>type: Released, key: A, modifiers: CapsLock</li>
</ol>
<p>CapsLock is on, user presses CapsLock, then A, then releases both.</p>
<ol>
<li>type: Pressed, key: CapsLock, modifiers: CapsLock</li>
<li>type: Pressed, key: A, modifiers: None</li>
<li>type: Released, key: CapsLock, modifiers: None</li>
<li>type: Released, key: A, modifiers: None</li>
</ol>
</td>
        </tr></table>







## **BITS**

### Modifiers {#Modifiers}
Type: <code>uint64</code>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>CAPS_LOCK</td>
            <td>1</td>
            <td><p>Applies when the <code>CAPS_LOCK</code> modifier is locked.</p>
</td>
        </tr><tr>
            <td>NUM_LOCK</td>
            <td>2</td>
            <td><p>Applies when the <code>NUM_LOCK</code> modifier is locked.</p>
</td>
        </tr><tr>
            <td>SCROLL_LOCK</td>
            <td>4</td>
            <td><p>Applies when the <code>SCROLL_LOCK</code> modifier is locked.</p>
</td>
        </tr></table>





