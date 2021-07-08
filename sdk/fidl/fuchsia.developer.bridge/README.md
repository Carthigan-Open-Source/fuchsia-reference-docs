[TOC]

# fuchsia.developer.bridge


## **PROTOCOLS**

## Daemon {#Daemon}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=47)*


### AddTarget {#Daemon.AddTarget}

<p>Manually add a target that cannot be discovered via MDNS.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='#TargetAddrInfo'>TargetAddrInfo</a></code>
            </td>
        </tr></table>


#### Response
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

#### Request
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


#### Response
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### EchoString {#Daemon.EchoString}

<p>Returns the input.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>


#### Response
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

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetFastboot_Result'>Daemon_GetFastboot_Result</a></code>
            </td>
        </tr></table>

### GetHash {#Daemon.GetHash}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

#### Request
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


#### Response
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

#### Request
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


#### Response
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

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetTarget_Result'>Daemon_GetTarget_Result</a></code>
            </td>
        </tr></table>

### GetVersionInfo {#Daemon.GetVersionInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ListTargets {#Daemon.ListTargets}

<p>Lists targets by nodename.
TODO(fxbug.dev/52798): Use an iterator instead of a limited vector.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_id</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response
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

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Daemon_StreamDiagnostics_Result'>Daemon_StreamDiagnostics_Result</a></code>
            </td>
        </tr></table>

## Echo {#Echo}
*Defined in [fuchsia.developer.bridge/echo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/echo.fidl;l=9)*


### EchoString {#Echo.EchoString}

<p>Returns the input.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>

## Fastboot {#Fastboot}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=34)*


### ContinueBoot {#Fastboot.ContinueBoot}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_ContinueBoot_Result'>Fastboot_ContinueBoot_Result</a></code>
            </td>
        </tr></table>

### Erase {#Fastboot.Erase}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>partition_name</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Erase_Result'>Fastboot_Erase_Result</a></code>
            </td>
        </tr></table>

### Flash {#Fastboot.Flash}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Flash_Result'>Fastboot_Flash_Result</a></code>
            </td>
        </tr></table>

### GetVar {#Fastboot.GetVar}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_GetVar_Result'>Fastboot_GetVar_Result</a></code>
            </td>
        </tr></table>

### Oem {#Fastboot.Oem}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>command</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Oem_Result'>Fastboot_Oem_Result</a></code>
            </td>
        </tr></table>

### Prepare {#Fastboot.Prepare}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#RebootListener'>RebootListener</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Prepare_Result'>Fastboot_Prepare_Result</a></code>
            </td>
        </tr></table>

### Reboot {#Fastboot.Reboot}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Reboot_Result'>Fastboot_Reboot_Result</a></code>
            </td>
        </tr></table>

### RebootBootloader {#Fastboot.RebootBootloader}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#RebootListener'>RebootListener</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_RebootBootloader_Result'>Fastboot_RebootBootloader_Result</a></code>
            </td>
        </tr></table>

### SetActive {#Fastboot.SetActive}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>slot</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_SetActive_Result'>Fastboot_SetActive_Result</a></code>
            </td>
        </tr></table>

### Stage {#Fastboot.Stage}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Stage_Result'>Fastboot_Stage_Result</a></code>
            </td>
        </tr></table>

## Mdns {#Mdns}
*Defined in [fuchsia.developer.bridge/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/mdns.fidl;l=38)*


### GetNextEvent {#Mdns.GetNextEvent}

<p>Gets the next event from the protocol. There is only ever meant to be
one event ready at a time on the service side, so it is important that
the client call this frequently.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>targets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Target'>Target</a>&gt;[512]</code>
            </td>
        </tr></table>

## RebootListener {#RebootListener}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=29)*

<p>Callback event listener for when the device reboots to the
bootloader.</p>

### OnReboot {#RebootListener.OnReboot}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## RepositoryIterator {#RepositoryIterator}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=66)*


### Next {#RepositoryIterator.Next}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>repos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RepositoryConfig'>RepositoryConfig</a>&gt;[512]</code>
            </td>
        </tr></table>

## RepositoryPackagesIterator {#RepositoryPackagesIterator}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=70)*


