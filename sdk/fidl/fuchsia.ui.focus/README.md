<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.focus



## **PROTOCOLS**

## FocusChainListener {#FocusChainListener}
*Defined in [fuchsia.ui.focus/focus_chain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.focus/focus_chain.fidl;l=38)*

<p>A FocusChainListener receives an updated FocusChain when focus changes.</p>


### OnFocusChange {#FocusChainListener.OnFocusChange}

<p>Sent when a focus change occurs.  Since <code>focus_chain</code> may contain an
empty update, every handler MUST respond to the message even
if its contents are not immediately useful.</p>


#### Request {#FocusChainListener.OnFocusChange_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>focus_chain</code></td>
            <td>
                <code><a class='link' href='#FocusChain'>FocusChain</a></code>
            </td>
        </tr></table>


#### Response {#FocusChainListener.OnFocusChange_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## FocusChainListenerRegistry {#FocusChainListenerRegistry}
*Defined in [fuchsia.ui.focus/focus_chain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.focus/focus_chain.fidl;l=49)*

<p>A FocusChainListenerRegistry allows listening to FocusChain updates.</p>


### Register {#FocusChainListenerRegistry.Register}



#### Request {#FocusChainListenerRegistry.Register_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#FocusChainListener'>FocusChainListener</a></code>
            </td>
        </tr></table>





## **STRUCTS**





## **TABLES**

### FocusChain [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FocusChain data-text="FocusChain"}


*Defined in [fuchsia.ui.focus/focus_chain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.focus/focus_chain.fidl;l=12)*

<p>A FocusChain tracks the status of the View hierarchy as View focus changes.</p>
<p>Reception. Only certain components may receive a FocusChain, as it
captures global information about the scene graph.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="FocusChain.focus_chain">
            <td>1</td>
            <td><code>focus_chain</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a>&gt;</code>
            </td>
            <td><p>The <code>focus_chain</code> is reported in order of dominance in the View
hierarchy; each adjacent pair of elements represents a
parent-child relationship.</p>
<p>The <code>focus_chain</code> MAY be unset when <code>FocusChain</code> message is received, if
the message is sent very early in the scene setup, before the first
view is available.</p>
<p>When <code>focus_chain</code> is set, however, the root View is always present
and occupies slot 0 in the <code>focus_chain</code>.  The newly-focused View
receives a <code>fuchsia.ui.input.FocusEvent</code> and occupies the final slot
in the vector.</p>
<p>If a View gets destroyed, a <code>FocusChain</code> holder that listens will
receive a <code>ZX_EVENTPAIR_PEER_CLOSED</code> signal on the corresponding
<code>ViewRef</code>.</p>
<h2>Invalidation.</h2>
<p>A FocusChain is invalid if any one if its ViewRefs is
invalid.</p>

</td>
        </tr></table>









