<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.system.state

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## SystemStateTransition {#SystemStateTransition}
*Defined in [fuchsia.system.state/system-state-transition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.system.state/system-state-transition.fidl;l=12)*
<p>Provides protocol for fetching relevant information during a system state transition.</p>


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



## **ENUMS**

### SystemPowerState [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SystemPowerState data-text="SystemPowerState"}
Type: <code>uint8</code>

*Defined in [fuchsia.system.state/system-state-transition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.system.state/system-state-transition.fidl;l=18)*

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





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_SYSTEM_POWER_STATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.system.state/system-state-transition.fidl;l=8">MAX_SYSTEM_POWER_STATES</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The number of variants of <code>SystemPowerState</code>.</p>
</td>
        </tr>
</table>
