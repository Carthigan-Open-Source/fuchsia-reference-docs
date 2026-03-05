<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.ufs.phy

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## UfsPhy {#UfsPhy}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=22)*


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

## Ufshci {#Ufshci}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=12)*
<p>Interface provided by the UFS MAC (controller driver) to the PHY driver,
allowing the PHY driver to send UIC commands (like DME_SET) or access
MAC-level registers required for PHY initialization.</p>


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
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=26)*

&lt;EMPTY&gt;

### Ufshci_DmeSet_Response  {#Ufshci_DmeSet_Response data-text="Ufshci_DmeSet_Response"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=18)*

&lt;EMPTY&gt;




## **UNIONS**

### UfsPhy_Init_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UfsPhy_Init_Result data-text="UfsPhy_Init_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=26)*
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

### Ufshci_DmeSet_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Ufshci_DmeSet_Result data-text="Ufshci_DmeSet_Result"}
*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=18)*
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

*Defined in [fuchsia.hardware.ufs.phy/ufs_phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=29)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="phy">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ufs.phy/ufs_phy.fidl;l=30">phy</a></td>
            <td>
                <code>fuchsia.hardware.ufs.phy/UfsPhy</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
