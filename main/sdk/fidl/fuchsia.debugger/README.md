<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.debugger

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>


## **PROTOCOLS**

## AgentIterator {#AgentIterator}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=42)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#AgentIterator.GetNext}




#### Request {#AgentIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#AgentIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>agents</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Agent'>Agent</a>&gt;</code>
            </td>
        </tr>
</table>

## AttachedProcessIterator {#AttachedProcessIterator}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=11)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#AttachedProcessIterator.GetNext}




#### Request {#AttachedProcessIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#AttachedProcessIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>process_names</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr>
</table>

## DebugAgent {#DebugAgent}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=18)*


### Connect {#DebugAgent.Connect}

<p>Hand the DebugAgent a socket that connects it to the debugger. This
will return ZX_ERR_ALREADY_BOUND if a connection already exists. When
the socket is closed, the DebugAgent will exit.</p>



#### Request {#DebugAgent.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
</table>


#### Response {#DebugAgent.Connect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_Connect_Result'>DebugAgent_Connect_Result</a></code>
            </td>
        </tr>
</table>

### GetAttachedProcesses {#DebugAgent.GetAttachedProcesses}

<p>Iterator over all processes that this agent is attached to. Note this is
not the same as the set of installed filters, but rather the set of
filters that matched and were later successfully attached.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#DebugAgent.GetAttachedProcesses_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#AttachedProcessIterator'>AttachedProcessIterator</a>&gt;</code>
            </td>
        </tr>
</table>


## Launcher {#Launcher}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=50)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetAgents {#Launcher.GetAgents}

<p>Iterator over all DebugAgent instances.</p>



#### Request {#Launcher.GetAgents_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#AgentIterator'>AgentIterator</a>&gt;</code>
            </td>
        </tr>
</table>


### Launch {#Launcher.Launch}

<p>Launch a new instance of DebugAgent listening on |agent|. The DebugAgent
will exit upon closing the corresponding client_end of this channel.
Clients must not close the channel until the debugging session is
completed.</p>



#### Request {#Launcher.Launch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>agent</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#DebugAgent'>DebugAgent</a>&gt;</code>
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

### Agent [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Agent data-text="Agent"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=36)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Agent.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#child_name'>child_name</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Agent.client_end">
            <td><code>client_end</code></td>
            <td>
                <code><a class='link' href='#DebugAgent'>DebugAgent</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DebugAgent_Connect_Response  {#DebugAgent_Connect_Response data-text="DebugAgent_Connect_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=24)*

&lt;EMPTY&gt;

### Launcher_Launch_Response  {#Launcher_Launch_Response data-text="Launcher_Launch_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=57)*

&lt;EMPTY&gt;




## **UNIONS**

### DebugAgent_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DebugAgent_Connect_Result data-text="DebugAgent_Connect_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=24)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugAgent_Connect_Result.response">
<td><h3 id="DebugAgent_Connect_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_Connect_Response'>DebugAgent_Connect_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_Connect_Result.err">
<td><h3 id="DebugAgent_Connect_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_Connect_Result.framework_err">
<td><h3 id="DebugAgent_Connect_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Launcher_Launch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Launcher_Launch_Result data-text="Launcher_Launch_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=57)*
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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Launcher_Launch_Result.framework_err">
<td><h3 id="Launcher_Launch_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



