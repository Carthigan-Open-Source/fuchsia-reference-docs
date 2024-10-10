<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.dash

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>


## **PROTOCOLS**

## Launcher {#Launcher}
*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=73)*


### ExploreComponentOverPty {#Launcher.ExploreComponentOverPty}

<p>Launch a dash process scoped to the component with the given moniker, forwarding the given
stdio PTY.</p>



#### Request {#Launcher.ExploreComponentOverPty_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>pty</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.hardware.pty/'>fuchsia.hardware.pty</a>/<a class='link' href='../fuchsia.hardware.pty/#Device'>Device</a></code>
            </td>
        </tr>
        <tr>
            <td><code>tool_urls</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a>&gt;:20</code>
            </td>
        </tr>
        <tr>
            <td><code>command</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr>
        <tr>
            <td><code>ns_layout</code></td>
            <td>
                <code><a class='link' href='#DashNamespaceLayout'>DashNamespaceLayout</a></code>
            </td>
        </tr>
</table>


#### Response {#Launcher.ExploreComponentOverPty_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Launcher_ExploreComponentOverPty_Result'>Launcher_ExploreComponentOverPty_Result</a></code>
            </td>
        </tr>
</table>

### ExploreComponentOverSocket {#Launcher.ExploreComponentOverSocket}

<p>Launch a dash process scoped to the component with the given moniker, forwarding the given
stdio socket.</p>
<p>The dash launcher will implicitly create a PTY and transfer bytes between the PTY and
the socket.</p>



#### Request {#Launcher.ExploreComponentOverSocket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>tool_urls</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a>&gt;:20</code>
            </td>
        </tr>
        <tr>
            <td><code>command</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr>
        <tr>
            <td><code>ns_layout</code></td>
            <td>
                <code><a class='link' href='#DashNamespaceLayout'>DashNamespaceLayout</a></code>
            </td>
        </tr>
</table>


#### Response {#Launcher.ExploreComponentOverSocket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Launcher_ExploreComponentOverSocket_Result'>Launcher_ExploreComponentOverSocket_Result</a></code>
            </td>
        </tr>
</table>

### ExplorePackageOverSocket {#Launcher.ExplorePackageOverSocket}

<p>Launch a dash process with the indicated [sub]package loaded into the namespace at /pkg,
forwarding the given stdio socket.</p>
<p>The dash launcher will implicitly create a PTY and transfer bytes between the PTY and
the socket.</p>
<p>Always uses <a class='link' href='../fuchsia.dash/'>fuchsia.dash</a>/<a class='link' href='../fuchsia.dash/#FuchsiaPkgResolver.FULL'>FuchsiaPkgResolver.FULL</a> to resolve package URLs with scheme
&quot;fuchsia-pkg&quot;.
Use <a class='link' href='../fuchsia.dash/'>fuchsia.dash</a>/<a class='link' href='../fuchsia.dash/#Launcher.ExplorePackageOverSocket2'>Launcher.ExplorePackageOverSocket2</a> instead to pick which resolver to
use with &quot;fuchsia-pkg&quot; URLs.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 20</span></div>



#### Request {#Launcher.ExplorePackageOverSocket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>subpackages</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>tool_urls</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a>&gt;:20</code>
            </td>
        </tr>
        <tr>
            <td><code>command</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr>
</table>


#### Response {#Launcher.ExplorePackageOverSocket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Launcher_ExplorePackageOverSocket_Result'>Launcher_ExplorePackageOverSocket_Result</a></code>
            </td>
        </tr>
</table>

### ExplorePackageOverSocket2 {#Launcher.ExplorePackageOverSocket2}

<p>Launch a dash process with the indicated [sub]package loaded into the namespace at /pkg,
forwarding the given stdio socket.</p>
<p>The dash launcher will implicitly create a PTY and transfer bytes between the PTY and
the socket.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>



