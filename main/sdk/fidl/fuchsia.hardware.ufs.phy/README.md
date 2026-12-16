<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.ufs.phy

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## UfsPhy {#UfsPhy}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=75)*


### GetProperties {#UfsPhy.GetProperties}

<p>Returns the PHY driver's static capabilities. The controller driver calls this once at
initialization to decide which power-management features it may use. A PHY driver that
does not implement this method is treated as supporting none of the optional features.</p>



#### Request {#UfsPhy.GetProperties_Request}

&lt;EMPTY&gt;


#### Response {#UfsPhy.GetProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_GetProperties_Result'>UfsPhy_GetProperties_Result</a></code>
            </td>
        </tr>
</table>

### Init {#UfsPhy.Init}

<p>Performs UFS PHY initialization after the host controller is enabled (<code>HCE = 1</code>) and before
link startup. The PHY must be in <code>ACTIVE</code>.</p>
<p>On failure, the PHY may power itself down and be left in <code>POWER_DOWN</code> without the caller
having stopped the host controller (the <code>HCE = 0</code> precondition of <code>POWER_DOWN</code> applies
only to <code>SetPowerState</code>). The caller must not access UFSHCI registers or call <code>Init</code>
again until a later <code>SetPowerState(ACTIVE)</code> call succeeds.</p>



#### Request {#UfsPhy.Init_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ufs_hci</code></td>
            <td>
                <code>client_end:<a class='link' href='#Ufshci'>Ufshci</a></code>
            </td>
        </tr>
</table>


#### Response {#UfsPhy.Init_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_Init_Result'>UfsPhy_Init_Result</a></code>
            </td>
        </tr>
</table>

### PrePowerModeChange {#UfsPhy.PrePowerModeChange}

<p>Performs PHY calibration and configuration prior to a power mode or gear change.</p>
<p>Requires <code>ACTIVE</code> after <code>Init</code> has succeeded. On failure, the PHY remains in <code>ACTIVE</code>.</p>



#### Request {#UfsPhy.PrePowerModeChange_Request}

&lt;EMPTY&gt;


#### Response {#UfsPhy.PrePowerModeChange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_PrePowerModeChange_Result'>UfsPhy_PrePowerModeChange_Result</a></code>
            </td>
        </tr>
</table>

### SetPowerState {#UfsPhy.SetPowerState}

