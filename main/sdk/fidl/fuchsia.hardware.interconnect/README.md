<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.interconnect

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=85)*


### GetNodeGraph {#Device.GetNodeGraph}

<p>Returns a list of all nodes and edges between those nodes.
Edges are directional, so if an interconnect allows bidirectional traffic,
it should be listed twice, once for each direction of traffic flow.
Edges must only be specified for directly adjacent nodes.</p>



#### Request {#Device.GetNodeGraph_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetNodeGraph_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetNodeGraph_Result'>Device_GetNodeGraph_Result</a></code>
            </td>
        </tr>
</table>

### GetPathEndpoints {#Device.GetPathEndpoints}

<p>The paths within the interconnect node graph which see bus traffic
and need to have constraints applied to by drivers. Each path will have
a device node instantiated for it.</p>



#### Request {#Device.GetPathEndpoints_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetPathEndpoints_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetPathEndpoints_Result'>Device_GetPathEndpoints_Result</a></code>
            </td>
        </tr>
</table>

### SetNodesBandwidth {#Device.SetNodesBandwidth}




#### Request {#Device.SetNodesBandwidth_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>nodes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeBandwidth'>NodeBandwidth</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Device.SetNodesBandwidth_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetNodesBandwidth_Result'>Device_SetNodesBandwidth_Result</a></code>
            </td>
        </tr>
</table>

## Path {#Path}
*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=117)*
<p>Represents a path from a node in one interconnect to another.</p>


### SetBandwidth {#Path.SetBandwidth}

<p>Sets the bandwidth interconnect path.</p>



#### Request {#Path.SetBandwidth_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BandwidthRequest'>BandwidthRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Path.SetBandwidth_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Path_SetBandwidth_Result'>Path_SetBandwidth_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_GetNodeGraph_Response  {#Device_GetNodeGraph_Response data-text="Device_GetNodeGraph_Response"}
*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=96)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetNodeGraph_Response.nodes">
            <td><code>nodes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Node'>Node</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetNodeGraph_Response.edges">
            <td><code>edges</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Edge'>Edge</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetPathEndpoints_Response  {#Device_GetPathEndpoints_Response data-text="Device_GetPathEndpoints_Response"}
*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=104)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetPathEndpoints_Response.paths">
            <td><code>paths</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PathEndpoints'>PathEndpoints</a>&gt;</code>
            </td>
            <td><p>Paths need not be between adjacent nodes, but a valid path from source node
to destination node must exist in the node graph.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_SetNodesBandwidth_Response  {#Device_SetNodesBandwidth_Response data-text="Device_SetNodesBandwidth_Response"}
*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=88)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_SetNodesBandwidth_Response.aggregated_bandwidth">
            <td><code>aggregated_bandwidth</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AggregatedBandwidth'>AggregatedBandwidth</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Path_SetBandwidth_Response  {#Path_SetBandwidth_Response data-text="Path_SetBandwidth_Response"}
*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=119)*

&lt;EMPTY&gt;



## **TABLES**

### AggregatedBandwidth  {#AggregatedBandwidth data-text="AggregatedBandwidth"}


*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=28)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AggregatedBandwidth.node_id">
<td><h3 id="AggregatedBandwidth.node_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>node_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Unique ID that refers to the node this bandwidth is requested for.</p>
</td>
        </tr>
        <tr id="AggregatedBandwidth.average_bandwidth_bps">
<td><h3 id="AggregatedBandwidth.average_bandwidth_bps" class="add-link hide-from-toc">2</h3></td>
            <td><code>average_bandwidth_bps</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The computed aggregate average bandwidth value, derived from requests.</p>
</td>
        </tr>
        <tr id="AggregatedBandwidth.peak_bandwidth_bps">
<td><h3 id="AggregatedBandwidth.peak_bandwidth_bps" class="add-link hide-from-toc">3</h3></td>
            <td><code>peak_bandwidth_bps</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The computed aggregate peak bandwidth value, derived from requests.</p>
</td>
        </tr>
</table>

### BandwidthRequest  {#BandwidthRequest data-text="BandwidthRequest"}


*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=14)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BandwidthRequest.average_bandwidth_bps">
<td><h3 id="BandwidthRequest.average_bandwidth_bps" class="add-link hide-from-toc">1</h3></td>
            <td><code>average_bandwidth_bps</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="BandwidthRequest.peak_bandwidth_bps">
<td><h3 id="BandwidthRequest.peak_bandwidth_bps" class="add-link hide-from-toc">2</h3></td>
            <td><code>peak_bandwidth_bps</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="BandwidthRequest.tag">
<td><h3 id="BandwidthRequest.tag" class="add-link hide-from-toc">3</h3></td>
            <td><code>tag</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional tag to be associated with the request.</p>
</td>
        </tr>
</table>

### Edge  {#Edge data-text="Edge"}


*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=50)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Edge.src_node_id">
<td><h3 id="Edge.src_node_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>src_node_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Source where bus traffic may originate.</p>
</td>
        </tr>
        <tr id="Edge.dst_node_id">
<td><h3 id="Edge.dst_node_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>dst_node_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Destination where bus traffic may travel to.</p>
</td>
        </tr>
        <tr id="Edge.weight">
<td><h3 id="Edge.weight" class="add-link hide-from-toc">3</h3></td>
            <td><code>weight</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An optional weight to apply to the edge. Used for calculating the optimal
path from between two nodes. If there are multiple paths from one node to
another, the path will be calculated by optimizing for the smallest sum of
all edge weights along the path. If not provided, the weight is assumed to
be 1.</p>
</td>
        </tr>
</table>

### Metadata  {#Metadata data-text="Metadata"}