### Next {#RepositoryPackagesIterator.Next}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>packages</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RepositoryPackage'>RepositoryPackage</a>&gt;</code>
            </td>
        </tr></table>

## RepositoryRegistry {#RepositoryRegistry}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=33)*


### AddRepository {#RepositoryRegistry.AddRepository}

<p>Add a repository named <code>name</code> that has the following [RepositorySpec].</p>

#### Request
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


#### Response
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

#### Request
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


#### Response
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

#### Request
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
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_ListPackages_Result'>RepositoryRegistry_ListPackages_Result</a></code>
            </td>
        </tr></table>

### ListRepositories {#RepositoryRegistry.ListRepositories}


#### Request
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_info</code></td>
            <td>
                <code><a class='link' href='#RepositoryTarget'>RepositoryTarget</a></code>
            </td>
        </tr></table>


#### Response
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>found</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

## TargetControl {#TargetControl}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=87)*


### Reboot {#TargetControl.Reboot}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#TargetRebootState'>TargetRebootState</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetControl_Reboot_Result'>TargetControl_Reboot_Result</a></code>
            </td>
        </tr></table>

## Tracing {#Tracing}
*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=44)*


### StartRecording {#Tracing.StartRecording}

<p>Starts a trace recording. If the target behind the query is already
running a trace, or some trace is actively writing to the output file,
this will</p>

#### Request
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


#### Response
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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>output_file</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Tracing_StopRecording_Result'>Tracing_StopRecording_Result</a></code>
            </td>
        </tr></table>

## UploadProgressListener {#UploadProgressListener}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=20)*

<p>Callback event listener for upload progress.</p>

### OnError {#UploadProgressListener.OnError}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### OnFinished {#UploadProgressListener.OnFinished}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnProgress {#UploadProgressListener.OnProgress}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bytes_written</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### OnStarted {#UploadProgressListener.OnStarted}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>





## **STRUCTS**