<p>Transitions the PHY to <code>state</code>. See <a class='link' href='#PowerState'>PowerState</a> for the hardware preconditions of each
target state.</p>
<h2>Power States and Held Resources</h2>
<p>Each lower power state holds a strict subset of the resources held by the state above it:</p>
<p>| State             | Power Domains | Core Clocks &amp; Rails | M-PHY Low-V Rail | Aux Clock |
|-------------------|---------------|---------------------|------------------|-----------|
| <code>ACTIVE</code>          | ON            | ON                  | ON               | ON        |
| <code>LINK_IDLE</code>       | ON            | ON                  | ON               | OFF       |
| <code>HIBERNATE_SLEEP</code> | ON            | ON                  | OFF              | OFF       |
| <code>POWER_DOWN</code>      | OFF           | OFF                 | OFF              | OFF       |</p>
<h2>Allowed Transitions</h2>
<ul>
<li><strong>Same state (<code>S -&gt; S</code>)</strong>: Always idempotent; returns <code>ZX_OK</code> without modifying hardware.</li>
<li><strong>Higher power to lower power (<code>ACTIVE -&gt; LINK_IDLE</code>, <code>ACTIVE/LINK_IDLE -&gt; HIBERNATE_SLEEP</code>, or <code>ACTIVE/LINK_IDLE/HIBERNATE_SLEEP -&gt; POWER_DOWN</code>)</strong>: Allowed.
Releases the additional resources not required in the target state.</li>
<li><strong>Any lower power state to <code>ACTIVE</code> (<code>LINK_IDLE/HIBERNATE_SLEEP/POWER_DOWN -&gt; ACTIVE</code>)</strong>:
Allowed. Restores all resources required for <code>ACTIVE</code>.</li>
<li><strong>Lower power to a higher non-<code>ACTIVE</code> state (<code>POWER_DOWN -&gt; LINK_IDLE</code>, <code>POWER_DOWN -&gt; HIBERNATE_SLEEP</code>, or <code>HIBERNATE_SLEEP -&gt; LINK_IDLE</code>)</strong>: Rejected with <code>ZX_ERR_BAD_STATE</code>.
The caller must transition to <code>ACTIVE</code> first.</li>
</ul>
<h2>Error Semantics</h2>
<ul>
<li><strong>Transitions to <code>ACTIVE</code>, <code>LINK_IDLE</code>, or <code>HIBERNATE_SLEEP</code></strong>: On failure, the PHY state
is unspecified, except that resources held by the lower-power of the previous and
requested states remain undisturbed (in particular, a failure when neither state is
<code>POWER_DOWN</code> does not enter <code>POWER_DOWN</code> or require <code>Init</code> after recovery). The caller
must not access UFSHCI registers until a later <code>SetPowerState(ACTIVE)</code> call succeeds.
That call restores every resource <code>ACTIVE</code> requires without disrupting unaffected
resources, even if the PHY was in <code>ACTIVE</code> before the failed call. Similarly, once the
host controller is stopped (<code>HCE = 0</code>), a later <code>SetPowerState(POWER_DOWN)</code> call powers
down every resource that may be on, even if the PHY was in <code>POWER_DOWN</code> before the failed
call.</li>
<li><strong>Unsupported state</strong>: A PHY that does not implement <code>LINK_IDLE</code> or <code>HIBERNATE_SLEEP</code>
returns <code>ZX_ERR_NOT_SUPPORTED</code> before it changes any hardware and stays in its previous
state. This is not a failed transition.</li>
<li><strong>Transitions to <code>POWER_DOWN</code></strong>: Every power-down step is attempted even if an earlier
step fails, the first error is returned, and the PHY transitions to <code>POWER_DOWN</code>.</li>
</ul>
<h2>Reentrancy</h2>
<p>The UFS driver may call <code>SetPowerState</code> while holding the locks that serialize its own
UIC traffic (it does so for the <code>ACTIVE</code> and <code>LINK_IDLE</code> votes issued around doorbells and
interrupts). Implementations must therefore complete <code>SetPowerState</code> without calling back
into <code>Ufshci</code> (<code>DmeGet</code>/<code>DmeSet</code>); any DME work belongs in <code>Init</code> or <code>PrePowerModeChange</code>.</p>



#### Request {#UfsPhy.SetPowerState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#PowerState'>PowerState</a></code>
            </td>
        </tr>
</table>


#### Response {#UfsPhy.SetPowerState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_SetPowerState_Result'>UfsPhy_SetPowerState_Result</a></code>
            </td>
        </tr>
</table>

## Ufshci {#Ufshci}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=54)*
<p>Interface provided by the UFS MAC (controller driver) to the PHY driver,
allowing the PHY driver to send UIC commands (like DME_SET) or access
MAC-level registers required for PHY initialization.</p>


### DmeGet {#Ufshci.DmeGet}

<p>Send a UIC DME_GET command to the UFS controller.
If the MIB attribute's value has not been set via the DME_SET command, a hardware reset
default value is returned by the device.
For invalid mib_attribute or gen_selector_index values, a ZX_ERR_INTERNAL error is returned.</p>



#### Request {#Ufshci.DmeGet_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>mib_attribute</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
        <tr>
            <td><code>gen_selector_index</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
</table>


#### Response {#Ufshci.DmeGet_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Ufshci_DmeGet_Result'>Ufshci_DmeGet_Result</a></code>
            </td>
        </tr>
</table>

### DmeSet {#Ufshci.DmeSet}

<p>Send a UIC DME_SET command to the UFS controller.</p>



#### Request {#Ufshci.DmeSet_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>mib_attribute</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
        <tr>
            <td><code>gen_selector_index</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Ufshci.DmeSet_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Ufshci_DmeSet_Result'>Ufshci_DmeSet_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### UfsPhy_Init_Response  {#UfsPhy_Init_Response data-text="UfsPhy_Init_Response"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=85)*

&lt;EMPTY&gt;

