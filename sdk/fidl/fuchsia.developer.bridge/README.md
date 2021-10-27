<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.developer.bridge

<p>A simple mDNS service for the daemon. Includes an API for subscribing to
events, as well as inspecting cached info.</p>
<p>Some more context on how targets are cached: when receiving an mDNS packet,
there is an additional record section that contains the nodename of the
target, its TTL (in seconds), and some additional metadata.</p>
<p>This library also covers the FFX tracing service, which is for running trace
readouts on a Fuchsia target. For more information/usage examples, see the
FFX trace plugin.</p>


## **PROTOCOLS**

## Daemon {#Daemon}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=45)*



### AddTarget {#Daemon.AddTarget}

<p>Manually add a target that cannot be discovered via MDNS.</p>
<p><b>DEPRECATED </b>- Use target collection service. See &#x60;target add&#x60; plugin.</p>

#### Request {#Daemon.AddTarget_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='#TargetAddrInfo'>TargetAddrInfo</a></code>
            </td>
        </tr></table>


#### Response {#Daemon.AddTarget_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_AddTarget_Result'>Daemon_AddTarget_Result</a></code>
            </td>
        </tr></table>

### ConnectToService {#Daemon.ConnectToService}

<p>Connects to a deamon service.</p>
<p>Takes a service name under which the channel will be connected (the
caller is intended to know the type of the channel a priori).</p>
<p>Developers are not intended to use this directly. Instead this should
be invoked automatically through the FFX plugin/service framework.</p>
<p>Again for emphasis: if you are a developer and you are invoking this
function directly, you should reconsider your actions.</p>


#### Request {#Daemon.ConnectToService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>server_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Daemon.ConnectToService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_ConnectToService_Result'>Daemon_ConnectToService_Result</a></code>
            </td>
        </tr></table>

### Crash {#Daemon.Crash}

<p>Crashes the daemon. Primarily used for testing.</p>


#### Request {#Daemon.Crash_Request}
&lt;EMPTY&gt;


#### Response {#Daemon.Crash_Response}
&lt;EMPTY&gt;

### EchoString {#Daemon.EchoString}

<p>Returns the input.</p>


#### Request {#Daemon.EchoString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>


#### Response {#Daemon.EchoString_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>

### GetFastboot {#Daemon.GetFastboot}

<p>Gets a fastboot proxy for the given target.
The target param expects an exact match with a target's
nodename.</p>
<p>If the target nodename is not included, this will return the fastboot
control instance for the target iff there is only one target in the
cache, else will return an error. If there are no targets in the cache,
will wait until the client chooses to time out.</p>
<p><b>DEPRECATED </b>- Use target_collection_service -&gt; open_target -&gt; open_fastboot instead</p>

#### Request {#Daemon.GetFastboot_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target</code></td>
            <td>
                <code>string[255]?</code>
            </td>
        </tr><tr>
            <td><code>fastboot</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Fastboot'>Fastboot</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Daemon.GetFastboot_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetFastboot_Result'>Daemon_GetFastboot_Result</a></code>
            </td>
        </tr></table>

### GetHash {#Daemon.GetHash}



#### Request {#Daemon.GetHash_Request}
&lt;EMPTY&gt;


#### Response {#Daemon.GetHash_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>

### GetRemoteControl {#Daemon.GetRemoteControl}

<p>Gets a remote control proxy for the given target.
The target param expects an exact match with a target's
nodename.</p>
<p>If the target nodename is not included, this will return the remote
control instance for the target iff there is only one target in the
cache, else will return an error. If there are no targets in the cache,
will wait until the client chooses to time out.</p>
<p><b>DEPRECATED </b>- Use target_collection_service -&gt; open_target -&gt; open_remote_control instead</p>

#### Request {#Daemon.GetRemoteControl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target</code></td>
            <td>
                <code>string[255]?</code>
            </td>
        </tr><tr>
            <td><code>remote</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#RemoteControl'>RemoteControl</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Daemon.GetRemoteControl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetRemoteControl_Result'>Daemon_GetRemoteControl_Result</a></code>
            </td>
        </tr></table>

### GetSshAddress {#Daemon.GetSshAddress}

<p>Attempts to get the SSH address for a given target.</p>
<p>Waits for:
1.) A target of the given nodename to appear (if it hasn't already).
2.) For the target to have an SSH-friendly address.</p>
<p>Returns:</p>
<ul>
<li>First address found for the target that satisfies step 2.</li>
</ul>
<p>Errors:</p>
<ul>
<li>Timeout error if steps 1 and 2 don't happen in time.</li>
<li>Cache error if a target has appeared but suddenly disappears before
running the function to completion.</li>
</ul>
<p><b>DEPRECATED </b>- Use target collection service. See get-ssh-address plugin.</p>

#### Request {#Daemon.GetSshAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target</code></td>
            <td>
                <code>string[255]?</code>
            </td>
        </tr><tr>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>


#### Response {#Daemon.GetSshAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetSshAddress_Result'>Daemon_GetSshAddress_Result</a></code>
            </td>
        </tr></table>

### GetTarget {#Daemon.GetTarget}

<p>Gets a target proxy for the given target.
The target param expects an exact match with a target's
nodename.</p>
<p>If the target nodename is not included, this will return the target
control instance for the target iff there is only one target in the
cache, else will return an error. If there are no targets in the cache,
will wait until the client chooses to time out.</p>


#### Request {#Daemon.GetTarget_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target</code></td>
            <td>
                <code>string[255]?</code>
            </td>
        </tr><tr>
            <td><code>target_controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#TargetControl'>TargetControl</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Daemon.GetTarget_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetTarget_Result'>Daemon_GetTarget_Result</a></code>
            </td>
        </tr></table>

### GetVersionInfo {#Daemon.GetVersionInfo}



#### Request {#Daemon.GetVersionInfo_Request}
&lt;EMPTY&gt;


#### Response {#Daemon.GetVersionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#VersionInfo'>VersionInfo</a></code>
            </td>
        </tr></table>

### Hang {#Daemon.Hang}

<p>Hang the daemon. Primarily used for testing.</p>


#### Request {#Daemon.Hang_Request}
&lt;EMPTY&gt;


#### Response {#Daemon.Hang_Response}
&lt;EMPTY&gt;

### ListTargets {#Daemon.ListTargets}

<p>Lists targets by nodename.
TODO(fxbug.dev/52798): Use an iterator instead of a limited vector.</p>
<p><b>DEPRECATED </b>- Use target collection service. See &#x60;target list&#x60; plugin.</p>

#### Request {#Daemon.ListTargets_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response {#Daemon.ListTargets_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Target'>Target</a>&gt;[512]</code>
            </td>
        </tr></table>

### Quit {#Daemon.Quit}

<p>Make the daemon exit.</p>


#### Request {#Daemon.Quit_Request}
&lt;EMPTY&gt;


#### Response {#Daemon.Quit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### RemoveTarget {#Daemon.RemoveTarget}

<p>Manually remove a target from the target list.</p>
<p>If target_id doesn't match a device name, the daemon will try to interpret it as an IP.</p>
<p><b>DEPRECATED </b>- Use target collection service. See &#x60;target remove&#x60; plugin.</p>

#### Request {#Daemon.RemoveTarget_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_id</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response {#Daemon.RemoveTarget_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_RemoveTarget_Result'>Daemon_RemoveTarget_Result</a></code>
            </td>
        </tr></table>

### StreamDiagnostics {#Daemon.StreamDiagnostics}

<p>Creates an iterator over diagnostics data. At present, this means cached log data.</p>
<p>Note that there is some duplication in this API and the StreamDiagnostics API in RCS.
This is because the surface for the daemon API needs to be slightly different:</p>
<ol>
<li>It needs to accomodate specifying a target.</li>
<li>The error surface is accordingly slightly different.</li>
<li>The parameters surface is currently different (SNAPSHOT_RECENT_THEN_SUBSCRIBE has no meaning
in the diagnostics bridge) and have different evolution paths - for example, the daemon may
eventually support multi-target log streaming.</li>
</ol>
<p>If the target field is a nodename or log session identifier (e.g. &quot;ffx_daemon&quot;),
then cached logs will be returned for that target even if the target is
currently offline.</p>


#### Request {#Daemon.StreamDiagnostics_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target</code></td>
            <td>
                <code>string[255]?</code>
            </td>
        </tr><tr>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#DaemonDiagnosticsStreamParameters'>DaemonDiagnosticsStreamParameters</a></code>
            </td>
        </tr><tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#ArchiveIterator'>ArchiveIterator</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Daemon.StreamDiagnostics_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_StreamDiagnostics_Result'>Daemon_StreamDiagnostics_Result</a></code>
            </td>
        </tr></table>