#### Request {#Launcher.ExplorePackageOverSocket2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>fuchsia_pkg_resolver</code></td>
            <td>
                <code><a class='link' href='#FuchsiaPkgResolver'>FuchsiaPkgResolver</a></code>
            </td>
        </tr>
        <tr>
            <td><code>url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>subpackages</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>tool_urls</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a>&gt;:20</code>
            </td>
        </tr>
        <tr>
            <td><code>command</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr>
</table>


#### Response {#Launcher.ExplorePackageOverSocket2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Launcher_ExplorePackageOverSocket2_Result'>Launcher_ExplorePackageOverSocket2_Result</a></code>
            </td>
        </tr>
</table>

### OnTerminated {#Launcher.OnTerminated}

<p>This event fires when a shell has terminated.</p>




#### Response {#Launcher.OnTerminated_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>return_code</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Launcher_ExploreComponentOverPty_Response  {#Launcher_ExploreComponentOverPty_Response data-text="Launcher_ExploreComponentOverPty_Response"}
*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=88)*

&lt;EMPTY&gt;

### Launcher_ExploreComponentOverSocket_Response  {#Launcher_ExploreComponentOverSocket_Response data-text="Launcher_ExploreComponentOverSocket_Response"}
*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=107)*

&lt;EMPTY&gt;

### Launcher_ExplorePackageOverSocket2_Response  {#Launcher_ExplorePackageOverSocket2_Response data-text="Launcher_ExplorePackageOverSocket2_Response"}
*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=174)*

&lt;EMPTY&gt;

### Launcher_ExplorePackageOverSocket_Response  {#Launcher_ExplorePackageOverSocket_Response data-text="Launcher_ExplorePackageOverSocket_Response"}
*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=140)*

&lt;EMPTY&gt;


## **ENUMS**

### DashNamespaceLayout [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DashNamespaceLayout data-text="DashNamespaceLayout"}
Type: <code>uint32</code>

*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=51)*
<p>The namespace layout to create for the dash process.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DashNamespaceLayout.NEST_ALL_INSTANCE_DIRS">
<td><h3 id="DashNamespaceLayout.NEST_ALL_INSTANCE_DIRS" class="add-link hide-from-toc">NEST_ALL_INSTANCE_DIRS</h3></td>
            <td><code>1</code></td>
            <td><p>All instance directories are nested under subdirectories.
e.g - namespace is under /ns, outgoing dir is under /out, etc.</p>
</td>
        </tr>
        <tr id="DashNamespaceLayout.INSTANCE_NAMESPACE_IS_ROOT">
<td><h3 id="DashNamespaceLayout.INSTANCE_NAMESPACE_IS_ROOT" class="add-link hide-from-toc">INSTANCE_NAMESPACE_IS_ROOT</h3></td>
            <td><code>2</code></td>
            <td><p>The instance namespace is the root of the dash shell.
Several ELF binaries and libraries in Fuchsia assume that directories like
<code>svc</code> and <code>dev</code> will be at the root. As a result, this layout should be
more compatible than nesting for running Fuchsia ELF binaries in the shell.</p>
</td>
        </tr>
</table>

### FuchsiaPkgResolver [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FuchsiaPkgResolver data-text="FuchsiaPkgResolver"}
Type: <code>uint32</code>

*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=64)*
<p>The package resolvers available for resolving package URLs with the <code>fuchsia-pkg</code> scheme.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FuchsiaPkgResolver.BASE">
<td><h3 id="FuchsiaPkgResolver.BASE" class="add-link hide-from-toc">BASE</h3></td>
            <td><code>1</code></td>
            <td><p>Resolves base packages from blobfs.</p>
</td>
        </tr>
        <tr id="FuchsiaPkgResolver.FULL">
<td><h3 id="FuchsiaPkgResolver.FULL" class="add-link hide-from-toc">FULL</h3></td>
            <td><code>2</code></td>
            <td><p>Resolves base, cache, or universe packages from blobfs and any configured remote
