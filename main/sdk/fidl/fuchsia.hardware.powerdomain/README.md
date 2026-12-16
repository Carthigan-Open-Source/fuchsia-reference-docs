<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.powerdomain

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Domain {#Domain}
*Defined in [fuchsia.hardware.powerdomain/powerdomain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerdomain/powerdomain.fidl;l=12)*
<p>Protocol for controlling a power domain.
Provides basic enable/disable support, typically used when full power management
is not required or is handled elsewhere.</p>


### Disable {#Domain.Disable}

<p>Withdraws this connection's vote. Succeeds (no-op) if no vote is held.
The resource is disabled only when no connection or system hold votes for it.</p>



#### Request {#Domain.Disable_Request}

&lt;EMPTY&gt;


#### Response {#Domain.Disable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Domain_Disable_Result'>Domain_Disable_Result</a></code>
            </td>
        </tr>
</table>

### Enable {#Domain.Enable}

<p>Votes for this resource to be enabled on behalf of this connection.
Idempotent: repeated calls on one connection do not stack.
If this connection closes, the vote is retained until the owning node's
driver is rebound and has started, at which point any vote the new
driver did not re-assert is released.</p>



#### Request {#Domain.Enable_Request}

&lt;EMPTY&gt;


#### Response {#Domain.Enable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Domain_Enable_Result'>Domain_Enable_Result</a></code>
            </td>
        </tr>
</table>

### IsEnabled {#Domain.IsEnabled}

<p>Returns the aggregate hardware state, not this connection's vote.</p>



#### Request {#Domain.IsEnabled_Request}

&lt;EMPTY&gt;


#### Response {#Domain.IsEnabled_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Domain_IsEnabled_Result'>Domain_IsEnabled_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Domain_Disable_Response  {#Domain_Disable_Response data-text="Domain_Disable_Response"}
*Defined in [fuchsia.hardware.powerdomain/powerdomain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerdomain/powerdomain.fidl;l=22)*

&lt;EMPTY&gt;

### Domain_Enable_Response  {#Domain_Enable_Response data-text="Domain_Enable_Response"}
*Defined in [fuchsia.hardware.powerdomain/powerdomain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerdomain/powerdomain.fidl;l=18)*

&lt;EMPTY&gt;

### Domain_IsEnabled_Response  {#Domain_IsEnabled_Response data-text="Domain_IsEnabled_Response"}
*Defined in [fuchsia.hardware.powerdomain/powerdomain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerdomain/powerdomain.fidl;l=25)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Domain_IsEnabled_Response.enabled">
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### DomainMetadata  {#DomainMetadata data-text="DomainMetadata"}


*Defined in [fuchsia.hardware.powerdomain/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerdomain/metadata.fidl;l=19)*
<p>The top-level metadata structure passed to drivers to describe their power domains.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DomainMetadata.domains">
<td><h3 id="DomainMetadata.domains" class="add-link hide-from-toc">1</h3></td>
            <td><code>domains</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PowerDomain'>PowerDomain</a>&gt;</code>
            </td>
            <td><p>List of power domains associated with the device.</p>
</td>
        </tr>
</table>

### PowerDomain  {#PowerDomain data-text="PowerDomain"}


*Defined in [fuchsia.hardware.powerdomain/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerdomain/metadata.fidl;l=8)*
<p>Represents a single power domain configuration for a device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerDomain.id">
<td><h3 id="PowerDomain.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The unique node ID / global ID generated for the client referencing this domain.</p>
</td>
        </tr>
        <tr id="PowerDomain.name">
<td><h3 id="PowerDomain.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the power domain reference (e.g., from "power-domain-names").</p>
</td>
        </tr>
        <tr id="PowerDomain.domain_id">
<td><h3 id="PowerDomain.domain_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>domain_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The hardware or resource ID of the power domain.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Domain_Disable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Domain_Disable_Result data-text="Domain_Disable_Result"}
*Defined in [fuchsia.hardware.powerdomain/powerdomain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerdomain/powerdomain.fidl;l=22)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Domain_Disable_Result.response">
<td><h3 id="Domain_Disable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Domain_Disable_Response'>Domain_Disable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Domain_Disable_Result.err">
<td><h3 id="Domain_Disable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Domain_Disable_Result.framework_err">
<td><h3 id="Domain_Disable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Domain_Enable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Domain_Enable_Result data-text="Domain_Enable_Result"}
*Defined in [fuchsia.hardware.powerdomain/powerdomain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerdomain/powerdomain.fidl;l=18)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Domain_Enable_Result.response">
<td><h3 id="Domain_Enable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Domain_Enable_Response'>Domain_Enable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Domain_Enable_Result.err">
<td><h3 id="Domain_Enable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Domain_Enable_Result.framework_err">
<td><h3 id="Domain_Enable_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Domain_IsEnabled_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Domain_IsEnabled_Result data-text="Domain_IsEnabled_Result"}
*Defined in [fuchsia.hardware.powerdomain/powerdomain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerdomain/powerdomain.fidl;l=25)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Domain_IsEnabled_Result.response">
<td><h3 id="Domain_IsEnabled_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Domain_IsEnabled_Response'>Domain_IsEnabled_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Domain_IsEnabled_Result.err">
<td><h3 id="Domain_IsEnabled_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Domain_IsEnabled_Result.framework_err">
<td><h3 id="Domain_IsEnabled_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.powerdomain/powerdomain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerdomain/powerdomain.fidl;l=30)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="domain">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.powerdomain/powerdomain.fidl;l=31">domain</a></td>
            <td>
                <code>fuchsia.hardware.powerdomain/Domain</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
