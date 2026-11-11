<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.net.resources

<p>A library for common types used across netstack FIDL APIs, similar to
fuchsia.net, but specifically meant to house <em>resource</em> types, i.e. types
that contain handles to Zircon objects.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



## **STRUCTS**

### GrantForInterfaceAuthorization [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#GrantForInterfaceAuthorization data-text="GrantForInterfaceAuthorization"}
*Defined in [fuchsia.net.resources/resources.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.resources/resources.fidl;l=17)*
<p>An authorization credential for an interface, which allows the caller to
prove ownership of the interface (e.g. by converting the credential into a
<a class='link' href='#ProofOfInterfaceAuthorization'>ProofOfInterfaceAuthorization</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="GrantForInterfaceAuthorization.interface_id">
            <td><code>interface_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceId'>InterfaceId</a></code>
            </td>
            <td><p>The ID of the interface this credential is authenticating.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="GrantForInterfaceAuthorization.token">
            <td><code>token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>The EVENT providing authentication over this interface.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### NetworkToken [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NetworkToken data-text="NetworkToken"}
*Defined in [fuchsia.net.resources/resources.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.resources/resources.fidl;l=46)*
<p>An opaque token minted by network policy services that represents a logical
network for the purpose of accessing network properties or binding traffic.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NetworkToken.value">
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ProofOfInterfaceAuthorization [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProofOfInterfaceAuthorization data-text="ProofOfInterfaceAuthorization"}
*Defined in [fuchsia.net.resources/resources.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.resources/resources.fidl;l=28)*
<p>A credential passed into the <code>fuchsia.net.&#42;</code> family of APIs to authenticate
access to a particular interface. The Netstack only needs the ability to
inspect the token's basic info when proving that the client is authorized
to access a resource.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ProofOfInterfaceAuthorization.interface_id">
            <td><code>interface_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceId'>InterfaceId</a></code>
            </td>
            <td><p>The ID of the interface this credential is authenticating.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ProofOfInterfaceAuthorization.token">
            <td><code>token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>The EVENT providing authentication over this interface.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WakeGroupToken [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WakeGroupToken data-text="WakeGroupToken"}
*Defined in [fuchsia.net.resources/resources.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.resources/resources.fidl;l=40)*
<p>A token representing a wake group that can be provided to networking
resources (such as sockets) to add them to the group, and waited upon to
receive wake signals.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WakeGroupToken.token">
            <td><code>token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>






