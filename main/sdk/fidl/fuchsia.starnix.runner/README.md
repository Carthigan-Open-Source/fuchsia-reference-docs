<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.starnix.runner

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Manager {#Manager}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=12)*


### ProxyWakeChannel {#Manager.ProxyWakeChannel}

<p>Creates a pass-through proxy that forwards messages between the <code>container_channel</code> and the
<code>remote_channel</code>.</p>
<p>If any messages arrive on <code>remote_channel</code> while the container is suspended via
<code>SuspendContainer</code>, the container will be resumed and <code>resume_event</code> will be signaled with
<code>ZX_EVENT_SIGNALED</code>. Any suspend call that is made while that signal is present on
<code>resume_event</code> will wake immediately. The container is responsible for clearing
<code>ZX_EVENT_SIGNALED</code>.</p>



#### Request {#Manager.ProxyWakeChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ManagerProxyWakeChannelRequest'>ManagerProxyWakeChannelRequest</a></code>
            </td>
        </tr>
</table>


### RegisterWakeWatcher {#Manager.RegisterWakeWatcher}

<p>Registers an eventpair that will be signaled when the container is suspended or resumed.
The signals are ASLEEP(USER_1) and AWAKE(USER_0).</p>
<p>The kernel returns AWAKE upon initial registration of the eventpair.</p>



#### Request {#Manager.RegisterWakeWatcher_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ManagerRegisterWakeWatcherRequest'>ManagerRegisterWakeWatcherRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Manager.RegisterWakeWatcher_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_RegisterWakeWatcher_Result'>Manager_RegisterWakeWatcher_Result</a></code>
            </td>
        </tr>
</table>

### Resume {#Manager.Resume}

<p>Resumes all suspended Starnix kernels.</p>



#### Request {#Manager.Resume_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ManagerResumeRequest'>ManagerResumeRequest</a></code>
            </td>
        </tr>
</table>


### Suspend {#Manager.Suspend}

<p>Suspends all the running Starnix kernels.
Returns after all processes have been suspended.</p>



#### Request {#Manager.Suspend_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ManagerSuspendRequest'>ManagerSuspendRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Manager.Suspend_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_Suspend_Result'>Manager_Suspend_Result</a></code>
            </td>
        </tr>
</table>

### SuspendContainer {#Manager.SuspendContainer}

<p>Suspends the container running in <code>job</code>.</p>
<p>The call will return successfully when <code>wake_event</code> has been signaled. Returns
an error if <code>wake_locks</code> is signaled at the end of suspension, or an error is
encountered when suspending the container's processes.</p>



#### Request {#Manager.SuspendContainer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ManagerSuspendContainerRequest'>ManagerSuspendContainerRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Manager.SuspendContainer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_SuspendContainer_Result'>Manager_SuspendContainer_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Manager_RegisterWakeWatcher_Response  {#Manager_RegisterWakeWatcher_Response data-text="Manager_RegisterWakeWatcher_Response"}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=71)*

&lt;EMPTY&gt;

### Manager_Suspend_Response  {#Manager_Suspend_Response data-text="Manager_Suspend_Response"}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=15)*

&lt;EMPTY&gt;


## **ENUMS**

### SuspendError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SuspendError data-text="SuspendError"}
Type: <code>uint32</code>

*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=74)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SuspendError.WAKE_LOCKS_EXIST">
<td><h3 id="SuspendError.WAKE_LOCKS_EXIST" class="add-link hide-from-toc">WAKE_LOCKS_EXIST</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SuspendError.SUSPEND_FAILURE">
<td><h3 id="SuspendError.SUSPEND_FAILURE" class="add-link hide-from-toc">SUSPEND_FAILURE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### ManagerProxyWakeChannelRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ManagerProxyWakeChannelRequest data-text="ManagerProxyWakeChannelRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=46)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ManagerProxyWakeChannelRequest.container_job">
<td><h3 id="ManagerProxyWakeChannelRequest.container_job" class="add-link hide-from-toc">1</h3></td>
            <td><code>container_job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
            <td><p>The job of the container that holds the other end of <code>container_channel</code>.</p>
</td>
        </tr>
        <tr id="ManagerProxyWakeChannelRequest.container_channel">
