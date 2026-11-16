<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.driver.development

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## CompositeInfoIterator {#CompositeInfoIterator}
*Defined in [fuchsia.driver.development/iterators.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/iterators.fidl;l=16)*
<p>Used to page through a CompositeList.</p>


### GetNext {#CompositeInfoIterator.GetNext}

<p>Returns up to 100 entries at a time. Returns empty when no more
composites are left.</p>



#### Request {#CompositeInfoIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#CompositeInfoIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>composites</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CompositeNodeInfo'>CompositeNodeInfo</a>&gt;</code>
            </td>
        </tr>
</table>

## CompositeNodeSpecIterator {#CompositeNodeSpecIterator}
*Defined in [fuchsia.driver.development/iterators.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/iterators.fidl;l=24)*


### GetNext {#CompositeNodeSpecIterator.GetNext}

<p>Returns empty when no more node groups are left.</p>



#### Request {#CompositeNodeSpecIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#CompositeNodeSpecIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>specs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#CompositeInfo'>CompositeInfo</a>&gt;</code>
            </td>
        </tr>
</table>

## DriverHostInfoIterator {#DriverHostInfoIterator}
*Defined in [fuchsia.driver.development/iterators.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/iterators.fidl;l=38)*


### GetNext {#DriverHostInfoIterator.GetNext}

<p>Returns empty when no more entries left.</p>



#### Request {#DriverHostInfoIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#DriverHostInfoIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>driver_hosts</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DriverHostInfo'>DriverHostInfo</a>&gt;</code>
            </td>
        </tr>
</table>

## DriverInfoIterator {#DriverInfoIterator}
*Defined in [fuchsia.driver.development/iterators.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/iterators.fidl;l=8)*


### GetNext {#DriverInfoIterator.GetNext}

<p>Returns empty when no more entries left.</p>



#### Request {#DriverInfoIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#DriverInfoIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>drivers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#DriverInfo'>DriverInfo</a>&gt;</code>
            </td>
        </tr>
</table>

## Manager {#Manager}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=50)*
<p>Interface for the driver development manager.
This interface should only be used for development and disabled in release builds.</p>


### AddTestNode {#Manager.AddTestNode}

<p>Adds test node under the root node.</p>



#### Request {#Manager.AddTestNode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#TestNodeAddArgs'>TestNodeAddArgs</a></code>
            </td>
        </tr>
</table>


#### Response {#Manager.AddTestNode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_AddTestNode_Result'>Manager_AddTestNode_Result</a></code>
            </td>
        </tr>
</table>

### BindAllUnboundNodes {#Manager.BindAllUnboundNodes}

<p>Attempts to bind all unbound nodes in the topology.
Returns new successful binds.</p>



#### Request {#Manager.BindAllUnboundNodes_Request}

&lt;EMPTY&gt;


#### Response {#Manager.BindAllUnboundNodes_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_BindAllUnboundNodes_Result'>Manager_BindAllUnboundNodes_Result</a></code>
            </td>
        </tr>
</table>

### BindAllUnboundNodes2 {#Manager.BindAllUnboundNodes2}

<p>Attempts to bind all unbound nodes in the topology.
Returns new successful binds.</p>



#### Request {#Manager.BindAllUnboundNodes2_Request}

&lt;EMPTY&gt;


#### Response {#Manager.BindAllUnboundNodes2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_BindAllUnboundNodes2_Result'>Manager_BindAllUnboundNodes2_Result</a></code>
            </td>
        </tr>
</table>

### DisableDriver {#Manager.DisableDriver}

<p>Disables the driver with the given driver component url.
Disabled drivers will not be considered for matching to nodes.
If a |package_hash| is provided, only that specific version of the driver
package will be disabled. Otherwise this applies to all existing versions
of a driver with the given url.
Returns an error ZX_ERR_NOT_FOUND if no drivers were affected.</p>



#### Request {#Manager.DisableDriver_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>driver_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
        <tr>
            <td><code>package_hash</code></td>
            <td>
                <code>string:64?</code>
            </td>
        </tr>
</table>


#### Response {#Manager.DisableDriver_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_DisableDriver_Result'>Manager_DisableDriver_Result</a></code>
            </td>
        </tr>
</table>

### EnableDriver {#Manager.EnableDriver}

<p>Enables the driver with the given driver component url.
This is only meant to revert a |DisableDriver| action.
Returns an error ZX_ERR_NOT_FOUND if no drivers were affected.</p>



#### Request {#Manager.EnableDriver_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>driver_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
        <tr>
            <td><code>package_hash</code></td>
            <td>
                <code>string:64?</code>
            </td>
        </tr>
</table>


#### Response {#Manager.EnableDriver_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_EnableDriver_Result'>Manager_EnableDriver_Result</a></code>
            </td>
        </tr>
</table>

### GetCompositeInfo {#Manager.GetCompositeInfo}

<p>Returns the list of composites in the system. This includes composites
that are not yet assembled and added into the node topology.</p>



#### Request {#Manager.GetCompositeInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#CompositeInfoIterator'>CompositeInfoIterator</a></code>
            </td>
        </tr>
</table>


### GetCompositeNodeSpecs {#Manager.GetCompositeNodeSpecs}

<p>Returns a list of all composite node specs that are known to the system.
If a |name_filter| is provided, the returned list will only include 1 spec,
the one with that exact name.</p>
<p>|iterator| is closed with following epitaphs on error:
ZX_ERR_NOT_FOUND indicates that there are no specs or if a |name_filter| is provided,
that there are no specs with that name.</p>



#### Request {#Manager.GetCompositeNodeSpecs_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name_filter</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#CompositeNodeSpecIterator'>CompositeNodeSpecIterator</a></code>
            </td>
        </tr>
</table>


### GetDriverHostInfo {#Manager.GetDriverHostInfo}

<p>Returns a list of all driver hosts that are known to the system.</p>