### Daemon_AddTarget_Response {#Daemon_AddTarget_Response}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=108)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Daemon_ConnectToService_Response {#Daemon_ConnectToService_Response}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=161)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Daemon_GetFastboot_Response {#Daemon_GetFastboot_Response}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=86)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Daemon_GetRemoteControl_Response {#Daemon_GetRemoteControl_Response}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=74)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Daemon_GetSshAddress_Response {#Daemon_GetSshAddress_Response}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=102)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Daemon_GetSshAddress_Response.ip">
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='#TargetAddrInfo'>TargetAddrInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Daemon_GetTarget_Response {#Daemon_GetTarget_Response}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=147)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Daemon_RemoveTarget_Response {#Daemon_RemoveTarget_Response}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=113)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Daemon_RemoveTarget_Response.removed">
            <td><code>removed</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Daemon_StreamDiagnostics_Response {#Daemon_StreamDiagnostics_Response}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=135)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Fastboot_ContinueBoot_Response {#Fastboot_ContinueBoot_Response}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Fastboot_Erase_Response {#Fastboot_Erase_Response}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=38)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Fastboot_Flash_Response {#Fastboot_Flash_Response}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=37)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Fastboot_GetVar_Response {#Fastboot_GetVar_Response}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Fastboot_GetVar_Response.value">
            <td><code>value</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Fastboot_Oem_Response {#Fastboot_Oem_Response}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Fastboot_Prepare_Response {#Fastboot_Prepare_Response}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Fastboot_RebootBootloader_Response {#Fastboot_RebootBootloader_Response}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Fastboot_Reboot_Response {#Fastboot_Reboot_Response}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=39)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Fastboot_SetActive_Response {#Fastboot_SetActive_Response}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=43)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Fastboot_Stage_Response {#Fastboot_Stage_Response}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=42)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RepositoryConfig {#RepositoryConfig}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=61)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RepositoryConfig.name">
            <td><code>name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="RepositoryConfig.spec">
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#RepositorySpec'>RepositorySpec</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RepositoryRegistry_AddRepository_Response {#RepositoryRegistry_AddRepository_Response}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RepositoryRegistry_DeregisterTarget_Response {#RepositoryRegistry_DeregisterTarget_Response}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RepositoryRegistry_ListPackages_Response {#RepositoryRegistry_ListPackages_Response}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=58)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RepositoryRegistry_RegisterTarget_Response {#RepositoryRegistry_RegisterTarget_Response}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=46)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TargetControl_Reboot_Response {#TargetControl_Reboot_Response}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=88)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TargetIp {#TargetIp}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetIp.ip">
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TargetIp.scope_id">
            <td><code>scope_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TargetIpPort {#TargetIpPort}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetIpPort.ip">
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TargetIpPort.scope_id">
            <td><code>scope_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TargetIpPort.port">
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Tracing_StartRecording_Response {#Tracing_StartRecording_Response}
*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=52)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Tracing_StopRecording_Response {#Tracing_StopRecording_Response}
*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=56)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### DaemonError {#DaemonError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DaemonError.TARGET_CACHE_ERROR">
            <td><code>TARGET_CACHE_ERROR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="DaemonError.TARGET_STATE_ERROR">
            <td><code>TARGET_STATE_ERROR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="DaemonError.RCS_CONNECTION_ERROR">
            <td><code>RCS_CONNECTION_ERROR</code></td>
            <td><code>3</code></td>
            <td></td>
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

### DiagnosticsStreamError {#DiagnosticsStreamError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/diagnostics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/diagnostics.fidl;l=15)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DiagnosticsStreamError.GENERIC_ERROR">
            <td><code>GENERIC_ERROR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="DiagnosticsStreamError.MISSING_PARAMETER">
            <td><code>MISSING_PARAMETER</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="DiagnosticsStreamError.TARGET_MATCH_FAILED">
            <td><code>TARGET_MATCH_FAILED</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="DiagnosticsStreamError.NO_MATCHING_TARGETS">
            <td><code>NO_MATCHING_TARGETS</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="DiagnosticsStreamError.NO_STREAM_FOR_TARGET">
            <td><code>NO_STREAM_FOR_TARGET</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="DiagnosticsStreamError.NO_MATCHING_OFFLINE_TARGETS">
            <td><code>NO_MATCHING_OFFLINE_TARGETS</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr></table>

### FastbootError {#FastbootError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=8)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FastbootError.PROTOCOL_ERROR">
            <td><code>PROTOCOL_ERROR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="FastbootError.COMMUNICATION_ERROR">
            <td><code>COMMUNICATION_ERROR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="FastbootError.REDISCOVERED_ERROR">
            <td><code>REDISCOVERED_ERROR</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="FastbootError.TARGET_ERROR">
            <td><code>TARGET_ERROR</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="FastbootError.NON_FASTBOOT_DEVICE">
            <td><code>NON_FASTBOOT_DEVICE</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="FastbootError.REBOOT_FAILED">
            <td><code>REBOOT_FAILED</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr></table>

### RecordingError {#RecordingError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=15)*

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
            <td><p>An error encountered if a trace recording has already been started.</p>
</td>
        </tr><tr id="RecordingError.RECORDING_STOP">
            <td><code>RECORDING_STOP</code></td>
            <td><code>3</code></td>
            <td><p>An error encountered when attempting to stop a trace. This causes an
immediate termination of the client channel, so the user should not
attempt to run <code>StopRecording</code> again.</p>
</td>
        </tr></table>

### RemoteControlState {#RemoteControlState}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=43)*

<p>Current known state of the remote control</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RemoteControlState.UP">
            <td><code>UP</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="RemoteControlState.DOWN">
            <td><code>DOWN</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="RemoteControlState.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### RepositoryError {#RepositoryError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=108)*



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
        </tr></table>

### RepositoryStorageType {#RepositoryStorageType}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=98)*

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

### StreamMode {#StreamMode}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/diagnostics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/diagnostics.fidl;l=8)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StreamMode.SNAPSHOT_ALL">
            <td><code>SNAPSHOT_ALL</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="StreamMode.SNAPSHOT_RECENT_THEN_SUBSCRIBE">
            <td><code>SNAPSHOT_RECENT_THEN_SUBSCRIBE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="StreamMode.SNAPSHOT_ALL_THEN_SUBSCRIBE">
            <td><code>SNAPSHOT_ALL_THEN_SUBSCRIBE</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="StreamMode.SUBSCRIBE">
            <td><code>SUBSCRIBE</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>

### TargetRebootError {#TargetRebootError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=69)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TargetRebootError.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="TargetRebootError.FASTBOOT_TO_RECOVERY">
            <td><code>FASTBOOT_TO_RECOVERY</code></td>
            <td><code>2</code></td>
            <td><p>Cannot reboot from fastboot to recovery.</p>
</td>
        </tr><tr id="TargetRebootError.TARGET_COMMUNICATION">
            <td><code>TARGET_COMMUNICATION</code></td>
            <td><code>3</code></td>
            <td><p>There was an Overnet communication issue with the target.</p>
</td>
        </tr><tr id="TargetRebootError.FASTBOOT_COMMUNICATION">
            <td><code>FASTBOOT_COMMUNICATION</code></td>
            <td><code>4</code></td>
            <td><p>There was a Fastboot protocol communication issue with the
target.</p>
</td>
        </tr></table>

### TargetRebootState {#TargetRebootState}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=80)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TargetRebootState.PRODUCT">
            <td><code>PRODUCT</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="TargetRebootState.BOOTLOADER">
            <td><code>BOOTLOADER</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="TargetRebootState.RECOVERY">
            <td><code>RECOVERY</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### TargetState {#TargetState}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=29)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TargetState.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="TargetState.DISCONNECTED">
            <td><code>DISCONNECTED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="TargetState.PRODUCT">
            <td><code>PRODUCT</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="TargetState.FASTBOOT">
            <td><code>FASTBOOT</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="TargetState.ZEDBOOT">
            <td><code>ZEDBOOT</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr></table>

### TargetType {#TargetType}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=38)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TargetType.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### DaemonDiagnosticsStreamParameters {#DaemonDiagnosticsStreamParameters}


*Defined in [fuchsia.developer.bridge/diagnostics.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/diagnostics.fidl;l=35)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DaemonDiagnosticsStreamParameters.stream_mode">
            <td>1</td>
            <td><code>stream_mode</code></td>
            <td>
                <code><a class='link' href='#StreamMode'>StreamMode</a></code>
            </td>
            <td></td>
        </tr><tr id="DaemonDiagnosticsStreamParameters.min_target_timestamp_nanos">
            <td>2</td>
            <td><code>min_target_timestamp_nanos</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr></table>

### FileSystemRepositorySpec {#FileSystemRepositorySpec}


*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=21)*

<p>[FileSystemRepositorySpec] describes a TUF repository found on the local filesystem.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="FileSystemRepositorySpec.path">
            <td>1</td>
            <td><code>path</code></td>
            <td>
                <code>string[4095]</code>
            </td>
            <td><p>File system path to the location of the repository.</p>
</td>
        </tr></table>

### MdnsBindEvent {#MdnsBindEvent}


*Defined in [fuchsia.developer.bridge/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/mdns.fidl;l=15)*

<p>Contains information about the socket bound during mDNS setup.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MdnsBindEvent.port">
            <td>1</td>
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr></table>

### PmRepositorySpec {#PmRepositorySpec}


*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=27)*

<p>[PmRepositorySpec] describes a TUF repository created by pm found on the local filesystem.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PmRepositorySpec.path">
            <td>1</td>
            <td><code>path</code></td>
            <td>
                <code>string[4095]</code>
            </td>
            <td><p>File system path to the location of the pm repository.</p>
</td>
        </tr></table>

### RepositoryPackage {#RepositoryPackage}


*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=74)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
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
        </tr></table>

### RepositoryTarget {#RepositoryTarget}


*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=84)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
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

