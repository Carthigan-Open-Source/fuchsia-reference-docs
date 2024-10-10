<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.session.power

<p>APIs for power aspects of the session.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## BlockingListener {#BlockingListener}
*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=80)*
<p>Interface implemented by components which elect to receive
power-state callbacks from a Session, and have the Session
block related power operations until the component replies.</p>
<p>Closing the server endpoint of <code>BlockingListener</code> will
remove the blocking listener from the registry and unblock
related power operations.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### OnResumeStarted {#BlockingListener.OnResumeStarted}

<p>Called by the <code>ListenerRegistry</code> to inform the component
that the system has started resuming.</p>
<p>The callee SHOULD minimize the time it (the callee) takes to reply,
since other power operations may block until the callee replies.</p>
<p>The caller SHOULD interpret an <code>UNKNOWN_METHOD</code> response as an
indication that the callee has no work that would block the
resume process.</p>



#### Request {#BlockingListener.OnResumeStarted_Request}

&lt;EMPTY&gt;


#### Response {#BlockingListener.OnResumeStarted_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BlockingListener_OnResumeStarted_Result'>BlockingListener_OnResumeStarted_Result</a></code>
            </td>
        </tr>
</table>

### OnSuspendFailed {#BlockingListener.OnSuspendFailed}

<p>Called by the <code>ListenerRegistry</code> to inform the component
that a suspend attempt failed.</p>
<p>The callee SHOULD minimize the time it (callee) takes to reply,
since later suspends may block until the callee replies.</p>
<p>The caller SHOULD interpret an <code>UNKNOWN_METHOD</code> response as an
indication that the callee has no work that would block future
power-state changes.</p>



#### Request {#BlockingListener.OnSuspendFailed_Request}

&lt;EMPTY&gt;


#### Response {#BlockingListener.OnSuspendFailed_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BlockingListener_OnSuspendFailed_Result'>BlockingListener_OnSuspendFailed_Result</a></code>
            </td>
        </tr>
</table>

## Handoff {#Handoff}
*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=17)*
<p>Lets the session manager handoff a power lease to a session component.</p>
<p>As an example, <code>session_manager</code> may take a lease on the
<code>ApplicationActivity</code> power element, and offer <a class='link' href='#Handoff'>Handoff</a> to the
session component. The session component can then take the lease from
<code>session_manager</code> when it is started. This way a constant dependency
is maintained on <code>ApplicationActivity</code> as the session is restarted.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Take {#Handoff.Take}

<p>Take the lease.</p>



#### Request {#Handoff.Take_Request}

&lt;EMPTY&gt;


#### Response {#Handoff.Take_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Handoff_Take_Result'>Handoff_Take_Result</a></code>
            </td>
        </tr>
</table>

## ListenerRegistry {#ListenerRegistry}
*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=53)*
<p>Allows components to request callbacks on power-state changes.</p>
<p>The timing of acknowledgements from <code>BlockingListener</code>s affects
the suspend and resume processes, as the <code>ListenerRegistry</code> MUST
wait for the <code>BlockingListener</code>s to respond.</p>
<p>Note, however, that the <code>ListenerRegistry</code> MAY apply a timeout
to the responses.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### RegisterBlockingListener {#ListenerRegistry.RegisterBlockingListener}

<p>Registers <code>listener</code> with the registry.</p>
<p>When the <code>ListenerRegistry</code> learns of power state changes, the
<code>ListenerRegistry</code> will forward the event to the <code>listener</code>.</p>
<p>See documentation of the <code>BlockingListener</code> methods for details
on which events are available, and the semantics of each callback.</p>
<p>The <code>ListenerRegistry</code> MUST continue to forward events to the
<code>listener</code>, even after the <code>ListenerRegistry</code> connection
is closed.</p>
<p>Replaces any existing <code>listener</code> that was previously registered.</p>



#### Request {#ListenerRegistry.RegisterBlockingListener_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#BlockingListener'>BlockingListener</a></code>
            </td>
        </tr>
</table>


#### Response {#ListenerRegistry.RegisterBlockingListener_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ListenerRegistry_RegisterBlockingListener_Result'>ListenerRegistry_RegisterBlockingListener_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### BlockingListener_OnResumeStarted_Response  {#BlockingListener_OnResumeStarted_Response data-text="BlockingListener_OnResumeStarted_Response"}
*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=90)*