## Echo {#Echo}
*Defined in [fuchsia.developer.bridge/echo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/echo.fidl;l=7)*



### EchoString {#Echo.EchoString}

<p>Returns the input.</p>


#### Request {#Echo.EchoString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response {#Echo.EchoString_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>

## Fastboot {#Fastboot}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=57)*



### ContinueBoot {#Fastboot.ContinueBoot}



#### Request {#Fastboot.ContinueBoot_Request}
&lt;EMPTY&gt;


#### Response {#Fastboot.ContinueBoot_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_ContinueBoot_Result'>Fastboot_ContinueBoot_Result</a></code>
            </td>
        </tr></table>

### Erase {#Fastboot.Erase}



#### Request {#Fastboot.Erase_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>partition_name</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response {#Fastboot.Erase_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Erase_Result'>Fastboot_Erase_Result</a></code>
            </td>
        </tr></table>

### Flash {#Fastboot.Flash}



#### Request {#Fastboot.Flash_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>partition_name</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>path</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr><tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#UploadProgressListener'>UploadProgressListener</a></code>
            </td>
        </tr></table>


#### Response {#Fastboot.Flash_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Flash_Result'>Fastboot_Flash_Result</a></code>
            </td>
        </tr></table>

### GetAllVars {#Fastboot.GetAllVars}



#### Request {#Fastboot.GetAllVars_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#VariableListener'>VariableListener</a></code>
            </td>
        </tr></table>


#### Response {#Fastboot.GetAllVars_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_GetAllVars_Result'>Fastboot_GetAllVars_Result</a></code>
            </td>
        </tr></table>

### GetStaged {#Fastboot.GetStaged}



#### Request {#Fastboot.GetStaged_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>


#### Response {#Fastboot.GetStaged_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_GetStaged_Result'>Fastboot_GetStaged_Result</a></code>
            </td>
        </tr></table>

### GetVar {#Fastboot.GetVar}



#### Request {#Fastboot.GetVar_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response {#Fastboot.GetVar_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_GetVar_Result'>Fastboot_GetVar_Result</a></code>
            </td>
        </tr></table>

### Oem {#Fastboot.Oem}



#### Request {#Fastboot.Oem_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>command</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response {#Fastboot.Oem_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Oem_Result'>Fastboot_Oem_Result</a></code>
            </td>
        </tr></table>

### Prepare {#Fastboot.Prepare}



#### Request {#Fastboot.Prepare_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#RebootListener'>RebootListener</a></code>
            </td>
        </tr></table>


#### Response {#Fastboot.Prepare_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Prepare_Result'>Fastboot_Prepare_Result</a></code>
            </td>
        </tr></table>

### Reboot {#Fastboot.Reboot}



#### Request {#Fastboot.Reboot_Request}
&lt;EMPTY&gt;


#### Response {#Fastboot.Reboot_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Reboot_Result'>Fastboot_Reboot_Result</a></code>
            </td>
        </tr></table>

### RebootBootloader {#Fastboot.RebootBootloader}



#### Request {#Fastboot.RebootBootloader_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#RebootListener'>RebootListener</a></code>
            </td>
        </tr></table>


#### Response {#Fastboot.RebootBootloader_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_RebootBootloader_Result'>Fastboot_RebootBootloader_Result</a></code>
            </td>
        </tr></table>

### SetActive {#Fastboot.SetActive}



#### Request {#Fastboot.SetActive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>slot</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response {#Fastboot.SetActive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_SetActive_Result'>Fastboot_SetActive_Result</a></code>
            </td>
        </tr></table>

### Stage {#Fastboot.Stage}



#### Request {#Fastboot.Stage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr><tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#UploadProgressListener'>UploadProgressListener</a></code>
            </td>
        </tr></table>


#### Response {#Fastboot.Stage_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Stage_Result'>Fastboot_Stage_Result</a></code>
            </td>
        </tr></table>

## FastbootTargetStream {#FastbootTargetStream}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=103)*



### GetNext {#FastbootTargetStream.GetNext}

<p>Gets the next target from the protocol. Intended to be used as a hanging get
on the client side.</p>


#### Request {#FastbootTargetStream.GetNext_Request}
&lt;EMPTY&gt;


#### Response {#FastbootTargetStream.GetNext_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#FastbootTarget'>FastbootTarget</a></code>
            </td>
        </tr></table>

## Mdns {#Mdns}
*Defined in [fuchsia.developer.bridge/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/mdns.fidl;l=30)*



### GetNextEvent {#Mdns.GetNextEvent}

<p>Gets the next event from the protocol. There is only ever meant to be
one event ready at a time on the service side, so it is important that
the client call this frequently.</p>


#### Request {#Mdns.GetNextEvent_Request}
&lt;EMPTY&gt;


#### Response {#Mdns.GetNextEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#MdnsEventType'>MdnsEventType</a>?</code>
            </td>
        </tr></table>

### GetTargets {#Mdns.GetTargets}

<p>Gets full cache of targets. It is advised to call this before
<code>GetNextEvent()</code>.</p>


#### Request {#Mdns.GetTargets_Request}
&lt;EMPTY&gt;


#### Response {#Mdns.GetTargets_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>targets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Target'>Target</a>&gt;[512]</code>
            </td>
        </tr></table>

## PackageEntryIterator {#PackageEntryIterator}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=100)*



### Next {#PackageEntryIterator.Next}



#### Request {#PackageEntryIterator.Next_Request}
&lt;EMPTY&gt;


#### Response {#PackageEntryIterator.Next_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PackageEntry'>PackageEntry</a>&gt;</code>
            </td>
        </tr></table>

## RebootListener {#RebootListener}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=42)*

<p>Callback event listener for when the device reboots to the
bootloader.</p>


### OnReboot {#RebootListener.OnReboot}



#### Request {#RebootListener.OnReboot_Request}
&lt;EMPTY&gt;



## RepositoryIterator {#RepositoryIterator}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=94)*



### Next {#RepositoryIterator.Next}



#### Request {#RepositoryIterator.Next_Request}
&lt;EMPTY&gt;


#### Response {#RepositoryIterator.Next_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>repos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RepositoryConfig'>RepositoryConfig</a>&gt;[512]</code>
            </td>
        </tr></table>

## RepositoryPackagesIterator {#RepositoryPackagesIterator}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=106)*



### Next {#RepositoryPackagesIterator.Next}



#### Request {#RepositoryPackagesIterator.Next_Request}
&lt;EMPTY&gt;


#### Response {#RepositoryPackagesIterator.Next_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>packages</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RepositoryPackage'>RepositoryPackage</a>&gt;</code>
            </td>
        </tr></table>

## RepositoryRegistry {#RepositoryRegistry}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=32)*



### AddRepository {#RepositoryRegistry.AddRepository}

<p>Add a repository named <code>name</code> that has the following [RepositorySpec].</p>


#### Request {#RepositoryRegistry.AddRepository_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>repository</code></td>
            <td>
                <code><a class='link' href='#RepositorySpec'>RepositorySpec</a></code>
            </td>
        </tr></table>


#### Response {#RepositoryRegistry.AddRepository_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_AddRepository_Result'>RepositoryRegistry_AddRepository_Result</a></code>
            </td>
        </tr></table>

### DeregisterTarget {#RepositoryRegistry.DeregisterTarget}

<p>Deregisters a repository from a target.</p>
<p><code>repo_name</code>: The configured name of the repository.
<code>target_identifier</code>: The target from which to deregister this repository.</p>


#### Request {#RepositoryRegistry.DeregisterTarget_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>repository_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>target_identifier</code></td>
            <td>
                <code>string[255]?</code>
            </td>
        </tr></table>


#### Response {#RepositoryRegistry.DeregisterTarget_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_DeregisterTarget_Result'>RepositoryRegistry_DeregisterTarget_Result</a></code>
            </td>
        </tr></table>

### ListPackages {#RepositoryRegistry.ListPackages}

<p>List the packages in the repository named <code>name</code>.</p>


#### Request {#RepositoryRegistry.ListPackages_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RepositoryPackagesIterator'>RepositoryPackagesIterator</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>include_fields</code></td>
            <td>
                <code><a class='link' href='#ListFields'>ListFields</a></code>
            </td>
        </tr></table>


#### Response {#RepositoryRegistry.ListPackages_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_ListPackages_Result'>RepositoryRegistry_ListPackages_Result</a></code>
            </td>
        </tr></table>

### ListRegisteredTargets {#RepositoryRegistry.ListRegisteredTargets}

