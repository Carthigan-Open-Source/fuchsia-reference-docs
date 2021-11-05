<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.tpm.cr50



## **PROTOCOLS**

## Cr50 {#Cr50}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=186)*



### CcdGetInfo {#Cr50.CcdGetInfo}

<p>Get information about the current state of case-closed debugging.</p>


#### Request {#Cr50.CcdGetInfo_Request}
&lt;EMPTY&gt;


#### Response {#Cr50.CcdGetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Cr50_CcdGetInfo_Result'>Cr50_CcdGetInfo_Result</a></code>
            </td>
        </tr></table>

### CcdLock {#Cr50.CcdLock}

<p>Lock case-closed debugging.</p>


#### Request {#Cr50.CcdLock_Request}
&lt;EMPTY&gt;


#### Response {#Cr50.CcdLock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Cr50_CcdLock_Result'>Cr50_CcdLock_Result</a></code>
            </td>
        </tr></table>

### CcdOpen {#Cr50.CcdOpen}

<p>Put case-closed debugging into the OPEN state.
See |CcdState| for a description of what each state means.</p>


#### Request {#Cr50.CcdOpen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>password</code></td>
            <td>
                <code>string[512]?</code>
            </td>
        </tr></table>


#### Response {#Cr50.CcdOpen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Cr50_CcdOpen_Result'>Cr50_CcdOpen_Result</a></code>
            </td>
        </tr></table>

### CcdUnlock {#Cr50.CcdUnlock}

<p>Put case-closed debugging into the UNLOCKED state.
See |CcdState| for a description of what each state means.</p>


#### Request {#Cr50.CcdUnlock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>password</code></td>
            <td>
                <code>string[512]?</code>
            </td>
        </tr></table>


#### Response {#Cr50.CcdUnlock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Cr50_CcdUnlock_Result'>Cr50_CcdUnlock_Result</a></code>
            </td>
        </tr></table>

### WpGetState {#Cr50.WpGetState}

<p>Get the current state of the AP BIOS flash write protect.</p>


#### Request {#Cr50.WpGetState_Request}
&lt;EMPTY&gt;


#### Response {#Cr50.WpGetState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Cr50_WpGetState_Result'>Cr50_WpGetState_Result</a></code>
            </td>
        </tr></table>

## PhysicalPresenceNotifier {#PhysicalPresenceNotifier}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=246)*

<p>Protocol used to notify client of a pending physical presence event.
This protocol has no form of backpressure because it is not expected to
generate a large number of messages. An unlock or open will usually result in less
than 20 messages.</p>


### OnChange {#PhysicalPresenceNotifier.OnChange}

<p>Called when the PP check has changed state.
If CLOSED is the first event sent, it means that no PP check was necessary
(i.e. CCD is already open). However, if CLOSED isn't the first event
sent, then CLOSED indicates that the PP check timed out.</p>




