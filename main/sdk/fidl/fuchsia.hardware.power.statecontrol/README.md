<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.power.statecontrol

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Admin {#Admin}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=39)*
<p>Provides methods to request that the system be transitioned into a supported power state.</p>
<p>Note (see https://fxbug.dev/42136295):
These methods do not return until after the state transition has been completed. In most cases
(e.g. Reboot), a successful transition means that the caller does not actually observe the
completion because the system will be rebooted before the call is completed. The implication is
that using a synchronous FIDL client with these methods will result in a blocked thread for the
duration of the call, or even for the remainder of the component's life (in the case of Reboot).
Therefore, if a synchronous FIDL client is to be used with this protocol then care should be
taken to avoid handling any shutdown-induced callbacks on the same thread that was used to
initiate the transition. Example callbacks include <a class='link' href='../fuchsia.process.lifecycle/'>fuchsia.process.lifecycle</a>/<a class='link' href='../fuchsia.process.lifecycle/#Lifecycle.Stop'>Lifecycle.Stop</a>
and <a class='link' href='../fuchsia.hardware.power.statecontrol/'>fuchsia.hardware.power.statecontrol</a>/<a class='link' href='../fuchsia.hardware.power.statecontrol/#RebootMethodsWatcher.OnReboot'>RebootMethodsWatcher.OnReboot</a>.
Alternatively, the caller could choose to use an asynchronous FIDL client with this protocol to
avoid blocking their calling thread.</p>


### Mexec {#Admin.Mexec}

<p>Performs a kernel mexec.</p>
<p>It is expected that the ZBI items specified by
<code>zx_system_mexec_payload_get()</code> have not yet been appended to the
provided data ZBI.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 33</span></div>



#### Request {#Admin.Mexec_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>kernel_zbi</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>data_zbi</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Admin.Mexec_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Admin_Mexec_Result'>Admin_Mexec_Result</a></code>
            </td>
        </tr>
</table>

### PerformReboot {#Admin.PerformReboot}

<p>Asks the device to reboot.</p>
<p>Arguments:</p>
<ul>
<li>options: The options with which to perform this requests.
<code>ZX_ERR_INVALID_ARGS</code> is returned if the options are
malformed (i.e. <code>reasons</code> is absent or empty).</li>
</ul>
<h1>Deprecation</h1>
<p>Use Shutdown, which allows callers to specify the intended action and reasons for the
action.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 29</span> <span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#Admin.PerformReboot_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RebootOptions'>RebootOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Admin.PerformReboot_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Admin_PerformReboot_Result'>Admin_PerformReboot_Result</a></code>
            </td>
        </tr>
</table>

### PowerFullyOn {#Admin.PowerFullyOn}

<p>Asks the device to enter a fully on state.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 29</span></div>



#### Request {#Admin.PowerFullyOn_Request}

&lt;EMPTY&gt;


#### Response {#Admin.PowerFullyOn_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Admin_PowerFullyOn_Result'>Admin_PowerFullyOn_Result</a></code>
            </td>
        </tr>
</table>

### Poweroff {#Admin.Poweroff}

<p>Asks all devices to enter a powered off state.</p>
<h1>Deprecation</h1>
<p>Use Shutdown, which allows callers to specify reasons why they are requesting a poweroff.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 29</span></div>



#### Request {#Admin.Poweroff_Request}

&lt;EMPTY&gt;


#### Response {#Admin.Poweroff_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Admin_Poweroff_Result'>Admin_Poweroff_Result</a></code>
            </td>
        </tr>
</table>

### RebootToBootloader {#Admin.RebootToBootloader}

<p>Asks the device to reboot into the bootloader.</p>
<h1>Deprecation</h1>
<p>Use Shutdown, which allows callers to specify reasons why they are requesting a reboot to
bootloader.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 29</span></div>



#### Request {#Admin.RebootToBootloader_Request}

&lt;EMPTY&gt;


#### Response {#Admin.RebootToBootloader_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Admin_RebootToBootloader_Result'>Admin_RebootToBootloader_Result</a></code>
            </td>
        </tr>
</table>

### RebootToRecovery {#Admin.RebootToRecovery}

<p>Asks the device to reboot into the recovery partition.</p>
<h1>Deprecation</h1>
<p>Use Shutdown, which allows callers to specify reasons why they are requesting a reboot to
recovery.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 29</span></div>



#### Request {#Admin.RebootToRecovery_Request}

&lt;EMPTY&gt;


#### Response {#Admin.RebootToRecovery_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Admin_RebootToRecovery_Result'>Admin_RebootToRecovery_Result</a></code>
            </td>
        </tr>
</table>

### Shutdown {#Admin.Shutdown}

<p>Asks the device to enter the state specified by <code>options.action</code>.</p>
<p>Arguments:</p>
<ul>
<li>options: The options with which to perform this request.
<code>ZX_ERR_INVALID_ARGS</code> is returned if <code>action</code> is absent.
<code>reasons</code> may be omitted, but adding a new enum value
instead is strongly encouraged.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>



#### Request {#Admin.Shutdown_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ShutdownOptions'>ShutdownOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Admin.Shutdown_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Admin_Shutdown_Result'>Admin_Shutdown_Result</a></code>
            </td>
        </tr>
</table>

### SuspendToRam {#Admin.SuspendToRam}

<p>Asks the device to enter the suspend to RAM (S3) power state.</p>
<h1>Removal</h1>
<p>Suspend to RAM is not supported. The server always returns ZX_ERR_NOT_SUPPORTED.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 33</span></div>



#### Request {#Admin.SuspendToRam_Request}

&lt;EMPTY&gt;


#### Response {#Admin.SuspendToRam_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Admin_SuspendToRam_Result'>Admin_SuspendToRam_Result</a></code>
            </td>
        </tr>
</table>

## RebootMethodsWatcherRegister {#RebootMethodsWatcherRegister}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=168)*
<p>Allows components to register a callback that will be executed when a Reboot
method is called. The main purpose of this protocol is to be able to track
reboot reasons. Consider relying on Component Framework's orderly shutdown
if you're looking at using this protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 29</span></div>


### RegisterWatcher {#RebootMethodsWatcherRegister.RegisterWatcher}

<p>Registers a watcher to be notified when a Reboot method is called.</p>
<p>Once the watcher has been successfully registered with the server, then
the request will be completed and the RebootMethodsWatcherRegister
channel will be left open (though a client is free to close it at this
time).</p>
<p>If there is an error in registering the watcher, then the
RebootMethodsWatcherRegister channel will be closed without completing
the request.</p>
<p>The provided <code>watcher</code> channel will be used at most once to notify the
watcher of an impending reboot and allow it the chance to respond.</p>
<p>Watchers can unregister by closing their <code>RebootWatcher</code> channel.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#RebootMethodsWatcherRegister.RegisterWatcher_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code>client_end:<a class='link' href='#RebootWatcher'>RebootWatcher</a></code>
            </td>
        </tr>
</table>


#### Response {#RebootMethodsWatcherRegister.RegisterWatcher_Response}

&lt;EMPTY&gt;

## RebootWatcher {#RebootWatcher}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=248)*
<p>Allows components to be notified when Reboot related methods are called.
Watchers will be given 'MAX_REBOOT_WATCHER_RESPONSE_TIME_SECONDS' to return
before the system power state is changed. The channel will be used once to
send a notification to the watcher. Once the watcher responds or the timeout
expires, the channel will be closed by the client of RebootWatcher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 29</span> <span class="fidl-attribute fidl-version">Added: 26</span></div>


### OnReboot {#RebootWatcher.OnReboot}




#### Request {#RebootWatcher.OnReboot_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RebootOptions'>RebootOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#RebootWatcher.OnReboot_Response}

&lt;EMPTY&gt;

## ShutdownWatcher {#ShutdownWatcher}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=260)*
<p>Allows components to be notified when the Shutdown method is called.
Watchers will be given 'MAX_SHUTDOWN_WATCHER_RESPONSE_TIME_SECONDS' to return
before the system power state is changed. The channel will be used once to
send a notification to the watcher. Once the watcher responds or the timeout
expires, the channel will be closed by the client of ShutdownWatcher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>


### OnShutdown {#ShutdownWatcher.OnShutdown}




#### Request {#ShutdownWatcher.OnShutdown_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ShutdownOptions'>ShutdownOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#ShutdownWatcher.OnShutdown_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ShutdownWatcher_OnShutdown_Result'>ShutdownWatcher_OnShutdown_Result</a></code>
            </td>
        </tr>
</table>

## ShutdownWatcherRegister {#ShutdownWatcherRegister}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=197)*
<p>Allows components to register a callback that will be executed when reboots or shutdowns occur.
The main purpose of this protocol is to be able to track shutdown reasons and provide signals
to critical platform components that cannot rely on Component Framework's orderly shutdown.
Before relying on this protocol, consider using Component Framework's orderly shutdown
pattern or component lifecycle hooks.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>


### RegisterTerminalStateWatcher {#ShutdownWatcherRegister.RegisterTerminalStateWatcher}

<p>Registers a watcher to be notified when the system begins a transition to a terminal state
regardless of the trigger.</p>
<p>The <a class='link' href='#TerminalStateWatcher'>TerminalStateWatcher</a> is notified for all reboots, power-offs, and kernel-initiated
shutdowns. It does not provide reasons or options.</p>
<p>Once the watcher has been successfully registered with the server, then
the request will be completed and the ShutdownWatcherRegister
channel will be left open (though a client is free to close it at this
time).</p>
<p>If there is an error in registering the watcher, then the
ShutdownWatcherRegister channel will be closed without completing
the request.</p>
<p>The provided <code>watcher</code> channel will be used at most once to notify the
watcher of an impending shutdown and allow it the chance to respond.</p>
<p>Watchers can unregister by closing their <code>TerminalStateWatcher</code> channel.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#ShutdownWatcherRegister.RegisterTerminalStateWatcher_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code>client_end:<a class='link' href='#TerminalStateWatcher'>TerminalStateWatcher</a></code>
            </td>
        </tr>
</table>


#### Response {#ShutdownWatcherRegister.RegisterTerminalStateWatcher_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ShutdownWatcherRegister_RegisterTerminalStateWatcher_Result'>ShutdownWatcherRegister_RegisterTerminalStateWatcher_Result</a></code>
            </td>
        </tr>
</table>

### RegisterWatcher {#ShutdownWatcherRegister.RegisterWatcher}

<p>Registers a watcher to be notified when the <code>Admin.Shutdown</code> method is called.</p>
<p>Once the watcher has been successfully registered with the server, then
the request will be completed and the ShutdownWatcherRegister
channel will be left open (though a client is free to close it at this
time).</p>
<p>If there is an error in registering the watcher, then the
ShutdownWatcherRegister channel will be closed without completing
the request.</p>
<p>The provided <code>watcher</code> channel will be used at most once to notify the
watcher of an impending shutdown and allow it the chance to respond.</p>
<p>Watchers can unregister by closing their <code>ShutdownWatcher</code> channel.</p>



#### Request {#ShutdownWatcherRegister.RegisterWatcher_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code>client_end:<a class='link' href='#ShutdownWatcher'>ShutdownWatcher</a></code>
            </td>
        </tr>
</table>


#### Response {#ShutdownWatcherRegister.RegisterWatcher_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ShutdownWatcherRegister_RegisterWatcher_Result'>ShutdownWatcherRegister_RegisterWatcher_Result</a></code>
            </td>
        </tr>
</table>

## TerminalStateWatcher {#TerminalStateWatcher}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=272)*
<p>Allows components to be notified when a transition to a terminal state begins.
Watchers will be given 'MAX_TERMINAL_STATE_WATCHER_RESPONSE_TIME_SECONDS' to return
before the system power state is changed. The channel will be used once to
send a notification to the watcher. Once the watcher responds or the timeout
expires, the channel will be closed by the client of TerminalStateWatcher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### OnTerminalStateTransitionStarted {#TerminalStateWatcher.OnTerminalStateTransitionStarted}




#### Request {#TerminalStateWatcher.OnTerminalStateTransitionStarted_Request}

&lt;EMPTY&gt;


#### Response {#TerminalStateWatcher.OnTerminalStateTransitionStarted_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#TerminalStateWatcher_OnTerminalStateTransitionStarted_Result'>TerminalStateWatcher_OnTerminalStateTransitionStarted_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Admin_Mexec_Response  {#Admin_Mexec_Response data-text="Admin_Mexec_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=109)*

&lt;EMPTY&gt;

### Admin_PerformReboot_Response  {#Admin_PerformReboot_Response data-text="Admin_PerformReboot_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=70)*

&lt;EMPTY&gt;

### Admin_PowerFullyOn_Response  {#Admin_PowerFullyOn_Response data-text="Admin_PowerFullyOn_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=42)*

&lt;EMPTY&gt;

### Admin_Poweroff_Response  {#Admin_Poweroff_Response data-text="Admin_Poweroff_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=96)*

&lt;EMPTY&gt;

### Admin_RebootToBootloader_Response  {#Admin_RebootToBootloader_Response data-text="Admin_RebootToBootloader_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=79)*

&lt;EMPTY&gt;

### Admin_RebootToRecovery_Response  {#Admin_RebootToRecovery_Response data-text="Admin_RebootToRecovery_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=88)*

&lt;EMPTY&gt;

### Admin_Shutdown_Response  {#Admin_Shutdown_Response data-text="Admin_Shutdown_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=54)*

&lt;EMPTY&gt;

### Admin_SuspendToRam_Response  {#Admin_SuspendToRam_Response data-text="Admin_SuspendToRam_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=119)*

&lt;EMPTY&gt;

### ShutdownWatcherRegister_RegisterTerminalStateWatcher_Response  {#ShutdownWatcherRegister_RegisterTerminalStateWatcher_Response data-text="ShutdownWatcherRegister_RegisterTerminalStateWatcher_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=239)*

&lt;EMPTY&gt;

### ShutdownWatcherRegister_RegisterWatcher_Response  {#ShutdownWatcherRegister_RegisterWatcher_Response data-text="ShutdownWatcherRegister_RegisterWatcher_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=215)*

&lt;EMPTY&gt;

### ShutdownWatcher_OnShutdown_Response  {#ShutdownWatcher_OnShutdown_Response data-text="ShutdownWatcher_OnShutdown_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=263)*

&lt;EMPTY&gt;

### TerminalStateWatcher_OnTerminalStateTransitionStarted_Response  {#TerminalStateWatcher_OnTerminalStateTransitionStarted_Response data-text="TerminalStateWatcher_OnTerminalStateTransitionStarted_Response"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=273)*

&lt;EMPTY&gt;


## **ENUMS**

### RebootReason2 [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RebootReason2 data-text="RebootReason2"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.statecontrol/reboot_reason.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/reboot_reason.fidl;l=10)*
<p>Why the system reboots.</p>
<p>Replaced by <code>ShutdownReason</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 29</span> <span class="fidl-attribute fidl-version">Added: 26</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RebootReason2.USER_REQUEST">
<td><h3 id="RebootReason2.USER_REQUEST" class="add-link hide-from-toc">USER_REQUEST</h3></td>
            <td><code>1</code></td>
            <td><p>The device rebooted because the end user of the device initiated the reboot.</p>
<p>DO NOT USE for any code path not directly related to an end user explicit reboot action.
Use DEVELOPER_REQUEST below instead.</p>
</td>
        </tr>
        <tr id="RebootReason2.DEVELOPER_REQUEST">
<td><h3 id="RebootReason2.DEVELOPER_REQUEST" class="add-link hide-from-toc">DEVELOPER_REQUEST</h3></td>
            <td><code>13</code></td>
            <td><p>The device rebooted because a developer initiated the reboot, typically via a shell command
or similar interface, including within an automated test.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>
</td>
        </tr>
        <tr id="RebootReason2.SYSTEM_UPDATE">
<td><h3 id="RebootReason2.SYSTEM_UPDATE" class="add-link hide-from-toc">SYSTEM_UPDATE</h3></td>
            <td><code>2</code></td>
            <td><p>A new system update has been downloaded.</p>
</td>
        </tr>
        <tr id="RebootReason2.RETRY_SYSTEM_UPDATE">
<td><h3 id="RebootReason2.RETRY_SYSTEM_UPDATE" class="add-link hide-from-toc">RETRY_SYSTEM_UPDATE</h3></td>
            <td><code>8</code></td>
            <td><p>Applying the system update has failed.</p>
</td>
        </tr>
        <tr id="RebootReason2.HIGH_TEMPERATURE">
<td><h3 id="RebootReason2.HIGH_TEMPERATURE" class="add-link hide-from-toc">HIGH_TEMPERATURE</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="RebootReason2.FACTORY_DATA_RESET">
<td><h3 id="RebootReason2.FACTORY_DATA_RESET" class="add-link hide-from-toc">FACTORY_DATA_RESET</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="RebootReason2.SESSION_FAILURE">
<td><h3 id="RebootReason2.SESSION_FAILURE" class="add-link hide-from-toc">SESSION_FAILURE</h3></td>
            <td><code>4</code></td>
            <td><p>Sessionmgr has failed.</p>
</td>
        </tr>
        <tr id="RebootReason2.SYSMGR_FAILURE">
<td><h3 id="RebootReason2.SYSMGR_FAILURE" class="add-link hide-from-toc">SYSMGR_FAILURE</h3></td>
            <td><code>5</code></td>
            <td><p>sysmgr crashed.</p>
</td>
        </tr>
        <tr id="RebootReason2.CRITICAL_COMPONENT_FAILURE">
<td><h3 id="RebootReason2.CRITICAL_COMPONENT_FAILURE" class="add-link hide-from-toc">CRITICAL_COMPONENT_FAILURE</h3></td>
            <td><code>7</code></td>
            <td><p>A critical system component has failed.</p>
</td>
        </tr>
        <tr id="RebootReason2.ZBI_SWAP">
<td><h3 id="RebootReason2.ZBI_SWAP" class="add-link hide-from-toc">ZBI_SWAP</h3></td>
            <td><code>9</code></td>
            <td><p>A boot partition change was effected.</p>
</td>
        </tr>
        <tr id="RebootReason2.OUT_OF_MEMORY">
<td><h3 id="RebootReason2.OUT_OF_MEMORY" class="add-link hide-from-toc">OUT_OF_MEMORY</h3></td>
            <td><code>10</code></td>
            <td><p>The system hit a critical low threshold of available memory.</p>
</td>
        </tr>
        <tr id="RebootReason2.NETSTACK_MIGRATION">
<td><h3 id="RebootReason2.NETSTACK_MIGRATION" class="add-link hide-from-toc">NETSTACK_MIGRATION</h3></td>
            <td><code>11</code></td>
            <td><p>The Netstack component is changing versions.</p>
</td>
        </tr>
        <tr id="RebootReason2.ANDROID_UNEXPECTED_REASON">
<td><h3 id="RebootReason2.ANDROID_UNEXPECTED_REASON" class="add-link hide-from-toc">ANDROID_UNEXPECTED_REASON</h3></td>
            <td><code>12</code></td>
            <td><p>An Android-initiated reboot reason that Starnix doesn't recognize</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>
</td>
        </tr>
        <tr id="RebootReason2.ANDROID_RESCUE_PARTY">
<td><h3 id="RebootReason2.ANDROID_RESCUE_PARTY" class="add-link hide-from-toc">ANDROID_RESCUE_PARTY</h3></td>
            <td><code>14</code></td>
            <td><p>Android called for the "RescueParty".</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="RebootReason2.ANDROID_CRITICAL_PROCESS_FAILURE">
<td><h3 id="RebootReason2.ANDROID_CRITICAL_PROCESS_FAILURE" class="add-link hide-from-toc">ANDROID_CRITICAL_PROCESS_FAILURE</h3></td>
            <td><code>15</code></td>
            <td><p>A critical Android process failed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
</table>

### ShutdownAction [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ShutdownAction data-text="ShutdownAction"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=143)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ShutdownAction.POWEROFF">
<td><h3 id="ShutdownAction.POWEROFF" class="add-link hide-from-toc">POWEROFF</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ShutdownAction.REBOOT">
<td><h3 id="ShutdownAction.REBOOT" class="add-link hide-from-toc">REBOOT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ShutdownAction.REBOOT_TO_RECOVERY">
<td><h3 id="ShutdownAction.REBOOT_TO_RECOVERY" class="add-link hide-from-toc">REBOOT_TO_RECOVERY</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ShutdownAction.REBOOT_TO_BOOTLOADER">
<td><h3 id="ShutdownAction.REBOOT_TO_BOOTLOADER" class="add-link hide-from-toc">REBOOT_TO_BOOTLOADER</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### ShutdownReason [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ShutdownReason data-text="ShutdownReason"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power.statecontrol/shutdown_reason.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/shutdown_reason.fidl;l=10)*
<p>Why the system is shutting down.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ShutdownReason.USER_REQUEST">
<td><h3 id="ShutdownReason.USER_REQUEST" class="add-link hide-from-toc">USER_REQUEST</h3></td>
            <td><code>1</code></td>
            <td><p>The end user of the device initiated the shutdown.</p>
<p>DO NOT USE for any code path not directly related to an end user explicit shutdown action.
Use DEVELOPER_REQUEST below instead.</p>
</td>
        </tr>
        <tr id="ShutdownReason.USER_REQUEST_DEVICE_STUCK">
<td><h3 id="ShutdownReason.USER_REQUEST_DEVICE_STUCK" class="add-link hide-from-toc">USER_REQUEST_DEVICE_STUCK</h3></td>
            <td><code>16</code></td>
            <td><p>The end user of the device initiated the shutdown because the device was stuck.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="ShutdownReason.DEVELOPER_REQUEST">
<td><h3 id="ShutdownReason.DEVELOPER_REQUEST" class="add-link hide-from-toc">DEVELOPER_REQUEST</h3></td>
            <td><code>2</code></td>
            <td><p>The developer initiated the shutdown, typically via a shell command or similar interface,
including within an automated test.</p>
</td>
        </tr>
        <tr id="ShutdownReason.SYSTEM_UPDATE">
<td><h3 id="ShutdownReason.SYSTEM_UPDATE" class="add-link hide-from-toc">SYSTEM_UPDATE</h3></td>
            <td><code>3</code></td>
            <td><p>A new system update has been downloaded.</p>
</td>
        </tr>
        <tr id="ShutdownReason.RETRY_SYSTEM_UPDATE">
<td><h3 id="ShutdownReason.RETRY_SYSTEM_UPDATE" class="add-link hide-from-toc">RETRY_SYSTEM_UPDATE</h3></td>
            <td><code>4</code></td>
            <td><p>Applying the system update has failed.</p>
</td>
        </tr>
        <tr id="ShutdownReason.HIGH_TEMPERATURE">
<td><h3 id="ShutdownReason.HIGH_TEMPERATURE" class="add-link hide-from-toc">HIGH_TEMPERATURE</h3></td>
            <td><code>5</code></td>
            <td><p>The device has crossed the high temperature threshold.</p>
</td>
        </tr>
        <tr id="ShutdownReason.FACTORY_DATA_RESET">
<td><h3 id="ShutdownReason.FACTORY_DATA_RESET" class="add-link hide-from-toc">FACTORY_DATA_RESET</h3></td>
            <td><code>6</code></td>
            <td><p>The device is about to perform an FDR.</p>
</td>
        </tr>
        <tr id="ShutdownReason.SESSION_FAILURE">
<td><h3 id="ShutdownReason.SESSION_FAILURE" class="add-link hide-from-toc">SESSION_FAILURE</h3></td>
            <td><code>7</code></td>
            <td><p>Sessionmgr has failed.</p>
</td>
        </tr>
        <tr id="ShutdownReason.CRITICAL_COMPONENT_FAILURE">
<td><h3 id="ShutdownReason.CRITICAL_COMPONENT_FAILURE" class="add-link hide-from-toc">CRITICAL_COMPONENT_FAILURE</h3></td>
            <td><code>8</code></td>
            <td><p>A critical system component has failed.</p>
</td>
        </tr>
        <tr id="ShutdownReason.ZBI_SWAP">
<td><h3 id="ShutdownReason.ZBI_SWAP" class="add-link hide-from-toc">ZBI_SWAP</h3></td>
            <td><code>9</code></td>
            <td><p>A boot partition change was effected.</p>
</td>
        </tr>
        <tr id="ShutdownReason.OUT_OF_MEMORY">
<td><h3 id="ShutdownReason.OUT_OF_MEMORY" class="add-link hide-from-toc">OUT_OF_MEMORY</h3></td>
            <td><code>10</code></td>
            <td><p>The system hit a critical low threshold of available memory.</p>
</td>
        </tr>
        <tr id="ShutdownReason.NETSTACK_MIGRATION">
<td><h3 id="ShutdownReason.NETSTACK_MIGRATION" class="add-link hide-from-toc">NETSTACK_MIGRATION</h3></td>
            <td><code>11</code></td>
            <td><p>The Netstack component is changing versions.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 33</span></div>
</td>
        </tr>
        <tr id="ShutdownReason.ANDROID_UNEXPECTED_REASON">
<td><h3 id="ShutdownReason.ANDROID_UNEXPECTED_REASON" class="add-link hide-from-toc">ANDROID_UNEXPECTED_REASON</h3></td>
            <td><code>12</code></td>
            <td><p>An Android-initiated shutdown reason that Starnix doesn't recognize.</p>
</td>
        </tr>
        <tr id="ShutdownReason.STARNIX_CONTAINER_NO_REASON">
<td><h3 id="ShutdownReason.STARNIX_CONTAINER_NO_REASON" class="add-link hide-from-toc">STARNIX_CONTAINER_NO_REASON</h3></td>
            <td><code>15</code></td>
            <td><p>A Starnix container initiated the shutdown but Starnix doesn't know why.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 30</span></div>
</td>
        </tr>
        <tr id="ShutdownReason.ANDROID_RESCUE_PARTY">
<td><h3 id="ShutdownReason.ANDROID_RESCUE_PARTY" class="add-link hide-from-toc">ANDROID_RESCUE_PARTY</h3></td>
            <td><code>13</code></td>
            <td><p>Android called for the "RescueParty".</p>
</td>
        </tr>
        <tr id="ShutdownReason.ANDROID_CRITICAL_PROCESS_FAILURE">
<td><h3 id="ShutdownReason.ANDROID_CRITICAL_PROCESS_FAILURE" class="add-link hide-from-toc">ANDROID_CRITICAL_PROCESS_FAILURE</h3></td>
            <td><code>14</code></td>
            <td><p>A critical Android process failed.</p>
</td>
        </tr>
        <tr id="ShutdownReason.BATTERY_DRAINED">
<td><h3 id="ShutdownReason.BATTERY_DRAINED" class="add-link hide-from-toc">BATTERY_DRAINED</h3></td>
            <td><code>17</code></td>
            <td><p>The device battery is drained.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="ShutdownReason.SUSPENSION_FAILURE">
<td><h3 id="ShutdownReason.SUSPENSION_FAILURE" class="add-link hide-from-toc">SUSPENSION_FAILURE</h3></td>
            <td><code>18</code></td>
            <td><p>The system failed to suspend or resume within the expected time.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="ShutdownReason.CRITICAL_DRIVER_FAILURE">
<td><h3 id="ShutdownReason.CRITICAL_DRIVER_FAILURE" class="add-link hide-from-toc">CRITICAL_DRIVER_FAILURE</h3></td>
            <td><code>19</code></td>
            <td><p>A critical driver has failed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="ShutdownReason.POWER_LEVEL_TRANSITION_STUCK">
<td><h3 id="ShutdownReason.POWER_LEVEL_TRANSITION_STUCK" class="add-link hide-from-toc">POWER_LEVEL_TRANSITION_STUCK</h3></td>
            <td><code>20</code></td>
            <td><p>The system failed to transition between power levels within the expected time.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>


## **TABLES**

### RebootOptions  {#RebootOptions data-text="RebootOptions"}


*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=134)*
<p>The options specified when a reboot is requested.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 29</span> <span class="fidl-attribute fidl-version">Added: 26</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RebootOptions.reasons">
<td><h3 id="RebootOptions.reasons" class="add-link hide-from-toc">1</h3></td>
            <td><code>reasons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RebootReason2'>RebootReason2</a>&gt;:100</code>
            </td>
            <td><p>The set of reboot reasons that are responsible for this reboot request.</p>
</td>
        </tr>
</table>

### ShutdownOptions  {#ShutdownOptions data-text="ShutdownOptions"}


*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=152)*
<p>The options specified when a shutdown is requested.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ShutdownOptions.action">
<td><h3 id="ShutdownOptions.action" class="add-link hide-from-toc">1</h3></td>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#ShutdownAction'>ShutdownAction</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ShutdownOptions.reasons">
<td><h3 id="ShutdownOptions.reasons" class="add-link hide-from-toc">2</h3></td>
            <td><code>reasons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ShutdownReason'>ShutdownReason</a>&gt;:100</code>
            </td>
            <td><p>The set of shutdown reasons that are responsible for this shutdown request.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Admin_Mexec_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Admin_Mexec_Result data-text="Admin_Mexec_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=109)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Admin_Mexec_Result.response">
