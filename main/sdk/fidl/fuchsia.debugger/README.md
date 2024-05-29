<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.debugger

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>


## **PROTOCOLS**

## AgentIterator {#AgentIterator}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=115)*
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
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=68)*


### AttachTo {#DebugAgent.AttachTo}

<p>Use the given filter to attach to any existing or subsequently created
components. This method will return the number of matches that were
present at the time of calling this method. All attached processes will
be detached when this agent is destroyed.</p>
<p>|filter| will be inspected for validity, with corresponding errors
returned. If the filter is invalid, no attaches will occur.</p>
<p>|num_matches| will contain the number of matches that were found
immediately upon filter installation if there was no error, that is, the
number of processes immediately within (or recursively in this realm, if
the option is specified) this component's corresponding job. Note that
filters may be installed <em>before</em> any components are actually resolved
and matched, so this number may be 0. This return value may be safely
ignored.</p>
<p>Invalid filters will return an error, see Filter above for details on
how to construct a filter.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#DebugAgent.AttachTo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pattern</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#FilterType'>FilterType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#FilterOptions'>FilterOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#DebugAgent.AttachTo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_AttachTo_Result'>DebugAgent_AttachTo_Result</a></code>
            </td>
        </tr>
</table>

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
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=123)*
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
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=109)*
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

### DebugAgent_AttachTo_Response  {#DebugAgent_AttachTo_Response data-text="DebugAgent_AttachTo_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=103)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DebugAgent_AttachTo_Response.num_matches">
            <td><code>num_matches</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DebugAgent_Connect_Response  {#DebugAgent_Connect_Response data-text="DebugAgent_Connect_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=74)*

&lt;EMPTY&gt;

### Filter  {#Filter data-text="Filter"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=55)*
<p>A filter that will apply to processes and components running now and in the
future. Any component or process that matches the given pattern and type
will be attached, thereafter allowing clients to query information about the
program(s). A valid filter will always contain a non-empty pattern string,
and a FilterType to discern what to compare the pattern against. Additional
options may be specified via FilterOptions.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Filter.pattern">
            <td><code>pattern</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A string pattern to be matched against the given |type|. An empty
pattern will result in a NO_PATTERN error.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Filter.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#FilterType'>FilterType</a></code>
            </td>
            <td><p>How to interpret |pattern|. See FilterType.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Filter.options">
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#FilterOptions'>FilterOptions</a></code>
            </td>
            <td><p>Additional options for this filter. See FilterOptions.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Launcher_Launch_Response  {#Launcher_Launch_Response data-text="Launcher_Launch_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=130)*

&lt;EMPTY&gt;


## **ENUMS**

### FilterError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FilterError data-text="FilterError"}
Type: <code>uint32</code>

*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=18)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FilterError.NO_PATTERN">
<td><h3 id="FilterError.NO_PATTERN" class="add-link hide-from-toc">NO_PATTERN</h3></td>
            <td><code>1</code></td>
            <td><p>Indicates that there was no pattern given in the filter.</p>
</td>
        </tr>
        <tr id="FilterError.UNKNOWN_TYPE">
<td><h3 id="FilterError.UNKNOWN_TYPE" class="add-link hide-from-toc">UNKNOWN_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>FilterType was either unspecified or an otherwise unknown type to this agent.</p>
</td>
        </tr>
</table>

### FilterType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FilterType data-text="FilterType"}
Type: <code>uint8</code>

*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=26)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FilterType.URL">
<td><h3 id="FilterType.URL" class="add-link hide-from-toc">URL</h3></td>
            <td><code>0</code></td>
            <td><p>Performs an exact match against a component's URL, sans hash values.
e.g. pattern fuchsia-pkg://fuchsia.com/package#meta/component.cm will
match fuchsia-pkg://fuchsia.com/package?hash=1234abcd#meta/component.cm.</p>
</td>
        </tr>
        <tr id="FilterType.MONIKER">
<td><h3 id="FilterType.MONIKER" class="add-link hide-from-toc">MONIKER</h3></td>
            <td><code>1</code></td>
            <td><p>Performs an exact match against a component's full moniker.</p>
</td>
        </tr>
        <tr id="FilterType.MONIKER_PREFIX">
<td><h3 id="FilterType.MONIKER_PREFIX" class="add-link hide-from-toc">MONIKER_PREFIX</h3></td>
            <td><code>2</code></td>
            <td><p>Matches any component moniker that includes the pattern as a prefix.</p>
</td>
        </tr>
        <tr id="FilterType.MONIKER_SUFFIX">
<td><h3 id="FilterType.MONIKER_SUFFIX" class="add-link hide-from-toc">MONIKER_SUFFIX</h3></td>
            <td><code>3</code></td>
            <td><p>Matches any component moniker that includes the pattern as a suffix.</p>
</td>
        </tr>
</table>


## **TABLES**

### FilterOptions  {#FilterOptions data-text="FilterOptions"}


*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=40)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FilterOptions.recursive">
<td><h3 id="FilterOptions.recursive" class="add-link hide-from-toc">1</h3></td>
            <td><code>recursive</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not to also match all child components in the matching
component's realm. When true, the matching component's full moniker will
be assumed to be the root of the realm, and all children components will
be launched within this realm.</p>
</td>
        </tr>
</table>


## **UNIONS**

### DebugAgent_AttachTo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DebugAgent_AttachTo_Result data-text="DebugAgent_AttachTo_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=103)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugAgent_AttachTo_Result.response">
<td><h3 id="DebugAgent_AttachTo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_AttachTo_Response'>DebugAgent_AttachTo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_AttachTo_Result.err">
<td><h3 id="DebugAgent_AttachTo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FilterError'>FilterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_AttachTo_Result.framework_err">
<td><h3 id="DebugAgent_AttachTo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DebugAgent_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DebugAgent_Connect_Result data-text="DebugAgent_Connect_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=74)*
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
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=130)*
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