#### Response {#PhysicalPresenceNotifier.OnChange_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#PhysicalPresenceEvent'>PhysicalPresenceEvent</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### CcdCapabilitySetting  {#CcdCapabilitySetting data-text="CcdCapabilitySetting"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=115)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CcdCapabilitySetting.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#CcdCapability'>CcdCapability</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CcdCapabilitySetting.current_state">
            <td><code>current_state</code></td>
            <td>
                <code><a class='link' href='#CcdCapabilityState'>CcdCapabilityState</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CcdCapabilitySetting.default_state">
            <td><code>default_state</code></td>
            <td>
                <code><a class='link' href='#CcdCapabilityState'>CcdCapabilityState</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CcdInfo  {#CcdInfo data-text="CcdInfo"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=149)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CcdInfo.capabilities">
            <td><code>capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CcdCapabilitySetting'>CcdCapabilitySetting</a>&gt;[32]</code>
            </td>
            <td><p>CCD capability settings.</p>

</td>
            <td>No default</td>
        </tr><tr id="CcdInfo.flags">
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#CcdFlags'>CcdFlags</a></code>
            </td>
            <td><p>CCD flags.</p>

</td>
            <td>No default</td>
        </tr><tr id="CcdInfo.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#CcdState'>CcdState</a></code>
            </td>
            <td><p>Current CCD state, some bits configurable.</p>

</td>
            <td>No default</td>
        </tr><tr id="CcdInfo.indicator">
            <td><code>indicator</code></td>
            <td>
                <code><a class='link' href='#CcdIndicator'>CcdIndicator</a></code>
            </td>
            <td><p>Indicates internal CCD state.</p>

</td>
            <td>No default</td>
        </tr><tr id="CcdInfo.force_disabled">
            <td><code>force_disabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if CCD is forcibly disabled.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Cr50_CcdGetInfo_Response  {#Cr50_CcdGetInfo_Response data-text="Cr50_CcdGetInfo_Response"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=188)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Cr50_CcdGetInfo_Response.rc">
            <td><code>rc</code></td>
            <td>
                <code><a class='link' href='#Cr50Rc'>Cr50Rc</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Cr50_CcdGetInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#CcdInfo'>CcdInfo</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Cr50_CcdLock_Response  {#Cr50_CcdLock_Response data-text="Cr50_CcdLock_Response"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=194)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Cr50_CcdLock_Response.rc">
            <td><code>rc</code></td>
            <td>
                <code><a class='link' href='#Cr50Rc'>Cr50Rc</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Cr50_CcdOpen_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Cr50_CcdOpen_Response data-text="Cr50_CcdOpen_Response"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=202)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Cr50_CcdOpen_Response.rc">
            <td><code>rc</code></td>
            <td>
                <code><a class='link' href='#Cr50Rc'>Cr50Rc</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Cr50_CcdOpen_Response.presence_checker">
            <td><code>presence_checker</code></td>
            <td>
                <code><a class='link' href='#PhysicalPresenceNotifier'>PhysicalPresenceNotifier</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Cr50_CcdUnlock_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Cr50_CcdUnlock_Response data-text="Cr50_CcdUnlock_Response"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=211)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Cr50_CcdUnlock_Response.rc">
            <td><code>rc</code></td>
            <td>
                <code><a class='link' href='#Cr50Rc'>Cr50Rc</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Cr50_CcdUnlock_Response.presence_checker">
            <td><code>presence_checker</code></td>
            <td>
                <code><a class='link' href='#PhysicalPresenceNotifier'>PhysicalPresenceNotifier</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Cr50_WpGetState_Response  {#Cr50_WpGetState_Response data-text="Cr50_WpGetState_Response"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=217)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Cr50_WpGetState_Response.rc">
            <td><code>rc</code></td>
            <td>
                <code><a class='link' href='#Cr50Rc'>Cr50Rc</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Cr50_WpGetState_Response.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#WpState'>WpState</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### CcdCapability [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CcdCapability}
Type: <code>uint32</code>

*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=60)*

<p>Case-closed debugging capabilities.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CcdCapability.GSC_RX_AP_TX">
            <td><code>GSC_RX_AP_TX</code></td>
            <td><code>0</code></td>
            <td><p>UART from AP.</p>

</td>
        </tr><tr id="CcdCapability.GSC_TX_AP_RX">
            <td><code>GSC_TX_AP_RX</code></td>
            <td><code>1</code></td>
            <td><p>UART to AP.</p>

</td>
        </tr><tr id="CcdCapability.GSC_RX_EC_TX">
            <td><code>GSC_RX_EC_TX</code></td>
            <td><code>2</code></td>
            <td><p>UART from EC.</p>

</td>
        </tr><tr id="CcdCapability.GSC_TX_EC_RX">
            <td><code>GSC_TX_EC_RX</code></td>
            <td><code>3</code></td>
            <td><p>UART to EC.</p>

</td>
        </tr><tr id="CcdCapability.AP_FLASH">
            <td><code>AP_FLASH</code></td>
            <td><code>4</code></td>
            <td><p>Access to AP SPI flash.</p>

</td>
        </tr><tr id="CcdCapability.EC_FLASH">
            <td><code>EC_FLASH</code></td>
            <td><code>5</code></td>
            <td><p>Access to EC flash.</p>