### UfsPhy_PrePowerModeChange_Response  {#UfsPhy_PrePowerModeChange_Response data-text="UfsPhy_PrePowerModeChange_Response"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=90)*

&lt;EMPTY&gt;

### UfsPhy_SetPowerState_Response  {#UfsPhy_SetPowerState_Response data-text="UfsPhy_SetPowerState_Response"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=154)*

&lt;EMPTY&gt;

### Ufshci_DmeGet_Response  {#Ufshci_DmeGet_Response data-text="Ufshci_DmeGet_Response"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=69)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Ufshci_DmeGet_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Ufshci_DmeSet_Response  {#Ufshci_DmeSet_Response data-text="Ufshci_DmeSet_Response"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=60)*

&lt;EMPTY&gt;


## **ENUMS**

### PowerState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PowerState data-text="PowerState"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=11)*
<p>Operating power states of the UFS PHY, ordered from highest to lowest power consumption.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PowerState.ACTIVE">
<td><h3 id="PowerState.ACTIVE" class="add-link hide-from-toc">ACTIVE</h3></td>
            <td><code>1</code></td>
            <td><p>All PHY power domains, regulators, and auxiliary clocks are enabled; UFSHCI registers and
the UniPro link are accessible.</p>
<p>A newly started PHY begins in <code>ACTIVE</code> (before <code>Init</code> has succeeded, so <code>LINK_IDLE</code> and
<code>HIBERNATE_SLEEP</code> are still rejected with <code>ZX_ERR_BAD_STATE</code>). Can be entered from any
state with no hardware preconditions. When waking from <code>POWER_DOWN</code>, the caller must
subsequently re-enable the host controller (<code>HCE = 1</code>) and call <code>Init</code> to re-initialize
the M-PHY before starting the link.</p>
</td>
        </tr>
        <tr id="PowerState.LINK_IDLE">
<td><h3 id="PowerState.LINK_IDLE" class="add-link hide-from-toc">LINK_IDLE</h3></td>
            <td><code>2</code></td>
            <td><p>The UniPro link is idle in Autonomous Hibernate (AH8) with no in-flight UFSHCI commands or
register accesses. Auxiliary clocks may be gated while all power rails and domains remain
enabled.</p>
<p>Preconditions: Can only be entered from <code>ACTIVE</code> after <code>Init</code> has succeeded. The UniPro
link must be in Autonomous Hibernate (AH8) with no in-flight UFSHCI commands or concurrent
register accesses. While in <code>LINK_IDLE</code>, UFSHCI registers must not be accessed.</p>
</td>
        </tr>
        <tr id="PowerState.HIBERNATE_SLEEP">
<td><h3 id="PowerState.HIBERNATE_SLEEP" class="add-link hide-from-toc">HIBERNATE_SLEEP</h3></td>
            <td><code>3</code></td>
            <td><p>The UFS device is in Sleep (<code>START STOP UNIT</code>) and the UniPro link is in software Hibern8
(<code>DME_HIBERNATE_ENTER</code>). Low-voltage M-PHY analog supplies and auxiliary clocks may be
disabled while device <code>VCC</code> and core power domains remain powered so wake to <code>ACTIVE</code> does
not require link re-startup.</p>
<p>Preconditions: Can only be entered from <code>ACTIVE</code> or <code>LINK_IDLE</code> after <code>Init</code> has succeeded.
The UFS device must be in Sleep (<code>START STOP UNIT</code>) and the UniPro link must be in software
Hibern8 (<code>DME_HIBERNATE_ENTER</code>). While in <code>HIBERNATE_SLEEP</code>, UFSHCI registers must not be
accessed and <code>DME_HIBERNATE_EXIT</code> must not be issued.</p>
</td>
        </tr>
        <tr id="PowerState.POWER_DOWN">
<td><h3 id="PowerState.POWER_DOWN" class="add-link hide-from-toc">POWER_DOWN</h3></td>
            <td><code>4</code></td>
            <td><p>The host controller is stopped (<code>HCE = 0</code>) and all UFS device rails, PHY resets,
