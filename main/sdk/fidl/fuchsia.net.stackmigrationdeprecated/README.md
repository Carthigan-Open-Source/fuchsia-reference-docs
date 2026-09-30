<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.net.stackmigrationdeprecated

<p>Provides facilities for migrating from Netstack2 to Netstack3.</p>
<p>This library provides the protocols necessary to conduct the network stack
migration to the newer version. It will be removed as soon as migration is
completed across all users, and it's not intended to be used beyond that.</p>
<p>At the time of its introduction there aren't platform-wide mechanisms to
achieve this, so this one-off library was created to achieve the migration
goals.</p>
<p>It should not be extended to serve other uses and, if there appears a
central platform-wide mechanism to achieve this before migration is fully
completed it might be deleted before then.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span>  <span class="fidl-attribute fidl-version">Added: 14</span></div>


## **PROTOCOLS**

## Control {#Control}
*Defined in [fuchsia.net.stackmigrationdeprecated/stackmigrationdeprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stackmigrationdeprecated/stackmigrationdeprecated.fidl;l=39)*
<p>Provides access to controlling netstack migration configuration.</p>


### SetAutomatedNetstackVersion {#Control.SetAutomatedNetstackVersion}

<p>Sets the automated target network stack version.</p>
<p>Takes effect on next boot.</p>
<ul>
<li>request <code>version</code> requested network stack version. If unset, the
automated version preference is cleared.</li>
</ul>



#### Request {#Control.SetAutomatedNetstackVersion_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>version</code></td>
            <td>
                <code><a class='link' href='#VersionSetting'>VersionSetting</a>?</code>
            </td>
        </tr>
</table>


#### Response {#Control.SetAutomatedNetstackVersion_Response}

&lt;EMPTY&gt;

### SetUserNetstackVersion {#Control.SetUserNetstackVersion}

<p>Sets user selection target network stack version.</p>
<p>Takes effect on next boot.</p>
<p>If set, the user netstack version preference always takes precedence
over the automated version selection.</p>
<ul>
<li>request <code>version</code> requested network stack version. If unset, the user
version preference is cleared.</li>
</ul>



#### Request {#Control.SetUserNetstackVersion_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>version</code></td>
            <td>
                <code><a class='link' href='#VersionSetting'>VersionSetting</a>?</code>
            </td>
        </tr>
</table>


#### Response {#Control.SetUserNetstackVersion_Response}

&lt;EMPTY&gt;

## State {#State}
*Defined in [fuchsia.net.stackmigrationdeprecated/stackmigrationdeprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stackmigrationdeprecated/stackmigrationdeprecated.fidl;l=67)*
<p>Provides access to reading netstack migration configuration.</p>


### GetNetstackVersion {#State.GetNetstackVersion}

<p>Gets the target network stack version.</p>
<ul>
<li>response <code>in_effect_version</code> the configurations currently in effect.</li>
</ul>



#### Request {#State.GetNetstackVersion_Request}

&lt;EMPTY&gt;


#### Response {#State.GetNetstackVersion_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>in_effect_version</code></td>
            <td>
                <code><a class='link' href='#InEffectVersion'>InEffectVersion</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### InEffectVersion  {#InEffectVersion data-text="InEffectVersion"}
*Defined in [fuchsia.net.stackmigrationdeprecated/stackmigrationdeprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stackmigrationdeprecated/stackmigrationdeprecated.fidl;l=72)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InEffectVersion.current_boot">
            <td><code>current_boot</code></td>
            <td>
                <code><a class='link' href='#NetstackVersion'>NetstackVersion</a></code>
            </td>
            <td><p>The value of the netstack version setting at boot time. This
reflects the currently running netstack.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="InEffectVersion.automated">
            <td><code>automated</code></td>
            <td>
                <code><a class='link' href='#VersionSetting'>VersionSetting</a>?</code>
            </td>
            <td><p>The automated netstack version selected. If set and no <code>user</code>
version is set, it'll be applied on next boot. This reflects the
last applied configuration through
<a class='link' href='#Control.SetAutomatedNetstackVersion'>Control.SetAutomatedNetstackVersion</a>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="InEffectVersion.user">
            <td><code>user</code></td>
            <td>
                <code><a class='link' href='#VersionSetting'>VersionSetting</a>?</code>
            </td>
            <td><p>The user netstack version selected. If set, it'll be applied on
next boot. The <code>user</code> version always takes predence over the
<code>automated</code> version. This reflects the last applied
configuration through <a class='link' href='#Control.SetUserNetstackVersion'>Control.SetUserNetstackVersion</a>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### VersionSetting  {#VersionSetting data-text="VersionSetting"}
*Defined in [fuchsia.net.stackmigrationdeprecated/stackmigrationdeprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stackmigrationdeprecated/stackmigrationdeprecated.fidl;l=33)*
<p>A wrapper type around <a class='link' href='#NetstackVersion'>NetstackVersion</a> providing optionality for
<a class='link' href='#Control'>Control</a> methods.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="VersionSetting.version">
            <td><code>version</code></td>
            <td>
                <code><a class='link' href='#NetstackVersion'>NetstackVersion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### NetstackVersion [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#NetstackVersion data-text="NetstackVersion"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.stackmigrationdeprecated/stackmigrationdeprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.stackmigrationdeprecated/stackmigrationdeprecated.fidl;l=25)*
<p>Known Network Stack versions.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="NetstackVersion.NETSTACK2">
<td><h3 id="NetstackVersion.NETSTACK2" class="add-link hide-from-toc">NETSTACK2</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="NetstackVersion.NETSTACK3">
<td><h3 id="NetstackVersion.NETSTACK3" class="add-link hide-from-toc">NETSTACK3</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>