#### Request {#Manager.GetDriverHostInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#DriverHostInfoIterator'>DriverHostInfoIterator</a></code>
            </td>
        </tr>
</table>


### GetDriverInfo {#Manager.GetDriverInfo}

<p>Returns a list of all drivers that are known to the system.
If a |driver_filter| is provided, the returned list will be filtered to
only include drivers specified in the filter.</p>
<p>|iterator| is closed with following epitaphs on error:
ZX_ERR_NOT_FOUND indicates that there is no driver matching the given path for at least
one driver in |driver_filter|.
ZX_ERR_BUFFER_TOO_SMALL indicates that the driver's bind program is longer than the
maximum number of instructions (BIND_PROGRAM_INSTRUCTIONS_MAX).</p>



#### Request {#Manager.GetDriverInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>driver_filter</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#DriverInfoIterator'>DriverInfoIterator</a></code>
            </td>
        </tr>
</table>


### GetNodeInfo {#Manager.GetNodeInfo}

<p>Returns the list of nodes that are running on the system.</p>
<p>If a |node_filter| is provided, the returned list will be filtered to
only include nodes specified in the filter. If |exact_match| is true,
then the filter must exactly match a node's topological path;
otherwise, it performs a substring match. The list will be empty if no
nodes match the filter.</p>
<p>|iterator| is closed with following epitaphs on error:
ZX_ERR_BAD_PATH indicates that the given path is not valid.
ZX_ERR_BUFFER_TOO_SMALL indicates either that the given path is too long,
or that the node has more than the maximum number of properties (PROPERTIES_MAX).</p>



#### Request {#Manager.GetNodeInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>node_filter</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#NodeInfoIterator'>NodeInfoIterator</a></code>
            </td>
        </tr>
        <tr>
            <td><code>exact_match</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


### RebindCompositesWithDriver {#Manager.RebindCompositesWithDriver}

<p>Rebinds any composites and composite specs that have the given driver_url. This means the
spec is rematched with possibly another driver, or none if the only matching driver is
disabled, and any active nodes created from this spec are removed and re-bound.</p>
<p>Returns the number of affected composite nodes.</p>



#### Request {#Manager.RebindCompositesWithDriver_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>driver_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
</table>


#### Response {#Manager.RebindCompositesWithDriver_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_RebindCompositesWithDriver_Result'>Manager_RebindCompositesWithDriver_Result</a></code>
            </td>
        </tr>
</table>

### RemoveTestNode {#Manager.RemoveTestNode}

<p>Removes the test node. The node is removed asynchronously and is
not guaranteed to be removed by the time this returns.</p>



#### Request {#Manager.RemoveTestNode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:1024</code>
            </td>
        </tr>
</table>


#### Response {#Manager.RemoveTestNode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_RemoveTestNode_Result'>Manager_RemoveTestNode_Result</a></code>
            </td>
        </tr>
</table>

### RestartDriverHosts {#Manager.RestartDriverHosts}

<p>Restarts all driver hosts containing the driver specified by the <code>driver_url</code>,
and returns the number of driver hosts that were restarted.
The |rematch_flags| will be used to decide for which restarting nodes the existing driver
should be bound vs. for which ones the matching process should be performed again.</p>



#### Request {#Manager.RestartDriverHosts_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>driver_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
        <tr>
            <td><code>rematch_flags</code></td>
            <td>
                <code><a class='link' href='#RestartRematchFlags'>RestartRematchFlags</a></code>
            </td>
        </tr>
</table>


#### Response {#Manager.RestartDriverHosts_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_RestartDriverHosts_Result'>Manager_RestartDriverHosts_Result</a></code>
            </td>
        </tr>
</table>

### RestartWithDictionary {#Manager.RestartWithDictionary}

<p>Restarts the driver components bound to the nodes identified in |node_ids|,
providing them with the given dictionary. All child nodes are also restarted
and provided with this dictionary. This operation is temporary and
is reversed by releasing the |release_fence| that is returned.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Manager.RestartWithDictionary_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:1024</code>
            </td>
        </tr>
        <tr>
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.sandbox/'>fuchsia.component.sandbox</a>/<a class='link' href='../fuchsia.component.sandbox/#DictionaryRef'>DictionaryRef</a></code>
            </td>
        </tr>
</table>


#### Response {#Manager.RestartWithDictionary_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_RestartWithDictionary_Result'>Manager_RestartWithDictionary_Result</a></code>
            </td>
        </tr>
</table>

### RestartWithDictionaryAndPowerDependencies {#Manager.RestartWithDictionaryAndPowerDependencies}

<p>Restarts the driver components bound to the node identified by |moniker|,
providing it with the given dictionary and power dependencies.
All child nodes are also restarted and provided with the dictionary,
but only the node identified by |moniker| will be provided with the
power dependencies. An empty vector of power dependencies results in
the driver's power element having no dependencies other than a
dependency on CPU. The |cpu_token_override| will be used as the token
for making dependencies on the CPU power element. This override remains
in place for all restarted drivers until the fence is released.</p>
<p>The effects of this call are temporary and are reversed by releasing
the |release_fence| that is returned.
TODO(https://fxbug.dev/494673577) Consolidate this API with
<code>RestartWithDictionary</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Manager.RestartWithDictionaryAndPowerDependencies_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:1024</code>
            </td>
        </tr>
        <tr>
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.sandbox/'>fuchsia.component.sandbox</a>/<a class='link' href='../fuchsia.component.sandbox/#DictionaryRef'>DictionaryRef</a></code>
            </td>
        </tr>
        <tr>
            <td><code>power_dependencies</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#LevelDependency'>LevelDependency</a>&gt;:128</code>
            </td>
        </tr>
        <tr>
            <td><code>cpu_token_override</code></td>
            <td>
                <code>handle&lt;event&gt;?</code>
            </td>
        </tr>
        <tr>
            <td><code>node_power_token_overrides</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodePowerTokenOverride'>NodePowerTokenOverride</a>&gt;:16</code>
            </td>
        </tr>
</table>


#### Response {#Manager.RestartWithDictionaryAndPowerDependencies_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_RestartWithDictionaryAndPowerDependencies_Result'>Manager_RestartWithDictionaryAndPowerDependencies_Result</a></code>
            </td>
        </tr>
</table>

### RunHealthCheck {#Manager.RunHealthCheck}

<p>Requests the driver bound to the node identified by |moniker| to perform a self-diagnostic
check.</p>
<p>|moniker| must exactly match either the node's component moniker (as reported in
<code>NodeInfo.moniker</code>) or its topological path. If no node matches, the call fails with
<code>NOT_FOUND</code>; if the matching node does not have a running driver, it fails with
<code>INVALID_STATE</code>.</p>



