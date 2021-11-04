<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.scheduler



## **PROTOCOLS**

## ProfileProvider {#ProfileProvider}
*Defined in [fuchsia.scheduler/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/profile.fidl;l=16)*



### GetCpuAffinityProfile {#ProfileProvider.GetCpuAffinityProfile}

<p>Obtain a handle for a profile that sets CPU affinity.</p>
<p>TODO(fxbug.dev/40858): This API will be deprecated and removed in the future, use
SetProfileByRole instead.</p>


#### Request {#ProfileProvider.GetCpuAffinityProfile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cpu_mask</code></td>
            <td>
                <code><a class='link' href='#CpuSet'>CpuSet</a></code>
            </td>
        </tr></table>


#### Response {#ProfileProvider.GetCpuAffinityProfile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>profile</code></td>
            <td>
                <code>handle&lt;profile&gt;?</code>
            </td>
        </tr></table>

### GetDeadlineProfile {#ProfileProvider.GetDeadlineProfile}

<p>Obtain a deadline profile handle.</p>
<p>TODO(fxbug.dev/40858): This API will be deprecated and removed in the future, use
SetProfileByRole instead.</p>


#### Request {#ProfileProvider.GetDeadlineProfile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>capacity</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>deadline</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>period</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response {#ProfileProvider.GetDeadlineProfile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>profile</code></td>
            <td>
                <code>handle&lt;profile&gt;?</code>
            </td>
        </tr></table>

### GetProfile {#ProfileProvider.GetProfile}

<p>Obtain a profile handle.</p>
<p>TODO(fxbug.dev/40858): This API will be deprecated and removed in the future, use
SetProfileByRole instead.</p>


#### Request {#ProfileProvider.GetProfile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>priority</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response {#ProfileProvider.GetProfile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>profile</code></td>
            <td>
                <code>handle&lt;profile&gt;?</code>
            </td>
        </tr></table>

### SetProfileByRole {#ProfileProvider.SetProfileByRole}

<p>Sets the given thread's profile based on the requested role. The exact
parameters of the profile are system dependent and may vary based on
device-specific tuning and/or runtime system goals.</p>


#### Request {#ProfileProvider.SetProfileByRole_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>thread</code></td>
            <td>
                <code>handle&lt;thread&gt;</code>
            </td>
        </tr><tr>
            <td><code>role</code></td>
            <td>
                <code>string[2048]</code>
            </td>
        </tr></table>


#### Response {#ProfileProvider.SetProfileByRole_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### CpuSet  {#CpuSet data-text="CpuSet"}
*Defined in [fuchsia.scheduler/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/profile.fidl;l=10)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CpuSet.mask">
            <td><code>mask</code></td>
            <td>
                <code>uint64[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













