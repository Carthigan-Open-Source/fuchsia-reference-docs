<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.starnix.runner

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Manager {#Manager}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=8)*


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


## **STRUCTS**

### Manager_Suspend_Response  {#Manager_Suspend_Response data-text="Manager_Suspend_Response"}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=11)*

&lt;EMPTY&gt;



## **TABLES**

### ManagerResumeRequest  {#ManagerResumeRequest data-text="ManagerResumeRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=14)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### ManagerSuspendRequest  {#ManagerSuspendRequest data-text="ManagerSuspendRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=11)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>


## **UNIONS**

### Manager_Suspend_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_Suspend_Result data-text="Manager_Suspend_Result"}
*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=11)*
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