*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=78)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata.paths">
<td><h3 id="Metadata.paths" class="add-link hide-from-toc">1</h3></td>
            <td><code>paths</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PathEndpoints'>PathEndpoints</a>&gt;</code>
            </td>
            <td><p>Paths need not be between adjacent nodes, but a valid path from source node
to destination node must exist in the node graph.</p>
</td>
        </tr>
</table>

### Node  {#Node data-text="Node"}


*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=37)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Node.id">
<td><h3 id="Node.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Unique ID that refers to this node in other structs.</p>
</td>
        </tr>
        <tr id="Node.name">
<td><h3 id="Node.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>The name of the node.</p>
</td>
        </tr>
        <tr id="Node.interconnect_name">
<td><h3 id="Node.interconnect_name" class="add-link hide-from-toc">3</h3></td>
            <td><code>interconnect_name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>An optional name of the interconnect the node lives on.</p>
</td>
        </tr>
        <tr id="Node.initial_avg_bandwidth_bps">
<td><h3 id="Node.initial_avg_bandwidth_bps" class="add-link hide-from-toc">4</h3></td>
            <td><code>initial_avg_bandwidth_bps</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Optional average bandwidth value to start with. If not provided, defaults to 0.</p>
</td>
        </tr>
        <tr id="Node.initial_peak_bandwidth_bps">
<td><h3 id="Node.initial_peak_bandwidth_bps" class="add-link hide-from-toc">5</h3></td>
            <td><code>initial_peak_bandwidth_bps</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Optional peak bandwidth value to start with. If not provided, defaults to 0.</p>
</td>
        </tr>
</table>

### NodeBandwidth  {#NodeBandwidth data-text="NodeBandwidth"}


*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=21)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeBandwidth.node_id">
<td><h3 id="NodeBandwidth.node_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>node_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Unique ID that refers to the node this bandwidth is requested for.</p>
</td>
        </tr>
        <tr id="NodeBandwidth.requests">
<td><h3 id="NodeBandwidth.requests" class="add-link hide-from-toc">2</h3></td>
            <td><code>requests</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BandwidthRequest'>BandwidthRequest</a>&gt;:64</code>
            </td>
            <td><p>Set of requests for all edges to this node.</p>
</td>
        </tr>
</table>

### PathEndpoints  {#PathEndpoints data-text="PathEndpoints"}


*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=63)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PathEndpoints.name">
<td><h3 id="PathEndpoints.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>Name for the path which is used for binding.</p>
</td>
        </tr>
        <tr id="PathEndpoints.id">
<td><h3 id="PathEndpoints.id" class="add-link hide-from-toc">2</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Id for the path which is used for binding.</p>
</td>
        </tr>
        <tr id="PathEndpoints.src_node_id">
<td><h3 id="PathEndpoints.src_node_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>src_node_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Source where bus traffic may originate.</p>
</td>
        </tr>
        <tr id="PathEndpoints.dst_node_id">
<td><h3 id="PathEndpoints.dst_node_id" class="add-link hide-from-toc">4</h3></td>
            <td><code>dst_node_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Destination where bus traffic may travel to.</p>
</td>
        </tr>
        <tr id="PathEndpoints.tag">
<td><h3 id="PathEndpoints.tag" class="add-link hide-from-toc">5</h3></td>
            <td><code>tag</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional tag associated with the path. Will be attached to bandwidth requests from
the client of the path automatically.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Device_GetNodeGraph_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetNodeGraph_Result data-text="Device_GetNodeGraph_Result"}
*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=96)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetNodeGraph_Result.response">
<td><h3 id="Device_GetNodeGraph_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetNodeGraph_Response'>Device_GetNodeGraph_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetNodeGraph_Result.framework_err">
<td><h3 id="Device_GetNodeGraph_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetPathEndpoints_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetPathEndpoints_Result data-text="Device_GetPathEndpoints_Result"}
*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=104)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetPathEndpoints_Result.response">
<td><h3 id="Device_GetPathEndpoints_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetPathEndpoints_Response'>Device_GetPathEndpoints_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetPathEndpoints_Result.framework_err">
<td><h3 id="Device_GetPathEndpoints_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetNodesBandwidth_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetNodesBandwidth_Result data-text="Device_SetNodesBandwidth_Result"}
*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=88)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetNodesBandwidth_Result.response">
<td><h3 id="Device_SetNodesBandwidth_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetNodesBandwidth_Response'>Device_SetNodesBandwidth_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetNodesBandwidth_Result.err">
<td><h3 id="Device_SetNodesBandwidth_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetNodesBandwidth_Result.framework_err">
<td><h3 id="Device_SetNodesBandwidth_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Path_SetBandwidth_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Path_SetBandwidth_Result data-text="Path_SetBandwidth_Result"}
*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=119)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Path_SetBandwidth_Result.response">
<td><h3 id="Path_SetBandwidth_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Path_SetBandwidth_Response'>Path_SetBandwidth_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Path_SetBandwidth_Result.err">
<td><h3 id="Path_SetBandwidth_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Path_SetBandwidth_Result.framework_err">
<td><h3 id="Path_SetBandwidth_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="EDGES_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=12">EDGES_MAX</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The largest allowed number of edges from one node to another.</p>
</td>
        </tr>
        <tr id="NAME_MAX_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=10">NAME_MAX_LENGTH</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The longest allowed length for an interconnect or node name.</p>
</td>
        </tr>
</table>

## **SERVICES**

### PathService {#PathService data-text="PathService"}

*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=122)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="path">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=123">path</a></td>
            <td>
                <code>fuchsia.hardware.interconnect/Path</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.interconnect/interconnect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=111)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.interconnect/interconnect.fidl;l=112">device</a></td>
            <td>
                <code>fuchsia.hardware.interconnect/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