#### Request {#Manager.RunHealthCheck_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:1024</code>
            </td>
        </tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#HealthCheckRequest'>HealthCheckRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Manager.RunHealthCheck_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_RunHealthCheck_Result'>Manager_RunHealthCheck_Result</a></code>
            </td>
        </tr>
</table>

### StartSuspendSession {#Manager.StartSuspendSession}

<p>Allows the driver node matching |target| and its descendants to
power down by removing the power dependencies that the AllDrivers element holds
on each bound leaf node in the subtree rooted at the node (or on the node itself
if it is a leaf).</p>
<p>The driver remains suspended as long as |token| is held alive. Closing or dropping
the client end of |token| automatically resumes the driver subtree by restoring
its power dependencies. If the target node is restarted while suspended, its suspend
session is cancelled.</p>
<p>Errors:</p>
<ul>
<li><code>ZX_ERR_INTERNAL</code>: If an internal error occurred.</li>
<li><code>ZX_ERR_INVALID_ARGS</code>: If |target.moniker| is missing or empty, or if |target| matches
multiple nodes and requires <code>disambiguator</code> to disambiguate.</li>
<li><code>ZX_ERR_NOT_FOUND</code>: If no node matches |target|, or a power
dependency was not found in Power Broker.</li>
<li><code>ZX_ERR_BAD_STATE</code>: If the target node or a node in its subtree is
not bound to a driver (for example, if the target or a descendant leaf
driver is stopped, unbinding, or mid-restart).</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: If driver suspend is not enabled on the
system, or the target node is a hermetic power test node.</li>
<li><code>ZX_ERR_ACCESS_DENIED</code>: If modifying power dependencies is not
authorized.</li>
<li><code>ZX_ERR_BAD_HANDLE</code>: If an invalid suspend session token handle was
provided.</li>
<li><code>ZX_ERR_ALREADY_EXISTS</code>: If a suspend session is already running for
the target node, an ancestor, or all leaf drivers in its subtree.</li>
<li><code>ZX_ERR_UNAVAILABLE</code>: If the system startup transition has not yet
completed.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Manager.StartSuspendSession_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#NodeTarget'>NodeTarget</a></code>
            </td>
        </tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Manager.StartSuspendSession_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_StartSuspendSession_Result'>Manager_StartSuspendSession_Result</a></code>
            </td>
        </tr>
</table>

### WaitForBootup {#Manager.WaitForBootup}

<p>Waits for bootup to complete.</p>



#### Request {#Manager.WaitForBootup_Request}

&lt;EMPTY&gt;


#### Response {#Manager.WaitForBootup_Response}

&lt;EMPTY&gt;

## NodeInfoIterator {#NodeInfoIterator}
*Defined in [fuchsia.driver.development/iterators.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/iterators.fidl;l=31)*


### GetNext {#NodeInfoIterator.GetNext}

<p>Returns empty when no more entries left.</p>



#### Request {#NodeInfoIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#NodeInfoIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>nodes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeInfo'>NodeInfo</a>&gt;</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Manager_AddTestNode_Response  {#Manager_AddTestNode_Response data-text="Manager_AddTestNode_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=154)*

&lt;EMPTY&gt;

