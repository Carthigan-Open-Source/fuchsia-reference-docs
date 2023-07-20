<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.update.config

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## OptOut {#OptOut}
*Defined in [fuchsia.update.config/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.config/config.fidl;l=28)*
<p>The state of the update system's opt-out functionality.</p>


### Get {#OptOut.Get}

<p>Gets the current update opt-out status.</p>
<ul>
<li>response <code>value</code> The user's current opt-out preference.</li>
</ul>



#### Request {#OptOut.Get_Request}

&lt;EMPTY&gt;


#### Response {#OptOut.Get_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptOutPreference'>OptOutPreference</a></code>
            </td>
        </tr>
</table>

## OptOutAdmin {#OptOutAdmin}
*Defined in [fuchsia.update.config/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.config/config.fidl;l=40)*
<p>Management for the state of the update system's opt-out functionality.</p>


### Set {#OptOutAdmin.Set}

<p>Sets the update opt-out preference to <code>value</code>.</p>
<ul>
<li>request <code>value</code> The user's new opt-out preference.</li>
</ul>
<ul>
<li>error Any error encountered while persisting the new setting.</li>
</ul>



#### Request {#OptOutAdmin.Set_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptOutPreference'>OptOutPreference</a></code>
            </td>
        </tr>
</table>


#### Response {#OptOutAdmin.Set_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#OptOutAdmin_Set_Result'>OptOutAdmin_Set_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### OptOutAdmin_Set_Response  {#OptOutAdmin_Set_Response data-text="OptOutAdmin_Set_Response"}
*Defined in [fuchsia.update.config/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.config/config.fidl;l=49)*

&lt;EMPTY&gt;


## **ENUMS**

### OptOutAdminError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#OptOutAdminError data-text="OptOutAdminError"}
Type: <code>uint32</code>

*Defined in [fuchsia.update.config/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.config/config.fidl;l=18)*
<p>An error encountered while administering the user's opt-out preference.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="OptOutAdminError.INTERNAL">
<td><h3 id="OptOutAdminError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>There was an internal error in setting the value.  The client is not
expected to be able to do something meaningful about this error,
except to try again later.</p>
</td>
        </tr>
</table>

### OptOutPreference [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#OptOutPreference data-text="OptOutPreference"}
Type: <code>uint32</code>

*Defined in [fuchsia.update.config/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.config/config.fidl;l=8)*
<p>User specified preference for automatic updates.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="OptOutPreference.ALLOW_ALL_UPDATES">
<td><h3 id="OptOutPreference.ALLOW_ALL_UPDATES" class="add-link hide-from-toc">ALLOW_ALL_UPDATES</h3></td>
            <td><code>1</code></td>
            <td><p>Allow all updates to be automatically applied.</p>
</td>
        </tr>
        <tr id="OptOutPreference.ALLOW_ONLY_SECURITY_UPDATES">
<td><h3 id="OptOutPreference.ALLOW_ONLY_SECURITY_UPDATES" class="add-link hide-from-toc">ALLOW_ONLY_SECURITY_UPDATES</h3></td>
            <td><code>2</code></td>
            <td><p>Only allow security updates to be automatically applied.</p>
</td>
        </tr>
</table>



## **UNIONS**

### OptOutAdmin_Set_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#OptOutAdmin_Set_Result data-text="OptOutAdmin_Set_Result"}
*Defined in [fuchsia.update.config/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.config/config.fidl;l=49)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="OptOutAdmin_Set_Result.response">
<td><h3 id="OptOutAdmin_Set_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#OptOutAdmin_Set_Response'>OptOutAdmin_Set_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="OptOutAdmin_Set_Result.err">
<td><h3 id="OptOutAdmin_Set_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#OptOutAdminError'>OptOutAdminError</a></code>
            </td>
            <td></td>
        </tr>
</table>



