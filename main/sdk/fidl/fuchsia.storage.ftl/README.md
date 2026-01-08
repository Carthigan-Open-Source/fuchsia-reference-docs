<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.storage.ftl

<p>Provides control of the FTL outside of the normal block operations
(read/write/trim/etc) or filesystem operations (mount/unmount/format/etc).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span> <span class="fidl-attribute fidl-version">Deprecated: NEXT</span> <span class="fidl-attribute fidl-version">Added: 25</span></div>


## **PROTOCOLS**

## Configuration {#Configuration}
*Defined in [fuchsia.storage.ftl/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.ftl/ftl.fidl;l=21)*
<p>Provides getter and setter for the state of the FTL configuration. Currently
only supports the wear leveling changes to be turned on and off.</p>


### Get {#Configuration.Get}

<p>Get the current configuration.</p>



#### Request {#Configuration.Get_Request}

&lt;EMPTY&gt;


#### Response {#Configuration.Get_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Configuration_Get_Result'>Configuration_Get_Result</a></code>
            </td>
        </tr>
</table>

### Set {#Configuration.Set}

<p>Set the current configuration.</p>



#### Request {#Configuration.Set_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConfigurationOptions'>ConfigurationOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Configuration.Set_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Configuration_Set_Result'>Configuration_Set_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Configuration_Set_Response  {#Configuration_Set_Response data-text="Configuration_Set_Response"}
*Defined in [fuchsia.storage.ftl/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.ftl/ftl.fidl;l=26)*

&lt;EMPTY&gt;



## **TABLES**

### ConfigurationOptions  {#ConfigurationOptions data-text="ConfigurationOptions"}


*Defined in [fuchsia.storage.ftl/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.ftl/ftl.fidl;l=13)*
<p>The list of configuration options.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConfigurationOptions.use_new_wear_leveling">
<td><h3 id="ConfigurationOptions.use_new_wear_leveling" class="add-link hide-from-toc">1</h3></td>
            <td><code>use_new_wear_leveling</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Use wear leveling that migrates long-lived data onto heavily worn blocks.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Configuration_Get_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Configuration_Get_Result data-text="Configuration_Get_Result"}
*Defined in [fuchsia.storage.ftl/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.ftl/ftl.fidl;l=23)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Configuration_Get_Result.response">
<td><h3 id="Configuration_Get_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ConfigurationOptions'>ConfigurationOptions</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_Get_Result.err">
<td><h3 id="Configuration_Get_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Configuration_Set_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Configuration_Set_Result data-text="Configuration_Set_Result"}
*Defined in [fuchsia.storage.ftl/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.ftl/ftl.fidl;l=26)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Configuration_Set_Result.response">
<td><h3 id="Configuration_Set_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Configuration_Set_Response'>Configuration_Set_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Configuration_Set_Result.err">
<td><h3 id="Configuration_Set_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.storage.ftl/ftl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.ftl/ftl.fidl;l=29)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="config">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.storage.ftl/ftl.fidl;l=30">config</a></td>
            <td>
                <code>fuchsia.storage.ftl/Configuration</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