</td>
        </tr><tr id="CcdCapability.OVERRIDE_WP">
            <td><code>OVERRIDE_WP</code></td>
            <td><code>6</code></td>
            <td><p>Override WP (temporarily or at boot).</p>

</td>
        </tr><tr id="CcdCapability.REBOOT_EC_AP">
            <td><code>REBOOT_EC_AP</code></td>
            <td><code>7</code></td>
            <td><p>Reboot EC/AP.</p>

</td>
        </tr><tr id="CcdCapability.GSC_FULL_CONSOLE">
            <td><code>GSC_FULL_CONSOLE</code></td>
            <td><code>8</code></td>
            <td><p>Allow access to full console.</p>

</td>
        </tr><tr id="CcdCapability.UNLOCK_NO_REBOOT">
            <td><code>UNLOCK_NO_REBOOT</code></td>
            <td><code>9</code></td>
            <td><p>Unlock/open CCD without AP reboot.</p>

</td>
        </tr><tr id="CcdCapability.UNLOCK_NO_SHORT_PP">
            <td><code>UNLOCK_NO_SHORT_PP</code></td>
            <td><code>10</code></td>
            <td><p>Unlock/open CCD without short physical presence check.</p>

</td>
        </tr><tr id="CcdCapability.OPEN_NO_TPM_WIPE">
            <td><code>OPEN_NO_TPM_WIPE</code></td>
            <td><code>11</code></td>
            <td><p>Open CCD without TPM wipe.</p>

</td>
        </tr><tr id="CcdCapability.OPEN_NO_LONG_PP">
            <td><code>OPEN_NO_LONG_PP</code></td>
            <td><code>12</code></td>
            <td><p>Open TPM without long physical presence check.</p>

</td>
        </tr><tr id="CcdCapability.BATTERY_BYPASS_PP">
            <td><code>BATTERY_BYPASS_PP</code></td>
            <td><code>13</code></td>
            <td><p>Allow disconnecting the battery to bypass the physical presence check.</p>

</td>
        </tr><tr id="CcdCapability.UNUSED">
            <td><code>UNUSED</code></td>
            <td><code>14</code></td>
            <td><p>Unused.</p>

</td>
        </tr><tr id="CcdCapability.I2C">
            <td><code>I2C</code></td>
            <td><code>15</code></td>
            <td><p>Access I2C via USB.</p>

</td>
        </tr><tr id="CcdCapability.FLASH_READ">
            <td><code>FLASH_READ</code></td>
            <td><code>16</code></td>
            <td><p>Read-only access to hash or dump EC/AP flash.</p>

</td>
        </tr><tr id="CcdCapability.OPEN_NO_DEV_MODE">
            <td><code>OPEN_NO_DEV_MODE</code></td>
            <td><code>17</code></td>
            <td><p>Open CCD without developer mode enabled.</p>

</td>
        </tr><tr id="CcdCapability.OPEN_FROM_USB">
            <td><code>OPEN_FROM_USB</code></td>
            <td><code>18</code></td>
            <td><p>Open CCD from USB.</p>

</td>
        </tr><tr id="CcdCapability.OVERRIDE_BATTERY_STATE">
            <td><code>OVERRIDE_BATTERY_STATE</code></td>
            <td><code>19</code></td>
            <td><p>Override battery presence temporarily or at boot.</p>

</td>
        </tr></table>

### CcdCapabilityState [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CcdCapabilityState}
Type: <code>uint32</code>

*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=104)*

<p>Represents the state of a CCD capability.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CcdCapabilityState.DEFAULT">
            <td><code>DEFAULT</code></td>
            <td><code>0</code></td>
            <td><p>Default value.</p>

</td>
        </tr><tr id="CcdCapabilityState.ALWAYS">
            <td><code>ALWAYS</code></td>
            <td><code>1</code></td>
            <td><p>Always available, even if locked.</p>

</td>
        </tr><tr id="CcdCapabilityState.UNLESS_LOCKED">
            <td><code>UNLESS_LOCKED</code></td>
            <td><code>2</code></td>
            <td><p>Available unless locked. (i.e. in UNLOCKED or OPEN states).</p>

