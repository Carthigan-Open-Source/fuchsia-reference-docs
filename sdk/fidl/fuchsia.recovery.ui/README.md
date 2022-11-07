<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.recovery.ui

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>

## **PROTOCOLS**

## FactoryResetCountdown {#FactoryResetCountdown}
*Defined in [fuchsia.recovery.ui/countdown.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.recovery.ui/countdown.fidl;l=21)*
<p>Protocol to watch for changes when a factory reset countdown is started or
cancelled. An immediate factory reset does not start a countdown.</p>

### Watch {#FactoryResetCountdown.Watch}

<p>Hanging get that returns when a factory reset is scheduled or a
scheduled factory reset is cancelled. Will return immediately on first
call per connection and then on change after that.</p>

#### Request {#FactoryResetCountdown.Watch_Request}

&lt;EMPTY&gt;


#### Response {#FactoryResetCountdown.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#FactoryResetCountdownState'>FactoryResetCountdownState</a></code>
            </td>
        </tr>
</table>

## ProgressRenderer {#ProgressRenderer}
*Defined in [fuchsia.recovery.ui/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.recovery.ui/progress.fidl;l=16)*
<p>Protocol to receive progress updates to display a carnelian based progress bar UI.</p>

### Render {#ProgressRenderer.Render}

<p>Called to send progress updates to the renderer.</p>
<p>The return value is used for flow control, and implementers should acknowledge receipt of
each message in order to continue receiving future messages.</p>

#### Request {#ProgressRenderer.Render_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>percent_complete</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr>
</table>


#### Response {#ProgressRenderer.Render_Response}

&lt;EMPTY&gt;



## **ENUMS**

### Status [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Status data-text="Status"}
Type: <code>uint32</code>

*Defined in [fuchsia.recovery.ui/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.recovery.ui/progress.fidl;l=6)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Status.ACTIVE">
<td><h3 id="Status.ACTIVE" class="add-link hide-from-toc">ACTIVE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="Status.PAUSED">
<td><h3 id="Status.PAUSED" class="add-link hide-from-toc">PAUSED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="Status.ERROR">
<td><h3 id="Status.ERROR" class="add-link hide-from-toc">ERROR</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="Status.CANCELLED">
<td><h3 id="Status.CANCELLED" class="add-link hide-from-toc">CANCELLED</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="Status.COMPLETE">
<td><h3 id="Status.COMPLETE" class="add-link hide-from-toc">COMPLETE</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### FactoryResetCountdownState  {#FactoryResetCountdownState data-text="FactoryResetCountdownState"}


*Defined in [fuchsia.recovery.ui/countdown.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.recovery.ui/countdown.fidl;l=11)*
<p>Information provided through the FactoryResetCountdown protocol on the
current factory reset state.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FactoryResetCountdownState.scheduled_reset_time">
<td><h3 id="FactoryResetCountdownState.scheduled_reset_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>scheduled_reset_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The time of when factory reset is scheduled to be triggered when a
countdown for factory reset is in progress with respect to the monotonic
clock. This field is left unpopulated if no reset is scheduled.</p>
</td>
        </tr>
</table>




