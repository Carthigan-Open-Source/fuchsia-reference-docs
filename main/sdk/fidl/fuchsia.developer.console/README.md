<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.developer.console

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Launcher {#Launcher}
*Defined in [fuchsia.developer.console/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.console/launcher.fidl;l=123)*


### Launch {#Launcher.Launch}

<p>Launches a process providing it the namespace available to the developer
console.</p>
<p>Returns when the launched process exits, informing its return code.</p>



#### Request {#Launcher.Launch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LaunchOptions'>LaunchOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Launcher.Launch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Launcher_Launch_Result'>Launcher_Launch_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Empty  {#Empty data-text="Empty"}
*Defined in [fuchsia.developer.console/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.console/launcher.fidl;l=29)*

&lt;EMPTY&gt;

### Launcher_Launch_Response  {#Launcher_Launch_Response data-text="Launcher_Launch_Response"}
*Defined in [fuchsia.developer.console/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.console/launcher.fidl;l=128)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Launcher_Launch_Response.return_code">
            <td><code>return_code</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PackageProgram [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PackageProgram data-text="PackageProgram"}
*Defined in [fuchsia.developer.console/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.console/launcher.fidl;l=60)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PackageProgram.package">
            <td><code>package</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.resolution/'>fuchsia.component.resolution</a>/<a class='link' href='../fuchsia.component.resolution/#Package'>Package</a></code>
            </td>
            <td><p>The resolved package where the launcher looks for the program.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PackageProgram.path">
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The path, relative to the package's directory, where the program
to be launched is found.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RawHandles [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RawHandles data-text="RawHandles"}
*Defined in [fuchsia.developer.console/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.console/launcher.fidl;l=73)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RawHandles.stdin">
            <td><code>stdin</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="RawHandles.stdout">
            <td><code>stdout</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="RawHandles.stderr">
            <td><code>stderr</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### LauncherError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LauncherError data-text="LauncherError"}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.console/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.console/launcher.fidl;l=12)*
<p>Standard errors for the Launcher protocol</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LauncherError.INTERNAL">
<td><h3 id="LauncherError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>Launcher encountered an unspecified, unexpected error.</p>
</td>
        </tr>
        <tr id="LauncherError.NOT_SUPPORTED">
<td><h3 id="LauncherError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>2</code></td>
            <td><p>Received unknown interaction or configuration variant.</p>
</td>
        </tr>
        <tr id="LauncherError.INVALID_NAMESPACE_PATH">
<td><h3 id="LauncherError.INVALID_NAMESPACE_PATH" class="add-link hide-from-toc">INVALID_NAMESPACE_PATH</h3></td>
            <td><code>3</code></td>
            <td><p>An invalid path was provided for the namespace.</p>
</td>
        </tr>
        <tr id="LauncherError.DUPLICATE_NAMESPACE_PATH">
<td><h3 id="LauncherError.DUPLICATE_NAMESPACE_PATH" class="add-link hide-from-toc">DUPLICATE_NAMESPACE_PATH</h3></td>
            <td><code>4</code></td>
            <td><p>Duplicate namespace paths were provided for the namespace.</p>
</td>
        </tr>
        <tr id="LauncherError.PROGRAM_LOAD_FAILED">
<td><h3 id="LauncherError.PROGRAM_LOAD_FAILED" class="add-link hide-from-toc">PROGRAM_LOAD_FAILED</h3></td>
            <td><code>5</code></td>
            <td><p>Failed to load executable VMO from provided program information.</p>
</td>
        </tr>
        <tr id="LauncherError.PROCESS_LAUNCH_FAILED">
<td><h3 id="LauncherError.PROCESS_LAUNCH_FAILED" class="add-link hide-from-toc">PROCESS_LAUNCH_FAILED</h3></td>
            <td><code>6</code></td>
            <td><p>The process could be built, but launching it failed.</p>
</td>
        </tr>
        <tr id="LauncherError.PTY_FAILED">
<td><h3 id="LauncherError.PTY_FAILED" class="add-link hide-from-toc">PTY_FAILED</h3></td>
            <td><code>7</code></td>
            <td><p>Launcher failed to set up the PTY proxying mechanism.</p>
</td>
        </tr>
</table>


## **TABLES**

### LaunchOptions [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LaunchOptions data-text="LaunchOptions"}


*Defined in [fuchsia.developer.console/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.console/launcher.fidl;l=32)*
<p>Options given to <a class='link' href='#Launcher.Launch'>Launcher.Launch</a>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LaunchOptions.name">
<td><h3 id="LaunchOptions.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>The launched process name.</p>
<p>Generated automatically if absent.</p>
</td>
        </tr>
        <tr id="LaunchOptions.args">
<td><h3 id="LaunchOptions.args" class="add-link hide-from-toc">2</h3></td>
            <td><code>args</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>Additional arguments to pass to the launched process.</p>
<p>The server computes argv0 automatically from <code>program</code>.</p>
<p>Interpreted as empty vector if absent.</p>
</td>
        </tr>
        <tr id="LaunchOptions.program">
<td><h3 id="LaunchOptions.program" class="add-link hide-from-toc">3</h3></td>
            <td><code>program</code></td>
            <td>
                <code><a class='link' href='#Program'>Program</a></code>
            </td>
            <td><p>The program to run.</p>
<p>Interpreted as <code>Program.default_shell</code> if absent.</p>
</td>
        </tr>
        <tr id="LaunchOptions.io_handles">
<td><h3 id="LaunchOptions.io_handles" class="add-link hide-from-toc">4</h3></td>
            <td><code>io_handles</code></td>
            <td>
                <code><a class='link' href='#IoHandles'>IoHandles</a></code>
            </td>
            <td><p>The standard input/output handles given to the program.</p>
<p>No standard IO handles are given if absent.</p>
</td>
        </tr>
        <tr id="LaunchOptions.env">
<td><h3 id="LaunchOptions.env" class="add-link hide-from-toc">7</h3></td>
            <td><code>env</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>Environment variables to set for the launched process.</p>
<p>Interpreted as empty vector if absent.</p>
</td>
        </tr>
        <tr id="LaunchOptions.namespace_entries">
<td><h3 id="LaunchOptions.namespace_entries" class="add-link hide-from-toc">8</h3></td>
            <td><code>namespace_entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.process/'>fuchsia.process</a>/<a class='link' href='../fuchsia.process/#NameInfo'>NameInfo</a>&gt;</code>
            </td>
            <td><p>Extra namespace entries to give to the launched process.</p>
<p>Entries that collide with the default entries provided by the developer
console override the defaults.</p>
<p>All namespace entry paths <em>MUST</em> start with a <code>/</code>,
<code>INVALID_NAMESPACE_PATH</code> is returned otherwise.</p>
<p>Interpreted as empty vector if absent.</p>
</td>
        </tr>
        <tr id="LaunchOptions.stopper">
<td><h3 id="LaunchOptions.stopper" class="add-link hide-from-toc">9</h3></td>
            <td><code>stopper</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>An event pair that must be kept alive for the created process to be
maintained.</p>
<p>Optional. If provided, the container job for the launched process is
destroyed when the peer handle for <code>stopper</code> is closed.</p>
</td>
        </tr>
        <tr id="LaunchOptions.directories_fixup">
<td><h3 id="LaunchOptions.directories_fixup" class="add-link hide-from-toc">10</h3></td>
            <td><code>directories_fixup</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Enables fixing up the launch namespace for the conventional shell
namespace.</p>
<p>When using the /toolbox namespace for launching programs, it may be
necessary to organize the directories given to toolbox so that they look
like a &quot;standardized&quot; directory layout. This is a built-in feature that
allows the server to provide this fix up which consists of walking
<code>/directories</code> in the namespace and applying the following renaming
rules:</p>
<ul>
<li><code>/directories/root-ssl-certificates</code> =&gt; <code>/config/ssl</code>.</li>
<li><code>/directories/build-info</code> =&gt; <code>/config/build_info</code>.</li>
<li><code>/directories/[any]</code> =&gt; <code>/[any]</code>.</li>
</ul>
<p>Interpreted as false if absent.</p>
</td>
        </tr>
</table>


## **UNIONS**

### IoHandles [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#IoHandles data-text="IoHandles"}
*Defined in [fuchsia.developer.console/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.console/launcher.fidl;l=71)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="IoHandles.raw_handles">
<td><h3 id="IoHandles.raw_handles" class="add-link hide-from-toc">1</h3></td>
            <td><code>raw_handles</code></td>
            <td>
                <code><a class='link' href='#RawHandles'>RawHandles</a></code>
            </td>
            <td><p>Raw handles are provided to the program.</p>
</td>
        </tr>
        <tr id="IoHandles.pty_socket">
<td><h3 id="IoHandles.pty_socket" class="add-link hide-from-toc">2</h3></td>
            <td><code>pty_socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>A zircon socket is used as data source and the data is forwarded to
the program via a PTY device. Both stderr and stdout end up in the
same socket.</p>
</td>
        </tr>
</table>

### Launcher_Launch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Launcher_Launch_Result data-text="Launcher_Launch_Result"}
*Defined in [fuchsia.developer.console/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.console/launcher.fidl;l=128)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Launcher_Launch_Result.response">
<td><h3 id="Launcher_Launch_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Launcher_Launch_Response'>Launcher_Launch_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Launcher_Launch_Result.err">
<td><h3 id="Launcher_Launch_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LauncherError'>LauncherError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Program [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Program data-text="Program"}
*Defined in [fuchsia.developer.console/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.console/launcher.fidl;l=46)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Program.default_shell">
<td><h3 id="Program.default_shell" class="add-link hide-from-toc">1</h3></td>
            <td><code>default_shell</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>The default developer shell is launched.</p>
<p>The default shell is controlled by product configuration. Thus, when
selecting this program the server automatically fills:</p>
<ul>
<li>environment PATH variable.</li>
<li>arguments for interactive vs not interactive sessions based on
arguments given to <code>LaunchOptions</code>.</li>
</ul>
</td>
        </tr>
        <tr id="Program.from_package">
<td><h3 id="Program.from_package" class="add-link hide-from-toc">2</h3></td>
            <td><code>from_package</code></td>
            <td>
                <code><a class='link' href='#PackageProgram'>PackageProgram</a></code>
            </td>
            <td><p>The provided program from some package is launched.</p>
<p>When <code>from_package</code> is used the provided <code>package</code> is automatically
added to the namespace under <code>/pkg</code>.</p>
</td>
        </tr>
</table>