&lt;EMPTY&gt;

### BlockingListener_OnSuspendFailed_Response  {#BlockingListener_OnSuspendFailed_Response data-text="BlockingListener_OnSuspendFailed_Response"}
*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=101)*

&lt;EMPTY&gt;

### Handoff_Take_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Handoff_Take_Response data-text="Handoff_Take_Response"}
*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=19)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Handoff_Take_Response.lease">
            <td><code>lease</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td><p>A lease on the power element.</p>
<p>This is secretly a <code>fuchsia.power.broker.LeaseControl</code> channel
but we'd like to avoid exposing that to <code>ffx</code>. When that protocol
is stabilized, we can replace the channel with that here.</p>
<p>TODO(https://fxbug.dev/339474151): This may also become an
eventpair as the linked bug tracks migrating lease control channel
to eventpair.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ListenerRegistry_RegisterBlockingListener_Response  {#ListenerRegistry_RegisterBlockingListener_Response data-text="ListenerRegistry_RegisterBlockingListener_Response"}
*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=69)*

&lt;EMPTY&gt;


## **ENUMS**

### HandoffError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HandoffError data-text="HandoffError"}
Type: <code>uint32</code>

*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=35)*
<p>Error when taking the power lease.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HandoffError.ALREADY_TAKEN">
<td><h3 id="HandoffError.ALREADY_TAKEN" class="add-link hide-from-toc">ALREADY_TAKEN</h3></td>
            <td><code>1</code></td>
            <td><p>The lease is already taken.</p>
</td>
        </tr>
        <tr id="HandoffError.UNAVAILABLE">
<td><h3 id="HandoffError.UNAVAILABLE" class="add-link hide-from-toc">UNAVAILABLE</h3></td>
            <td><code>2</code></td>
            <td><p>The lease is not available due to errors or configuration.</p>
</td>
        </tr>
</table>



## **UNIONS**

### BlockingListener_OnResumeStarted_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#BlockingListener_OnResumeStarted_Result data-text="BlockingListener_OnResumeStarted_Result"}
*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=90)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BlockingListener_OnResumeStarted_Result.response">
<td><h3 id="BlockingListener_OnResumeStarted_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BlockingListener_OnResumeStarted_Response'>BlockingListener_OnResumeStarted_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BlockingListener_OnResumeStarted_Result.framework_err">
<td><h3 id="BlockingListener_OnResumeStarted_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### BlockingListener_OnSuspendFailed_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#BlockingListener_OnSuspendFailed_Result data-text="BlockingListener_OnSuspendFailed_Result"}
*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=101)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BlockingListener_OnSuspendFailed_Result.response">
<td><h3 id="BlockingListener_OnSuspendFailed_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BlockingListener_OnSuspendFailed_Response'>BlockingListener_OnSuspendFailed_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BlockingListener_OnSuspendFailed_Result.framework_err">
<td><h3 id="BlockingListener_OnSuspendFailed_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Handoff_Take_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Handoff_Take_Result data-text="Handoff_Take_Result"}
*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=19)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Handoff_Take_Result.response">
<td><h3 id="Handoff_Take_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Handoff_Take_Response'>Handoff_Take_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Handoff_Take_Result.err">
<td><h3 id="Handoff_Take_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#HandoffError'>HandoffError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Handoff_Take_Result.framework_err">
<td><h3 id="Handoff_Take_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ListenerRegistry_RegisterBlockingListener_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ListenerRegistry_RegisterBlockingListener_Result data-text="ListenerRegistry_RegisterBlockingListener_Result"}
*Defined in [fuchsia.session.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.power/power.fidl;l=69)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ListenerRegistry_RegisterBlockingListener_Result.response">
<td><h3 id="ListenerRegistry_RegisterBlockingListener_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ListenerRegistry_RegisterBlockingListener_Response'>ListenerRegistry_RegisterBlockingListener_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ListenerRegistry_RegisterBlockingListener_Result.framework_err">
<td><h3 id="ListenerRegistry_RegisterBlockingListener_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