<p>Get a list associating repositories with the targets they have been registered to.</p>


#### Request {#RepositoryRegistry.ListRegisteredTargets_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RepositoryTargetsIterator'>RepositoryTargetsIterator</a>&gt;</code>
            </td>
        </tr></table>



### ListRepositories {#RepositoryRegistry.ListRepositories}



#### Request {#RepositoryRegistry.ListRepositories_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RepositoryIterator'>RepositoryIterator</a>&gt;</code>
            </td>
        </tr></table>



### RegisterTarget {#RepositoryRegistry.RegisterTarget}

<p>Registers a repository on a target.</p>
<p><code>target_info</code>: Metadata describing the repository registration.</p>


#### Request {#RepositoryRegistry.RegisterTarget_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_info</code></td>
            <td>
                <code><a class='link' href='#RepositoryTarget'>RepositoryTarget</a></code>
            </td>
        </tr></table>


#### Response {#RepositoryRegistry.RegisterTarget_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_RegisterTarget_Result'>RepositoryRegistry_RegisterTarget_Result</a></code>
            </td>
        </tr></table>

### RemoveRepository {#RepositoryRegistry.RemoveRepository}

<p>Returns true if the repository was removed, or false if there is no
repository named <code>name</code>.</p>


#### Request {#RepositoryRegistry.RemoveRepository_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response {#RepositoryRegistry.RemoveRepository_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>found</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### ShowPackage {#RepositoryRegistry.ShowPackage}

<p>List the components in the package named <code>package_name</code> from a repo named <code>repository_name</code> .</p>


#### Request {#RepositoryRegistry.ShowPackage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>repository_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>package_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#PackageEntryIterator'>PackageEntryIterator</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#RepositoryRegistry.ShowPackage_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_ShowPackage_Result'>RepositoryRegistry_ShowPackage_Result</a></code>
            </td>
        </tr></table>

## RepositoryTargetsIterator {#RepositoryTargetsIterator}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=112)*



### Next {#RepositoryTargetsIterator.Next}



#### Request {#RepositoryTargetsIterator.Next_Request}
&lt;EMPTY&gt;


#### Response {#RepositoryTargetsIterator.Next_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>registrations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RepositoryTarget'>RepositoryTarget</a>&gt;</code>
            </td>
        </tr></table>

## TargetCollection {#TargetCollection}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=122)*

<p>A protocol defining a collection of Fuchsia targets. This is used to inspect
and interact with fuchsia targets that the daemon has discovered.</p>


### AddTarget {#TargetCollection.AddTarget}

<p>Manually adds a target that cannot be discovered via mDNS.</p>


#### Request {#TargetCollection.AddTarget_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='#TargetAddrInfo'>TargetAddrInfo</a></code>
            </td>
        </tr></table>


#### Response {#TargetCollection.AddTarget_Response}
&lt;EMPTY&gt;

### ListTargets {#TargetCollection.ListTargets}



#### Request {#TargetCollection.ListTargets_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code>string[255]?</code>
            </td>
        </tr><tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#TargetCollectionIterator'>TargetCollectionIterator</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#TargetCollection.ListTargets_Response}
&lt;EMPTY&gt;

### OpenTarget {#TargetCollection.OpenTarget}

<p>Opens a target handle given the query matches exactly one
target. If a target does not yet exist in the cache that matches the
query, then this will hang until one is found. It is the caller's
responsibility to time out if this call takes too long.</p>


#### Request {#TargetCollection.OpenTarget_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code>string[255]?</code>
            </td>
        </tr><tr>
            <td><code>target_handle</code></td>
            <td>
                <code>request&lt;<a class='link' href='#TargetHandle'>TargetHandle</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#TargetCollection.OpenTarget_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetCollection_OpenTarget_Result'>TargetCollection_OpenTarget_Result</a></code>
            </td>
        </tr></table>

### RemoveTarget {#TargetCollection.RemoveTarget}

<p>Manually remove a target from the target list.</p>
<p>If the target_id doesn't match a device name, the daaemon will attempt
to interpret it as an IP.</p>


#### Request {#TargetCollection.RemoveTarget_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_id</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response {#TargetCollection.RemoveTarget_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>removed</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

## TargetCollectionIterator {#TargetCollectionIterator}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=105)*



### GetNext {#TargetCollectionIterator.GetNext}



#### Request {#TargetCollectionIterator.GetNext_Request}
&lt;EMPTY&gt;


#### Response {#TargetCollectionIterator.GetNext_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>entry</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Target'>Target</a>&gt;</code>
            </td>
        </tr></table>

## TargetControl {#TargetControl}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=98)*



### Reboot {#TargetControl.Reboot}

<p><b>DEPRECATED </b>- Please use target collection -&gt; target handle instead.</p>

#### Request {#TargetControl.Reboot_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#TargetRebootState'>TargetRebootState</a></code>
            </td>
        </tr></table>


#### Response {#TargetControl.Reboot_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetControl_Reboot_Result'>TargetControl_Reboot_Result</a></code>
            </td>
        </tr></table>

## TargetHandle {#TargetHandle}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=157)*

<p>This is a handle to a target received from the target collection.
Not to be confused with the <code>TargetControl</code> protocol. This is exclusively
for use with the target collection service.</p>


### GetSshAddress {#TargetHandle.GetSshAddress}

<p>Waits for an SSH address to become available on the target.</p>
<p>Returns:</p>
<ul>
<li>The first cached address viable for SSH. If there isn't one, will
wait until there is. It is the client's responsibility to handle
potential timeouts.</li>
</ul>


#### Request {#TargetHandle.GetSshAddress_Request}
&lt;EMPTY&gt;


#### Response {#TargetHandle.GetSshAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#TargetAddrInfo'>TargetAddrInfo</a></code>
            </td>
        </tr></table>

### OpenFastboot {#TargetHandle.OpenFastboot}

<p>Opens a Fastboot controller for a given target.</p>
<p>Returns:</p>
<ul>
<li>Nothing on success.</li>
</ul>


#### Request {#TargetHandle.OpenFastboot_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fastboot</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Fastboot'>Fastboot</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#TargetHandle.OpenFastboot_Response}
&lt;EMPTY&gt;

### OpenRemoteControl {#TargetHandle.OpenRemoteControl}

<p>Opens a connection to the RemoteControlService for a given
target. If the target is not in a state that allows opening up the
remote control, will wait until it is. It is the client's responsibilty
to handle potential timeouts here otherwise it will wait indefinitely.</p>
<p>Returns:</p>
<ul>
<li>Nothing on success.</li>
</ul>


#### Request {#TargetHandle.OpenRemoteControl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>remote_control</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#RemoteControl'>RemoteControl</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#TargetHandle.OpenRemoteControl_Response}
&lt;EMPTY&gt;

### Reboot {#TargetHandle.Reboot}

<p>Reboots the target to the desired state.</p>
<p>Returns:</p>
<ul>
<li>Empty struct on success.</li>
</ul>
<p>Errors:</p>
<ul>
<li>See [TargetRebootError] for failure states.</li>
</ul>


#### Request {#TargetHandle.Reboot_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#TargetRebootState'>TargetRebootState</a></code>
            </td>
        </tr></table>


#### Response {#TargetHandle.Reboot_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandle_Reboot_Result'>TargetHandle_Reboot_Result</a></code>
            </td>
        </tr></table>

## Tracing {#Tracing}
*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=49)*



### StartRecording {#Tracing.StartRecording}

<p>Starts a trace recording. If the target behind the query is already
running a trace, or some trace is actively writing to the output file,
this will return a [RecordingAlreadyStarted] error.</p>
<p>On success, returns the target on which the trace is running.</p>


#### Request {#Tracing.StartRecording_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_query</code></td>
            <td>
                <code>string[255]?</code>
            </td>
        </tr><tr>
            <td><code>output_file</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#TraceOptions'>TraceOptions</a></code>
            </td>
        </tr><tr>
            <td><code>target_config</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing.controller/'>fuchsia.tracing.controller</a>/<a class='link' href='../fuchsia.tracing.controller/#TraceConfig'>TraceConfig</a></code>
            </td>
        </tr></table>


#### Response {#Tracing.StartRecording_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Tracing_StartRecording_Result'>Tracing_StartRecording_Result</a></code>
            </td>
        </tr></table>

### StopRecording {#Tracing.StopRecording}

<p>Stops the trace recording, flushing the remaining contents to the output
file.</p>
<p>Returns:</p>
<ul>
<li>the resolved target for which the trace was running.</li>
</ul>


#### Request {#Tracing.StopRecording_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>output_file</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response {#Tracing.StopRecording_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Tracing_StopRecording_Result'>Tracing_StopRecording_Result</a></code>
            </td>
        </tr></table>

