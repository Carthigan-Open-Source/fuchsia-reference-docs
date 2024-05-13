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

<p>Suspends all the running Starnix kernels.</p>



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





## **TABLES**

### ManagerResumeRequest  {#ManagerResumeRequest data-text="ManagerResumeRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=13)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### ManagerSuspendRequest  {#ManagerSuspendRequest data-text="ManagerSuspendRequest"}


*Defined in [fuchsia.starnix.runner/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.runner/manager.fidl;l=10)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>




