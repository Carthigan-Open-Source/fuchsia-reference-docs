<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.power.button



## **PROTOCOLS**

## Monitor {#Monitor}
*Defined in [fuchsia.power.button/button.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.button/button.fidl;l=20)*

<p>Protocol to manage the power button monitor.
This protocol allows applications to configure the action performed when the
power button is pressed.
It is intended for board-specific components that need to use the power
button for their own purposes (e.g. as a physical presence check).</p>


### GetAction {#Monitor.GetAction}

<p>Get the current action for the power button.
Always returns immediately, never fails.</p>


#### Request {#Monitor.GetAction_Request}
&lt;EMPTY&gt;


#### Response {#Monitor.GetAction_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#Action'>Action</a></code>
            </td>
        </tr></table>

### SetAction {#Monitor.SetAction}

<p>Set the action that will be performed when the power button is pressed.
Always returns immediately, never fails.</p>


#### Request {#Monitor.SetAction_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#Action'>Action</a></code>
            </td>
        </tr></table>


#### Response {#Monitor.SetAction_Response}
&lt;EMPTY&gt;



## **STRUCTS**



## **ENUMS**

### Action [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Action}
Type: <code>uint32</code>

*Defined in [fuchsia.power.button/button.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.button/button.fidl;l=7)*

<p>Action to perform when power button is pressed.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Action.IGNORE">
            <td><code>IGNORE</code></td>
            <td><code>0</code></td>
            <td><p>Do nothing.</p>

</td>
        </tr><tr id="Action.SHUTDOWN">
            <td><code>SHUTDOWN</code></td>
            <td><code>1</code></td>
            <td><p>Shutdown the system.</p>

</td>
        </tr></table>