<td><h3 id="ManagerProxyWakeChannelRequest.container_channel" class="add-link hide-from-toc">2</h3></td>
            <td><code>container_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td><p>The channel endpoint that is connected to the container.</p>
</td>
        </tr>
        <tr id="ManagerProxyWakeChannelRequest.remote_channel">
<td><h3 id="ManagerProxyWakeChannelRequest.remote_channel" class="add-link hide-from-toc">3</h3></td>
            <td><code>remote_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td><p>The channel endpoint that is connected to a component outside the container.</p>
</td>
        </tr>
        <tr id="ManagerProxyWakeChannelRequest.resume_event">
<td><h3 id="ManagerProxyWakeChannelRequest.resume_event" class="add-link hide-from-toc">4</h3></td>
            <td><code>resume_event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>The event that will be signaled when a message appears on <code>container_channel</code> while the
container is suspended.</p>
</td>
        </tr>
        <tr id="ManagerProxyWakeChannelRequest.name">
<td><h3 id="ManagerProxyWakeChannelRequest.name" class="add-link hide-from-toc">5</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>The name of the proxy, used for debugging purposes.</p>
</td>
        </tr>
</table>

### ManagerRegisterWakeWatcherRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ManagerRegisterWakeWatcherRequest data-text="ManagerRegisterWakeWatcherRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=68)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ManagerRegisterWakeWatcherRequest.watcher">
<td><h3 id="ManagerRegisterWakeWatcherRequest.watcher" class="add-link hide-from-toc">1</h3></td>
            <td><code>watcher</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>The event that will be signaled when the container's wake status changes.</p>
</td>
        </tr>
</table>

### ManagerResumeRequest  {#ManagerResumeRequest data-text="ManagerResumeRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=18)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### ManagerSuspendContainerRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ManagerSuspendContainerRequest data-text="ManagerSuspendContainerRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=25)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ManagerSuspendContainerRequest.container_job">
<td><h3 id="ManagerSuspendContainerRequest.container_job" class="add-link hide-from-toc">1</h3></td>
            <td><code>container_job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
            <td><p>The job of the container to suspend.</p>
</td>
        </tr>
        <tr id="ManagerSuspendContainerRequest.wake_locks">
<td><h3 id="ManagerSuspendContainerRequest.wake_locks" class="add-link hide-from-toc">2</h3></td>
            <td><code>wake_locks</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>The event that is used to signal whether or not there are any active wake locks
in the container.</p>
</td>
        </tr>
</table>

### ManagerSuspendRequest  {#ManagerSuspendRequest data-text="ManagerSuspendRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=15)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### Manager_SuspendContainer_Response  {#Manager_SuspendContainer_Response data-text="Manager_SuspendContainer_Response"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=31)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_SuspendContainer_Response.suspend_time">
<td><h3 id="Manager_SuspendContainer_Response.suspend_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>suspend_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The amount of time spent in the suspend state.</p>
<p>It is used for tracking suspend stats in the Starnix kernel.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Manager_RegisterWakeWatcher_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_RegisterWakeWatcher_Result data-text="Manager_RegisterWakeWatcher_Result"}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=71)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_RegisterWakeWatcher_Result.response">
<td><h3 id="Manager_RegisterWakeWatcher_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_RegisterWakeWatcher_Response'>Manager_RegisterWakeWatcher_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_RegisterWakeWatcher_Result.framework_err">
<td><h3 id="Manager_RegisterWakeWatcher_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_SuspendContainer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_SuspendContainer_Result data-text="Manager_SuspendContainer_Result"}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=31)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_SuspendContainer_Result.response">
<td><h3 id="Manager_SuspendContainer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_SuspendContainer_Response'>Manager_SuspendContainer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_SuspendContainer_Result.err">
<td><h3 id="Manager_SuspendContainer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SuspendError'>SuspendError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_SuspendContainer_Result.framework_err">
<td><h3 id="Manager_SuspendContainer_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_Suspend_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_Suspend_Result data-text="Manager_Suspend_Result"}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=15)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_Suspend_Result.response">
<td><h3 id="Manager_Suspend_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_Suspend_Response'>Manager_Suspend_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_Suspend_Result.framework_err">
<td><h3 id="Manager_Suspend_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="PROXY_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=9">PROXY_NAME_LEN</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>
