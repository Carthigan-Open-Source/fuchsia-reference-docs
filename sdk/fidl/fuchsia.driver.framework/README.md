<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.driver.framework



## **PROTOCOLS**

## Driver {#Driver}
*Defined in [fuchsia.driver.framework/driver_host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_host.fidl;l=67)*

<p>Protocol through which a driver's lifecycle can be managed.</p>
<p>Closing the protocol's channel is used to signal:</p>
<ol>
<li>To the driver runner that the driver has stopped.</li>
<li>To the driver host that the driver should stop.</li>
</ol>


## DriverHost {#DriverHost}
*Defined in [fuchsia.driver.framework/driver_host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_host.fidl;l=71)*

<p>Protocol through which a driver host can be managed.</p>


### Start {#DriverHost.Start}

<p>Start a driver within a driver host.</p>


#### Request {#DriverHost.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_args</code></td>
            <td>
                <code><a class='link' href='#DriverStartArgs'>DriverStartArgs</a></code>
            </td>
        </tr><tr>
            <td><code>driver</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Driver'>Driver</a>&gt;</code>
            </td>
        </tr></table>



## DriverIndex {#DriverIndex}
*Defined in [fuchsia.driver.framework/driver_index.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_index.fidl;l=38)*

<p>Protocol through which the driver index can be queried.</p>


### MatchDriver {#DriverIndex.MatchDriver}

<p>Match a set of device arguments to a driver package URL.</p>


#### Request {#DriverIndex.MatchDriver_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#NodeAddArgs'>NodeAddArgs</a></code>
            </td>
        </tr></table>


#### Response {#DriverIndex.MatchDriver_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverIndex_MatchDriver_Result'>DriverIndex_MatchDriver_Result</a></code>
            </td>
        </tr></table>

### MatchDriversV1 {#DriverIndex.MatchDriversV1}

<p>This function returns a vector of drivers that match a device.
This should only be used by DFv1 and should be removed.
If more than MAX drivers match, only MAX drivers will be returned.</p>


#### Request {#DriverIndex.MatchDriversV1_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#NodeAddArgs'>NodeAddArgs</a></code>
            </td>
        </tr></table>


#### Response {#DriverIndex.MatchDriversV1_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverIndex_MatchDriversV1_Result'>DriverIndex_MatchDriversV1_Result</a></code>
            </td>
        </tr></table>

### WaitForBaseDrivers {#DriverIndex.WaitForBaseDrivers}

<p>This function will block until base drivers are loaded.</p>


#### Request {#DriverIndex.WaitForBaseDrivers_Request}
&lt;EMPTY&gt;


#### Response {#DriverIndex.WaitForBaseDrivers_Response}
&lt;EMPTY&gt;

## Node {#Node}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=104)*

<p>Protocol through which a driver manages a node that it is bound to.</p>


### AddChild {#Node.AddChild}

<p>Adds a child node to this node.</p>
<p>If <code>node</code> is present, this driver takes responsibility for binding to
the newly created child. Otherwise, the driver framework will locate an
appropriate driver to bind the child to.</p>


#### Request {#Node.AddChild_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#NodeAddArgs'>NodeAddArgs</a></code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#NodeController'>NodeController</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>node</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Node'>Node</a>&gt;?</code>
            </td>
        </tr></table>


#### Response {#Node.AddChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node_AddChild_Result'>Node_AddChild_Result</a></code>
            </td>
        </tr></table>

## NodeController {#NodeController}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=72)*

<p>Protocol through which a parent node controls one of its children.</p>


### OnBind {#NodeController.OnBind}

<p>Event that is triggered when the associated <code>Node</code> is bound to a driver.</p>




#### Response {#NodeController.OnBind_Response}
&lt;EMPTY&gt;

### Remove {#NodeController.Remove}

<p>Removes the node and all of its children.</p>


#### Request {#NodeController.Remove_Request}
&lt;EMPTY&gt;





## **STRUCTS**