regulators, clocks, and power domains are powered down.</p>
<p>Preconditions: Can be entered from any state after the caller has stopped the host
controller (<code>HCE = 0</code>). While in <code>POWER_DOWN</code>, UFSHCI registers must not be accessed and
<code>Ufshci</code> calls fail with <code>ZX_ERR_BAD_STATE</code>.</p>
</td>
        </tr>
</table>


## **TABLES**

### UfsPhy_GetProperties_Response  {#UfsPhy_GetProperties_Response data-text="UfsPhy_GetProperties_Response"}


*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=95)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UfsPhy_GetProperties_Response.supports_suspend_resume">
<td><h3 id="UfsPhy_GetProperties_Response.supports_suspend_resume" class="add-link hide-from-toc">1</h3></td>
            <td><code>supports_suspend_resume</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether <code>POWER_DOWN</code> suspend and resume are implemented, i.e. the PHY can power down
the UFS device, PHY, and host controller power domains and bring them back up. When
unset or false the controller driver only uses link hibernation for system suspend.</p>
</td>
        </tr>
</table>


## **UNIONS**

### UfsPhy_GetProperties_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UfsPhy_GetProperties_Result data-text="UfsPhy_GetProperties_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=95)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UfsPhy_GetProperties_Result.response">
<td><h3 id="UfsPhy_GetProperties_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_GetProperties_Response'>UfsPhy_GetProperties_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UfsPhy_GetProperties_Result.framework_err">
<td><h3 id="UfsPhy_GetProperties_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UfsPhy_Init_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UfsPhy_Init_Result data-text="UfsPhy_Init_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=85)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UfsPhy_Init_Result.response">
<td><h3 id="UfsPhy_Init_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_Init_Response'>UfsPhy_Init_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UfsPhy_Init_Result.err">
<td><h3 id="UfsPhy_Init_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UfsPhy_Init_Result.framework_err">
<td><h3 id="UfsPhy_Init_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UfsPhy_PrePowerModeChange_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UfsPhy_PrePowerModeChange_Result data-text="UfsPhy_PrePowerModeChange_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=90)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UfsPhy_PrePowerModeChange_Result.response">
<td><h3 id="UfsPhy_PrePowerModeChange_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_PrePowerModeChange_Response'>UfsPhy_PrePowerModeChange_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UfsPhy_PrePowerModeChange_Result.err">
<td><h3 id="UfsPhy_PrePowerModeChange_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UfsPhy_PrePowerModeChange_Result.framework_err">
<td><h3 id="UfsPhy_PrePowerModeChange_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UfsPhy_SetPowerState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UfsPhy_SetPowerState_Result data-text="UfsPhy_SetPowerState_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=154)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UfsPhy_SetPowerState_Result.response">
<td><h3 id="UfsPhy_SetPowerState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_SetPowerState_Response'>UfsPhy_SetPowerState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UfsPhy_SetPowerState_Result.err">
<td><h3 id="UfsPhy_SetPowerState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UfsPhy_SetPowerState_Result.framework_err">
<td><h3 id="UfsPhy_SetPowerState_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Ufshci_DmeGet_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Ufshci_DmeGet_Result data-text="Ufshci_DmeGet_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=69)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Ufshci_DmeGet_Result.response">
<td><h3 id="Ufshci_DmeGet_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Ufshci_DmeGet_Response'>Ufshci_DmeGet_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Ufshci_DmeGet_Result.err">
<td><h3 id="Ufshci_DmeGet_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Ufshci_DmeGet_Result.framework_err">
<td><h3 id="Ufshci_DmeGet_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Ufshci_DmeSet_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Ufshci_DmeSet_Result data-text="Ufshci_DmeSet_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=60)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Ufshci_DmeSet_Result.response">
<td><h3 id="Ufshci_DmeSet_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Ufshci_DmeSet_Response'>Ufshci_DmeSet_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Ufshci_DmeSet_Result.err">
<td><h3 id="Ufshci_DmeSet_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Ufshci_DmeSet_Result.framework_err">
<td><h3 id="Ufshci_DmeSet_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=157)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="phy">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=158">phy</a></td>
            <td>
                <code>fuchsia.hardware.ufs.phy/UfsPhy</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="inline_crypto">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=159">inline_crypto</a></td>
            <td>
                <code>fuchsia.hardware.inlineencryption/Controller</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