## Tunnel {#Tunnel}
*Defined in [fuchsia.developer.bridge/tunnel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tunnel.fidl;l=16)*



### ForwardPort {#Tunnel.ForwardPort}

<p>Forwards a TCP port on the host to the target address, from the target node.</p>


#### Request {#Tunnel.ForwardPort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>host_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr><tr>
            <td><code>target_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#Tunnel.ForwardPort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Tunnel_ForwardPort_Result'>Tunnel_ForwardPort_Result</a></code>
            </td>
        </tr></table>

### ReversePort {#Tunnel.ReversePort}

<p>Forwards a TCP port on the target to the host address, from the host.</p>


#### Request {#Tunnel.ReversePort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>host_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr><tr>
            <td><code>target_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#Tunnel.ReversePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Tunnel_ReversePort_Result'>Tunnel_ReversePort_Result</a></code>
            </td>
        </tr></table>

## UploadProgressListener {#UploadProgressListener}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=27)*

<p>Callback event listener for upload progress.</p>


### OnError {#UploadProgressListener.OnError}



#### Request {#UploadProgressListener.OnError_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### OnFinished {#UploadProgressListener.OnFinished}



#### Request {#UploadProgressListener.OnFinished_Request}
&lt;EMPTY&gt;



### OnProgress {#UploadProgressListener.OnProgress}



#### Request {#UploadProgressListener.OnProgress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bytes_written</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### OnStarted {#UploadProgressListener.OnStarted}



#### Request {#UploadProgressListener.OnStarted_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



## VariableListener {#VariableListener}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=48)*

<p>Callback event listener for listing all variables.</p>


### OnVariable {#VariableListener.OnVariable}



#### Request {#VariableListener.OnVariable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>





## **STRUCTS**

### Daemon_AddTarget_Response  {#Daemon_AddTarget_Response data-text="Daemon_AddTarget_Response"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=131)*




&lt;EMPTY&gt;

### Daemon_ConnectToService_Response  {#Daemon_ConnectToService_Response data-text="Daemon_ConnectToService_Response"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=193)*




&lt;EMPTY&gt;

### Daemon_GetFastboot_Response  {#Daemon_GetFastboot_Response data-text="Daemon_GetFastboot_Response"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=99)*




&lt;EMPTY&gt;

### Daemon_GetRemoteControl_Response  {#Daemon_GetRemoteControl_Response data-text="Daemon_GetRemoteControl_Response"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=85)*




&lt;EMPTY&gt;

