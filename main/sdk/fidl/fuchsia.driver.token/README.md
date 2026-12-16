<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.driver.token

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Debug {#Debug}
*Defined in [fuchsia.driver.token/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/debug.fidl;l=10)*
<p>Requests to output driver info to persistent logs.</p>


### GetHostKoid {#Debug.GetHostKoid}

<p>Returns the KOID of the host process for the node uniquely identified
by <code>node_token</code>.</p>



#### Request {#Debug.GetHostKoid_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>node_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Debug.GetHostKoid_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Debug_GetHostKoid_Result'>Debug_GetHostKoid_Result</a></code>
            </td>
        </tr>
</table>

### LogStackTrace {#Debug.LogStackTrace}

<p>Triggers a log of a full stack trace for the host corresponding to
a node uniquely identified by <code>node_token</code>.</p>



#### Request {#Debug.LogStackTrace_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>node_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Debug.LogStackTrace_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Debug_LogStackTrace_Result'>Debug_LogStackTrace_Result</a></code>
            </td>
        </tr>
</table>

## NodeBusTopology {#NodeBusTopology}
*Defined in [fuchsia.driver.token/node_bus_topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/node_bus_topology.fidl;l=14)*
<p>Provides the bus topology for the given node.</p>


### Get {#NodeBusTopology.Get}




#### Request {#NodeBusTopology.Get_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr>
</table>


#### Response {#NodeBusTopology.Get_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeBusTopology_Get_Result'>NodeBusTopology_Get_Result</a></code>
            </td>
        </tr>
</table>

## NodeToken {#NodeToken}
*Defined in [fuchsia.driver.token/node_token.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/node_token.fidl;l=14)*
<p>A protocol that is meant to be composed into other protocols to allow driver
clients to query the node token associated with the driver. This token can be
exchanged with the driver framework via protocols such as
<code>fuchsia.driver.token/NodeBusTopology.Get</code> to learn more information about the
node.</p>


### Get {#NodeToken.Get}




#### Request {#NodeToken.Get_Request}

&lt;EMPTY&gt;


#### Response {#NodeToken.Get_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeToken_Get_Result'>NodeToken_Get_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Debug_GetHostKoid_Response  {#Debug_GetHostKoid_Response data-text="Debug_GetHostKoid_Response"}
*Defined in [fuchsia.driver.token/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/debug.fidl;l=21)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Debug_GetHostKoid_Response.host_koid">
            <td><code>host_koid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Debug_LogStackTrace_Response  {#Debug_LogStackTrace_Response data-text="Debug_LogStackTrace_Response"}
*Defined in [fuchsia.driver.token/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/debug.fidl;l=15)*

&lt;EMPTY&gt;

### NodeBusTopology_Get_Response  {#NodeBusTopology_Get_Response data-text="NodeBusTopology_Get_Response"}
*Defined in [fuchsia.driver.token/node_bus_topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/node_bus_topology.fidl;l=17)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NodeBusTopology_Get_Response.path">
            <td><code>path</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#BusInfo'>BusInfo</a>&gt;:20</code>
            </td>
            <td><p>A series of bus fragments descibing the bus topology for this node.
An example:
path[0] = { type: ACPI, address: I2C0, stability: Stable }
path[1] = { type: I2C, address: 0x1, stability: Stable }</p>
</td>
            <td>No default</td>
        </tr>
</table>

### NodeToken_Get_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NodeToken_Get_Response data-text="NodeToken_Get_Response"}
*Defined in [fuchsia.driver.token/node_token.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/node_token.fidl;l=15)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NodeToken_Get_Response.token">
            <td><code>token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>




## **UNIONS**

### Debug_GetHostKoid_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Debug_GetHostKoid_Result data-text="Debug_GetHostKoid_Result"}
*Defined in [fuchsia.driver.token/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/debug.fidl;l=21)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Debug_GetHostKoid_Result.response">
<td><h3 id="Debug_GetHostKoid_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Debug_GetHostKoid_Response'>Debug_GetHostKoid_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_GetHostKoid_Result.err">
<td><h3 id="Debug_GetHostKoid_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_GetHostKoid_Result.framework_err">
<td><h3 id="Debug_GetHostKoid_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Debug_LogStackTrace_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Debug_LogStackTrace_Result data-text="Debug_LogStackTrace_Result"}
*Defined in [fuchsia.driver.token/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/debug.fidl;l=15)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Debug_LogStackTrace_Result.response">
<td><h3 id="Debug_LogStackTrace_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Debug_LogStackTrace_Response'>Debug_LogStackTrace_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_LogStackTrace_Result.err">
<td><h3 id="Debug_LogStackTrace_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_LogStackTrace_Result.framework_err">
<td><h3 id="Debug_LogStackTrace_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### NodeBusTopology_Get_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#NodeBusTopology_Get_Result data-text="NodeBusTopology_Get_Result"}
*Defined in [fuchsia.driver.token/node_bus_topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/node_bus_topology.fidl;l=17)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeBusTopology_Get_Result.response">
<td><h3 id="NodeBusTopology_Get_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NodeBusTopology_Get_Response'>NodeBusTopology_Get_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NodeBusTopology_Get_Result.err">
<td><h3 id="NodeBusTopology_Get_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### NodeToken_Get_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NodeToken_Get_Result data-text="NodeToken_Get_Result"}
*Defined in [fuchsia.driver.token/node_token.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/node_token.fidl;l=15)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeToken_Get_Result.response">
<td><h3 id="NodeToken_Get_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NodeToken_Get_Response'>NodeToken_Get_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NodeToken_Get_Result.err">
<td><h3 id="NodeToken_Get_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_SEGMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.token/node_bus_topology.fidl;l=10">MAX_SEGMENTS</a></td>
                <td>
                    <code>20</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>