### DriverIndex_MatchDriver_Response  {#DriverIndex_MatchDriver_Response data-text="DriverIndex_MatchDriver_Response"}
*Defined in [fuchsia.driver.framework/driver_index.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_index.fidl;l=42)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DriverIndex_MatchDriver_Response.driver">
            <td><code>driver</code></td>
            <td>
                <code><a class='link' href='#MatchedDriver'>MatchedDriver</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DriverIndex_MatchDriversV1_Response  {#DriverIndex_MatchDriversV1_Response data-text="DriverIndex_MatchDriversV1_Response"}
*Defined in [fuchsia.driver.framework/driver_index.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_index.fidl;l=55)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DriverIndex_MatchDriversV1_Response.drivers">
            <td><code>drivers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MatchedDriver'>MatchedDriver</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Node_AddChild_Response  {#Node_AddChild_Response data-text="Node_AddChild_Response"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=114)*




&lt;EMPTY&gt;



## **ENUMS**

### NodeError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#NodeError}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=81)*

<p>Error codes for the Node protocol.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="NodeError.NODE_REMOVED">
            <td><code>NODE_REMOVED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="NodeError.NAME_MISSING">
            <td><code>NAME_MISSING</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="NodeError.NAME_INVALID">
            <td><code>NAME_INVALID</code></td>
            <td><code>3</code></td>
            <td><p>The Node's name is invalid. Specifically, it must not contain a period
in its name.</p>

</td>
        </tr><tr id="NodeError.NAME_ALREADY_EXISTS">
            <td><code>NAME_ALREADY_EXISTS</code></td>
            <td><code>4</code></td>
            <td><p>A sibling Node exists with the same name.</p>

</td>
        </tr><tr id="NodeError.OFFER_SOURCE_NAME_MISSING">
            <td><code>OFFER_SOURCE_NAME_MISSING</code></td>
            <td><code>5</code></td>
            <td><p>An offer for this Node is missing a source name.</p>

</td>
        </tr><tr id="NodeError.OFFER_REF_EXISTS">
            <td><code>OFFER_REF_EXISTS</code></td>
            <td><code>6</code></td>
            <td><p>An offer for this Node should not have a source or target.</p>

</td>
        </tr><tr id="NodeError.SYMBOL_NAME_MISSING">
            <td><code>SYMBOL_NAME_MISSING</code></td>
            <td><code>7</code></td>
            <td><p>A symbol for this Node is missing a name.</p>

</td>
        </tr><tr id="NodeError.SYMBOL_ADDRESS_MISSING">
            <td><code>SYMBOL_ADDRESS_MISSING</code></td>
            <td><code>8</code></td>
            <td><p>A symbol for this Node is missing an address.</p>

</td>
        </tr><tr id="NodeError.SYMBOL_ALREADY_EXISTS">
            <td><code>SYMBOL_ALREADY_EXISTS</code></td>
            <td><code>9</code></td>
            <td><p>There is another symbol for this Node with the same name.</p>

</td>
        </tr></table>



## **TABLES**

### DriverCapabilities [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DriverCapabilities data-text="DriverCapabilities"}


*Defined in [fuchsia.driver.framework/driver_host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_host.fidl;l=16)*

<p>Capabilities for a driver.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DriverCapabilities.node_name">
            <td>1</td>
            <td><code>node_name</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td><p>Name of the node that provided |offers|.</p>

</td>
        </tr><tr id="DriverCapabilities.offers">
            <td>2</td>
            <td><code>offers</code></td>
            <td>
                <code>vector&lt;string&gt;[128]</code>
            </td>
            <td><p>Offers provided to a driver. These are names of FIDL protocols that can
be accessed through |exposed_dir|.</p>

</td>
        </tr><tr id="DriverCapabilities.exposed_dir">
            <td>3</td>
            <td><code>exposed_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>Exposed directory through which |offers| can be accessed.</p>

</td>
        </tr></table>

### DriverStartArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DriverStartArgs data-text="DriverStartArgs"}


*Defined in [fuchsia.driver.framework/driver_host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_host.fidl;l=29)*

<p>Arguments for starting a driver.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DriverStartArgs.node">
            <td>1</td>
            <td><code>node</code></td>
            <td>
                <code><a class='link' href='#Node'>Node</a></code>
            </td>
            <td><p>Node that the driver is bound to.</p>

</td>
        </tr><tr id="DriverStartArgs.symbols">
            <td>2</td>
            <td><code>symbols</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeSymbol'>NodeSymbol</a>&gt;[64]</code>
            </td>
            <td><p>Symbols provided to the driver, for |node|. These come from the driver
that added |node|, and are filtered to the symbols requested in the bind
program.</p>

</td>
        </tr><tr id="DriverStartArgs.url">
            <td>3</td>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>URL of the package containing the driver. This is purely informational,
used only to provide data for inspect.</p>

</td>
        </tr><tr id="DriverStartArgs.program">
            <td>4</td>
            <td><code>program</code></td>
            <td>
                <code><a class='link' href='../fuchsia.data/'>fuchsia.data</a>/<a class='link' href='../fuchsia.data/#Dictionary'>Dictionary</a></code>
            </td>
            <td><p>Information about the driver to start. Currently, we support the
following entries:</p>
<ol>
<li>&quot;binary&quot;: a string containing the package-relative path to the
driver binary.</li>
<li>&quot;colocate&quot; (optional): a string containing &quot;true&quot; or &quot;false&quot;
specifying whether the driver should be colocated in the same
driver host as the driver that added |node|. If not specified, the
driver will be launched in a new driver host.</li>
</ol>

</td>
        </tr><tr id="DriverStartArgs.ns">
            <td>5</td>
            <td><code>ns</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.runner/'>fuchsia.component.runner</a>/<a class='link' href='../fuchsia.component.runner/#ComponentNamespaceEntry'>ComponentNamespaceEntry</a>&gt;[32]</code>
            </td>
            <td><p>Incoming namespace provided to the driver.</p>

</td>
        </tr><tr id="DriverStartArgs.outgoing_dir">
            <td>6</td>
            <td><code>outgoing_dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
            <td><p>Outgoing directory served by the driver.</p>

</td>
        </tr><tr id="DriverStartArgs.capabilities">
            <td>7</td>
            <td><code>capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DriverCapabilities'>DriverCapabilities</a>&gt;[64]</code>
            </td>
            <td><p>Capabilities provided to the driver, for |node|.</p>

</td>
        </tr></table>

### MatchedDriver  {#MatchedDriver data-text="MatchedDriver"}


*Defined in [fuchsia.driver.framework/driver_index.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_index.fidl;l=11)*

<p>Driver matched by the driver index.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="MatchedDriver.url">
            <td>1</td>
            <td><code>url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>URL of the driver component.</p>

</td>
        </tr><tr id="MatchedDriver.node_index">
            <td>2</td>
            <td><code>node_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Node index for a composite driver (optional).</p>

</td>
        </tr><tr id="MatchedDriver.num_nodes">
            <td>3</td>
            <td><code>num_nodes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Total number of nodes for a composite driver (optional).</p>

</td>
        </tr><tr id="MatchedDriver.composite_node_names">
            <td>6</td>
            <td><code>composite_node_names</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>A list of all the node names for this composite driver (optional).
These are ordered according to index.</p>

</td>
        </tr><tr id="MatchedDriver.composite_name">
            <td>5</td>
            <td><code>composite_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the composite device that is created (optional).</p>

</td>
        </tr><tr id="MatchedDriver.driver_url">
            <td>4</td>
            <td><code>driver_url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>URL of the driver library.
This should only be used by DriverManager before Drivers-As-Components.</p>

</td>
        </tr><tr id="MatchedDriver.colocate">
            <td>7</td>
            <td><code>colocate</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If this is true then the driver should be colocated in its parent's DriverHost.</p>

</td>
        </tr></table>

### NodeAddArgs  {#NodeAddArgs data-text="NodeAddArgs"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=57)*

<p>Arguments for adding a node.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="NodeAddArgs.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td><p>Name of the node.</p>

</td>
        </tr><tr id="NodeAddArgs.offers">
            <td>2</td>
            <td><code>offers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Offer'>Offer</a>&gt;[128]</code>
            </td>
            <td><p>Capabilities to offer to the driver that is bound to this node.</p>

</td>
        </tr><tr id="NodeAddArgs.symbols">
            <td>3</td>
            <td><code>symbols</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeSymbol'>NodeSymbol</a>&gt;[64]</code>
            </td>
            <td><p>Functions to provide to the driver that is bound to this node.</p>

</td>
        </tr><tr id="NodeAddArgs.properties">
            <td>4</td>
            <td><code>properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeProperty'>NodeProperty</a>&gt;[64]</code>
            </td>
            <td><p>Properties of the node.</p>

</td>
        </tr></table>

### NodeProperty  {#NodeProperty data-text="NodeProperty"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=48)*

<p>Definition of a property for a node. A property is commonly used to match a
node to a driver for driver binding.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="NodeProperty.key">
            <td>1</td>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#NodePropertyKey'>NodePropertyKey</a></code>
            </td>
            <td><p>Key for the property.</p>

</td>
        </tr><tr id="NodeProperty.value">
            <td>2</td>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#NodePropertyValue'>NodePropertyValue</a></code>
            </td>
            <td><p>Value for the property.</p>

</td>
        </tr></table>

### NodeSymbol  {#NodeSymbol data-text="NodeSymbol"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=27)*

<p>Definition of a symbol provided by a driver for a node. A symbol is local to
a driver host.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="NodeSymbol.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td><p>Name of the symbol.</p>

</td>
        </tr><tr id="NodeSymbol.address">
            <td>2</td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#vaddr'>vaddr</a></code>
            </td>
            <td><p>Virtual address of the symbol, within a driver host's process.</p>

</td>
        </tr></table>



## **UNIONS**

### DriverIndex_MatchDriver_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DriverIndex_MatchDriver_Result data-text="DriverIndex_MatchDriver_Result"}
*Defined in [fuchsia.driver.framework/driver_index.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_index.fidl;l=42)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DriverIndex_MatchDriver_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverIndex_MatchDriver_Response'>DriverIndex_MatchDriver_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DriverIndex_MatchDriver_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DriverIndex_MatchDriversV1_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DriverIndex_MatchDriversV1_Result data-text="DriverIndex_MatchDriversV1_Result"}
*Defined in [fuchsia.driver.framework/driver_index.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_index.fidl;l=55)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DriverIndex_MatchDriversV1_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverIndex_MatchDriversV1_Response'>DriverIndex_MatchDriversV1_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DriverIndex_MatchDriversV1_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### NodePropertyKey [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#NodePropertyKey data-text="NodePropertyKey"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=35)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="NodePropertyKey.int_value">
            <td>1</td>
            <td><code>int_value</code></td>
            <td>
                <code><a class='link' href='#NodePropertyKeyUint'>NodePropertyKeyUint</a></code>
            </td>
            <td>
</td>
        </tr><tr id="NodePropertyKey.string_value">
            <td>2</td>
            <td><code>string_value</code></td>
            <td>
                <code><a class='link' href='#NodePropertyKeyString'>NodePropertyKeyString</a></code>
            </td>
            <td>
</td>
        </tr></table>

### NodePropertyValue [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#NodePropertyValue data-text="NodePropertyValue"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=40)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="NodePropertyValue.int_value">
            <td>1</td>
            <td><code>int_value</code></td>
            <td>
                <code><a class='link' href='#NodePropertyValueUint'>NodePropertyValueUint</a></code>
            </td>
            <td>
</td>
        </tr><tr id="NodePropertyValue.string_value">
            <td>2</td>
            <td><code>string_value</code></td>
            <td>
                <code><a class='link' href='#NodePropertyValueString'>NodePropertyValueString</a></code>
            </td>
            <td>
</td>
        </tr><tr id="NodePropertyValue.bool_value">
            <td>3</td>
            <td><code>bool_value</code></td>
            <td>
                <code><a class='link' href='#NodePropertyValueBool'>NodePropertyValueBool</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Node_AddChild_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Node_AddChild_Result data-text="Node_AddChild_Result"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=114)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Node_AddChild_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node_AddChild_Response'>Node_AddChild_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Node_AddChild_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#NodeError'>NodeError</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_CAPABILITY_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_host.fidl;l=13">MAX_CAPABILITY_COUNT</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NAMESPACE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_host.fidl;l=12">MAX_NAMESPACE_COUNT</a></td>
            <td>
                    <code><a class='link' href='../fuchsia.component.runner/'>fuchsia.component.runner</a>/<a class='link' href='../fuchsia.component.runner/#MAX_NAMESPACE_COUNT'>MAX_NAMESPACE_COUNT</a></code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NODE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=22">MAX_NODE_NAME_LENGTH</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_OFFER_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=18">MAX_OFFER_COUNT</a></td>
            <td>
                    <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#MAX_DYNAMIC_OFFER_COUNT'>MAX_DYNAMIC_OFFER_COUNT</a></code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_PROPERTY_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=20">MAX_PROPERTY_COUNT</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_SYMBOL_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=19">MAX_SYMBOL_COUNT</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_SYMBOL_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=23">MAX_SYMBOL_NAME_LENGTH</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="NodePropertyKeyString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=11">NodePropertyKeyString</a></td>
            <td>
                <code>string</code>[<code>256</code>]</td>
            <td>
</td>
        </tr><tr id="NodePropertyKeyUint">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=12">NodePropertyKeyUint</a></td>
            <td>
                <code>uint32</code></td>
            <td>
</td>
        </tr><tr id="NodePropertyValueBool">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=15">NodePropertyValueBool</a></td>
            <td>
                <code>bool</code></td>
            <td>
</td>
        </tr><tr id="NodePropertyValueEnum">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=16">NodePropertyValueEnum</a></td>
            <td>
                <code>string</code>[<code>256</code>]</td>
            <td>
</td>
        </tr><tr id="NodePropertyValueString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=14">NodePropertyValueString</a></td>
            <td>
                <code>string</code>[<code>256</code>]</td>
            <td>
</td>
        </tr><tr id="NodePropertyValueUint">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=13">NodePropertyValueUint</a></td>
            <td>
                <code>uint32</code></td>
            <td>
</td>
        </tr></table>