### Daemon_GetSshAddress_Response  {#Daemon_GetSshAddress_Response data-text="Daemon_GetSshAddress_Response"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=118)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Daemon_GetSshAddress_Response.ip">
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='#TargetAddrInfo'>TargetAddrInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Daemon_GetTarget_Response  {#Daemon_GetTarget_Response data-text="Daemon_GetTarget_Response"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=178)*




&lt;EMPTY&gt;

### Daemon_RemoveTarget_Response  {#Daemon_RemoveTarget_Response data-text="Daemon_RemoveTarget_Response"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=139)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Daemon_RemoveTarget_Response.removed">
            <td><code>removed</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Daemon_StreamDiagnostics_Response  {#Daemon_StreamDiagnostics_Response data-text="Daemon_StreamDiagnostics_Response"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=165)*




&lt;EMPTY&gt;

### Fastboot_ContinueBoot_Response  {#Fastboot_ContinueBoot_Response data-text="Fastboot_ContinueBoot_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=81)*




&lt;EMPTY&gt;

### Fastboot_Erase_Response  {#Fastboot_Erase_Response data-text="Fastboot_Erase_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=76)*




&lt;EMPTY&gt;

### Fastboot_Flash_Response  {#Fastboot_Flash_Response data-text="Fastboot_Flash_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=73)*




&lt;EMPTY&gt;

### Fastboot_GetAllVars_Response  {#Fastboot_GetAllVars_Response data-text="Fastboot_GetAllVars_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=68)*




&lt;EMPTY&gt;

### Fastboot_GetStaged_Response  {#Fastboot_GetStaged_Response data-text="Fastboot_GetStaged_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=84)*




&lt;EMPTY&gt;

### Fastboot_GetVar_Response  {#Fastboot_GetVar_Response data-text="Fastboot_GetVar_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=63)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Fastboot_GetVar_Response.value">
            <td><code>value</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Fastboot_Oem_Response  {#Fastboot_Oem_Response data-text="Fastboot_Oem_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=94)*




&lt;EMPTY&gt;

### Fastboot_Prepare_Response  {#Fastboot_Prepare_Response data-text="Fastboot_Prepare_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=60)*




&lt;EMPTY&gt;

### Fastboot_RebootBootloader_Response  {#Fastboot_RebootBootloader_Response data-text="Fastboot_RebootBootloader_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=80)*




&lt;EMPTY&gt;

### Fastboot_Reboot_Response  {#Fastboot_Reboot_Response data-text="Fastboot_Reboot_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=77)*




&lt;EMPTY&gt;

### Fastboot_SetActive_Response  {#Fastboot_SetActive_Response data-text="Fastboot_SetActive_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=91)*




&lt;EMPTY&gt;

### Fastboot_Stage_Response  {#Fastboot_Stage_Response data-text="Fastboot_Stage_Response"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=88)*




&lt;EMPTY&gt;

### RepositoryConfig  {#RepositoryConfig data-text="RepositoryConfig"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=89)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RepositoryConfig.name">
            <td><code>name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RepositoryConfig.spec">
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#RepositorySpec'>RepositorySpec</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RepositoryRegistry_AddRepository_Response  {#RepositoryRegistry_AddRepository_Response data-text="RepositoryRegistry_AddRepository_Response"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=37)*




&lt;EMPTY&gt;

### RepositoryRegistry_DeregisterTarget_Response  {#RepositoryRegistry_DeregisterTarget_Response data-text="RepositoryRegistry_DeregisterTarget_Response"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=65)*




&lt;EMPTY&gt;

### RepositoryRegistry_ListPackages_Response  {#RepositoryRegistry_ListPackages_Response data-text="RepositoryRegistry_ListPackages_Response"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=74)*




&lt;EMPTY&gt;

### RepositoryRegistry_RegisterTarget_Response  {#RepositoryRegistry_RegisterTarget_Response data-text="RepositoryRegistry_RegisterTarget_Response"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=56)*




&lt;EMPTY&gt;

### RepositoryRegistry_ShowPackage_Response  {#RepositoryRegistry_ShowPackage_Response data-text="RepositoryRegistry_ShowPackage_Response"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=81)*




&lt;EMPTY&gt;

### TargetCollection_OpenTarget_Response  {#TargetCollection_OpenTarget_Response data-text="TargetCollection_OpenTarget_Response"}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=135)*




&lt;EMPTY&gt;

### TargetControl_Reboot_Response  {#TargetControl_Reboot_Response data-text="TargetControl_Reboot_Response"}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=102)*




&lt;EMPTY&gt;

### TargetHandle_Reboot_Response  {#TargetHandle_Reboot_Response data-text="TargetHandle_Reboot_Response"}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=196)*




&lt;EMPTY&gt;

### TargetIp  {#TargetIp data-text="TargetIp"}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=10)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetIp.ip">
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TargetIp.scope_id">
            <td><code>scope_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TargetIpPort  {#TargetIpPort data-text="TargetIpPort"}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=15)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetIpPort.ip">
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TargetIpPort.scope_id">
            <td><code>scope_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TargetIpPort.port">
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Tracing_StartRecording_Response  {#Tracing_StartRecording_Response data-text="Tracing_StartRecording_Response"}
*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=60)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Tracing_StartRecording_Response.target">
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Target'>Target</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Tracing_StopRecording_Response  {#Tracing_StopRecording_Response data-text="Tracing_StopRecording_Response"}
*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=71)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Tracing_StopRecording_Response.target">
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Target'>Target</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Tunnel_ForwardPort_Response  {#Tunnel_ForwardPort_Response data-text="Tunnel_ForwardPort_Response"}
*Defined in [fuchsia.developer.bridge/tunnel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tunnel.fidl;l=22)*




&lt;EMPTY&gt;

### Tunnel_ReversePort_Response  {#Tunnel_ReversePort_Response data-text="Tunnel_ReversePort_Response"}
*Defined in [fuchsia.developer.bridge/tunnel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tunnel.fidl;l=29)*




&lt;EMPTY&gt;



## **ENUMS**

### DaemonError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DaemonError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=11)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DaemonError.TARGET_CACHE_ERROR">
            <td><code>TARGET_CACHE_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="DaemonError.TARGET_STATE_ERROR">
            <td><code>TARGET_STATE_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="DaemonError.RCS_CONNECTION_ERROR">
            <td><code>RCS_CONNECTION_ERROR</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="DaemonError.TIMEOUT">
            <td><code>TIMEOUT</code></td>
            <td><code>4</code></td>
            <td><p>A generic timeout error.</p>

</td>
        </tr><tr id="DaemonError.TARGET_CACHE_EMPTY">
            <td><code>TARGET_CACHE_EMPTY</code></td>
            <td><code>5</code></td>
            <td><p>When querying for a target, the cache was empty.</p>

</td>
        </tr><tr id="DaemonError.TARGET_AMBIGUOUS">
            <td><code>TARGET_AMBIGUOUS</code></td>
            <td><code>6</code></td>
            <td><p>When querying for a target (specified or not), there were
too many matches to be clear on which target was the intent
of the query.</p>

</td>
        </tr><tr id="DaemonError.TARGET_NOT_FOUND">
            <td><code>TARGET_NOT_FOUND</code></td>
            <td><code>7</code></td>
            <td><p>When querying for a target, no matches were found.</p>

</td>
        </tr><tr id="DaemonError.TARGET_IN_FASTBOOT">
            <td><code>TARGET_IN_FASTBOOT</code></td>
            <td><code>8</code></td>
            <td><p>When attempting to connect to RCS on a Fastboot device.</p>

</td>
        </tr><tr id="DaemonError.NON_FASTBOOT_DEVICE">
            <td><code>NON_FASTBOOT_DEVICE</code></td>
            <td><code>9</code></td>
            <td><p>Fastboot device expected.</p>

</td>
        </tr><tr id="DaemonError.SERVICE_NOT_FOUND">
            <td><code>SERVICE_NOT_FOUND</code></td>
            <td><code>10</code></td>
            <td><p>When attempting to connect to a service that does not exist on the
daemon.</p>

</td>
        </tr><tr id="DaemonError.SERVICE_OPEN_ERROR">
            <td><code>SERVICE_OPEN_ERROR</code></td>
            <td><code>11</code></td>
            <td><p>An error was encountered when attempting to open a service stream.</p>

</td>
        </tr><tr id="DaemonError.BAD_SERVICE_REGISTER_STATE">
            <td><code>BAD_SERVICE_REGISTER_STATE</code></td>
            <td><code>12</code></td>
            <td><p>An error encountered when the daemon's service register is in a bad
state internally. This is primarily caused by trying to open a service
while the daaemon is actively shutting down, and should be extremely
rare.</p>

</td>
        </tr><tr id="DaemonError.TARGET_IN_ZEDBOOT">
            <td><code>TARGET_IN_ZEDBOOT</code></td>
            <td><code>13</code></td>
            <td><p>When attempting to connect to RCS on a Fastboot device.</p>

</td>
        </tr></table>

### DiagnosticsStreamError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DiagnosticsStreamError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/diagnostics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/diagnostics.fidl;l=13)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DiagnosticsStreamError.GENERIC_ERROR">
            <td><code>GENERIC_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="DiagnosticsStreamError.MISSING_PARAMETER">
            <td><code>MISSING_PARAMETER</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="DiagnosticsStreamError.TARGET_MATCH_FAILED">
            <td><code>TARGET_MATCH_FAILED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="DiagnosticsStreamError.NO_MATCHING_TARGETS">
            <td><code>NO_MATCHING_TARGETS</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="DiagnosticsStreamError.NO_STREAM_FOR_TARGET">
            <td><code>NO_STREAM_FOR_TARGET</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="DiagnosticsStreamError.NO_MATCHING_OFFLINE_TARGETS">
            <td><code>NO_MATCHING_OFFLINE_TARGETS</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr></table>

### FastbootError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FastbootError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=15)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FastbootError.PROTOCOL_ERROR">
            <td><code>PROTOCOL_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="FastbootError.COMMUNICATION_ERROR">
            <td><code>COMMUNICATION_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="FastbootError.REDISCOVERED_ERROR">
            <td><code>REDISCOVERED_ERROR</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="FastbootError.TARGET_ERROR">
            <td><code>TARGET_ERROR</code></td>
            <td><code>4</code></td>
            <td><p><b>DEPRECATED </b></p>
</td>
        </tr><tr id="FastbootError.NON_FASTBOOT_DEVICE">
            <td><code>NON_FASTBOOT_DEVICE</code></td>
            <td><code>5</code></td>
            <td><p><b>DEPRECATED </b></p>
</td>
        </tr><tr id="FastbootError.REBOOT_FAILED">
            <td><code>REBOOT_FAILED</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr></table>

### FastbootInterface [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FastbootInterface}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=49)*

<p>Interface fastboot is connected over.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FastbootInterface.USB">
            <td><code>USB</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="FastbootInterface.UDP">
            <td><code>UDP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="FastbootInterface.TCP">
            <td><code>TCP</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### OpenTargetError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#OpenTargetError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=111)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="OpenTargetError.QUERY_AMBIGUOUS">
            <td><code>QUERY_AMBIGUOUS</code></td>
            <td><code>1</code></td>
            <td><p>When querying for a target, an ambiguous query was received (one that
matched multiple targets).</p>

</td>
        </tr><tr id="OpenTargetError.TARGET_NOT_FOUND">
            <td><code>TARGET_NOT_FOUND</code></td>
            <td><code>2</code></td>
            <td><p>No targets were able to match the query after waiting.</p>

</td>
        </tr></table>

### RecordingError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RecordingError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=11)*

<p>This covers erorr from using the <code>Tracing</code> protocol below (specifically
trace recording errors).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RecordingError.TARGET_PROXY_OPEN">
            <td><code>TARGET_PROXY_OPEN</code></td>
            <td><code>0</code></td>
            <td><p>Error encountered when opening the proxy to the target.</p>

</td>
        </tr><tr id="RecordingError.RECORDING_START">
            <td><code>RECORDING_START</code></td>
            <td><code>1</code></td>
            <td><p>This is a general error when starting a trace.</p>

</td>
        </tr><tr id="RecordingError.RECORDING_ALREADY_STARTED">
            <td><code>RECORDING_ALREADY_STARTED</code></td>
            <td><code>2</code></td>
            <td><p>An error encountered if a trace recording has already been started
for a given Fuchsia target.</p>

</td>
        </tr><tr id="RecordingError.RECORDING_STOP">
            <td><code>RECORDING_STOP</code></td>
            <td><code>3</code></td>
            <td><p>An error encountered when attempting to stop a trace. This causes an
immediate termination of the client channel, so the user should not
attempt to run <code>StopRecording</code> again.</p>

</td>
        </tr><tr id="RecordingError.DUPLICATE_TRACE_FILE">
            <td><code>DUPLICATE_TRACE_FILE</code></td>
            <td><code>4</code></td>
            <td><p>Error for when a trace file is already being written to by the tracing
service.</p>

</td>
        </tr><tr id="RecordingError.NO_SUCH_TRACE_FILE">
            <td><code>NO_SUCH_TRACE_FILE</code></td>
            <td><code>5</code></td>
            <td><p>When attempting to stop a trace, there were no active traces found for
the given file.</p>

</td>
        </tr></table>

### RemoteControlState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RemoteControlState}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=42)*

<p>Current known state of the remote control</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RemoteControlState.UP">
            <td><code>UP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="RemoteControlState.DOWN">
            <td><code>DOWN</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="RemoteControlState.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### RepositoryError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RepositoryError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=172)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RepositoryError.MISSING_REPOSITORY_NAME">
            <td><code>MISSING_REPOSITORY_NAME</code></td>
            <td><code>1</code></td>
            <td><p>Repository &quot;name&quot; is missing in an API where it is required.</p>

</td>
        </tr><tr id="RepositoryError.NO_MATCHING_REPOSITORY">
            <td><code>NO_MATCHING_REPOSITORY</code></td>
            <td><code>2</code></td>
            <td><p>No repository matches the provided name.</p>

</td>
        </tr><tr id="RepositoryError.TARGET_COMMUNICATION_FAILURE">
            <td><code>TARGET_COMMUNICATION_FAILURE</code></td>
            <td><code>3</code></td>
            <td><p>There was an error communicating with the target. This may mean that
the target does not exist, is down or unreachable, or that there was an
error communicating with a proxy on target.
TODO(fxbug.dev/77904) make this more specific when we have more specific
errors from the underlying API.</p>

</td>
        </tr><tr id="RepositoryError.REPOSITORY_MANAGER_ERROR">
            <td><code>REPOSITORY_MANAGER_ERROR</code></td>
            <td><code>4</code></td>
            <td><p>There was an error from the fuchsia.pkg.RepositoryRegistry.</p>

</td>
        </tr><tr id="RepositoryError.REWRITE_ENGINE_ERROR">
            <td><code>REWRITE_ENGINE_ERROR</code></td>
            <td><code>5</code></td>
            <td><p>There was a error from fuchsia.pkg.rewrite.Engine.</p>

</td>
        </tr><tr id="RepositoryError.UNKNOWN_REPOSITORY_SPEC">
            <td><code>UNKNOWN_REPOSITORY_SPEC</code></td>
            <td><code>6</code></td>
            <td><p>Unknown repository spec type.</p>

</td>
        </tr><tr id="RepositoryError.MISSING_REPOSITORY_SPEC_FIELD">
            <td><code>MISSING_REPOSITORY_SPEC_FIELD</code></td>
            <td><code>7</code></td>
            <td><p>Repository spec is missing a required field.</p>

</td>
        </tr><tr id="RepositoryError.IO_ERROR">
            <td><code>IO_ERROR</code></td>
            <td><code>8</code></td>
            <td><p>Some unspecified error occurred during I/O.</p>

</td>
        </tr><tr id="RepositoryError.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>9</code></td>
            <td><p>Some unspecified internal error occurred.</p>

</td>
        </tr><tr id="RepositoryError.EXPIRED_REPOSITORY_METADATA">
            <td><code>EXPIRED_REPOSITORY_METADATA</code></td>
            <td><code>10</code></td>
            <td><p>Repository metadata is expired.</p>

</td>
        </tr><tr id="RepositoryError.NO_MATCHING_REGISTRATION">
            <td><code>NO_MATCHING_REGISTRATION</code></td>
            <td><code>11</code></td>
            <td><p>No repository registration matches the provided repository and target.</p>

</td>
        </tr></table>

### RepositoryStorageType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RepositoryStorageType}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=162)*

<p>Where the repository storage is written to.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RepositoryStorageType.EPHEMERAL">
            <td><code>EPHEMERAL</code></td>
            <td><code>1</code></td>
            <td><p>Ephemeral, or in-memory storage. This repository metadata will be lost
when the process or device is restarted. The default type.</p>

</td>
        </tr><tr id="RepositoryStorageType.PERSISTENT">
            <td><code>PERSISTENT</code></td>
            <td><code>2</code></td>
            <td><p>Persistent, where the repository metadata is written to mutable storage
and is available after a reboot.</p>

</td>
        </tr></table>

### StreamMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StreamMode}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/diagnostics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/diagnostics.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StreamMode.SNAPSHOT_ALL">
            <td><code>SNAPSHOT_ALL</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="StreamMode.SNAPSHOT_RECENT_THEN_SUBSCRIBE">
            <td><code>SNAPSHOT_RECENT_THEN_SUBSCRIBE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="StreamMode.SNAPSHOT_ALL_THEN_SUBSCRIBE">
            <td><code>SNAPSHOT_ALL_THEN_SUBSCRIBE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="StreamMode.SUBSCRIBE">
            <td><code>SUBSCRIBE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### TargetRebootError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TargetRebootError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=76)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TargetRebootError.FASTBOOT_TO_RECOVERY">
            <td><code>FASTBOOT_TO_RECOVERY</code></td>
            <td><code>1</code></td>
            <td><p>Cannot reboot from fastboot to recovery.</p>

</td>
        </tr><tr id="TargetRebootError.TARGET_COMMUNICATION">
            <td><code>TARGET_COMMUNICATION</code></td>
            <td><code>2</code></td>
            <td><p>There was an Overnet communication issue with the target.</p>

</td>
        </tr><tr id="TargetRebootError.FASTBOOT_COMMUNICATION">
            <td><code>FASTBOOT_COMMUNICATION</code></td>
            <td><code>3</code></td>
            <td><p>There was a Fastboot protocol communication issue with the
target.</p>

</td>
        </tr><tr id="TargetRebootError.NETSVC_ADDRESS_NOT_FOUND">
            <td><code>NETSVC_ADDRESS_NOT_FOUND</code></td>
            <td><code>4</code></td>
            <td><p>No netsvc address was found for the target when attempting
to reboot from Zedboot.</p>

</td>
        </tr><tr id="TargetRebootError.NETSVC_COMMUNICATION">
            <td><code>NETSVC_COMMUNICATION</code></td>
            <td><code>5</code></td>
            <td><p>Error when running a function through netsvc protocol.</p>

</td>
        </tr></table>

### TargetRebootState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TargetRebootState}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=91)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TargetRebootState.PRODUCT">
            <td><code>PRODUCT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="TargetRebootState.BOOTLOADER">
            <td><code>BOOTLOADER</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="TargetRebootState.RECOVERY">
            <td><code>RECOVERY</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### TargetState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TargetState}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=28)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TargetState.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="TargetState.DISCONNECTED">
            <td><code>DISCONNECTED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="TargetState.PRODUCT">
            <td><code>PRODUCT</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="TargetState.FASTBOOT">
            <td><code>FASTBOOT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="TargetState.ZEDBOOT">
            <td><code>ZEDBOOT</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>

### TargetType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TargetType}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=37)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TargetType.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### TunnelError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TunnelError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/tunnel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tunnel.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TunnelError.COULD_NOT_LISTEN">
            <td><code>COULD_NOT_LISTEN</code></td>
            <td><code>1</code></td>
            <td><p>Could not listen on the port from which we were attempting to forward.</p>

</td>
        </tr><tr id="TunnelError.TARGET_CONNECT_FAILED">
            <td><code>TARGET_CONNECT_FAILED</code></td>
            <td><code>2</code></td>
            <td><p>Could not connect to the target to establish a tunnel.</p>

</td>
        </tr></table>



## **TABLES**

### DaemonDiagnosticsStreamParameters  {#DaemonDiagnosticsStreamParameters data-text="DaemonDiagnosticsStreamParameters"}


*Defined in [fuchsia.developer.bridge/diagnostics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/diagnostics.fidl;l=33)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DaemonDiagnosticsStreamParameters.stream_mode">
            <td>1</td>
            <td><code>stream_mode</code></td>
            <td>
                <code><a class='link' href='#StreamMode'>StreamMode</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DaemonDiagnosticsStreamParameters.min_target_timestamp_nanos">
            <td>2</td>
            <td><code>min_target_timestamp_nanos</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr></table>

### FastbootTarget  {#FastbootTarget data-text="FastbootTarget"}


*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=97)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="FastbootTarget.serial">
            <td>1</td>
            <td><code>serial</code></td>
            <td>
                <code>string[252]</code>
            </td>
            <td><p>The fastboot serial number of the target.</p>

</td>
        </tr></table>

### FileSystemRepositorySpec  {#FileSystemRepositorySpec data-text="FileSystemRepositorySpec"}


*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=20)*

<p>[FileSystemRepositorySpec] describes a TUF repository found on the local filesystem.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="FileSystemRepositorySpec.path">
            <td>1</td>
            <td><code>path</code></td>
            <td>
                <code>string[4095]</code>
            </td>
            <td><p>File system path to the location of the repository.</p>

</td>
        </tr></table>

### MdnsBindEvent  {#MdnsBindEvent data-text="MdnsBindEvent"}


*Defined in [fuchsia.developer.bridge/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/mdns.fidl;l=7)*

<p>Contains information about the socket bound during mDNS setup.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="MdnsBindEvent.port">
            <td>1</td>
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
        </tr></table>

### PackageEntry  {#PackageEntry data-text="PackageEntry"}


*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=118)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="PackageEntry.path">
            <td>1</td>
            <td><code>path</code></td>
            <td>
                <code>string[4095]</code>
            </td>
            <td><p>Blob name</p>

