<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.keyboard.focus



## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.ui.keyboard.focus/focus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.keyboard.focus/focus.fidl;l=21)*

<p>Updates the focus of the keyboard subsystem.</p>
<h1>Roles</h1>
<p>This protocol will typically be:</p>
<ul>
<li>Implemented by platform components implementing the keyboard
subsystem. For example, <code>ime_service.cmx</code>.</li>
<li>Consumed by platform components which control UI policy.
E.g. Root Presenter, or the Workstation Session.</li>
</ul>
<h1>Related protocols</h1>
<ul>
<li><code>fuchsia.ui.input3.Keyboard</code> (for receiving keystrokes)</li>
<li><code>fuchsia.ui.input.InputMethodEditor</code> (for text editing)</li>
</ul>


### Notify {#Controller.Notify}

<p>Informs the implementer of <code>Controller</code> that further keyboard
data should be routed to the keystroke/text consumer
associated with <code>view_ref</code>.</p>
<h1>Notes</h1>
<ul>
<li>The callee should monitor the provided <code>ViewRef</code> for a
<code>ZX_EVENTPAIR_PEER_CLOSED</code> signal (see documentation for
<code>fuchsia.ui.views.ViewRefControl</code>).</li>
<li>When the <code>ViewRef</code> receives <code>ZX_EVENTPAIR_PEER_CLOSED</code>, the
callee should stop delivering keystroke/text to
the consumer associated with <code>view_ref</code>.</li>
<li>The caller should wait for each call to be acknowledged
before calling again, to avoid queueing large numbers of
of updates.</li>
</ul>


#### Request {#Controller.Notify_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr></table>


#### Response {#Controller.Notify_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