<td><h3 id="Admin_Mexec_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Admin_Mexec_Response'>Admin_Mexec_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Admin_Mexec_Result.err">
<td><h3 id="Admin_Mexec_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Admin_PerformReboot_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Admin_PerformReboot_Result data-text="Admin_PerformReboot_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=70)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Admin_PerformReboot_Result.response">
<td><h3 id="Admin_PerformReboot_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Admin_PerformReboot_Response'>Admin_PerformReboot_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Admin_PerformReboot_Result.err">
<td><h3 id="Admin_PerformReboot_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Admin_PowerFullyOn_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Admin_PowerFullyOn_Result data-text="Admin_PowerFullyOn_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=42)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Admin_PowerFullyOn_Result.response">
<td><h3 id="Admin_PowerFullyOn_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Admin_PowerFullyOn_Response'>Admin_PowerFullyOn_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Admin_PowerFullyOn_Result.err">
<td><h3 id="Admin_PowerFullyOn_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Admin_Poweroff_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Admin_Poweroff_Result data-text="Admin_Poweroff_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=96)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Admin_Poweroff_Result.response">
<td><h3 id="Admin_Poweroff_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Admin_Poweroff_Response'>Admin_Poweroff_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Admin_Poweroff_Result.err">
<td><h3 id="Admin_Poweroff_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Admin_RebootToBootloader_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Admin_RebootToBootloader_Result data-text="Admin_RebootToBootloader_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=79)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Admin_RebootToBootloader_Result.response">
<td><h3 id="Admin_RebootToBootloader_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Admin_RebootToBootloader_Response'>Admin_RebootToBootloader_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Admin_RebootToBootloader_Result.err">
<td><h3 id="Admin_RebootToBootloader_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Admin_RebootToRecovery_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Admin_RebootToRecovery_Result data-text="Admin_RebootToRecovery_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=88)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Admin_RebootToRecovery_Result.response">
<td><h3 id="Admin_RebootToRecovery_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Admin_RebootToRecovery_Response'>Admin_RebootToRecovery_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Admin_RebootToRecovery_Result.err">
<td><h3 id="Admin_RebootToRecovery_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Admin_Shutdown_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Admin_Shutdown_Result data-text="Admin_Shutdown_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=54)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Admin_Shutdown_Result.response">
<td><h3 id="Admin_Shutdown_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Admin_Shutdown_Response'>Admin_Shutdown_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Admin_Shutdown_Result.err">
<td><h3 id="Admin_Shutdown_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Admin_SuspendToRam_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Admin_SuspendToRam_Result data-text="Admin_SuspendToRam_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=119)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Admin_SuspendToRam_Result.response">
<td><h3 id="Admin_SuspendToRam_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Admin_SuspendToRam_Response'>Admin_SuspendToRam_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Admin_SuspendToRam_Result.err">
<td><h3 id="Admin_SuspendToRam_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ShutdownWatcherRegister_RegisterTerminalStateWatcher_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ShutdownWatcherRegister_RegisterTerminalStateWatcher_Result data-text="ShutdownWatcherRegister_RegisterTerminalStateWatcher_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=239)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ShutdownWatcherRegister_RegisterTerminalStateWatcher_Result.response">
<td><h3 id="ShutdownWatcherRegister_RegisterTerminalStateWatcher_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ShutdownWatcherRegister_RegisterTerminalStateWatcher_Response'>ShutdownWatcherRegister_RegisterTerminalStateWatcher_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ShutdownWatcherRegister_RegisterTerminalStateWatcher_Result.framework_err">
<td><h3 id="ShutdownWatcherRegister_RegisterTerminalStateWatcher_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ShutdownWatcherRegister_RegisterWatcher_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ShutdownWatcherRegister_RegisterWatcher_Result data-text="ShutdownWatcherRegister_RegisterWatcher_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=215)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ShutdownWatcherRegister_RegisterWatcher_Result.response">
<td><h3 id="ShutdownWatcherRegister_RegisterWatcher_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ShutdownWatcherRegister_RegisterWatcher_Response'>ShutdownWatcherRegister_RegisterWatcher_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ShutdownWatcherRegister_RegisterWatcher_Result.framework_err">
<td><h3 id="ShutdownWatcherRegister_RegisterWatcher_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ShutdownWatcher_OnShutdown_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ShutdownWatcher_OnShutdown_Result data-text="ShutdownWatcher_OnShutdown_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=263)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ShutdownWatcher_OnShutdown_Result.response">
<td><h3 id="ShutdownWatcher_OnShutdown_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ShutdownWatcher_OnShutdown_Response'>ShutdownWatcher_OnShutdown_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ShutdownWatcher_OnShutdown_Result.framework_err">
<td><h3 id="ShutdownWatcher_OnShutdown_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### TerminalStateWatcher_OnTerminalStateTransitionStarted_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TerminalStateWatcher_OnTerminalStateTransitionStarted_Result data-text="TerminalStateWatcher_OnTerminalStateTransitionStarted_Result"}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=273)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TerminalStateWatcher_OnTerminalStateTransitionStarted_Result.response">
<td><h3 id="TerminalStateWatcher_OnTerminalStateTransitionStarted_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TerminalStateWatcher_OnTerminalStateTransitionStarted_Response'>TerminalStateWatcher_OnTerminalStateTransitionStarted_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TerminalStateWatcher_OnTerminalStateTransitionStarted_Result.framework_err">
<td><h3 id="TerminalStateWatcher_OnTerminalStateTransitionStarted_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_REBOOT_REASONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=125">MAX_REBOOT_REASONS</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The maximum number of reboot reasons that can be attributed to a single
reboot request.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 29</span> <span class="fidl-attribute fidl-version">Added: 26</span></div>
</td>
        </tr>
        <tr id="MAX_REBOOT_WATCHER_RESPONSE_TIME_SECONDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=12">MAX_REBOOT_WATCHER_RESPONSE_TIME_SECONDS</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maxium number of seconds the server will wait for responses from all RebootMethodsWatchers
before changing the system power state.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 29</span></div>
</td>
        </tr>
        <tr id="MAX_SHUTDOWN_REASONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=130">MAX_SHUTDOWN_REASONS</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The maximum number of shutdown reasons that can be attributed to a single
shutdown request.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="MAX_SHUTDOWN_WATCHER_RESPONSE_TIME_SECONDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=17">MAX_SHUTDOWN_WATCHER_RESPONSE_TIME_SECONDS</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of seconds the server will wait for responses from all ShutdownWatchers
before changing the system power state.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="MAX_TERMINAL_STATE_WATCHER_RESPONSE_TIME_SECONDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl;l=22">MAX_TERMINAL_STATE_WATCHER_RESPONSE_TIME_SECONDS</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of seconds the server will wait for responses from all TerminalStateWatchers
before changing the system power state.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