</td>
        </tr><tr id="CcdCapabilityState.IF_OPENED">
            <td><code>IF_OPENED</code></td>
            <td><code>3</code></td>
            <td><p>Only available if opened.</p>

</td>
        </tr></table>

### CcdState [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CcdState}
Type: <code>uint8</code>

*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=43)*

<p>State of case-closed debugging features on this device.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CcdState.LOCKED">
            <td><code>LOCKED</code></td>
            <td><code>0</code></td>
            <td><p>Locked. CCD configuration is read-only. ALWAYS capabilities are
available.</p>

</td>
        </tr><tr id="CcdState.UNLOCKED">
            <td><code>UNLOCKED</code></td>
            <td><code>1</code></td>
            <td><p>Unlocked:</p>
<ul>
<li>Requires a short physical presence check.</li>
<li>CCD password can be changed (unless it was set with CCD open).</li>
<li>Limited access to CCD configuration (can toggle capabilities between
ALWAYS and UNLESS_LOCKED, but cannot set flags or change OPEN
capabilities).</li>
</ul>

</td>
        </tr><tr id="CcdState.OPEN">
            <td><code>OPEN</code></td>
            <td><code>2</code></td>
            <td><p>Opened. Full access to all CCD capabilities and configuration.
Requires a long physical presence check.</p>

</td>
        </tr></table>

### Cr50Status [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Cr50Status}
Type: <code>uint8</code>

*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=13)*

<p>Vendor-specific TPM response codes.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Cr50Status.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td><p>Command succeeded.</p>

</td>
        </tr><tr id="Cr50Status.BOGUS_ARGS">
            <td><code>BOGUS_ARGS</code></td>
            <td><code>1</code></td>
            <td><p>Incorrect parameters.</p>

</td>
        </tr><tr id="Cr50Status.READ_FLASH_FAIL">
            <td><code>READ_FLASH_FAIL</code></td>
            <td><code>2</code></td>
            <td><p>Failed while reading from flash.</p>

</td>
        </tr><tr id="Cr50Status.WRITE_FLASH_FAIL">
            <td><code>WRITE_FLASH_FAIL</code></td>
            <td><code>3</code></td>
            <td><p>Failed while writing to flash.</p>

</td>
        </tr><tr id="Cr50Status.REQUEST_TOO_BIG">
            <td><code>REQUEST_TOO_BIG</code></td>
            <td><code>4</code></td>
            <td><p>Request or part of request too big.</p>

</td>
        </tr><tr id="Cr50Status.RESPONSE_TOO_BIG">
            <td><code>RESPONSE_TOO_BIG</code></td>
            <td><code>5</code></td>
            <td><p>Response too big for the response buffer allocated by the TPM.</p>

</td>
        </tr><tr id="Cr50Status.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>6</code></td>
            <td><p>Unspecified internal error.</p>

</td>
        </tr><tr id="Cr50Status.NOT_ALLOWED">
            <td><code>NOT_ALLOWED</code></td>
            <td><code>7</code></td>
            <td><p>Command not allowed in current state.</p>

</td>
        </tr><tr id="Cr50Status.NO_SUCH_SUBCOMMAND">
            <td><code>NO_SUCH_SUBCOMMAND</code></td>
            <td><code>8</code></td>
            <td><p>Command was given an unknown subcommand.</p>

</td>
        </tr><tr id="Cr50Status.IN_PROGRESS">
            <td><code>IN_PROGRESS</code></td>
            <td><code>9</code></td>
            <td><p>Command is in progress.</p>

</td>
        </tr><tr id="Cr50Status.PASSWORD_REQUIRED">
            <td><code>PASSWORD_REQUIRED</code></td>
            <td><code>10</code></td>
            <td><p>Password is required for this command.</p>

</td>
        </tr><tr id="Cr50Status.NVMEM_LOCKED">
            <td><code>NVMEM_LOCKED</code></td>
            <td><code>11</code></td>
            <td><p>Non-volatile memory was locked.</p>