</td>
        </tr><tr id="PackageEntry.hash">
            <td>2</td>
            <td><code>hash</code></td>
            <td>
                <code>string[4095]</code>
            </td>
            <td><p>Blob's merkle hash</p>

</td>
        </tr><tr id="PackageEntry.size">
            <td>3</td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size in bytes of this blob.</p>

</td>
        </tr><tr id="PackageEntry.modified">
            <td>4</td>
            <td><code>modified</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Last modification timestamp (seconds since UNIX epoch). May be null
depending on repository source.</p>

</td>
        </tr></table>

### PmRepositorySpec  {#PmRepositorySpec data-text="PmRepositorySpec"}


*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=26)*

<p>[PmRepositorySpec] describes a TUF repository created by pm found on the local filesystem.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="PmRepositorySpec.path">
            <td>1</td>
            <td><code>path</code></td>
            <td>
                <code>string[4095]</code>
            </td>
            <td><p>File system path to the location of the pm repository.</p>

</td>
        </tr></table>

### RepositoryPackage  {#RepositoryPackage data-text="RepositoryPackage"}


*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=134)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="RepositoryPackage.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string[2048]</code>
            </td>
            <td><p>Package name</p>

</td>
        </tr><tr id="RepositoryPackage.hash">
            <td>2</td>
            <td><code>hash</code></td>
            <td>
                <code>string[2048]</code>
            </td>
            <td><p>Package's merkle hash</p>