### Target {#Target}


*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=49)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Target.nodename">
            <td>1</td>
            <td><code>nodename</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr><tr id="Target.addresses">
            <td>2</td>
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TargetAddrInfo'>TargetAddrInfo</a>&gt;[256]</code>
            </td>
            <td></td>
        </tr><tr id="Target.age_ms">
            <td>3</td>
            <td><code>age_ms</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr><tr id="Target.rcs_state">
            <td>4</td>
            <td><code>rcs_state</code></td>
            <td>
                <code><a class='link' href='#RemoteControlState'>RemoteControlState</a></code>
            </td>
            <td></td>
        </tr><tr id="Target.target_type">
            <td>5</td>
            <td><code>target_type</code></td>
            <td>
                <code><a class='link' href='#TargetType'>TargetType</a></code>
            </td>
            <td></td>
        </tr><tr id="Target.target_state">
            <td>6</td>
            <td><code>target_state</code></td>
            <td>
                <code><a class='link' href='#TargetState'>TargetState</a></code>
            </td>
            <td></td>
        </tr><tr id="Target.product_config">
            <td>7</td>
            <td><code>product_config</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td></td>
        </tr><tr id="Target.board_config">
            <td>8</td>
            <td><code>board_config</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td></td>
        </tr><tr id="Target.serial_number">
            <td>9</td>
            <td><code>serial_number</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td></td>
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
        </tr></table>