</td>
        </tr><tr id="Cr50Status.NO_SUCH_COMMAND">
            <td><code>NO_SUCH_COMMAND</code></td>
            <td><code>127</code></td>
            <td><p>Unsupported command.</p>

</td>
        </tr></table>

### PhysicalPresenceState [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PhysicalPresenceState}
Type: <code>uint32</code>

*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=223)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PhysicalPresenceState.CLOSED">
            <td><code>CLOSED</code></td>
            <td><code>0</code></td>
            <td><p>Physical presence check timed out, or there isn't one currently running.</p>

</td>
        </tr><tr id="PhysicalPresenceState.AWAITING_PRESS">
            <td><code>AWAITING_PRESS</code></td>
            <td><code>1</code></td>
            <td><p>TPM is ready to receive next press.</p>

</td>
        </tr><tr id="PhysicalPresenceState.BETWEEN_PRESSES">
            <td><code>BETWEEN_PRESSES</code></td>
            <td><code>2</code></td>
            <td><p>TPM is waiting - not ready to receive a press yet.</p>

</td>
        </tr><tr id="PhysicalPresenceState.DONE">
            <td><code>DONE</code></td>
            <td><code>3</code></td>
            <td><p>Physical presence check succeeded and CCD is unlocked/open.</p>

</td>
        </tr></table>





## **UNIONS**

### Cr50Rc [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Cr50Rc data-text="Cr50Rc"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=163)*

<p>Response code type for cr50 commands.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Cr50Rc.tpm">
            <td>1</td>
            <td><code>tpm</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tpm/'>fuchsia.tpm</a>/<a class='link' href='../fuchsia.tpm/#TpmRc'>TpmRc</a></code>
            </td>
            <td><p>TPM standard response code.</p>

</td>
        </tr><tr id="Cr50Rc.cr50">
            <td>2</td>
            <td><code>cr50</code></td>
            <td>
                <code><a class='link' href='#Cr50Status'>Cr50Status</a></code>
            </td>
            <td><p>Cr50 vendor response code.</p>

</td>
        </tr></table>

### Cr50_CcdGetInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Cr50_CcdGetInfo_Result data-text="Cr50_CcdGetInfo_Result"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=188)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Cr50_CcdGetInfo_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Cr50_CcdGetInfo_Response'>Cr50_CcdGetInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Cr50_CcdGetInfo_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Cr50_CcdLock_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Cr50_CcdLock_Result data-text="Cr50_CcdLock_Result"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=194)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Cr50_CcdLock_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Cr50_CcdLock_Response'>Cr50_CcdLock_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Cr50_CcdLock_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Cr50_CcdOpen_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Cr50_CcdOpen_Result data-text="Cr50_CcdOpen_Result"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=202)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Cr50_CcdOpen_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Cr50_CcdOpen_Response'>Cr50_CcdOpen_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Cr50_CcdOpen_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Cr50_CcdUnlock_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Cr50_CcdUnlock_Result data-text="Cr50_CcdUnlock_Result"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=211)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Cr50_CcdUnlock_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Cr50_CcdUnlock_Response'>Cr50_CcdUnlock_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Cr50_CcdUnlock_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Cr50_WpGetState_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Cr50_WpGetState_Result data-text="Cr50_WpGetState_Result"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=217)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Cr50_WpGetState_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Cr50_WpGetState_Response'>Cr50_WpGetState_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Cr50_WpGetState_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PhysicalPresenceEvent [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PhysicalPresenceEvent data-text="PhysicalPresenceEvent"}
*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=235)*

<p>Union passed to OnChange() event handler of |PhysicalPresenceNotifier|.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="PhysicalPresenceEvent.err">
            <td>1</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>An error occurred while polling the TPM.</p>

</td>
        </tr><tr id="PhysicalPresenceEvent.state">
            <td>2</td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#PhysicalPresenceState'>PhysicalPresenceState</a></code>
            </td>
            <td><p>Physical presence status.</p>

</td>
        </tr></table>



## **BITS**