</td>
        </tr><tr id="RepositoryPackage.size">
            <td>3</td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size in bytes of all blobs in this package.</p>

</td>
        </tr><tr id="RepositoryPackage.modified">
            <td>4</td>
            <td><code>modified</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Last modification timestamp (seconds since UNIX epoch). May be null depending on repository
source.</p>

</td>
        </tr><tr id="RepositoryPackage.entries">
            <td>5</td>
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PackageEntry'>PackageEntry</a>&gt;</code>
            </td>
            <td><p>List of blobs in this package: currently, this is only components.</p>

</td>
        </tr></table>

### RepositoryTarget  {#RepositoryTarget data-text="RepositoryTarget"}


*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=148)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="RepositoryTarget.repo_name">
            <td>1</td>
            <td><code>repo_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td><p>The configured name of the repository</p>

</td>
        </tr><tr id="RepositoryTarget.target_identifier">
            <td>2</td>
            <td><code>target_identifier</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td><p>The target on which to configure this repository</p>

</td>
        </tr><tr id="RepositoryTarget.aliases">
            <td>3</td>
            <td><code>aliases</code></td>
            <td>
                <code>vector&lt;string&gt;[32]</code>
            </td>
            <td><p>An optional list of hostnames. A rewrite rule will be added
for each hostname in this list to resolve to this repository.</p>

</td>
        </tr><tr id="RepositoryTarget.storage_type">
            <td>4</td>
            <td><code>storage_type</code></td>
            <td>
                <code><a class='link' href='#RepositoryStorageType'>RepositoryStorageType</a></code>
            </td>
            <td><p>Controls how repository metadata is persisted across reboots. Optional, if absent presumed
to be EPHEMERAL.</p>

</td>
        </tr></table>

### Target  {#Target data-text="Target"}


*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=55)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Target.nodename">
            <td>1</td>
            <td><code>nodename</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="Target.addresses">
            <td>2</td>
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TargetAddrInfo'>TargetAddrInfo</a>&gt;[256]</code>
            </td>
            <td>
</td>
        </tr><tr id="Target.age_ms">
            <td>3</td>
            <td><code>age_ms</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr><tr id="Target.rcs_state">
            <td>4</td>
            <td><code>rcs_state</code></td>
            <td>
                <code><a class='link' href='#RemoteControlState'>RemoteControlState</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Target.target_type">
            <td>5</td>
            <td><code>target_type</code></td>
            <td>
                <code><a class='link' href='#TargetType'>TargetType</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Target.target_state">
            <td>6</td>
            <td><code>target_state</code></td>
            <td>
                <code><a class='link' href='#TargetState'>TargetState</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Target.product_config">
            <td>7</td>
            <td><code>product_config</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr><tr id="Target.board_config">
            <td>8</td>
            <td><code>board_config</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr><tr id="Target.serial_number">
            <td>9</td>
            <td><code>serial_number</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td>
</td>
        </tr><tr id="Target.ssh_address">
            <td>10</td>
            <td><code>ssh_address</code></td>
            <td>
                <code><a class='link' href='#TargetAddrInfo'>TargetAddrInfo</a></code>
            </td>
            <td><p>ssh_address is the preferred address to use to connect to the
device over SSH, and will include a port number if a custom SSH
port number has been set.</p>

</td>
        </tr><tr id="Target.fastboot_interface">
            <td>11</td>
            <td><code>fastboot_interface</code></td>
            <td>
                <code><a class='link' href='#FastbootInterface'>FastbootInterface</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TraceOptions  {#TraceOptions data-text="TraceOptions"}


*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=37)*

<p>Covers how a trace will be run when invoking <code>StartRecording</code>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="TraceOptions.duration">
            <td>1</td>
            <td><code>duration</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>Determines how long a trace recording will run before terminating in
fractional seconds. This is an &quot;at-least&quot; duration, with the actual
runtime terminating likely a few dozen milliseconds longer.</p>
<p>If this is not set, a trace will run indefinitely and must be stopped
using <code>StopRecording</code>. Or by cleanly shutting down the daemon via
<code>ffx daemon stop</code> or by using the Deamon proxy itself.</p>

</td>
        </tr></table>

### VersionInfo  {#VersionInfo data-text="VersionInfo"}


*Defined in [fuchsia.developer.bridge/version.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/version.fidl;l=9)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="VersionInfo.commit_hash">
            <td>1</td>
            <td><code>commit_hash</code></td>
            <td>
                <code>string[40]</code>
            </td>
            <td>
</td>
        </tr><tr id="VersionInfo.commit_timestamp">
            <td>2</td>
            <td><code>commit_timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr><tr id="VersionInfo.build_version">
            <td>3</td>
            <td><code>build_version</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### Daemon_AddTarget_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Daemon_AddTarget_Result data-text="Daemon_AddTarget_Result"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=131)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Daemon_AddTarget_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_AddTarget_Response'>Daemon_AddTarget_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Daemon_AddTarget_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Daemon_ConnectToService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Daemon_ConnectToService_Result data-text="Daemon_ConnectToService_Result"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=193)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Daemon_ConnectToService_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_ConnectToService_Response'>Daemon_ConnectToService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Daemon_ConnectToService_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Daemon_GetFastboot_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Daemon_GetFastboot_Result data-text="Daemon_GetFastboot_Result"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=99)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Daemon_GetFastboot_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetFastboot_Response'>Daemon_GetFastboot_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Daemon_GetFastboot_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Daemon_GetRemoteControl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Daemon_GetRemoteControl_Result data-text="Daemon_GetRemoteControl_Result"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=85)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Daemon_GetRemoteControl_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetRemoteControl_Response'>Daemon_GetRemoteControl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Daemon_GetRemoteControl_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Daemon_GetSshAddress_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Daemon_GetSshAddress_Result data-text="Daemon_GetSshAddress_Result"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=118)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Daemon_GetSshAddress_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetSshAddress_Response'>Daemon_GetSshAddress_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Daemon_GetSshAddress_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Daemon_GetTarget_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Daemon_GetTarget_Result data-text="Daemon_GetTarget_Result"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=178)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Daemon_GetTarget_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetTarget_Response'>Daemon_GetTarget_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Daemon_GetTarget_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Daemon_RemoveTarget_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Daemon_RemoveTarget_Result data-text="Daemon_RemoveTarget_Result"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=139)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Daemon_RemoveTarget_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_RemoveTarget_Response'>Daemon_RemoveTarget_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Daemon_RemoveTarget_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Daemon_StreamDiagnostics_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Daemon_StreamDiagnostics_Result data-text="Daemon_StreamDiagnostics_Result"}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=165)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Daemon_StreamDiagnostics_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_StreamDiagnostics_Response'>Daemon_StreamDiagnostics_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Daemon_StreamDiagnostics_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DiagnosticsStreamError'>DiagnosticsStreamError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_ContinueBoot_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_ContinueBoot_Result data-text="Fastboot_ContinueBoot_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=81)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_ContinueBoot_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_ContinueBoot_Response'>Fastboot_ContinueBoot_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_ContinueBoot_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_Erase_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_Erase_Result data-text="Fastboot_Erase_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=76)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Erase_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Erase_Response'>Fastboot_Erase_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_Erase_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_Flash_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_Flash_Result data-text="Fastboot_Flash_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=73)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Flash_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Flash_Response'>Fastboot_Flash_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_Flash_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_GetAllVars_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_GetAllVars_Result data-text="Fastboot_GetAllVars_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=68)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_GetAllVars_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_GetAllVars_Response'>Fastboot_GetAllVars_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_GetAllVars_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_GetStaged_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_GetStaged_Result data-text="Fastboot_GetStaged_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=84)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_GetStaged_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_GetStaged_Response'>Fastboot_GetStaged_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_GetStaged_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_GetVar_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_GetVar_Result data-text="Fastboot_GetVar_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=63)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_GetVar_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_GetVar_Response'>Fastboot_GetVar_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_GetVar_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_Oem_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_Oem_Result data-text="Fastboot_Oem_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=94)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Oem_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Oem_Response'>Fastboot_Oem_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_Oem_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_Prepare_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_Prepare_Result data-text="Fastboot_Prepare_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=60)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Prepare_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Prepare_Response'>Fastboot_Prepare_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_Prepare_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_RebootBootloader_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_RebootBootloader_Result data-text="Fastboot_RebootBootloader_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=80)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_RebootBootloader_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_RebootBootloader_Response'>Fastboot_RebootBootloader_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_RebootBootloader_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_Reboot_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_Reboot_Result data-text="Fastboot_Reboot_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=77)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Reboot_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Reboot_Response'>Fastboot_Reboot_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_Reboot_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_SetActive_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_SetActive_Result data-text="Fastboot_SetActive_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=91)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_SetActive_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_SetActive_Response'>Fastboot_SetActive_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_SetActive_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Fastboot_Stage_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Fastboot_Stage_Result data-text="Fastboot_Stage_Result"}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=88)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Stage_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Stage_Response'>Fastboot_Stage_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Fastboot_Stage_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### MdnsEventType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#MdnsEventType data-text="MdnsEventType"}