### TraceOptions {#TraceOptions}


*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=32)*

<p>Covers how a trace will be run when invoking <code>StartRecording</code>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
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

### VersionInfo {#VersionInfo}


*Defined in [fuchsia.developer.bridge/version.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/version.fidl;l=11)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="VersionInfo.commit_hash">
            <td>1</td>
            <td><code>commit_hash</code></td>
            <td>
                <code>string[40]</code>
            </td>
            <td></td>
        </tr><tr id="VersionInfo.commit_timestamp">
            <td>2</td>
            <td><code>commit_timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr><tr id="VersionInfo.build_version">
            <td>3</td>
            <td><code>build_version</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### Daemon_AddTarget_Result {#Daemon_AddTarget_Result}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=108)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Daemon_AddTarget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_AddTarget_Response'>Daemon_AddTarget_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Daemon_AddTarget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td></td>
        </tr></table>

### Daemon_ConnectToService_Result {#Daemon_ConnectToService_Result}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=161)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Daemon_ConnectToService_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_ConnectToService_Response'>Daemon_ConnectToService_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Daemon_ConnectToService_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td></td>
        </tr></table>

### Daemon_GetFastboot_Result {#Daemon_GetFastboot_Result}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=86)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Daemon_GetFastboot_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetFastboot_Response'>Daemon_GetFastboot_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Daemon_GetFastboot_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td></td>
        </tr></table>

### Daemon_GetRemoteControl_Result {#Daemon_GetRemoteControl_Result}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=74)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Daemon_GetRemoteControl_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetRemoteControl_Response'>Daemon_GetRemoteControl_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Daemon_GetRemoteControl_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td></td>
        </tr></table>

### Daemon_GetSshAddress_Result {#Daemon_GetSshAddress_Result}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=102)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Daemon_GetSshAddress_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetSshAddress_Response'>Daemon_GetSshAddress_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Daemon_GetSshAddress_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td></td>
        </tr></table>

### Daemon_GetTarget_Result {#Daemon_GetTarget_Result}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=147)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Daemon_GetTarget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_GetTarget_Response'>Daemon_GetTarget_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Daemon_GetTarget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td></td>
        </tr></table>

### Daemon_RemoveTarget_Result {#Daemon_RemoveTarget_Result}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=113)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Daemon_RemoveTarget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_RemoveTarget_Response'>Daemon_RemoveTarget_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Daemon_RemoveTarget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DaemonError'>DaemonError</a></code>
            </td>
            <td></td>
        </tr></table>

### Daemon_StreamDiagnostics_Result {#Daemon_StreamDiagnostics_Result}
*Defined in [fuchsia.developer.bridge/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=135)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Daemon_StreamDiagnostics_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Daemon_StreamDiagnostics_Response'>Daemon_StreamDiagnostics_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Daemon_StreamDiagnostics_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DiagnosticsStreamError'>DiagnosticsStreamError</a></code>
            </td>
            <td></td>
        </tr></table>

