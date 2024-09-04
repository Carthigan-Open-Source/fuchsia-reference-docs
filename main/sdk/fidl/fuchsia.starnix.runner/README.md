<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.starnix.runner

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Manager {#Manager}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=10)*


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

### Manager_SuspendContainer_Response  {#Manager_SuspendContainer_Response data-text="Manager_SuspendContainer_Response"}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=30)*

&lt;EMPTY&gt;

### Manager_Suspend_Response  {#Manager_Suspend_Response data-text="Manager_Suspend_Response"}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=13)*

&lt;EMPTY&gt;


## **ENUMS**

### SuspendError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SuspendError data-text="SuspendError"}
Type: <code>uint32</code>

*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=33)*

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

### ManagerResumeRequest  {#ManagerResumeRequest data-text="ManagerResumeRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=16)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### ManagerSuspendContainerRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ManagerSuspendContainerRequest data-text="ManagerSuspendContainerRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=23)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ManagerSuspendContainerRequest.container_job">
<td><h3 id="ManagerSuspendContainerRequest.container_job" class="add-link hide-from-toc">1</h3></td>
            <td><code>container_job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="ManagerSuspendContainerRequest.wake_locks">
<td><h3 id="ManagerSuspendContainerRequest.wake_locks" class="add-link hide-from-toc">2</h3></td>
            <td><code>wake_locks</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="ManagerSuspendContainerRequest.wake_event">
<td><h3 id="ManagerSuspendContainerRequest.wake_event" class="add-link hide-from-toc">3</h3></td>
            <td><code>wake_event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### ManagerSuspendRequest  {#ManagerSuspendRequest data-text="ManagerSuspendRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=13)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>


## **UNIONS**

### Manager_SuspendContainer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_SuspendContainer_Result data-text="Manager_SuspendContainer_Result"}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=30)*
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
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=13)*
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



