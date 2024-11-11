<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.system.state

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## SystemStateTransition {#SystemStateTransition}
*Defined in [fuchsia.system.state/system-state-transition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.system.state/system-state-transition.fidl;l=14)*
<p>Provides protocol for fetching relevant information during a system state transition.</p>


### GetMexecZbis {#SystemStateTransition.GetMexecZbis}

<p>When the system termination state is MEXEC, in the course of shutting
down, driver_manager will perform an mexec itself after suspending all
drivers. This method allows driver manager to fetch the kernel and
data ZBIs to be passed to zx_system_mexec().</p>
<p>This method only should only be invoked in the case MEXEC shutdown.</p>
<p>It is expected that the ZBI items specified by
<code>zx_system_mexec_payload_get()</code> have not yet been appended to the
provided data ZBI.</p>
<p>Returns</p>
<ul>
<li>ZX_ERR_BAD_STATE: The termination system state is not set to MEXEC.</li>
</ul>



#### Request {#SystemStateTransition.GetMexecZbis_Request}

&lt;EMPTY&gt;


#### Response {#SystemStateTransition.GetMexecZbis_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SystemStateTransition_GetMexecZbis_Result'>SystemStateTransition_GetMexecZbis_Result</a></code>
            </td>
        </tr>
</table>

### GetTerminationSystemState {#SystemStateTransition.GetTerminationSystemState}

<p>Gets the termination state.</p>



#### Request {#SystemStateTransition.GetTerminationSystemState_Request}

&lt;EMPTY&gt;


#### Response {#SystemStateTransition.GetTerminationSystemState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#SystemPowerState'>SystemPowerState</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### SystemStateTransition_GetMexecZbis_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SystemStateTransition_GetMexecZbis_Response data-text="SystemStateTransition_GetMexecZbis_Response"}
*Defined in [fuchsia.system.state/system-state-transition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.system.state/system-state-transition.fidl;l=45)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SystemStateTransition_GetMexecZbis_Response.kernel_zbi">
            <td><code>kernel_zbi</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SystemStateTransition_GetMexecZbis_Response.data_zbi">
            <td><code>data_zbi</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### SystemPowerState [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SystemPowerState data-text="SystemPowerState"}
Type: <code>uint8</code>

*Defined in [fuchsia.system.state/system-state-transition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.system.state/system-state-transition.fidl;l=20)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SystemPowerState.FULLY_ON">
<td><h3 id="SystemPowerState.FULLY_ON" class="add-link hide-from-toc">FULLY_ON</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SystemPowerState.REBOOT">
<td><h3 id="SystemPowerState.REBOOT" class="add-link hide-from-toc">REBOOT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="SystemPowerState.REBOOT_BOOTLOADER">
<td><h3 id="SystemPowerState.REBOOT_BOOTLOADER" class="add-link hide-from-toc">REBOOT_BOOTLOADER</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="SystemPowerState.REBOOT_RECOVERY">
<td><h3 id="SystemPowerState.REBOOT_RECOVERY" class="add-link hide-from-toc">REBOOT_RECOVERY</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="SystemPowerState.POWEROFF">
<td><h3 id="SystemPowerState.POWEROFF" class="add-link hide-from-toc">POWEROFF</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="SystemPowerState.MEXEC">
<td><h3 id="SystemPowerState.MEXEC" class="add-link hide-from-toc">MEXEC</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="SystemPowerState.SUSPEND_RAM">
<td><h3 id="SystemPowerState.SUSPEND_RAM" class="add-link hide-from-toc">SUSPEND_RAM</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="SystemPowerState.REBOOT_KERNEL_INITIATED">
<td><h3 id="SystemPowerState.REBOOT_KERNEL_INITIATED" class="add-link hide-from-toc">REBOOT_KERNEL_INITIATED</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
</table>



## **UNIONS**

### SystemStateTransition_GetMexecZbis_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SystemStateTransition_GetMexecZbis_Result data-text="SystemStateTransition_GetMexecZbis_Result"}
*Defined in [fuchsia.system.state/system-state-transition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.system.state/system-state-transition.fidl;l=45)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SystemStateTransition_GetMexecZbis_Result.response">
<td><h3 id="SystemStateTransition_GetMexecZbis_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SystemStateTransition_GetMexecZbis_Response'>SystemStateTransition_GetMexecZbis_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SystemStateTransition_GetMexecZbis_Result.err">
<td><h3 id="SystemStateTransition_GetMexecZbis_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_SYSTEM_POWER_STATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.system.state/system-state-transition.fidl;l=10">MAX_SYSTEM_POWER_STATES</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The number of variants of <code>SystemPowerState</code>.</p>
</td>
        </tr>
</table>