### CcdFlags [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CcdFlags}
Type: <code>uint32</code>

*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=121)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CcdFlags.TEST_LAB">
            <td>TEST_LAB</td>
            <td>1</td>
            <td><p>Test lab mode enabled. Read only.</p>

</td>
        </tr><tr id="CcdFlags.PASSWORD_SET_WHEN_UNLOCKED">
            <td>PASSWORD_SET_WHEN_UNLOCKED</td>
            <td>2</td>
            <td><p>State when password was set (0 = open, 1 = unlocked). Read only.</p>

</td>
        </tr><tr id="CcdFlags.FACTORY_MODE_ENABLED">
            <td>FACTORY_MODE_ENABLED</td>
            <td>4</td>
            <td><p>Factory mode state. Read only.</p>

</td>
        </tr><tr id="CcdFlags.RDDKEEPALIVE_AT_BOOT">
            <td>RDDKEEPALIVE_AT_BOOT</td>
            <td>32768</td>
            <td><p>Enable Rddkeepalive at boot.</p>

</td>
        </tr><tr id="CcdFlags.OVERRIDE_BATT_AT_BOOT">
            <td>OVERRIDE_BATT_AT_BOOT</td>
            <td>65536</td>
            <td><p>Override battery presence at boot.</p>

</td>
        </tr><tr id="CcdFlags.OVERRIDE_BATT_STATE_CONNECT">
            <td>OVERRIDE_BATT_STATE_CONNECT</td>
            <td>131072</td>
            <td><p>If overriding battery presence, what state? (0 = disconnected, 1 =
connected).</p>

</td>
        </tr><tr id="CcdFlags.OVERRIDE_WP_AT_BOOT">
            <td>OVERRIDE_WP_AT_BOOT</td>
            <td>262144</td>
            <td><p>Override write protect at boot.</p>

</td>
        </tr><tr id="CcdFlags.OVERRIDE_WP_STATE_ENABLED">
            <td>OVERRIDE_WP_STATE_ENABLED</td>
            <td>524288</td>
            <td><p>If override WP, what value should it have? (0 = disabled, 1 = enabled).</p>

</td>
        </tr></table>

### CcdIndicator [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CcdIndicator}
Type: <code>uint8</code>

*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=142)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CcdIndicator.HAS_PASSWORD">
            <td>HAS_PASSWORD</td>
            <td>1</td>
            <td><p>1 if CCD has a password.</p>

</td>
        </tr><tr id="CcdIndicator.ALL_CAPS_DEFAULT">
            <td>ALL_CAPS_DEFAULT</td>
            <td>2</td>
            <td><p>1 if all capabilities are default.</p>

</td>
        </tr></table>

### WpState [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WpState}
Type: <code>uint8</code>

*Defined in [fuchsia.tpm.cr50/cr50.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=171)*

<p>Write protect status field.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WpState.UPDATE">
            <td>UPDATE</td>
            <td>1</td>
            <td><p>Appears to be unused.</p>

</td>
        </tr><tr id="WpState.ENABLE">
            <td>ENABLE</td>
            <td>2</td>
            <td><p>If set, then WP is enabled.</p>

</td>
        </tr><tr id="WpState.FORCE">
            <td>FORCE</td>
            <td>4</td>
            <td><p>If set, then the current WP state is forced.</p>

</td>
        </tr><tr id="WpState.AT_BOOT_SET">
            <td>AT_BOOT_SET</td>
            <td>8</td>
            <td><p>If set, then WP state is overriden at boot.
Otherwise WP is enabled if battery is present, disabled otherwise.</p>

</td>
        </tr><tr id="WpState.AT_BOOT_ENABLE">
            <td>AT_BOOT_ENABLE</td>
            <td>16</td>
            <td><p>Determines state of WP at boot if AT_BOOT_SET is set.</p>

</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="CCD_CAPABILITY_COUNT_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=9">CCD_CAPABILITY_COUNT_MAX</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="CCD_PASSWORD_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tpm.cr50/cr50.fidl;l=10">CCD_PASSWORD_MAX</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