### Manager_BindAllUnboundNodes2_Response  {#Manager_BindAllUnboundNodes2_Response data-text="Manager_BindAllUnboundNodes2_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=146)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Manager_BindAllUnboundNodes2_Response.binding_result">
            <td><code>binding_result</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeBindingInfo'>NodeBindingInfo</a>&gt;:256</code>
            </td>
            <td><p>List of new bindings that happened as a result of this.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Manager_BindAllUnboundNodes_Response  {#Manager_BindAllUnboundNodes_Response data-text="Manager_BindAllUnboundNodes_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=139)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Manager_BindAllUnboundNodes_Response.binding_result">
            <td><code>binding_result</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeBindingInfo'>NodeBindingInfo</a>&gt;:10</code>
            </td>
            <td><p>List of new bindings that happened as a result of this.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Manager_DisableDriver_Response  {#Manager_DisableDriver_Response data-text="Manager_DisableDriver_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=127)*

&lt;EMPTY&gt;

### Manager_EnableDriver_Response  {#Manager_EnableDriver_Response data-text="Manager_EnableDriver_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=135)*

&lt;EMPTY&gt;

### Manager_RebindCompositesWithDriver_Response  {#Manager_RebindCompositesWithDriver_Response data-text="Manager_RebindCompositesWithDriver_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=221)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Manager_RebindCompositesWithDriver_Response.count">
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Manager_RemoveTestNode_Response  {#Manager_RemoveTestNode_Response data-text="Manager_RemoveTestNode_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=160)*

&lt;EMPTY&gt;

### Manager_RestartDriverHosts_Response  {#Manager_RestartDriverHosts_Response data-text="Manager_RestartDriverHosts_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=114)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Manager_RestartDriverHosts_Response.count">
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Manager_RestartWithDictionaryAndPowerDependencies_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Manager_RestartWithDictionaryAndPowerDependencies_Response data-text="Manager_RestartWithDictionaryAndPowerDependencies_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=208)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Manager_RestartWithDictionaryAndPowerDependencies_Response.release_fence">
            <td><code>release_fence</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>The caller should keep this handle alive while the modified drivers are needed.
Releasing this will reset the operation.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Manager_RestartWithDictionary_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Manager_RestartWithDictionary_Response data-text="Manager_RestartWithDictionary_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=175)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Manager_RestartWithDictionary_Response.release_fence">
            <td><code>release_fence</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>The caller should keep this handle alive while the modified drivers are needed.
Releasing this will reset the operation.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Manager_StartSuspendSession_Response  {#Manager_StartSuspendSession_Response data-text="Manager_StartSuspendSession_Response"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=270)*

&lt;EMPTY&gt;

### NodePowerTokenOverride [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NodePowerTokenOverride data-text="NodePowerTokenOverride"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=26)*
<p>Specifies a custom power token override for a targeted child or composite node.
Used during driver restart operations to replace default power topology tokens
with mock or test power tokens.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NodePowerTokenOverride.target_node">
            <td><code>target_node</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>Moniker or name of the target node whose power token should be overridden.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="NodePowerTokenOverride.token">
            <td><code>token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>Custom power element token event handle to associate with the target node.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### DispatcherState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DispatcherState data-text="DispatcherState"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=111)*
<p>The lifecycle state of a dispatcher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DispatcherState.RUNNING">
<td><h3 id="DispatcherState.RUNNING" class="add-link hide-from-toc">RUNNING</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="DispatcherState.SHUTTING_DOWN">
<td><h3 id="DispatcherState.SHUTTING_DOWN" class="add-link hide-from-toc">SHUTTING_DOWN</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="DispatcherState.SHUTDOWN">
<td><h3 id="DispatcherState.SHUTDOWN" class="add-link hide-from-toc">SHUTDOWN</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="DispatcherState.DESTROYED">
<td><h3 id="DispatcherState.DESTROYED" class="add-link hide-from-toc">DESTROYED</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### CompositeNodeInfo  {#CompositeNodeInfo data-text="CompositeNodeInfo"}


*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=80)*
<p>Contains information for a composite node.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeNodeInfo.parent_topological_paths">
<td><h3 id="CompositeNodeInfo.parent_topological_paths" class="add-link hide-from-toc">1</h3></td>
            <td><code>parent_topological_paths</code></td>
            <td>
                <code>vector&lt;string?&gt;</code>
            </td>
            <td><p>The topological paths of the parent nodes of this composite, ordered by index.</p>
</td>
        </tr>
        <tr id="CompositeNodeInfo.topological_path">
<td><h3 id="CompositeNodeInfo.topological_path" class="add-link hide-from-toc">2</h3></td>
            <td><code>topological_path</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The topological path of the created composite node. Empty if not created.</p>
</td>
        </tr>
        <tr id="CompositeNodeInfo.composite">
<td><h3 id="CompositeNodeInfo.composite" class="add-link hide-from-toc">3</h3></td>
            <td><code>composite</code></td>
            <td>
                <code><a class='link' href='#CompositeInfo'>CompositeInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CompositeNodeInfo.parent_monikers">
<td><h3 id="CompositeNodeInfo.parent_monikers" class="add-link hide-from-toc">4</h3></td>
            <td><code>parent_monikers</code></td>
            <td>
                <code>vector&lt;string?&gt;</code>
            </td>
            <td><p>The monikers of the parent nodes of this composite, ordered by index.</p>
</td>
        </tr>
        <tr id="CompositeNodeInfo.moniker">
<td><h3 id="CompositeNodeInfo.moniker" class="add-link hide-from-toc">5</h3></td>
            <td><code>moniker</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>The moniker of the created composite node. Empty if not created.</p>
</td>
        </tr>
</table>

### DispatcherDebugStats  {#DispatcherDebugStats data-text="DispatcherDebugStats"}


*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=139)*
<p>Request and inlining statistics for a dispatcher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DispatcherDebugStats.num_total_requests">
<td><h3 id="DispatcherDebugStats.num_total_requests" class="add-link hide-from-toc">1</h3></td>
            <td><code>num_total_requests</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total number of requests processed by this dispatcher.</p>
</td>
        </tr>
        <tr id="DispatcherDebugStats.num_inlined_requests">
<td><h3 id="DispatcherDebugStats.num_inlined_requests" class="add-link hide-from-toc">2</h3></td>
            <td><code>num_inlined_requests</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of requests that were inlined.</p>
</td>
        </tr>
        <tr id="DispatcherDebugStats.non_inlined">
<td><h3 id="DispatcherDebugStats.non_inlined" class="add-link hide-from-toc">3</h3></td>
            <td><code>non_inlined</code></td>
            <td>
                <code><a class='link' href='#NonInlinedRequestStats'>NonInlinedRequestStats</a></code>
            </td>
            <td><p>Breakdown of reasons why requests were not inlined.</p>
</td>
        </tr>
</table>

### DispatcherInfo  {#DispatcherInfo data-text="DispatcherInfo"}


*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=166)*
<p>Contains information for a dispatcher.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DispatcherInfo.driver">
<td><h3 id="DispatcherInfo.driver" class="add-link hide-from-toc">1</h3></td>
            <td><code>driver</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>The driver which created this dispatcher.</p>
</td>
        </tr>
        <tr id="DispatcherInfo.name">
<td><h3 id="DispatcherInfo.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the dispatcher.</p>
</td>
        </tr>
        <tr id="DispatcherInfo.options">
<td><h3 id="DispatcherInfo.options" class="add-link hide-from-toc">3</h3></td>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The options the dispatcher was created with.</p>
</td>
        </tr>
        <tr id="DispatcherInfo.scheduler_role">
<td><h3 id="DispatcherInfo.scheduler_role" class="add-link hide-from-toc">4</h3></td>
            <td><code>scheduler_role</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The scheduler role of the dispatcher.</p>
</td>
        </tr>
        <tr id="DispatcherInfo.dispatcher_ptr">
<td><h3 id="DispatcherInfo.dispatcher_ptr" class="add-link hide-from-toc">5</h3></td>
            <td><code>dispatcher_ptr</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the dispatcher in the driver host process.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DispatcherInfo.driver_ptr">
<td><h3 id="DispatcherInfo.driver_ptr" class="add-link hide-from-toc">6</h3></td>
            <td><code>driver_ptr</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the driver owner in the driver host process.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DispatcherInfo.synchronized">
<td><h3 id="DispatcherInfo.synchronized" class="add-link hide-from-toc">7</h3></td>
            <td><code>synchronized</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the dispatcher is synchronized.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DispatcherInfo.allow_sync_calls">
<td><h3 id="DispatcherInfo.allow_sync_calls" class="add-link hide-from-toc">8</h3></td>
            <td><code>allow_sync_calls</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the dispatcher allows blocking synchronous calls.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DispatcherInfo.state">
<td><h3 id="DispatcherInfo.state" class="add-link hide-from-toc">9</h3></td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#DispatcherState'>DispatcherState</a></code>
            </td>
            <td><p>Current lifecycle state of the dispatcher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DispatcherInfo.destroy_context">
<td><h3 id="DispatcherInfo.destroy_context" class="add-link hide-from-toc">10</h3></td>
            <td><code>destroy_context</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Name of the dispatcher that initiated destruction, if <code>Destroy</code> was called.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DispatcherInfo.destroy_user_initiated">
<td><h3 id="DispatcherInfo.destroy_user_initiated" class="add-link hide-from-toc">11</h3></td>
            <td><code>destroy_user_initiated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether <code>Destroy</code> was user-initiated (<code>true</code>) or environment-initiated (<code>false</code>).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DispatcherInfo.debug_stats">
<td><h3 id="DispatcherInfo.debug_stats" class="add-link hide-from-toc">12</h3></td>
            <td><code>debug_stats</code></td>
            <td>
                <code><a class='link' href='#DispatcherDebugStats'>DispatcherDebugStats</a></code>
            </td>
            <td><p>Request and inlining statistics for the dispatcher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DispatcherInfo.queued_tasks">
<td><h3 id="DispatcherInfo.queued_tasks" class="add-link hide-from-toc">13</h3></td>
            <td><code>queued_tasks</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#QueuedTaskInfo'>QueuedTaskInfo</a>&gt;</code>
            </td>
            <td><p>Currently queued tasks on the dispatcher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DispatcherInfo.num_queued_tasks">
<td><h3 id="DispatcherInfo.num_queued_tasks" class="add-link hide-from-toc">14</h3></td>
            <td><code>num_queued_tasks</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total number of queued tasks on the dispatcher prior to any truncation.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### DriverHostInfo  {#DriverHostInfo data-text="DriverHostInfo"}


*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=221)*
<p>Contains information for a driver host.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DriverHostInfo.process_koid">
<td><h3 id="DriverHostInfo.process_koid" class="add-link hide-from-toc">1</h3></td>
            <td><code>process_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>The process KOID of the driver host.</p>