### Fastboot_ContinueBoot_Result {#Fastboot_ContinueBoot_Result}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=41)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_ContinueBoot_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_ContinueBoot_Response'>Fastboot_ContinueBoot_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Fastboot_ContinueBoot_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td></td>
        </tr></table>

### Fastboot_Erase_Result {#Fastboot_Erase_Result}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=38)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Erase_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Erase_Response'>Fastboot_Erase_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Fastboot_Erase_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td></td>
        </tr></table>

### Fastboot_Flash_Result {#Fastboot_Flash_Result}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=37)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Flash_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Flash_Response'>Fastboot_Flash_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Fastboot_Flash_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td></td>
        </tr></table>

### Fastboot_GetVar_Result {#Fastboot_GetVar_Result}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=36)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_GetVar_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_GetVar_Response'>Fastboot_GetVar_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Fastboot_GetVar_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td></td>
        </tr></table>

### Fastboot_Oem_Result {#Fastboot_Oem_Result}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=44)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Oem_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Oem_Response'>Fastboot_Oem_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Fastboot_Oem_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td></td>
        </tr></table>

### Fastboot_Prepare_Result {#Fastboot_Prepare_Result}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=35)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Prepare_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Prepare_Response'>Fastboot_Prepare_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Fastboot_Prepare_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td></td>
        </tr></table>

### Fastboot_RebootBootloader_Result {#Fastboot_RebootBootloader_Result}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=40)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_RebootBootloader_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_RebootBootloader_Response'>Fastboot_RebootBootloader_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Fastboot_RebootBootloader_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td></td>
        </tr></table>

### Fastboot_Reboot_Result {#Fastboot_Reboot_Result}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=39)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Reboot_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Reboot_Response'>Fastboot_Reboot_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Fastboot_Reboot_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td></td>
        </tr></table>

### Fastboot_SetActive_Result {#Fastboot_SetActive_Result}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=43)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_SetActive_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_SetActive_Response'>Fastboot_SetActive_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Fastboot_SetActive_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td></td>
        </tr></table>

### Fastboot_Stage_Result {#Fastboot_Stage_Result}
*Defined in [fuchsia.developer.bridge/fastboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/fastboot.fidl;l=42)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Fastboot_Stage_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Fastboot_Stage_Response'>Fastboot_Stage_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Fastboot_Stage_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FastbootError'>FastbootError</a></code>
            </td>
            <td></td>
        </tr></table>

### MdnsEventType {#MdnsEventType}
*Defined in [fuchsia.developer.bridge/mdns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/mdns.fidl;l=19)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MdnsEventType.target_found">
            <td><code>target_found</code></td>
            <td>
                <code><a class='link' href='#Target'>Target</a></code>
            </td>
            <td><p>Sent to subscribers when a new target is found on the network. This
is only propagated when the target is either seen for the first time,
or if the target has previously expired.</p>
</td>
        </tr><tr id="MdnsEventType.target_rediscovered">
            <td><code>target_rediscovered</code></td>
            <td>
                <code><a class='link' href='#Target'>Target</a></code>
            </td>
            <td><p>Sent to subscribers when a target has been discovered after having
alreaady been stored in the cache. This can often be treated the same
as <code>target_found</code>.</p>
</td>
        </tr><tr id="MdnsEventType.target_expired">
            <td><code>target_expired</code></td>
            <td>
                <code><a class='link' href='#Target'>Target</a></code>
            </td>
            <td><p>Sent to subscribers when a target has expired (the target has not been
rediscovered after the TTL has been reached). The target can be
rediscovered later. If this happens a <code>target_found</code> event will be sent.</p>
</td>
        </tr><tr id="MdnsEventType.socket_bound">
            <td><code>socket_bound</code></td>
            <td>
                <code><a class='link' href='#MdnsBindEvent'>MdnsBindEvent</a></code>
            </td>
            <td><p>An event propagated when the multicast listener is bound. Primarily
for testing.</p>
</td>
        </tr></table>

### RepositoryRegistry_AddRepository_Result {#RepositoryRegistry_AddRepository_Result}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=35)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RepositoryRegistry_AddRepository_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_AddRepository_Response'>RepositoryRegistry_AddRepository_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RepositoryRegistry_AddRepository_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RepositoryError'>RepositoryError</a></code>
            </td>
            <td></td>
        </tr></table>

