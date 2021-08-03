<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.gpu.mali



## **PROTOCOLS**

## ArmMali {#ArmMali}
*Defined in [fuchsia.hardware.gpu.mali/mali.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.gpu.mali/mali.fidl;l=20)*

<p>Low-level protocol between ARM Mali GPU driver and low-level SoC driver.</p>


### EnterProtectedMode {#ArmMali.EnterProtectedMode}

<p>Cause the GPU to enter protected mode. All buses must be idle and the L2
cache cleared before executing this command.</p>


#### Request {#ArmMali.EnterProtectedMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ArmMali.EnterProtectedMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### FinishExitProtectedMode {#ArmMali.FinishExitProtectedMode}

<p>Allows the GPU to access non-protected memory. Must only be called after
StartExitProtectedMode. The RESET_COMPLETED bit in the GPU_IRQ_RAWSTAT
register must be set while this is called.</p>


#### Request {#ArmMali.FinishExitProtectedMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ArmMali.FinishExitProtectedMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetProperties {#ArmMali.GetProperties}



#### Request {#ArmMali.GetProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ArmMali.GetProperties_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#MaliProperties'>MaliProperties</a></code>
            </td>
        </tr></table>

### StartExitProtectedMode {#ArmMali.StartExitProtectedMode}

<p>Start the process of exiting protected mode. All buses must be idle and
the L2 cache cleared before executing this command. The GPU will not be
able to access any memory after this command is complete and will be
reset. The driver must wait for the reset to complete then call
FinishExitProtectedMode().</p>


#### Request {#ArmMali.StartExitProtectedMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ArmMali.StartExitProtectedMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### MaliProperties  {#MaliProperties data-text="MaliProperties"}
*Defined in [fuchsia.hardware.gpu.mali/mali.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.gpu.mali/mali.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MaliProperties.supports_protected_mode">
            <td><code>supports_protected_mode</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MaliProperties.use_protected_mode_callbacks">
            <td><code>use_protected_mode_callbacks</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the driver should use Enter/StartExit/FinishExit protected mode
callbacks rather than entering protected mode directly with register
writes.</p>

</td>
            <td>No default</td>
        </tr>
</table>