</td>
        </tr>
        <tr id="DriverHostInfo.threads">
<td><h3 id="DriverHostInfo.threads" class="add-link hide-from-toc">2</h3></td>
            <td><code>threads</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ThreadInfo'>ThreadInfo</a>&gt;</code>
            </td>
            <td><p>The list of threads of the driver host.</p>
</td>
        </tr>
        <tr id="DriverHostInfo.drivers">
<td><h3 id="DriverHostInfo.drivers" class="add-link hide-from-toc">3</h3></td>
            <td><code>drivers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a>&gt;</code>
            </td>
            <td><p>List of drivers loaded into this driver host.</p>
</td>
        </tr>
        <tr id="DriverHostInfo.dispatchers">
<td><h3 id="DriverHostInfo.dispatchers" class="add-link hide-from-toc">4</h3></td>
            <td><code>dispatchers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DispatcherInfo'>DispatcherInfo</a>&gt;</code>
            </td>
            <td><p>List of dispatchers .</p>
</td>
        </tr>
        <tr id="DriverHostInfo.name">
<td><h3 id="DriverHostInfo.name" class="add-link hide-from-toc">5</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Optional name of the driver host.</p>
</td>
        </tr>
</table>

### NodeBindingInfo  {#NodeBindingInfo data-text="NodeBindingInfo"}


*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=62)*
<p>Information about a node binding to either a driver or a composite.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeBindingInfo.node_name">
<td><h3 id="NodeBindingInfo.node_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>node_name</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>Full topological name of the node.</p>
</td>
        </tr>
        <tr id="NodeBindingInfo.driver_url">
<td><h3 id="NodeBindingInfo.driver_url" class="add-link hide-from-toc">2</h3></td>
            <td><code>driver_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>This is the component url for the driver that bound to the node.
If this is present, then |composite_parents| must not be.</p>
</td>
        </tr>
        <tr id="NodeBindingInfo.composite_parents">
<td><h3 id="NodeBindingInfo.composite_parents" class="add-link hide-from-toc">3</h3></td>
            <td><code>composite_parents</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#CompositeParent'>CompositeParent</a>&gt;</code>
            </td>
            <td><p>The composite parents that this node binded to.
If this is present, then |driver_url| must not be.</p>
</td>
        </tr>
</table>

### NodeInfo  {#NodeInfo data-text="NodeInfo"}


*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=14)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeInfo.id">
<td><h3 id="NodeInfo.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique ID identifying the node.</p>
</td>
        </tr>
        <tr id="NodeInfo.parent_ids">
<td><h3 id="NodeInfo.parent_ids" class="add-link hide-from-toc">2</h3></td>
            <td><code>parent_ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td><p>List of ids representing parents. If more than one, this is a composite node.</p>
</td>
        </tr>
        <tr id="NodeInfo.child_ids">
<td><h3 id="NodeInfo.child_ids" class="add-link hide-from-toc">3</h3></td>
            <td><code>child_ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td><p>List of ids representing children.</p>