repositories.</p>
</td>
        </tr>
</table>

### LauncherError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LauncherError data-text="LauncherError"}
Type: <code>uint32</code>

*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=15)*
<p>Standard errors for the Launcher protocol</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LauncherError.INTERNAL">
<td><h3 id="LauncherError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>Launcher encountered an unspecified error</p>
</td>
        </tr>
        <tr id="LauncherError.BAD_MONIKER">
<td><h3 id="LauncherError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>2</code></td>
            <td><p>Moniker could not be parsed by launcher</p>
</td>
        </tr>
        <tr id="LauncherError.INSTANCE_NOT_FOUND">
<td><h3 id="LauncherError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>3</code></td>
            <td><p>No instance was found matching the moniker</p>
</td>
        </tr>
        <tr id="LauncherError.REALM_QUERY">
<td><h3 id="LauncherError.REALM_QUERY" class="add-link hide-from-toc">REALM_QUERY</h3></td>
            <td><code>4</code></td>
            <td><p>Error occurred using fuchsia.sys2.RealmQuery</p>
</td>
        </tr>
        <tr id="LauncherError.PROCESS_LAUNCHER">
<td><h3 id="LauncherError.PROCESS_LAUNCHER" class="add-link hide-from-toc">PROCESS_LAUNCHER</h3></td>
            <td><code>5</code></td>
            <td><p>Error occurred using fuchsia.process.Launcher</p>
</td>
        </tr>
        <tr id="LauncherError.DASH_BINARY">
<td><h3 id="LauncherError.DASH_BINARY" class="add-link hide-from-toc">DASH_BINARY</h3></td>
            <td><code>6</code></td>
            <td><p>Error loading dash binary</p>
</td>
        </tr>
        <tr id="LauncherError.PTY">
<td><h3 id="LauncherError.PTY" class="add-link hide-from-toc">PTY</h3></td>
            <td><code>7</code></td>
            <td><p>Error occurred involving the PTY</p>
</td>
        </tr>
        <tr id="LauncherError.INSTANCE_NOT_RESOLVED">
<td><h3 id="LauncherError.INSTANCE_NOT_RESOLVED" class="add-link hide-from-toc">INSTANCE_NOT_RESOLVED</h3></td>
            <td><code>8</code></td>
            <td><p>Instance is not in a resolved state, so there is nothing to explore</p>
</td>
        </tr>
        <tr id="LauncherError.PACKAGE_RESOLVER">
<td><h3 id="LauncherError.PACKAGE_RESOLVER" class="add-link hide-from-toc">PACKAGE_RESOLVER</h3></td>
            <td><code>9</code></td>
            <td><p>Error occurred using fuchsia.pkg.PackageResolver</p>
</td>
        </tr>
        <tr id="LauncherError.TOOLS_CANNOT_RESOLVE">
<td><h3 id="LauncherError.TOOLS_CANNOT_RESOLVE" class="add-link hide-from-toc">TOOLS_CANNOT_RESOLVE</h3></td>
            <td><code>10</code></td>
            <td><p>Error resolving tools package</p>
</td>
        </tr>
        <tr id="LauncherError.BAD_URL">
<td><h3 id="LauncherError.BAD_URL" class="add-link hide-from-toc">BAD_URL</h3></td>
            <td><code>11</code></td>
            <td><p>URL could not be parsed by launcher</p>
</td>
        </tr>
        <tr id="LauncherError.TOOLS_BINARY_READ">
<td><h3 id="LauncherError.TOOLS_BINARY_READ" class="add-link hide-from-toc">TOOLS_BINARY_READ</h3></td>
            <td><code>12</code></td>
            <td><p>Error reading a binary from a tools package</p>
</td>
        </tr>
        <tr id="LauncherError.NON_UNIQUE_BINARY_NAME">