### RepositoryRegistry_DeregisterTarget_Result {#RepositoryRegistry_DeregisterTarget_Result}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=55)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RepositoryRegistry_DeregisterTarget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_DeregisterTarget_Response'>RepositoryRegistry_DeregisterTarget_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RepositoryRegistry_DeregisterTarget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RepositoryError'>RepositoryError</a></code>
            </td>
            <td></td>
        </tr></table>

### RepositoryRegistry_ListPackages_Result {#RepositoryRegistry_ListPackages_Result}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=58)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RepositoryRegistry_ListPackages_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_ListPackages_Response'>RepositoryRegistry_ListPackages_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RepositoryRegistry_ListPackages_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RepositoryError'>RepositoryError</a></code>
            </td>
            <td></td>
        </tr></table>

### RepositoryRegistry_RegisterTarget_Result {#RepositoryRegistry_RegisterTarget_Result}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=46)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RepositoryRegistry_RegisterTarget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryRegistry_RegisterTarget_Response'>RepositoryRegistry_RegisterTarget_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RepositoryRegistry_RegisterTarget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RepositoryError'>RepositoryError</a></code>
            </td>
            <td></td>
        </tr></table>

### RepositorySpec {#RepositorySpec}
*Defined in [fuchsia.developer.bridge/repo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=15)*

<p>Describes all the possible repositories that could be managed by this service.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RepositorySpec.file_system">
            <td><code>file_system</code></td>
            <td>
                <code><a class='link' href='#FileSystemRepositorySpec'>FileSystemRepositorySpec</a></code>
            </td>
            <td></td>
        </tr><tr id="RepositorySpec.pm">
            <td><code>pm</code></td>
            <td>
                <code><a class='link' href='#PmRepositorySpec'>PmRepositorySpec</a></code>
            </td>
            <td></td>
        </tr></table>

### TargetAddrInfo {#TargetAddrInfo}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=23)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TargetAddrInfo.ip">
            <td><code>ip</code></td>
            <td>
                <code><a class='link' href='#TargetIp'>TargetIp</a></code>
            </td>
            <td></td>
        </tr><tr id="TargetAddrInfo.ip_port">
            <td><code>ip_port</code></td>
            <td>
                <code><a class='link' href='#TargetIpPort'>TargetIpPort</a></code>
            </td>
            <td></td>
        </tr></table>

### TargetControl_Reboot_Result {#TargetControl_Reboot_Result}
*Defined in [fuchsia.developer.bridge/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/target.fidl;l=88)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TargetControl_Reboot_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetControl_Reboot_Response'>TargetControl_Reboot_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TargetControl_Reboot_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetRebootError'>TargetRebootError</a></code>
            </td>
            <td></td>
        </tr></table>

### Tracing_StartRecording_Result {#Tracing_StartRecording_Result}
*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=52)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Tracing_StartRecording_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Tracing_StartRecording_Response'>Tracing_StartRecording_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Tracing_StartRecording_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RecordingError'>RecordingError</a></code>
            </td>
            <td></td>
        </tr></table>

### Tracing_StopRecording_Result {#Tracing_StopRecording_Result}
*Defined in [fuchsia.developer.bridge/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/tracing.fidl;l=56)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Tracing_StopRecording_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Tracing_StopRecording_Response'>Tracing_StopRecording_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Tracing_StopRecording_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RecordingError'>RecordingError</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ALIASES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=12">MAX_ALIASES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="MAX_BUILD_VERSION_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/version.fidl;l=9">MAX_BUILD_VERSION_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="MAX_GIT_COMMIT_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/version.fidl;l=8">MAX_GIT_COMMIT_LENGTH</a></td>
            <td>
                    <code>40</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=9">MAX_NAME</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="MAX_PATH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=10">MAX_PATH</a></td>
            <td>
                    <code>4095</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="MAX_REPOS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/repo.fidl;l=11">MAX_REPOS</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="MAX_SERVICE_NAME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.bridge/daemon.fidl;l=11">MAX_SERVICE_NAME_SIZE</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