</td>
        </tr>
        <tr id="NodeInfo.driver_host_koid">
<td><h3 id="NodeInfo.driver_host_koid" class="add-link hide-from-toc">4</h3></td>
            <td><code>driver_host_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>The process KOID of the driver host the driver resides within.</p>
</td>
        </tr>
        <tr id="NodeInfo.bound_driver_url">
<td><h3 id="NodeInfo.bound_driver_url" class="add-link hide-from-toc">5</h3></td>
            <td><code>bound_driver_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>URL to the driver component manifest</p>
</td>
        </tr>
        <tr id="NodeInfo.moniker">
<td><h3 id="NodeInfo.moniker" class="add-link hide-from-toc">7</h3></td>
            <td><code>moniker</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>The collection-relative moniker of the node.</p>
</td>
        </tr>
        <tr id="NodeInfo.node_property_list">
<td><h3 id="NodeInfo.node_property_list" class="add-link hide-from-toc">8</h3></td>
            <td><code>node_property_list</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#NodeProperties'>NodeProperties</a></code>
            </td>
            <td><p>Properties of the node.</p>
</td>
        </tr>
        <tr id="NodeInfo.offer_list">
<td><h3 id="NodeInfo.offer_list" class="add-link hide-from-toc">9</h3></td>
            <td><code>offer_list</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Offer'>Offer</a>&gt;</code>
            </td>
            <td><p>Component offers to the node.</p>
</td>
        </tr>
        <tr id="NodeInfo.quarantined">
<td><h3 id="NodeInfo.quarantined" class="add-link hide-from-toc">10</h3></td>
            <td><code>quarantined</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the node is in a quarantined state. That is, the |bound_driver_url| has failed to
start, and the node is no longer running its driver instance.</p>
</td>
        </tr>
        <tr id="NodeInfo.bus_topology">
<td><h3 id="NodeInfo.bus_topology" class="add-link hide-from-toc">11</h3></td>
            <td><code>bus_topology</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#BusInfo'>BusInfo</a>&gt;:20</code>
            </td>
            <td><p>Information about the node's bus topology.</p>
</td>
        </tr>
        <tr id="NodeInfo.topological_path">
<td><h3 id="NodeInfo.topological_path" class="add-link hide-from-toc">12</h3></td>
            <td><code>topological_path</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>The topological path of the node in devfs.</p>
</td>
        </tr>
        <tr id="NodeInfo.is_running">
<td><h3 id="NodeInfo.is_running" class="add-link hide-from-toc">13</h3></td>
            <td><code>is_running</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the driver bound to this node has completed starting and is currently running.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="NodeInfo.disambiguator">
<td><h3 id="NodeInfo.disambiguator" class="add-link hide-from-toc">14</h3></td>
            <td><code>disambiguator</code></td>
            <td>
                <code>string:16</code>
            </td>
            <td><p>Deterministic, stable hash of the node's primary-parent ancestry, used to disambiguate
nodes whose monikers collide.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### NodeTarget  {#NodeTarget data-text="NodeTarget"}


*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=38)*
<p>Identifies a target driver node by its component moniker and optional disambiguator.</p>
<p>Field values can be retrieved from <code>Manager.GetNodeInfo</code> or viewed by driver
developers with <code>ffx driver node list -v</code> and <code>ffx driver node show</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeTarget.moniker">
<td><h3 id="NodeTarget.moniker" class="add-link hide-from-toc">1</h3></td>
            <td><code>moniker</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>Required. Component moniker of the target node.</p>
</td>
        </tr>
        <tr id="NodeTarget.disambiguator">
<td><h3 id="NodeTarget.disambiguator" class="add-link hide-from-toc">2</h3></td>
            <td><code>disambiguator</code></td>
            <td>
                <code>string:16</code>
            </td>
            <td><p>Optional. 16-character deterministic structural disambiguator of the
target node, used to disambiguate colliding monikers.</p>
</td>
        </tr>
</table>

### NonInlinedRequestStats  {#NonInlinedRequestStats data-text="NonInlinedRequestStats"}


*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=120)*
<p>Breakdown of reasons why requests were not inlined by the driver runtime.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NonInlinedRequestStats.allow_sync_calls">
<td><h3 id="NonInlinedRequestStats.allow_sync_calls" class="add-link hide-from-toc">1</h3></td>
            <td><code>allow_sync_calls</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Calling from a non-blocking to a blocking (<code>ALLOW_SYNC_CALLS</code>) dispatcher.</p>
</td>
        </tr>
        <tr id="NonInlinedRequestStats.parallel_dispatch">
<td><h3 id="NonInlinedRequestStats.parallel_dispatch" class="add-link hide-from-toc">2</h3></td>
            <td><code>parallel_dispatch</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Another thread was already dispatching a request.</p>
</td>
        </tr>
        <tr id="NonInlinedRequestStats.task">
<td><h3 id="NonInlinedRequestStats.task" class="add-link hide-from-toc">3</h3></td>
            <td><code>task</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The request was a task.</p>
</td>
        </tr>
        <tr id="NonInlinedRequestStats.unknown_thread">
<td><h3 id="NonInlinedRequestStats.unknown_thread" class="add-link hide-from-toc">4</h3></td>
            <td><code>unknown_thread</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The request was queued from an unknown thread.</p>
</td>
        </tr>
        <tr id="NonInlinedRequestStats.reentrant">
<td><h3 id="NonInlinedRequestStats.reentrant" class="add-link hide-from-toc">5</h3></td>
            <td><code>reentrant</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The request would have been reentrant.</p>
</td>
        </tr>
        <tr id="NonInlinedRequestStats.channel_wait_not_yet_registered">
<td><h3 id="NonInlinedRequestStats.channel_wait_not_yet_registered" class="add-link hide-from-toc">6</h3></td>
            <td><code>channel_wait_not_yet_registered</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Channel wait was not yet registered when the message was received.</p>
