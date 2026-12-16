<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.driver.debug

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Debug {#Debug}
*Defined in [fuchsia.driver.debug/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.debug/debug.fidl;l=25)*
<p>Protocol for executing interactive driver debug commands.</p>


### Execute {#Debug.Execute}

<p>Executes a command with the provided argument vector.</p>
<p>The argument vector <code>args</code> is passed to the driver's command handler
as-is, without in-flight modification. The argument vector follows
standard command-line conventions (analogous to argv), where the first
argument (<code>args[0]</code>) is typically the command or subcommand name,
followed by any flags or positional arguments.</p>
<p>Standard output and standard error from command execution are streamed
to the provided <code>stdout</code> and <code>stderr</code> sockets. The driver or command
handler writes to these sockets and closes them upon or before
returning the response.</p>
<p>Returns the command's process exit code (<code>exit_code</code>), where 0
typically denotes success.</p>
<h2>Error</h2>
<p>Returns a <code>zx.Status</code> error if the execution request itself fails:</p>
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code>: <code>args</code> is empty.</li>
<li><code>ZX_ERR_NOT_FOUND</code>: The requested command in <code>args[0]</code> is unknown.</li>
</ul>



#### Request {#Debug.Execute_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>args</code></td>
            <td>
                <code>vector&lt;string:1024&gt;:128</code>
            </td>
        </tr>
        <tr>
            <td><code>stdout</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>stderr</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Debug.Execute_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Debug_Execute_Result'>Debug_Execute_Result</a></code>
            </td>
        </tr>
</table>

### ListCommands {#Debug.ListCommands}

<p>Lists all supported commands and their descriptions.</p>



#### Request {#Debug.ListCommands_Request}

&lt;EMPTY&gt;


#### Response {#Debug.ListCommands_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Debug_ListCommands_Result'>Debug_ListCommands_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Debug_Execute_Response  {#Debug_Execute_Response data-text="Debug_Execute_Response"}
*Defined in [fuchsia.driver.debug/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.debug/debug.fidl;l=65)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Debug_Execute_Response.exit_code">
            <td><code>exit_code</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>The command's exit code, where 0 typically denotes success.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Debug_ListCommands_Response  {#Debug_ListCommands_Response data-text="Debug_ListCommands_Response"}
*Defined in [fuchsia.driver.debug/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.debug/debug.fidl;l=71)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Debug_ListCommands_Response.commands">
            <td><code>commands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CommandInfo'>CommandInfo</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### CommandInfo  {#CommandInfo data-text="CommandInfo"}


*Defined in [fuchsia.driver.debug/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.debug/debug.fidl;l=15)*
<p>Metadata for a supported command in the Debug protocol.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CommandInfo.name">
<td><h3 id="CommandInfo.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>The name of the command.</p>
</td>
        </tr>
        <tr id="CommandInfo.description">
<td><h3 id="CommandInfo.description" class="add-link hide-from-toc">2</h3></td>
            <td><code>description</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>A human-readable description of what the command does and its usage.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Debug_Execute_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Debug_Execute_Result data-text="Debug_Execute_Result"}
*Defined in [fuchsia.driver.debug/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.debug/debug.fidl;l=65)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Debug_Execute_Result.response">
<td><h3 id="Debug_Execute_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Debug_Execute_Response'>Debug_Execute_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_Execute_Result.err">
<td><h3 id="Debug_Execute_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_Execute_Result.framework_err">
<td><h3 id="Debug_Execute_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Debug_ListCommands_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Debug_ListCommands_Result data-text="Debug_ListCommands_Result"}
*Defined in [fuchsia.driver.debug/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.debug/debug.fidl;l=71)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Debug_ListCommands_Result.response">
<td><h3 id="Debug_ListCommands_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Debug_ListCommands_Response'>Debug_ListCommands_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_ListCommands_Result.err">
<td><h3 id="Debug_ListCommands_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_ListCommands_Result.framework_err">
<td><h3 id="Debug_ListCommands_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_ARG_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.debug/debug.fidl;l=10">MAX_ARG_COUNT</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_ARG_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.debug/debug.fidl;l=9">MAX_ARG_LENGTH</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COMMAND_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.debug/debug.fidl;l=12">MAX_COMMAND_COUNT</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_COMMAND_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.debug/debug.fidl;l=8">MAX_COMMAND_NAME_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DESCRIPTION_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.debug/debug.fidl;l=11">MAX_DESCRIPTION_LENGTH</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>
