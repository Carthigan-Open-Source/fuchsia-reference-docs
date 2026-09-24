<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.developer.ffxdaemonlifecycle

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span>  <span class="fidl-attribute fidl-version">Added: 16</span></div>


## **PROTOCOLS**

## DaemonLifecycleControl {#DaemonLifecycleControl}
*Defined in [fuchsia.developer.ffxdaemonlifecycle/daemon.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.ffxdaemonlifecycle/daemon.fidl;l=7)*


### GetVersionInfo {#DaemonLifecycleControl.GetVersionInfo}




#### Request {#DaemonLifecycleControl.GetVersionInfo_Request}

&lt;EMPTY&gt;


#### Response {#DaemonLifecycleControl.GetVersionInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#VersionInfo'>VersionInfo</a></code>
            </td>
        </tr>
</table>

### Quit {#DaemonLifecycleControl.Quit}

<p>Requests for the Daemon to exit. Receives 'true' to indicate the request
was received and the Daemon will then shut down shortly thereafter.</p>



#### Request {#DaemonLifecycleControl.Quit_Request}

&lt;EMPTY&gt;


#### Response {#DaemonLifecycleControl.Quit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>




## **TABLES**

### VersionInfo  {#VersionInfo data-text="VersionInfo"}


*Defined in [fuchsia.developer.ffxdaemonlifecycle/version.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.ffxdaemonlifecycle/version.fidl;l=12)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VersionInfo.commit_hash">
<td><h3 id="VersionInfo.commit_hash" class="add-link hide-from-toc">1</h3></td>
            <td><code>commit_hash</code></td>
            <td>
                <code>string:40</code>
            </td>
            <td><p>Git commit hash of HEAD at build time.</p>
</td>
        </tr>
        <tr id="VersionInfo.commit_timestamp">
<td><h3 id="VersionInfo.commit_timestamp" class="add-link hide-from-toc">2</h3></td>
            <td><code>commit_timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>UTC timestamp of the HEAD commit in seconds.</p>
</td>
        </tr>
        <tr id="VersionInfo.build_version">
<td><h3 id="VersionInfo.build_version" class="add-link hide-from-toc">3</h3></td>
            <td><code>build_version</code></td>
            <td>
                <code>string:100</code>
            </td>
            <td><p>The build version, pulled from //build/info.</p>
</td>
        </tr>
        <tr id="VersionInfo.abi_revision">
<td><h3 id="VersionInfo.abi_revision" class="add-link hide-from-toc">4</h3></td>
            <td><code>abi_revision</code></td>
            <td>
                <code><a class='link' href='../fuchsia.version/'>fuchsia.version</a>/<a class='link' href='../fuchsia.version/#AbiRevision'>AbiRevision</a></code>
            </td>
            <td><p>The ABI revision denotes the semantics of the Fuchsia System Interface
that an application expects the platform to provide. The number
has no ordering relationship (higher is not newer or older).
Can be mapped to an api_level using //sdk/version_history.json.</p>
</td>
        </tr>
        <tr id="VersionInfo.api_level">
<td><h3 id="VersionInfo.api_level" class="add-link hide-from-toc">5</h3></td>
            <td><code>api_level</code></td>
            <td>
                <code><a class='link' href='../fuchsia.version/'>fuchsia.version</a>/<a class='link' href='../fuchsia.version/#ApiLevel'>ApiLevel</a></code>
            </td>
            <td><p>The API level denotes a set of APIs available when building an
application for a given release of the FUCHSIA IDK. Higher number
means newer.
Can be mapped to an abi_revision using //sdk/version_history.json.</p>
</td>
        </tr>
        <tr id="VersionInfo.exec_path">
<td><h3 id="VersionInfo.exec_path" class="add-link hide-from-toc">6</h3></td>
            <td><code>exec_path</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td><p>Path of the actual FFX executable. This allows us to make absolutely
sure commands match the daemon they're communicating with.</p>
</td>
        </tr>
        <tr id="VersionInfo.build_id">
<td><h3 id="VersionInfo.build_id" class="add-link hide-from-toc">7</h3></td>
            <td><code>build_id</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>Build ID of the FFX executable.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_BUILD_VERSION_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.ffxdaemonlifecycle/version.fidl;l=9">MAX_BUILD_VERSION_LENGTH</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_EXEC_PATH_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.ffxdaemonlifecycle/version.fidl;l=10">MAX_EXEC_PATH_LENGTH</a></td>
                <td>
                    <code>4096</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_GIT_COMMIT_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.ffxdaemonlifecycle/version.fidl;l=8">MAX_GIT_COMMIT_LENGTH</a></td>
                <td>
                    <code>40</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
</table>