</td>
        </tr>
        <tr id="NonInlinedRequestStats.no_thread_migration">
<td><h3 id="NonInlinedRequestStats.no_thread_migration" class="add-link hide-from-toc">7</h3></td>
            <td><code>no_thread_migration</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Called into a dispatcher that wasn't allowed to migrate threads.</p>
</td>
        </tr>
</table>

### QueuedTaskInfo  {#QueuedTaskInfo data-text="QueuedTaskInfo"}


*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=150)*
<p>Diagnostic information for a task queued on a dispatcher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="QueuedTaskInfo.ptr">
<td><h3 id="QueuedTaskInfo.ptr" class="add-link hide-from-toc">1</h3></td>
            <td><code>ptr</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the queued <code>async_task_t</code>.</p>
</td>
        </tr>
        <tr id="QueuedTaskInfo.handler">
<td><h3 id="QueuedTaskInfo.handler" class="add-link hide-from-toc">2</h3></td>
            <td><code>handler</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the task handler function.</p>
</td>
        </tr>
        <tr id="QueuedTaskInfo.initiating_dispatcher">
<td><h3 id="QueuedTaskInfo.initiating_dispatcher" class="add-link hide-from-toc">3</h3></td>
            <td><code>initiating_dispatcher</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the dispatcher that queued this task, if queued from a runtime thread.</p>
</td>
        </tr>
        <tr id="QueuedTaskInfo.initiating_dispatcher_name">
<td><h3 id="QueuedTaskInfo.initiating_dispatcher_name" class="add-link hide-from-toc">4</h3></td>
            <td><code>initiating_dispatcher_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Name of the dispatcher that queued this task, if known.</p>
</td>
        </tr>
        <tr id="QueuedTaskInfo.initiating_driver">
<td><h3 id="QueuedTaskInfo.initiating_driver" class="add-link hide-from-toc">5</h3></td>
            <td><code>initiating_driver</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the driver that queued this task, if queued from a runtime thread.</p>
</td>
        </tr>
        <tr id="QueuedTaskInfo.initiating_driver_url">
<td><h3 id="QueuedTaskInfo.initiating_driver_url" class="add-link hide-from-toc">6</h3></td>
            <td><code>initiating_driver_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>URL of the driver that queued this task, if known.</p>
</td>
        </tr>
</table>

### TestNodeAddArgs  {#TestNodeAddArgs data-text="TestNodeAddArgs"}


*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=238)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TestNodeAddArgs.name">
<td><h3 id="TestNodeAddArgs.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>Name of the node.</p>
</td>
        </tr>
        <tr id="TestNodeAddArgs.properties">
<td><h3 id="TestNodeAddArgs.properties" class="add-link hide-from-toc">2</h3></td>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#NodeProperties'>NodeProperties</a></code>
            </td>
            <td><p>Properties of the node.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### ThreadInfo  {#ThreadInfo data-text="ThreadInfo"}


*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=98)*
<p>Contains information for a thread.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ThreadInfo.koid">
<td><h3 id="ThreadInfo.koid" class="add-link hide-from-toc">1</h3></td>
            <td><code>koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>The koid for the thread.</p>
</td>
        </tr>
        <tr id="ThreadInfo.name">
<td><h3 id="ThreadInfo.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the thread.</p>
</td>
        </tr>
        <tr id="ThreadInfo.scheduler_role">
<td><h3 id="ThreadInfo.scheduler_role" class="add-link hide-from-toc">3</h3></td>
            <td><code>scheduler_role</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The scheduler role of the thread.</p>
</td>
        </tr>
</table>


## **UNIONS**

### CompositeInfo [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CompositeInfo data-text="CompositeInfo"}
*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=75)*
<p>Contains information for a composite.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeInfo.composite">
<td><h3 id="CompositeInfo.composite" class="add-link hide-from-toc">2</h3></td>
            <td><code>composite</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#CompositeInfo'>CompositeInfo</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_AddTestNode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_AddTestNode_Result data-text="Manager_AddTestNode_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=154)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_AddTestNode_Result.response">
