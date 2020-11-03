[TOC]

# fuchsia.driver.framework


## **PROTOCOLS**

## Driver {#Driver}
*Defined in [fuchsia.driver.framework/driver_host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/driver_host.fidl#43)*

<p>Protocol through which a driver's lifecycle can be managed.</p>
<p>Closing the protocol's channel is used to signal:</p>
<ol>
<li>To the driver manager that the driver has stopped.</li>
<li>To the driver that it should stop.</li>
</ol>

## DriverHost {#DriverHost}
*Defined in [fuchsia.driver.framework/driver_host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/driver_host.fidl#48)*

<p>Protocol through which a driver host can be managed.</p>

### Start {#fuchsia.driver.framework/DriverHost.Start}

<p>Start a driver within a driver host.</p>

#### Request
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
*Defined in [fuchsia.driver.framework/driver_index.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/driver_index.fidl#12)*

<p>Protocol through which the driver index can be queried.</p>

### Match {#fuchsia.driver.framework/DriverIndex.Match}

<p>Match a set of device arguments to a driver package URL.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#NodeAddArgs'>NodeAddArgs</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverIndex_Match_Result'>DriverIndex_Match_Result</a></code>
            </td>
        </tr></table>

## Node {#Node}
*Defined in [fuchsia.driver.framework/topology.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/topology.fidl#44)*

<p>Protocol through which a driver manages a node that it is bound to.</p>

### AddChild {#fuchsia.driver.framework/Node.AddChild}

<p>Adds a child node to this node.</p>
<p>If <code>node</code> is present, this driver takes responsibility for binding to
the newly created child. Otherwise, the driver framework will locate an
appropriate driver to bind the child to.</p>

#### Request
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



## NodeController {#NodeController}
*Defined in [fuchsia.driver.framework/topology.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/topology.fidl#38)*

<p>Protocol through which a parent node controls one of its children.</p>

### Remove {#fuchsia.driver.framework/NodeController.Remove}

<p>Removes the node and all of its children.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>





## **STRUCTS**

### DriverIndex_Match_Response {#DriverIndex_Match_Response}
*Defined in [fuchsia.driver.framework/driver_index.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/driver_index.fidl#15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DriverIndex_Match_Response.url">
            <td><code>url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DriverIndex_Match_Response.matched_args">
            <td><code>matched_args</code></td>
            <td>
                <code><a class='link' href='#NodeAddArgs'>NodeAddArgs</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### DriverStartArgs {#DriverStartArgs}


*Defined in [fuchsia.driver.framework/driver_host.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/driver_host.fidl#12)*

<p>Arguments for starting a driver.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DriverStartArgs.node">
            <td>1</td>
            <td><code>node</code></td>
            <td>
                <code><a class='link' href='#Node'>Node</a></code>
            </td>
            <td><p>The node that the driver is being bound to.</p>
</td>
        </tr><tr id="DriverStartArgs.symbols">
            <td>2</td>
            <td><code>symbols</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DriverSymbol'>DriverSymbol</a>&gt;[64]</code>
            </td>
            <td><p>The symbols provided to the driver, for |node|. These come from the
driver that added the node, and are filtered to the symbols requested
in the bind program.</p>
</td>
        </tr><tr id="DriverStartArgs.program">
            <td>3</td>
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
            <td>4</td>
            <td><code>ns</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.runner/'>fuchsia.component.runner</a>/<a class='link' href='../fuchsia.component.runner/#ComponentNamespaceEntry'>ComponentNamespaceEntry</a>&gt;[32]</code>
            </td>
            <td><p>The incoming namespace provided to the driver.</p>
</td>
        </tr><tr id="DriverStartArgs.outgoing_dir">
            <td>5</td>
            <td><code>outgoing_dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
            <td><p>The outgoing directory served by the driver.</p>
</td>
        </tr></table>

### DriverSymbol {#DriverSymbol}


*Defined in [fuchsia.driver.framework/topology.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/topology.fidl#17)*

<p>Definition of a symbol provided by a driver, local to a driver host.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DriverSymbol.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td><p>Name of the symbol.</p>
</td>
        </tr><tr id="DriverSymbol.address">
            <td>2</td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#vaddr'>vaddr</a></code>
            </td>
            <td><p>Virtual address of the symbol, within a driver host's process.</p>
</td>
        </tr></table>

### NodeAddArgs {#NodeAddArgs}


*Defined in [fuchsia.driver.framework/topology.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/topology.fidl#26)*

<p>Arguments for adding a node.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="NodeAddArgs.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td><p>The name of the node.</p>
</td>
        </tr><tr id="NodeAddArgs.offers">
            <td>2</td>
            <td><code>offers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.sys2/'>fuchsia.sys2</a>/<a class='link' href='../fuchsia.sys2/#OfferDecl'>OfferDecl</a>&gt;[64]</code>
            </td>
            <td><p>FIDL services to offer to the driver that is bound to this node.</p>
</td>
        </tr><tr id="NodeAddArgs.symbols">
            <td>3</td>
            <td><code>symbols</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DriverSymbol'>DriverSymbol</a>&gt;[64]</code>
            </td>
            <td><p>Functions to provide to the driver that is bound to this node.</p>
</td>
        </tr></table>



## **UNIONS**

### DriverIndex_Match_Result {#DriverIndex_Match_Result}
*Defined in [fuchsia.driver.framework/driver_index.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/driver_index.fidl#15)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DriverIndex_Match_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverIndex_Match_Response'>DriverIndex_Match_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DriverIndex_Match_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_DEVICE_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/topology.fidl#14">MAX_DEVICE_NAME_LENGTH</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="MAX_OFFER_COUNT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/topology.fidl#11">MAX_OFFER_COUNT</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="MAX_SYMBOL_COUNT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/topology.fidl#12">MAX_SYMBOL_COUNT</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="MAX_SYMBOL_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.driver.framework/topology.fidl#13">MAX_SYMBOL_NAME_LENGTH</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