*Defined in [fuchsia.developer.bridge/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/mdns.fidl;l=11)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="MdnsEventType.target_found">
            <td>1</td>
            <td><code>target_found</code></td>
            <td>
                <code><a class='link' href='#Target'>Target</a></code>
            </td>
            <td><p>Sent to subscribers when a new target is found on the network. This
is only propagated when the target is either seen for the first time,
or if the target has previously expired.</p>

</td>
        </tr><tr id="MdnsEventType.target_rediscovered">
            <td>2</td>
            <td><code>target_rediscovered</code></td>
            <td>
                <code><a class='link' href='#Target'>Target</a></code>
            </td>
            <td><p>Sent to subscribers when a target has been discovered after having
alreaady been stored in the cache. This can often be treated the same
as <code>target_found</code>.</p>

</td>
        </tr><tr id="MdnsEventType.target_expired">
            <td>3</td>
            <td><code>target_expired</code></td>
            <td>
                <code><a class='link' href='#Target'>Target</a></code>
            </td>
            <td><p>Sent to subscribers when a target has expired (the target has not been
rediscovered after the TTL has been reached). The target can be
rediscovered later. If this happens a <code>target_found</code> event will be sent.</p>

</td>
        </tr><tr id="MdnsEventType.socket_bound">
            <td>4</td>
            <td><code>socket_bound</code></td>
            <td>
                <code><a class='link' href='#MdnsBindEvent'>MdnsBindEvent</a></code>
            </td>
            <td><p>An event propagated when the multicast listener is bound. Primarily
for testing.</p>

</td>
        </tr></table>

### RepositoryRegistry_AddRepository_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RepositoryRegistry_AddRepository_Result data-text="RepositoryRegistry_AddRepository_Result"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=37)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RepositoryRegistry_AddRepository_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_AddRepository_Response'>RepositoryRegistry_AddRepository_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RepositoryRegistry_AddRepository_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RepositoryError'>RepositoryError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RepositoryRegistry_DeregisterTarget_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RepositoryRegistry_DeregisterTarget_Result data-text="RepositoryRegistry_DeregisterTarget_Result"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=65)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RepositoryRegistry_DeregisterTarget_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_DeregisterTarget_Response'>RepositoryRegistry_DeregisterTarget_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RepositoryRegistry_DeregisterTarget_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RepositoryError'>RepositoryError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RepositoryRegistry_ListPackages_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RepositoryRegistry_ListPackages_Result data-text="RepositoryRegistry_ListPackages_Result"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=74)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RepositoryRegistry_ListPackages_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_ListPackages_Response'>RepositoryRegistry_ListPackages_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RepositoryRegistry_ListPackages_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RepositoryError'>RepositoryError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RepositoryRegistry_RegisterTarget_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RepositoryRegistry_RegisterTarget_Result data-text="RepositoryRegistry_RegisterTarget_Result"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=56)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RepositoryRegistry_RegisterTarget_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_RegisterTarget_Response'>RepositoryRegistry_RegisterTarget_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RepositoryRegistry_RegisterTarget_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RepositoryError'>RepositoryError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RepositoryRegistry_ShowPackage_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RepositoryRegistry_ShowPackage_Result data-text="RepositoryRegistry_ShowPackage_Result"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=81)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RepositoryRegistry_ShowPackage_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_ShowPackage_Response'>RepositoryRegistry_ShowPackage_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RepositoryRegistry_ShowPackage_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RepositoryError'>RepositoryError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RepositorySpec [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RepositorySpec data-text="RepositorySpec"}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=14)*

<p>Describes all the possible repositories that could be managed by this service.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RepositorySpec.file_system">
            <td>1</td>
            <td><code>file_system</code></td>
            <td>
                <code><a class='link' href='#FileSystemRepositorySpec'>FileSystemRepositorySpec</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RepositorySpec.pm">
            <td>2</td>
            <td><code>pm</code></td>
            <td>
                <code><a class='link' href='#PmRepositorySpec'>PmRepositorySpec</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetAddrInfo [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetAddrInfo data-text="TargetAddrInfo"}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=22)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetAddrInfo.ip">
            <td>1</td>
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='#TargetIp'>TargetIp</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetAddrInfo.ip_port">
            <td>2</td>
            <td><code>ip_port</code></td>
            <td>
                <code><a class='link' href='#TargetIpPort'>TargetIpPort</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetCollection_OpenTarget_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetCollection_OpenTarget_Result data-text="TargetCollection_OpenTarget_Result"}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=135)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetCollection_OpenTarget_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetCollection_OpenTarget_Response'>TargetCollection_OpenTarget_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetCollection_OpenTarget_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#OpenTargetError'>OpenTargetError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetControl_Reboot_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetControl_Reboot_Result data-text="TargetControl_Reboot_Result"}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=102)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetControl_Reboot_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetControl_Reboot_Response'>TargetControl_Reboot_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetControl_Reboot_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetRebootError'>TargetRebootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandle_Reboot_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandle_Reboot_Result data-text="TargetHandle_Reboot_Result"}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=196)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandle_Reboot_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandle_Reboot_Response'>TargetHandle_Reboot_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandle_Reboot_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetRebootError'>TargetRebootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Tracing_StartRecording_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Tracing_StartRecording_Result data-text="Tracing_StartRecording_Result"}
*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=60)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Tracing_StartRecording_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Tracing_StartRecording_Response'>Tracing_StartRecording_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Tracing_StartRecording_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RecordingError'>RecordingError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Tracing_StopRecording_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Tracing_StopRecording_Result data-text="Tracing_StopRecording_Result"}
*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=71)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Tracing_StopRecording_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Tracing_StopRecording_Response'>Tracing_StopRecording_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Tracing_StopRecording_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RecordingError'>RecordingError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Tunnel_ForwardPort_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Tunnel_ForwardPort_Result data-text="Tunnel_ForwardPort_Result"}
*Defined in [fuchsia.developer.bridge/tunnel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tunnel.fidl;l=22)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Tunnel_ForwardPort_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Tunnel_ForwardPort_Response'>Tunnel_ForwardPort_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Tunnel_ForwardPort_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TunnelError'>TunnelError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Tunnel_ReversePort_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Tunnel_ReversePort_Result data-text="Tunnel_ReversePort_Result"}
*Defined in [fuchsia.developer.bridge/tunnel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tunnel.fidl;l=29)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Tunnel_ReversePort_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Tunnel_ReversePort_Response'>Tunnel_ReversePort_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Tunnel_ReversePort_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TunnelError'>TunnelError</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### ListFields [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ListFields}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=130)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ListFields.COMPONENTS">
            <td>COMPONENTS</td>
            <td>1</td>
            <td>
</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ALIASES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=11">MAX_ALIASES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_BUILD_VERSION_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/version.fidl;l=7">MAX_BUILD_VERSION_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_FASTBOOT_MESSAGE_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=13">MAX_FASTBOOT_MESSAGE_SIZE</a></td>
            <td>
                    <code>252</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum size of a fastboot response is 256 bytes, minus
four bytes for the header defining the type of message.</p>

</td>
        </tr>
    <tr id="MAX_GIT_COMMIT_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/version.fidl;l=6">MAX_GIT_COMMIT_LENGTH</a></td>
            <td>
                    <code>40</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=8">MAX_NAME</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_PATH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=9">MAX_PATH</a></td>
            <td>
                    <code>4095</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_REPOS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=10">MAX_REPOS</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_SERVICE_NAME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=9">MAX_SERVICE_NAME_SIZE</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