<td><h3 id="Manager_AddTestNode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_AddTestNode_Response'>Manager_AddTestNode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_AddTestNode_Result.err">
<td><h3 id="Manager_AddTestNode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#NodeError'>NodeError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_AddTestNode_Result.framework_err">
<td><h3 id="Manager_AddTestNode_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_BindAllUnboundNodes2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_BindAllUnboundNodes2_Result data-text="Manager_BindAllUnboundNodes2_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=146)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_BindAllUnboundNodes2_Result.response">
<td><h3 id="Manager_BindAllUnboundNodes2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_BindAllUnboundNodes2_Response'>Manager_BindAllUnboundNodes2_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_BindAllUnboundNodes2_Result.err">
<td><h3 id="Manager_BindAllUnboundNodes2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_BindAllUnboundNodes2_Result.framework_err">
<td><h3 id="Manager_BindAllUnboundNodes2_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_BindAllUnboundNodes_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_BindAllUnboundNodes_Result data-text="Manager_BindAllUnboundNodes_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=139)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_BindAllUnboundNodes_Result.response">
<td><h3 id="Manager_BindAllUnboundNodes_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_BindAllUnboundNodes_Response'>Manager_BindAllUnboundNodes_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_BindAllUnboundNodes_Result.err">
<td><h3 id="Manager_BindAllUnboundNodes_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_BindAllUnboundNodes_Result.framework_err">
<td><h3 id="Manager_BindAllUnboundNodes_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_DisableDriver_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_DisableDriver_Result data-text="Manager_DisableDriver_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=127)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_DisableDriver_Result.response">
<td><h3 id="Manager_DisableDriver_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_DisableDriver_Response'>Manager_DisableDriver_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_DisableDriver_Result.err">
<td><h3 id="Manager_DisableDriver_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_DisableDriver_Result.framework_err">
<td><h3 id="Manager_DisableDriver_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_EnableDriver_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_EnableDriver_Result data-text="Manager_EnableDriver_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=135)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_EnableDriver_Result.response">
<td><h3 id="Manager_EnableDriver_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_EnableDriver_Response'>Manager_EnableDriver_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_EnableDriver_Result.err">
<td><h3 id="Manager_EnableDriver_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_EnableDriver_Result.framework_err">
<td><h3 id="Manager_EnableDriver_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_RebindCompositesWithDriver_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_RebindCompositesWithDriver_Result data-text="Manager_RebindCompositesWithDriver_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=221)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_RebindCompositesWithDriver_Result.response">
<td><h3 id="Manager_RebindCompositesWithDriver_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_RebindCompositesWithDriver_Response'>Manager_RebindCompositesWithDriver_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_RebindCompositesWithDriver_Result.err">
<td><h3 id="Manager_RebindCompositesWithDriver_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_RemoveTestNode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_RemoveTestNode_Result data-text="Manager_RemoveTestNode_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=160)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_RemoveTestNode_Result.response">
<td><h3 id="Manager_RemoveTestNode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_RemoveTestNode_Response'>Manager_RemoveTestNode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_RemoveTestNode_Result.err">
<td><h3 id="Manager_RemoveTestNode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_RemoveTestNode_Result.framework_err">
<td><h3 id="Manager_RemoveTestNode_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_RestartDriverHosts_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_RestartDriverHosts_Result data-text="Manager_RestartDriverHosts_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=114)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_RestartDriverHosts_Result.response">
<td><h3 id="Manager_RestartDriverHosts_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_RestartDriverHosts_Response'>Manager_RestartDriverHosts_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_RestartDriverHosts_Result.err">
<td><h3 id="Manager_RestartDriverHosts_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_RestartDriverHosts_Result.framework_err">
<td><h3 id="Manager_RestartDriverHosts_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_RestartWithDictionaryAndPowerDependencies_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Manager_RestartWithDictionaryAndPowerDependencies_Result data-text="Manager_RestartWithDictionaryAndPowerDependencies_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=208)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_RestartWithDictionaryAndPowerDependencies_Result.response">
<td><h3 id="Manager_RestartWithDictionaryAndPowerDependencies_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_RestartWithDictionaryAndPowerDependencies_Response'>Manager_RestartWithDictionaryAndPowerDependencies_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_RestartWithDictionaryAndPowerDependencies_Result.err">
<td><h3 id="Manager_RestartWithDictionaryAndPowerDependencies_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_RestartWithDictionary_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Manager_RestartWithDictionary_Result data-text="Manager_RestartWithDictionary_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=175)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_RestartWithDictionary_Result.response">
<td><h3 id="Manager_RestartWithDictionary_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_RestartWithDictionary_Response'>Manager_RestartWithDictionary_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_RestartWithDictionary_Result.err">
<td><h3 id="Manager_RestartWithDictionary_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_RunHealthCheck_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_RunHealthCheck_Result data-text="Manager_RunHealthCheck_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=235)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_RunHealthCheck_Result.response">
<td><h3 id="Manager_RunHealthCheck_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#HealthCheckResponse'>HealthCheckResponse</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_RunHealthCheck_Result.err">
<td><h3 id="Manager_RunHealthCheck_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#HealthCheckError'>HealthCheckError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_RunHealthCheck_Result.framework_err">
<td><h3 id="Manager_RunHealthCheck_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Manager_StartSuspendSession_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_StartSuspendSession_Result data-text="Manager_StartSuspendSession_Result"}
*Defined in [fuchsia.driver.development/development.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=270)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_StartSuspendSession_Result.response">
<td><h3 id="Manager_StartSuspendSession_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_StartSuspendSession_Response'>Manager_StartSuspendSession_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_StartSuspendSession_Result.err">
<td><h3 id="Manager_StartSuspendSession_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_StartSuspendSession_Result.framework_err">
<td><h3 id="Manager_StartSuspendSession_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### RestartRematchFlags [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RestartRematchFlags data-text="RestartRematchFlags"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.development/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=250)*
<p>These flags indicate when a |fuchsia.driver.index.DriverIndex::MatchDriver| call should be
made for a node that is restarting in order to find a new driver, instead of reusing the driver
that was previously bound to the node.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RestartRematchFlags.REQUESTED">
<td><h3 id="RestartRematchFlags.REQUESTED" class="add-link hide-from-toc">REQUESTED</h3></td>
            <td>1</td>
            <td><p>Rematch nodes that are currently bound to the requested driver. The requested driver is
the driver url that the restart operation was initiated for.</p>
</td>
        </tr>
        <tr id="RestartRematchFlags.NON_REQUESTED">
<td><h3 id="RestartRematchFlags.NON_REQUESTED" class="add-link hide-from-toc">NON_REQUESTED</h3></td>
            <td>2</td>
            <td><p>Rematch nodes that are currently bound to a driver other than the requested driver. These
are nodes that are affected by the restart of the requested driver, for example when
it is a colocated parent.</p>
</td>
        </tr>
        <tr id="RestartRematchFlags.COMPOSITE_SPEC">
<td><h3 id="RestartRematchFlags.COMPOSITE_SPEC" class="add-link hide-from-toc">COMPOSITE_SPEC</h3></td>
            <td>8</td>
            <td><p>Rematch nodes that are created as part of a completed composite spec.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="BINDING_RESULT_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=13">BINDING_RESULT_MAX</a></td>
                <td>
                    <code>10</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="BINDING_RESULT_MAX_2">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=15">BINDING_RESULT_MAX_2</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="HASH_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=17">HASH_LENGTH</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_SEGMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=12">MAX_SEGMENTS</a></td>
                <td>
                    <code>20</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="NODE_MONIKER_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/types.fidl;l=11">NODE_MONIKER_MAX</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="POWER_TOKEN_OVERRIDES_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.development/development.fidl;l=20">POWER_TOKEN_OVERRIDES_MAX</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint8</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
