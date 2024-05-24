<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.session.power

<p>APIs for power aspects of the session.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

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


## **STRUCTS**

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