<td><h3 id="LauncherError.NON_UNIQUE_BINARY_NAME" class="add-link hide-from-toc">NON_UNIQUE_BINARY_NAME</h3></td>
            <td><code>13</code></td>
            <td><p>A binary name was repeated</p>
</td>
        </tr>
        <tr id="LauncherError.PROCESS_RESOLVER">
<td><h3 id="LauncherError.PROCESS_RESOLVER" class="add-link hide-from-toc">PROCESS_RESOLVER</h3></td>
            <td><code>14</code></td>
            <td><p>Error occurred using fuchsia.process.Resolver</p>
</td>
        </tr>
        <tr id="LauncherError.VMEX_RESOURCE">
<td><h3 id="LauncherError.VMEX_RESOURCE" class="add-link hide-from-toc">VMEX_RESOURCE</h3></td>
            <td><code>15</code></td>
            <td><p>Error occurred using fuchsia.kernel.VmexResource</p>
</td>
        </tr>
        <tr id="LauncherError.RESOLVE_TARGET_PACKAGE">
<td><h3 id="LauncherError.RESOLVE_TARGET_PACKAGE" class="add-link hide-from-toc">RESOLVE_TARGET_PACKAGE</h3></td>
            <td><code>16</code></td>
            <td><p>Error resolving the package that is to be explored.</p>
</td>
        </tr>
</table>



## **UNIONS**

### Launcher_ExploreComponentOverPty_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Launcher_ExploreComponentOverPty_Result data-text="Launcher_ExploreComponentOverPty_Result"}
*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=88)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Launcher_ExploreComponentOverPty_Result.response">
<td><h3 id="Launcher_ExploreComponentOverPty_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Launcher_ExploreComponentOverPty_Response'>Launcher_ExploreComponentOverPty_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Launcher_ExploreComponentOverPty_Result.err">
<td><h3 id="Launcher_ExploreComponentOverPty_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LauncherError'>LauncherError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Launcher_ExploreComponentOverSocket_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Launcher_ExploreComponentOverSocket_Result data-text="Launcher_ExploreComponentOverSocket_Result"}
*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=107)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Launcher_ExploreComponentOverSocket_Result.response">
<td><h3 id="Launcher_ExploreComponentOverSocket_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Launcher_ExploreComponentOverSocket_Response'>Launcher_ExploreComponentOverSocket_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Launcher_ExploreComponentOverSocket_Result.err">
<td><h3 id="Launcher_ExploreComponentOverSocket_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LauncherError'>LauncherError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Launcher_ExplorePackageOverSocket2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Launcher_ExplorePackageOverSocket2_Result data-text="Launcher_ExplorePackageOverSocket2_Result"}
*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=174)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Launcher_ExplorePackageOverSocket2_Result.response">
<td><h3 id="Launcher_ExplorePackageOverSocket2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Launcher_ExplorePackageOverSocket2_Response'>Launcher_ExplorePackageOverSocket2_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Launcher_ExplorePackageOverSocket2_Result.err">
<td><h3 id="Launcher_ExplorePackageOverSocket2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LauncherError'>LauncherError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Launcher_ExplorePackageOverSocket_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Launcher_ExplorePackageOverSocket_Result data-text="Launcher_ExplorePackageOverSocket_Result"}
*Defined in [fuchsia.dash/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=140)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Launcher_ExplorePackageOverSocket_Result.response">
<td><h3 id="Launcher_ExplorePackageOverSocket_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Launcher_ExplorePackageOverSocket_Response'>Launcher_ExplorePackageOverSocket_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Launcher_ExplorePackageOverSocket_Result.err">
<td><h3 id="Launcher_ExplorePackageOverSocket_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LauncherError'>LauncherError</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_URLS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.dash/launcher.fidl;l=12">MAX_URLS</a></td>
                <td>
                    <code>20</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Maximum number of URLs allowed to be sent to the launcher.</p>
</td>
        </tr>
</table>
