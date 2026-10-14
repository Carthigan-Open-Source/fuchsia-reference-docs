<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.ufs.phy

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## UfsPhy {#UfsPhy}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=34)*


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

<p>Perform the UFS PHY specific initialization which happens before link startup.</p>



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

<p>Perform PHY calibration and configuration prior to power mode / gear change.</p>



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

### Resume {#UfsPhy.Resume}

<p>Powers up the UFS power domains and clocks prior to host controller enable and link startup.</p>
<p>Calling <code>Resume</code> while not suspended is a no-op that returns success. On failure the PHY
must release anything it acquired during the attempt and remain suspended, so that the
caller may either call <code>Suspend</code> or retry <code>Resume</code>.</p>



#### Request {#UfsPhy.Resume_Request}

&lt;EMPTY&gt;


#### Response {#UfsPhy.Resume_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_Resume_Result'>UfsPhy_Resume_Result</a></code>
            </td>
        </tr>
</table>

### Suspend {#UfsPhy.Suspend}

<p>Powers down the UFS device rails, PHY reset, regulators, clocks, and power domains.</p>
<p>The caller must have stopped the host controller (HCE = 0) before calling this; after it
returns the UFSHCI register space must not be accessed until <code>Resume</code> has succeeded.
Calling <code>Suspend</code> while already suspended is a no-op. On failure the PHY is still
considered suspended (every step is attempted and the first error reported), so the caller
must go through <code>Resume</code> to bring it back. Only resources that are actually held are
released, so <code>Suspend</code> is also safe to call after a failed <code>Resume</code> (which has already
released what it acquired). The host controller is stopped for the whole duration of
<code>Suspend</code> and <code>Resume</code>, so <code>Ufshci</code> calls made from within them fail with ZX_ERR_BAD_STATE.</p>



#### Request {#UfsPhy.Suspend_Request}

&lt;EMPTY&gt;


#### Response {#UfsPhy.Suspend_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_Suspend_Result'>UfsPhy_Suspend_Result</a></code>
            </td>
        </tr>
</table>

## Ufshci {#Ufshci}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=13)*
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
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=38)*

&lt;EMPTY&gt;

### UfsPhy_PrePowerModeChange_Response  {#UfsPhy_PrePowerModeChange_Response data-text="UfsPhy_PrePowerModeChange_Response"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=41)*

&lt;EMPTY&gt;

### UfsPhy_Resume_Response  {#UfsPhy_Resume_Response data-text="UfsPhy_Resume_Response"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=70)*

&lt;EMPTY&gt;

### UfsPhy_Suspend_Response  {#UfsPhy_Suspend_Response data-text="UfsPhy_Suspend_Response"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=63)*

&lt;EMPTY&gt;

### Ufshci_DmeGet_Response  {#Ufshci_DmeGet_Response data-text="Ufshci_DmeGet_Response"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=28)*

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
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=19)*

&lt;EMPTY&gt;



## **TABLES**

### UfsPhy_GetProperties_Response  {#UfsPhy_GetProperties_Response data-text="UfsPhy_GetProperties_Response"}


*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=46)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UfsPhy_GetProperties_Response.supports_suspend_resume">
<td><h3 id="UfsPhy_GetProperties_Response.supports_suspend_resume" class="add-link hide-from-toc">1</h3></td>
            <td><code>supports_suspend_resume</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether <code>Suspend</code> and <code>Resume</code> are implemented, i.e. the PHY can power down the UFS
device, PHY and host controller power domains and bring them back up. When unset or
false the controller driver only uses link hibernation for system suspend.</p>
</td>
        </tr>
</table>


## **UNIONS**

### UfsPhy_GetProperties_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UfsPhy_GetProperties_Result data-text="UfsPhy_GetProperties_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=46)*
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
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=38)*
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
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=41)*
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

### UfsPhy_Resume_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UfsPhy_Resume_Result data-text="UfsPhy_Resume_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=70)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UfsPhy_Resume_Result.response">
<td><h3 id="UfsPhy_Resume_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_Resume_Response'>UfsPhy_Resume_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UfsPhy_Resume_Result.err">
<td><h3 id="UfsPhy_Resume_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UfsPhy_Resume_Result.framework_err">
<td><h3 id="UfsPhy_Resume_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UfsPhy_Suspend_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UfsPhy_Suspend_Result data-text="UfsPhy_Suspend_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=63)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UfsPhy_Suspend_Result.response">
<td><h3 id="UfsPhy_Suspend_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UfsPhy_Suspend_Response'>UfsPhy_Suspend_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UfsPhy_Suspend_Result.err">
<td><h3 id="UfsPhy_Suspend_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UfsPhy_Suspend_Result.framework_err">
<td><h3 id="UfsPhy_Suspend_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Ufshci_DmeGet_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Ufshci_DmeGet_Result data-text="Ufshci_DmeGet_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=28)*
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
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=19)*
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

*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=73)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="phy">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=74">phy</a></td>
            <td>
                <code>fuchsia.hardware.ufs.phy/UfsPhy</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="inline_crypto">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=75">inline_crypto</a></td>
            <td>
                <code>fuchsia.hardware.inlineencryption/Controller</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
